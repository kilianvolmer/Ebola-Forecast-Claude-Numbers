# Numbers forecast — 2026 Bundibugyo Ebola outbreak, DR Congo (reported confirmed counts)

**forecast_date:** 2026-11-24 (Tuesday; from the pipeline runtime contract)
**Information cutoff / shared issue time:** 2026-11-24T06:00Z
**Output CSV:** `forecasts/numbers/2026-11-24.csv` (16 rows, DRC only, 19-quantile schema). No prior `2026-11-24*.csv` existed, so no `_v2` suffix.
**Prior rounds (in-repo; no `prior_forecasts/` mount this run):** `forecasts/numbers/2026-11-17.csv` + `reasoning/2026-11-17_numbers-forecast.md` (its +1 target 2026-11-22 is **not yet observed**; scored provisionally on 6 of its 8 days); `forecasts/numbers/2026-11-10.csv` (its +1 target 2026-11-15 is now **final**); `forecasts/numbers/2026-11-03.csv` (+2 target 2026-11-15 now final); `forecasts/numbers/2026-10-27.csv` (+3 target 2026-11-15 now final). All scored in §3, used as priors, not copied.

**Headline: the plateau held for a third week, and the anchor weekday moved from Saturday to Friday.** The series now runs to **2026-11-20 (a Friday)**, so the Sun–Sat weekly grid that framed the last eight rounds no longer ends on the anchor. I re-cut the weekly series on a **Sat–Fri** grid ending exactly at the anchor. On that grid the last five weeks read **461, 538, 464, 438, 446** confirmed cases and **267, 255, 244, 230, 243** confirmed deaths: a step down from the late-October peak followed by three weeks at ~440–465, with the newest week **up 1.8% on cases and up 5.7% on deaths**. The 14-day case-rate ladder fell for a third time (71.57 → 64.43 → **63.14**/day) and the 28-day ladder for a third time (70.14 → 67.89 → **67.36**), but the 7-day rate (63.71) now sits *above* the 14-day (63.14). The fall in the smoothers is the late-October peak rolling out of the window, not an ongoing descent. The **+1 bridging window is 9 days** (2026-11-21 … 2026-11-29); `days_from_anchor` = 9 / 16 / 23 / 30.

**The changes this round:** λ₀ 65.5 → **63.6** cases/day (−2.9%); λ_D 34.4 → **34.3** deaths/day (−0.3%); the case weekly-ratio path moves from a 0.9930 geometric mean to **0.9915**; the death ratio path from 0.9940 to **0.9947**; the same-window death:case ratio is raised from ~0.513 to **~0.530**; case widths are **widened ~4.5%**, death widths **narrowed ~3%**; and the between-horizon correlation is **lowered from ρ ≈ 0.85 to ρ ≈ 0.75**. The direction of the level moves is set by the scoring in §3, where last round's +1 is running at roughly the **47th percentile on cases and the 56th on deaths** on 6 of 8 days, and the now-final 2026-11-10 +1 came in at the **42.5th / 55.0th**.

**Data-quality status re-read from the metadata this round (not carried forward):**
- **The anchor day 2026-11-20 is curated-corroborated.** The metadata's four live GitHub series all carry `latest_date: 2026-11-20` with `latest_value` **11762** (confirmed cases), **5775** (confirmed deaths), **3240** (recovered) and **2036** (suspected in isolation) — all four identical to the combined CSV's last row (line 183). An `insp_fallback` entry for 2026-11-20 exists (SitRep **N°190**) but its `values` object is **empty** `{}` and its `missing_columns` are the three long-dead suspected-case columns, so it contributed nothing to the confirmed series. Second consecutive round with a curated anchor.
- **Days 2026-11-15 … 2026-11-19 are clean.** No `insp_fallback`, no `insp_gap_fallbacks` and no `github_parser_conflicts` entry exists for any of them (a grep of the metadata for those dates returns nothing). They came straight from the curated GitHub series.
- **No new `github_parser_conflicts` after 2026-11-06.** The register's last entry remains 11-06 (cases github 10878 vs parser 10879; recovered 2919 vs 2935; github retained both). Days 11-07 … 11-20 are conflict-free — a third clean fortnight.
- **The 2026-11-02 gap persists** (the series jumps 11-01 → 11-03). None of the windows used below has 11-02 as an endpoint, so every rate statistic here is gap-immune. The one cost is one missing trailing-7 reading (ending 11-09), dropped symmetrically from both sides of the matched-weekday comparison in §4.
- **`outdated_INSP_reports.csv` is unchanged for a sixth week** — 5 rows, latest moved 2026-10-05 (SitRep N°140 for 10-01 superseded by N°141). No numbers taken from it.
- **`national_suspected_cases_in_isolation` has roughly doubled in two weeks** — Sat–Fri weekly mean 1125.3 → **1812.1** (+61%), with daily values 1681, 1681, 1743, 1743, 1722, 2079, 2036 over 11-14 … 11-20. Treated in §5.4 and §7.2 as right-tail width, **not** as a median driver.
- **Reporting lag at the anchor is 4 days** (anchor 11-20, cutoff 11-24T06:00Z), one day longer than last round's 3. The whole +1 window is unobserved and begins the day after the anchor.

---

## 1. Sources actually read (this run)

| File | What I used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative **confirmed** cases & deaths, daily, through **2026-11-20** (last row, line 183); also `national_cumulative_recovered_cases` and `national_suspected_cases_in_isolation`. Rows read: header (line 1), lines 85–120 and 120–183 |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance; anchor corroboration (`latest_date 2026-11-20`, values 11762 / 5775 / 3240 / 2036); the empty-`values` `insp_fallback` for 11-20 (SitRep N°190); the conflict register (latest entry 11-06, read in full at lines 995–1021); the stale suspected-case columns (270 @ 2026-08-04, 91 @ 2026-07-11, 13393 @ 2026-08-04) |
| `data/processed/outdated_INSP_reports.csv` | 5 rows, latest moved 2026-10-05. Unchanged for a sixth week. No numbers taken from it |
| `forecasts/numbers/2026-11-17.csv`, `reasoning/2026-11-17_numbers-forecast.md` | Prior forecast + method; scored in §3 (its +1 is 6/8 observed) |
| `forecasts/numbers/2026-11-10.csv` | Its +1 target (2026-11-15) is now **fully** observed; scored cleanly in §3 |
| `forecasts/numbers/2026-11-03.csv` | Its +2 target (2026-11-15) is now **fully** observed; scored in §3 |
| `forecasts/numbers/2026-10-27.csv` | Its +3 target (2026-11-15) is now **fully** observed; scored in §3 (rows 4 and 12 read individually) |

I did **not** take any figure from `data/processed/README_bdbv2026_mobility_data.md` (established in prior rounds to contain no case, death or intervention figures; its coverage ends 2025-12-22, before this outbreak). The task forecasts DRC only; other countries enter only through the separate spillover forecast.

There are still **no qualitative/narrative sources in this repository** — no WHO bulletins, no situation-report text, no vaccination-coverage or response-capacity series. Every number below is arithmetic on `DRC_numerical_data_daily.csv`. The sole authority is INSP (the DRC national public-health institute), so there is no inter-organisation disagreement to reconcile; the within-INSP curated-vs-parser conflicts recorded in the metadata are already applied in the combined CSV. **No disagreement with the reference series arises anywhere in this round.**

**Basis:** reported **confirmed** cases and **confirmed** deaths (`national_cumulative_confirmed_cases` / `national_cumulative_confirmed_deaths`). Suspected cases and suspected deaths are **not** included in any forecast figure.

**Safety boundary.** Nothing in this round required, retrieved or restated any laboratory, diagnostic, sample-handling, clinical-treatment, dosing or experimental-design material; the repository contains none and I did not supply any from memory or analogy. This is a population-level count forecast only.

---

## 2. Frame

**Country.** DRC only (`country = DRC`).

**Weekday verification.** 2026 is not a leap year. Cumulative day-of-year offsets: Jan 31, Feb 59, Mar 90, Apr 120, May 151, Jun 181, Jul 212, Aug 243, Sep 273, Oct 304, Nov 334. So Nov d → doy 304 + d; Dec d → doy 334 + d. The independent weekday fix carried forward from the Uganda metadata string "Tuesday, 28 July 2026" → **doy 209 is a Tuesday**. Everything follows by doy subtraction mod 7:

- 2026-11-20 → doy 324; 324 − 209 = 115; 115 mod 7 = 3 → Tue + 3 = **Friday** (anchor) ✔
- 2026-11-24 → doy 328; 119 mod 7 = 0 → **Tuesday** ✔ (matches the runtime contract)
- 2026-11-29 → doy 333; 124 mod 7 = 5 → **Sunday** ✔
- 2026-12-06 → doy 340; 131 mod 7 = 5 → **Sunday** ✔
- 2026-12-13 → doy 347; 138 mod 7 = 5 → **Sunday** ✔
- 2026-12-20 → doy 354; 145 mod 7 = 5 → **Sunday** ✔

The four Sundays strictly after forecast_date are therefore **2026-11-29, 12-06, 12-13, 12-20** — matching the runtime contract. (2026-11-22 is a Sunday but is *before* forecast_date, so it is not a horizon; it is also not in the data, which is why last round's +1 cannot yet be finally scored.)

**Anchor (+0).**

| anchor_date | cum. confirmed cases | cum. confirmed deaths | source |
|---|---|---|---|
| **2026-11-20** (Fri) | **11762** | **5775** | `DRC_numerical_data_daily.csv` last row (line 183); corroborated by `DRC_numerical_data_daily_metadata.json` → GitHub `latest_date 2026-11-20`, `latest_value` 11762 (cases) and 5775 (deaths) |

Both metrics are reported on the same latest date, so a single `anchor_date` serves both; 2026-11-20 is the latest date on or before the 2026-11-24T06:00Z cutoff on which **either** metric is reported.

**`days_from_anchor`** (doy subtraction from 324): 333 − 324 = **9**; 340 − 324 = **16**; 347 − 324 = **23**; 354 − 324 = **30**.

So the **+1 `new` figure covers a 9-day bridging interval (2026-11-21 … 2026-11-29)**; +2/+3/+4 are clean 7-day weeks (11-30…12-06, 12-07…12-13, 12-14…12-20). The 9 days are handled inside the piecewise-exponential integration (§5.5), not by pro-rating a weekly figure.

**The weekly-grid change.** Because the anchor moved from Saturday (11-14) to Friday (11-20), the Sun–Sat grid used in the last eight rounds no longer terminates at the anchor, and it **cannot be advanced**: the Sun–Sat week 11-15 … 11-21 is incomplete (the file stops at 11-20). I therefore re-cut the weekly series on a **Sat–Fri grid ending at the anchor**, and flag every place where the alignment change matters (§5.1, §7.2). All level and trend statistics use multiples of 7 days ending at the anchor, so they are weekday-balanced regardless of grid name.

---

## 3. Scoring the prior forecasts

### 3.1 The 2026-11-10 forecast's +1 target (2026-11-15) is now FINAL

Window 11-08 … 11-15, 8 days, from anchor 11-07 (10920 cases / 5323 deaths).
- **Observed cases:** 11432 − 10920 = **512**.
- **Observed deaths:** 5593 − 5323 = **270**.

Published 2026-11-10 `+1` rows (CSV lines 2 and 10), with the percentile each column represents (`loX` = (50 − X/2)th):

| metric | lo40 (30th) | lo30 (35th) | lo20 (40th) | lo10 (45th) | median | hi10 (55th) | observed | percentile |
|---|---|---|---|---|---|---|---|---|
| cases new | 486 | 497 | 507 | 517 | **528** | 541 | **512** | **≈42.5th** |
| deaths new | 239 | 244 | 250 | 256 | **262** | 270 | **270** | **55.0th** |

Arithmetic: 512 lies between lo20 = 507 (40th) and lo10 = 517 (45th): 40 + 5 × (512 − 507)/(517 − 507) = 40 + 2.50 = **42.5**. 270 equals hi10 exactly → **55.0**.

**The pro-rata provisional method over-shot in both metrics this time.** Last round I scored this same target provisionally at **≈46.7th (cases) and ≈62.1st (deaths)** on 7 of its 8 days. The finals are 42.5 and 55.0 — errors of **4.2 and 7.1** percentile points, both in the same direction. The cause is identifiable: the eighth day, 2026-11-15, was a Sunday with increments of only **+56 cases / +25 deaths**, below the window average (512/8 = 64.0 cases, 270/8 = 33.8 deaths). Pro-rata assumes the unobserved tail of the window looks like the observed head; when the tail is a low-reporting day it does not. **Action taken:** I still use the pro-rata method for this round's provisional score (§3.4), but I now treat its output as having a **±5 percentile-point** band rather than the ±2 the 11-03 scoring suggested, and I down-weight it in the λ decisions accordingly.

### 3.2 The 2026-11-03 forecast's +2 target (2026-11-15) is now FINAL

Window 11-09 … 11-15, 7 days (gap-immune: endpoints 11-08 and 11-15 both observed).
- **Observed cases:** 11432 − 10990 = **442**. **Observed deaths:** 5593 − 5354 = **239**.

| metric | lo90 (5th) | lo80 (10th) | lo70 (15th) | lo60 (20th) | lo50 (25th) | lo40 (30th) | median | observed | percentile |
|---|---|---|---|---|---|---|---|---|
| cases new | 407 | 425 | 439 | 450 | 461 | 471 | **513** | **442** | **≈16.4th** |
| deaths new | 204 | 215 | 222 | 229 | 234 | 240 | **264** | **239** | **≈29.2nd** |

Arithmetic: 15 + 5 × (442 − 439)/(450 − 439) = 15 + 5 × 0.2727 = **16.4**. 25 + 5 × (239 − 234)/(240 − 234) = 25 + 5 × 0.8333 = **29.2**.

### 3.3 The 2026-10-27 forecast's +3 target (2026-11-15) is now FINAL

Same window, 442 cases / 239 deaths, against the 10-27 round's `+3` rows (lines 4 and 12):

| metric | lo50 (25th) | lo40 (30th) | lo30 (35th) | lo20 (40th) | median | observed | percentile |
|---|---|---|---|---|---|---|---|
| cases new | 442 | 454 | 465 | 477 | **501** | **442** | **25.0th** |
| deaths new | 221 | 228 | 234 | 241 | **255** | **239** | **≈38.6th** |

Arithmetic: 442 = lo50 exactly → **25.0**. 35 + 5 × (239 − 234)/(241 − 234) = 35 + 5 × 0.7143 = **38.6**.

### 3.4 The 2026-11-17 forecast's +1 target (2026-11-22) is 6 of 8 days observed

The +1 window was 11-15 … 11-22 (8 days). The series stops at 11-20, so **6 of 8 days are observed**.
- **Observed cases 11-15 … 11-20 (6 d):** 11762 − 11376 = **386** (64.33/day).
- **Observed deaths 11-15 … 11-20 (6 d):** 5775 − 5568 = **207** (34.50/day).
- Prior +1 medians (8 d, unrounded): cases **521.00**, deaths **267.32**. Pro-rata 6/8: cases **390.75**, deaths **200.49**.

*Pro-rata scaling of the prior distribution.* Case ratio 386/390.75 = 0.9878438; ln = −0.012156 − 0.0000739 − 0.0000006 = **−0.0122305**. The prior's +1 case **σ_L** = 0.128520, so w = −0.0122305/0.128520 = **−0.095164**. |w| is below the 45th-percentile effective exponent (0.150840), so the outturn sits between the 45th and 50th: 50 − 5 × (0.095164/0.150840) = 50 − 3.16 = **≈46.8th percentile** (provisional, 6 of 8 days, ±5 points).

Death ratio 207/200.49 = 1.0324705; ln = 0.032471 − 0.000527 + 0.0000114 = **+0.0319554**. Prior +1 death σ_R = 0.169280 → w = **+0.188763**, between 0.150840 (55th) and 0.301427 (60th): 55 + 5 × (0.188763 − 0.150840)/(0.301427 − 0.150840) = 55 + 5 × 0.25183 = **≈56.3rd percentile** (provisional, ±5 points).

**Sixteen rounds running, every scored outturn has fallen inside the 90% band.**

### 3.5 Diagnosis

**Case percentile history** (+1 target of each round, finals): ~87 (08-11), ~20 (08-18), ~12 (08-25), ~84 (09-01), ~61 (09-08), ~6 (09-15), ~11 (09-22), ~82 (09-29), ~65 (10-06), ~68 (10-13), ~60.7 (10-20), ~48.8 (10-27), ~24.5 (11-03), **42.5 (11-10, now final)**; plus ~46.8 provisional (11-17). Mean of the fourteen finals = (87+20+12+84+61+6+11+82+65+68+60.7+48.8+24.5+42.5)/14 = 672.5/14 = **48.0** — still unbiased.

**Interval-shape diagnostic.** Of the fourteen final case outturns, **6 fell inside the central 50% band** (61, 65, 68, 60.7, 48.8, 42.5) against an expected 7.0, and **0 fell outside the 90% band** against an expected 1.4. sd of Binomial(14, 0.1) = √(14 × 0.1 × 0.9) = √1.26 = 1.12. The tail deficit is **1.25 sd** — mild, accumulating slowly, and the same signal as last round. It is the sole reason I cut the discretionary width cushion from 12% to 5% in §7.2 rather than holding it while the variance inputs rose.

**Death percentile history (recent finals):** ~88.2 (10-20 +1), 45.0 (10-27 +1), 11.3 (11-03 +1), **55.0 (11-10 +1)**, with **29.2** (11-03 +2), **38.6** (10-27 +3), 26.7 (10-27 +2), 57.5 (10-20 +3) and ~56.3 provisional (11-17 +1). Mean of the eight finals = (88.2+45.0+11.3+55.0+29.2+38.6+26.7+57.5)/8 = 351.5/8 = **43.9** — slightly low, i.e. death medians have on average been a touch high. This is one of two reasons the death level is nudged down this round and the death widths narrowed rather than widened.

**Longer-horizon diagnostic — the one systematic bias worth naming.** The three targets that matured onto 2026-11-15 were forecast at horizons +1 (11-10, 42.5th), +2 (11-03, 16.4th) and +3 (10-27, 25.0th). The further back the round, the lower the percentile: the older rounds, made when the level was ~500/week, projected too *high* because they assumed a shallower decline than the step-down that actually occurred between late October and mid-November. The same pattern held for 11-08 (24.5 / 29.5 / 47.9 at +1 / +2 / +3). This is a real warning that **when the series steps down, my medium-horizon medians lag it**. It is, however, a warning about *level steps*, not about trend: both the +1 medians now in hand (42.5, 46.8) are well centred, which says the level is right *now*. I act on it only through the width (the trend-uncertainty term, §7.2) and not by steepening the median path beyond what the trend statistics support.

Five readings, each acted on:

1. **The case level must come down again, by about the amount the data moved.** λ₀ was 65.5/day; the realised 7-day rate ending at the new anchor is **63.71/day** — a log error of ln(63.714/65.5) = ln(0.972733) = **−0.0276**, against last round's −0.0252 and −0.1039 before that. A third consecutive small downward error, each about the same size. The blend is unchanged in form; its inputs have moved down.
2. **The death level is essentially where I put it.** λ_D was 34.4/day; the realised 7-day rate is **34.71/day** — a log error of ln(34.714/34.4) = ln(1.009140) = **+0.0091**, the smallest level error of either metric in any round this autumn. The three-method death machinery is working; I change its *inputs* (the death:case ratio) rather than its structure.
3. **The case trend call was about right in sign, slightly too shallow in the medium window.** The published path had geometric mean 0.9930/week; the realised matched 7-day window ratio is **1.0183** (446/438) and the smoothed matched-weekday trace is **1.0344**. Both are *above* the published path. But the 14-day blocks read **0.9393** and the 21-day **0.9650**, both well below. The two ends of the window structure disagree more sharply than last round, which is why the widths go up on cases.
4. **The medium-window smoothers have now fallen for three consecutive steps**, and most of that is mechanical. The 14-day case ladder (Fri-ending) runs 68.71 → 71.36 → 71.57 → 64.43 → **63.14**/day and the 28-day ladder 67.39 → 70.43 → 70.14 → 67.89 → **67.36**. The 11-point drop in the 14-day ladder between 11-06 and 11-13 is the **538** week (10-24 … 10-30) leaving the window. The remaining declines (−2.0%, −0.8%) are small. The honest reading is "the October level is gone and has not come back", not "the series is falling at 6%/week".
5. **The anti-whipsaw rule bites upward again, and harder.** Lag-1 autocorrelation of the Sat–Fri weekly case log-innovations is **r₁ ≈ −0.26** over 13 observations (§5.2) — about twice as negative as the Sun–Sat estimate of −0.13. I therefore shrink the newest matched reading (1.0183) and the smoothed trace (1.0344) hard toward the structural mean (0.9817) and do not chase either. The same rule, applied in the other direction, is why the median does not follow the 0.9393 two-week blocks.

**What I changed as a result.**

1. **λ₀ 65.5 → 63.6 cases/day (−2.9%)**, same 0.5/0.3/0.2 blend of the 7-/14-/21-day weekday-balanced rates ending at the anchor.
2. **λ_D 34.4 → 34.3 deaths/day (−0.3%)**, same blend.
3. **Case weekly-ratio path 0.990/0.992/0.994/0.996 → 0.987/0.990/0.993/0.996** (geometric mean 0.9930 → **0.9915**).
4. **Same-window death:case ratio path 0.513→0.507 raised to 0.530 → 0.524**, anchored between the 14-day aggregate (0.5351) and the 28-day (0.5154), on the 21-day (0.5319), below the 7-day (0.5448).
5. **Death ratio path for method B 0.991/0.993/0.995/0.997 → 0.992/0.994/0.996/0.997** (geometric mean 0.9940 → **0.9947**), still marginally shallower than the case path.
6. **Case widths widened ~4.5%** after one round of narrowing (base σ 0.136/0.147/0.163/0.182 → **0.142/0.154/0.170/0.190**) and **death widths narrowed ~3%** (0.160/0.174/0.194/0.218 → **0.156/0.169/0.187/0.209**). Reasons in §7.2 — the two series genuinely moved in opposite directions on every variance input.
7. **Between-horizon correlation lowered from ρ ≈ 0.85 to ρ ≈ 0.75** (§7.1), on the strength of the more negative lag-1 autocorrelation and an explicit variance decomposition.
8. **The weekly grid is re-cut from Sun–Sat to Sat–Fri**, forced by the anchor weekday change, and every alignment-sensitive statistic is recomputed rather than carried forward.
9. **The pro-rata provisional scoring method is retained but de-weighted** (§3.1): a ±5-point band rather than ±2.
10. **Retained judgements.** The 07-22 dump stays in the anchor and out of every forward rate; all rate statistics use gap-immune cumulative differences; the anti-whipsaw rule is retained and applied symmetrically; φ is retained unchanged; the 0.945/1.058 skew is retained; the three-method death blend with weights 1/1/0.5 is retained; **no turning point is imposed** — the path declines very gently because the fitted trend declines very gently, not because a peak was decreed.

---

## 4. The data window used

**Daily flow, 11-14 → 11-20** (all curated; no fallback or conflict entries for 11-15 … 11-19; 11-20's fallback contributed nothing):

| date | wkday | cases | Δ | deaths | Δ | recovered | Δ | isolation |
|---|---|---|---|---|---|---|---|---|
| 11-14 | Sat | 11376 | — | 5568 | — | 3083 | — | 1681 |
| 11-15 | Sun | 11432 | +56 | 5593 | +25 | 3109 | +26 | 1681 |
| 11-16 | Mon | 11504 | +72 | 5630 | +37 | 3142 | +33 | 1743 |
| 11-17 | Tue | 11613 | +109 | 5678 | +48 | 3148 | +6 | 1743 |
| 11-18 | Wed | 11680 | +67 | 5715 | +37 | 3190 | +42 | 1722 |
| 11-19 | Thu | 11723 | +43 | 5752 | +37 | 3215 | +25 | 2079 |
| **11-20** | **Fri** | **11762** | **+39** | **5775** | **+23** | **3240** | **+25** | **2036** |

Increment check (cases, 11-15 … 11-20): 56 + 72 + 109 + 67 + 43 + 39 = **386** = 11762 − 11376 ✔. Deaths: 25 + 37 + 48 + 37 + 37 + 23 = **207** = 5775 − 5568 ✔. Recovered: 26 + 33 + 6 + 42 + 25 + 25 = **157** = 3240 − 3083 ✔.

**Complete Sat–Fri weekly totals** (cumulative differences at Friday endpoints; every gap or blank day falls strictly inside a week, never on an endpoint, so every total is exact):

| week (Sat–Fri) | cases | ratio | deaths | ratio | deaths/cases |
|---|---|---|---|---|---|
| 08-15 → 08-21 | 615 | — | 334 | — | 0.5431 |
| 08-22 → 08-28 | 487 | 0.792 | 256 | 0.766 | 0.5257 |
| 08-29 → 09-04 | 577 | 1.185 | 272 | 1.063 | 0.4714 |
| 09-05 → 09-11 | 591 | 1.024 | 303 | 1.114 | 0.5127 |
| 09-12 → 09-18 | 501 | 0.848 | 239 | 0.789 | 0.4770 |
| 09-19 → 09-25 | 375 | 0.749 | 176 | 0.736 | 0.4693 |
| 09-26 → 10-02 | 453 | 1.208 | 228 | 1.295 | 0.5033 |
| 10-03 → 10-09 | 472 | 1.042 | 235 | 1.031 | 0.4979 |
| 10-10 → 10-16 | 501 | 1.061 | 221 | 0.940 | 0.4411 |
| 10-17 → 10-23 | 461 | 0.920 | 267 | 1.208 | 0.5792 |
| 10-24 → 10-30 | 538 | 1.167 | 255 | 0.955 | 0.4740 |
| 10-31 → 11-06 | 464 | 0.862 | 244 | 0.957 | 0.5259 |
| 11-07 → 11-13 | 438 | 0.944 | 230 | 0.943 | 0.5251 |
| **11-14 → 11-20** | **446** | **1.018** | **243** | **1.057** | **0.5448** |

Arithmetic for the newest row: 446 = 11762 − 11316; 243 = 5775 − 5532; 446/438 = 1.01826; 243/230 = 1.05652; 243/446 = 0.54484. Endpoint values used: V(08-14) = 4843/2272, V(08-21) = 5458/2606, V(08-28) = 5945/2862, V(09-04) = 6522/3134, V(09-11) = 7113/3437, V(09-18) = 7614/3676, V(09-25) = 7989/3852, V(10-02) = 8442/4080, V(10-09) = 8914/4315, V(10-16) = 9415/4536, V(10-23) = 9876/4803, V(10-30) = 10414/5058, V(11-06) = 10878/5302, V(11-13) = 11316/5532, V(11-20) = 11762/5775 — all read directly from the CSV. Note the week 10-03 → 10-09 spans the two rows (10-07, 10-08) whose confirmed columns are **blank**, and the week 10-31 → 11-06 spans the **missing 11-02 row**; both weeks' endpoints are observed, so both totals are exact and nothing is interpolated.

**Trailing-7-day totals**, V(d) − V(d−7), at every date with both endpoints observed, 11-14 → 11-20:

| ending | 11-14 | 11-15 | 11-16 | 11-17 | 11-18 | 11-19 | 11-20 |
|---|---|---|---|---|---|---|---|
| cases | 456 | 442 | 462 | 499 | 483 | 469 | **446** |
| deaths | 245 | 239 | 243 | 245 | 244 | 247 | **243** |

Cases: 11376 − 10920 = 456; 11432 − 10990 = 442; 11504 − 11042 = 462; 11613 − 11114 = 499; 11680 − 11197 = 483; 11723 − 11254 = 469; 11762 − 11316 = 446.
Deaths: 5568 − 5323 = 245; 5593 − 5354 = 239; 5630 − 5387 = 243; 5678 − 5433 = 245; 5715 − 5471 = 244; 5752 − 5505 = 247; 5775 − 5532 = 243.

**The death trailing-7 series is the tightest run in this file's history: 245, 239, 243, 245, 244, 247, 243 — a range of 8 counts (3.3%) across seven consecutive readings.** That is the single strongest piece of evidence in the round, and it says reported confirmed deaths are running at a stable ~34.7/day. It is the reason the death widths narrow.

**The matched-weekday comparison with the prior week** (Sat, Sun, Tue, Wed, Thu, Fri — Monday dropped on both sides because the trailing-7 window ending 11-09 has the missing 11-02 as its lower endpoint, so its counterpart 11-16 is dropped too):
- Cases this week: 456 + 442 + 499 + 483 + 469 + 446 = 2795, mean **465.83**. Prior week same six (ending 11-07, 11-08, 11-10, 11-11, 11-12, 11-13): 453 + 458 + 446 + 456 + 451 + 438 = 2702, mean **450.33**. Smoothed ratio **1.0344**.
- Deaths this week: 245 + 239 + 245 + 244 + 247 + 243 = 1463, mean **243.83**. Prior week same six: 220 + 228 + 235 + 241 + 238 + 230 = 1392, mean **232.00**. Smoothed ratio **1.0510**.

**Both smoothed traces are now up**, reversing last round's picture (0.9720 cases / 0.9979 deaths). Two cautions that stop me taking them at face value. (a) The case figure is inflated by the single day **11-17 (+109 cases)**, which is the largest daily case increment since the 2026-07-22 backlog event; it enters four of the six trailing-7 readings (ending 11-17, 11-18, 11-19, 11-20) and lifts the mean by roughly 109 × 4/6 − (a typical day) ≈ +25, i.e. about 5 percentage points of the 3.4%. Drop 11-17 from both sides and the case trace is roughly flat. (b) The last two days of the window (+43, +39 cases) are the two lowest daily case increments in three weeks, which pulls the endpoint reading (446) back to the level of the week before (438). **My reading is that the underlying case level is flat at ~445/week with one lumpy day inside it, and that the death level is genuinely and stably ~243/week.**

---

## 5. Cases — level and growth, with arithmetic

### 5.1 Matched-window week-on-week ratios (momentum)

7-day windows against the identically-aligned window one week earlier:

| ending | B = V(d) − V(d−7) | A = V(d−7) − V(d−14) | B/A |
|---|---|---|---|
| 11-06 | 464 | 538 | 0.8625 |
| 11-13 | 438 | 464 | 0.9440 |
| 11-20 | 446 | 438 | **1.0183** |

**14-day matched blocks:** 11-07 → 11-20 = 11762 − 10878 = **884** (= 438 + 446 ✔); 10-24 → 11-06 = 10878 − 9876 = **1002** (= 538 + 464 ✔). Ratio 884/1002 = 0.882236; ln = −0.1252950, /2 = −0.0626475 → **0.9393**/week. (The sharpest decliner on the board. Its base contains the **538** peak week, so it measures a *step down that has already finished*, not ongoing decline.)

### 5.2 Longer windows, regressions, and the noise structure

All blocks are gap-immune cumulative differences ending at the anchor unless stated. Only multiples of 7 days are weekday-balanced, so those are the ones used for level and trend.

- **Rate levels ending at the anchor.** 7-day 446/7 = **63.714**/day; 14-day 884/14 = **63.143**; 21-day (11762 − 10414 = 1348)/21 = **64.190**; 28-day (11762 − 9876 = 1886)/28 = **67.357**. Cross-check against the weekly table: 884 = 438 + 446 ✔; 1348 = 464 + 438 + 446 ✔; 1886 = 538 + 464 + 438 + 446 ✔. Spread ln(67.357/63.143) = ln(1.066737) = 0.066737 − 0.002227 + 0.0000991 − 0.0000050 = **0.0646**, up from last round's 0.0551 — the level is slightly *less* well identified, entirely because the 28-day window still holds the 538 week.
- **The 14-day rate ladder (Fri-ending):** 10-23 **68.714** (962/14, 962 = 9876 − 8914), 10-30 **71.357** (999/14, 999 = 10414 − 9415), 11-06 **71.571** (1002/14), 11-13 **64.429** (902/14, 902 = 11316 − 10414), **11-20 63.143** (884/14). A third consecutive decline, but only −2.0% on the previous after the −10.0% step.
- **28-day rate ladder:** 10-23 1887/28 = **67.393** (1887 = 9876 − 7989); 10-30 1972/28 = **70.429** (1972 = 10414 − 8442); 11-06 1964/28 = **70.143** (1964 = 10878 − 8914); 11-13 1901/28 = **67.893** (1901 = 11316 − 9415); **11-20 1886/28 = 67.357**. Third consecutive decline, −0.8%.
- **Three-week blocks.** 10-10 → 10-30 (21 d): 10414 − 8914 = 1500 (= 501 + 461 + 538 ✔). 10-31 → 11-20 (21 d): 1348 (= 464 + 438 + 446 ✔). Ratio 1348/1500 = 0.898667; ln = −0.1068430; /3 → e^(−0.0356143) = **0.9650**/week. *Peak-contaminated*: the base contains the 538 week.
- **Four-week blocks.** 09-26 → 10-23 (28 d): 9876 − 7989 = 1887 (= 453 + 472 + 501 + 461 ✔). 10-24 → 11-20 (28 d): 1886. Ratio 1886/1887 = 0.999470; ln = −0.000530; /4 → **0.99987 ≈ 1.0000**/week. *Mildly trough-contaminated*: the base contains the post-dip recovery weeks.
- **Two-week blocks** **0.9393** (§5.1), peak-contaminated.
- **6-week log-linear regression** on Sat–Fri weekly totals (501, 461, 538, 464, 438, 446), t = 0…5. ln = 6.216606, 6.133398, 6.287858, 6.139884, 6.082219, 6.100319; Σ = 36.960284, mean = **6.1600473**; Σ(t−2.5)² = 17.5. Deviations +0.056559, −0.026649, +0.127811, −0.020163, −0.077828, −0.059728 (Σ ≈ 0 ✔). Σ(t−2.5)·dev = −0.1413975 + 0.0399735 − 0.0639055 − 0.0100815 − 0.1167420 − 0.1493200 = **−0.4414730**; slope = −0.4414730/17.5 = **−0.0252270** → weekly ratio e^(−0.025227) = **0.9751** (was 1.0023 on the Sun–Sat grid).
- **Regression residual sd.** Residuals −0.0065085, −0.0644895, +0.1151975, −0.0075495, −0.0399875, +0.0033395 (Σ ≈ 0 ✔); Σr² = **0.01913887**; /4 = 0.00478472 → **sd = 0.0692/week** (was 0.0701). Slope SE = 0.0692/√17.5 = 0.0692/4.183300 = 0.016542; t₄ = 2.776 → ±0.045921 → slope CI [−0.071148, +0.020694] → **weekly-ratio 95% CI [0.9313, 1.0209]**. Unlike every previous round this CI is **predominantly below 1.0**, though it still straddles it.
- **4-week regression** (538, 464, 438, 446), t = 0…3: ln mean 6.152570; deviations +0.135288, −0.012686, −0.070351, +0.000669; Σ(t−1.5)² = 5. Σ(t−1.5)·dev = −0.202932 + 0.006343 − 0.0351755 − 0.0783765 = **−0.3101410**; /5 → slope **−0.0620282** → **0.9399**/week. *Peak-contaminated*: its base is the 538 week.
- **3-week regression** (464, 438, 446): mean 6.107474; deviations +0.032410, −0.025255, −0.007155; Σ(t−1)·dev = −0.032410 + 0 − 0.007155 = −0.039565; /2 → slope **−0.0197825** → **0.9804**/week.
- **Smoothed matched-weekday trailing-7 week-on-week** (§4): 450.33 → 465.83 = **1.0344**/week.
- **13-step endpoint trend.** (446/615)^(1/13): ln(446/615) = ln 0.725203 = −0.3213036; /13 = −0.0247157 → **0.9756**/week.

**Noise structure.** The thirteen week-to-week log changes of the Sat–Fri case series are −0.233358, +0.169578, +0.023974, −0.165210, −0.289680, +0.188966, +0.041087, +0.059627, −0.083208, +0.154460, −0.147974, −0.057665, **+0.018100**. Sum = −0.321303 (= ln(446/615) ✔); mean = **−0.0247156** (= the 0.9756/week trend ✔). Σ(d − mean)² = **0.284338**, /12 → **innovation sd = 0.1539 per week** on this grid (vs 0.1211 on the Sun–Sat grid last round). Lag-1: Σ of the twelve consecutive deviation products = **−0.072551** → autocovariance −0.0060459; r₁ = −0.0060459/0.0236948 = **−0.255**. Mean reversion is markedly stronger on this grid than the −0.13 measured on the Sun–Sat grid, which is why (a) I do not extrapolate the +1.8% week and (b) I lower ρ in §7.1.

*On the grid change and the innovation sd.* The two grids are two legitimate estimators of the same weekly shock, and they disagree (0.1211 vs 0.1539). The forecast windows at +2…+4 are **Mon–Sun** weeks, a third alignment I have not measured. I therefore use the **variance-average** of the two measured grids: (0.1211² + 0.1539²)/2 = (0.0146651 + 0.0236852)/2 = 0.0191752 → **σ_noise = 0.1385**. This is a reconciliation, not a reduction in error, and it is the single largest driver of the case width increase in §7.2.

**Synthesis — six structurally distinct, window-diverse estimates:** 13-step endpoint trend **0.9756**, 4-week blocks **0.9999**, 3-week blocks **0.9650**, 6-week fit **0.9751**, 4-week fit **0.9399**, smoothed matched-weekday momentum **1.0344**. Sum = 5.8899; simple mean = **0.9817**; sd of the six = √(0.0052155/5) = **0.0323** (was 0.0231 — the estimates now agree notably less well). The 3-week fit (0.9804), the 2-week blocks (0.9393) and the newest matched window (1.0183) sit outside and are used as references.

**Central call: weekly ratios 0.987 / 0.990 / 0.993 / 0.996**, geometric mean = e^((−0.0130852 − 0.0100503 − 0.0070246 − 0.0040080)/4) = e^(−0.0341681/4) = e^(−0.0085420) = **0.9915/week**. Four judgement calls, each named:

1. **The central ratio sits about half-way between the structural mean (0.9817) and flat (1.0000)** — the same shading rule as the last two rounds. Geometric half-way is e^(ln(0.9817)/2) = e^(−0.0184680/2) = e^(−0.0092340) = **0.9908**; the published path's geometric mean (0.9915) is within 0.07pp of it. I start at the structural mean because it is the honest centre of the six window-diverse estimates, and shade up by half the gap to 1.0 for two reasons: (a) three of the low estimates (the 2-week blocks 0.9393, the 3-week blocks 0.9650 and the 4-week fit 0.9399) are **peak-contaminated** — their base period contains the 538 week, so they fit a slope through a step-down that has already finished, exactly the mirror of the trough contamination I discounted in October; and (b) **both** short-end readings are above 1.0 this round (newest matched window 1.0183, smoothed trace 1.0344), which is a stronger upward signal than last round's single one.
2. **But the ratio stays clearly below 1.0.** Three separable pieces of evidence hold it there: (a) the **6-week regression slope has turned decisively negative** (−0.0252/week) with a CI predominantly below 1.0 — the first round in which that has been true; (b) the **14- and 28-day ladders have both fallen for three consecutive steps**, so the October level has not returned; (c) the 13-step endpoint trend has been ~0.975/week for three months and the series keeps returning to it.
3. **The decline decelerates with horizon (0.987 → 0.996).** Reasoning unchanged in form: the shortest-window evidence is split (0.939 two-week blocks vs 1.018 newest week), the longest-window evidence is neutral (4-week blocks 1.0000), and a path that starts near the medium-window reading and reverts toward flat is the natural reconciliation. The spread of the deceleration is slightly wider than last round's (0.990→0.996) because the path starts further from flat.
4. **I do not impose a turning point.** There is no decreed peak, floor, plateau or end date. The path declines because the fitted trend declines. Equally I do not declare a plateau: the published 90% band at +4 runs **320–598** new cases/week, which spans "renewed decline toward 320/week" and "the October level of ~540 returns".

**Intervention effects.** The repository contains no vaccination-coverage series, no deployment record of any medical countermeasure, no response-capacity indicator and no narrative source. I therefore cannot attribute the plateau, the late-September dip, the October uptick, the late-October death surge, the November step-down or this week's flattening to any specific pharmaceutical or non-pharmaceutical intervention, and I neither add a step-change for one nor exclude one within the forecast window. The forecast encodes the observed trajectory empirically through the ratio sequence and attributes it to nothing. This is a limitation of the evidence, stated rather than filled.

### 5.3 Level at the anchor (2026-11-20)

Weekday-balanced windows ending at the anchor, V(11-20) − V(11-20 − k):

| k (days) | window | new cases | per day |
|---|---|---|---|
| 28 | 10-24 → 11-20 | 1886 | 67.357 |
| 21 | 10-31 → 11-20 | 1348 | 64.190 |
| 14 | 11-07 → 11-20 | **884** | **63.143** |
| 7 | 11-14 → 11-20 | **446** | **63.714** |

**λ₀ = 63.6 cases/day = 445.2/week at 2026-11-20.** Construction, the same blend as the last six rounds: 0.5 × 63.7143 + 0.3 × 63.1429 + 0.2 × 64.1905 = 31.85715 + 18.94287 + 12.83810 = **63.63812** → **63.6**. Taken as-is; no discretionary rounding in either direction. As last round, the blend does little work: it places the level **0.1% below the newest week** (63.71) because the 7- and 14-day readings are within 0.9% of each other and only the 21-day pulls up slightly. That near-coincidence is itself the clearest statement that the series has settled at ~63–64/day.

### 5.4 Corroborating indicators

**`national_suspected_cases_in_isolation` — a second large jump, and again the main two-sided signal of the round.** Sat–Fri weekly means: 11-07 … 11-13 = (1010 + 966 + 651 + 981 + 1676 + 1538 + 1055) = 7877/7 = **1125.3**; 11-14 … 11-20 = (1681 + 1681 + 1743 + 1743 + 1722 + 2079 + 2036) = 12685/7 = **1812.1**. That is **+61.0%** on the prior week, on top of last round's +20%, and roughly **1.8×** the steady ~1010–1035 of mid-October. Unlike last week, the within-week pattern is now smooth and high (1681–2079) rather than erratic, but with **four values repeated on consecutive days** (1681 on 11-14 and 11-15; 1743 on 11-16 and 11-17), which is the signature of a value carried forward rather than re-measured.

The same three readings as last round, which I still cannot separate from this repository:
- **(a) Genuine surge in suspected-case detection / isolation capacity.** A larger isolated pool would be a *leading* indicator of more confirmations in the next 1–3 weeks — an upside risk for cases and, with lag, deaths.
- **(b) Confirmation backlog.** ~1812 isolated suspects per day against ~64 confirmations/day means the confirmed fraction of the isolated pool has fallen sharply. If confirmation throughput has not kept pace, confirmations may be made up later in a batch — the same mechanism as the 07-22 dump, which remains the only precedent in the file.
- **(c) Reporting artefact / carry-forward.** The repeated consecutive values point this way for at least part of the move.

**This round the evidence against (a) as a near-term median driver got stronger, not weaker.** The pool rose from ~1015 to 1125 (+11%) in the week ending 11-13; confirmations in the *following* week rose 438 → 446 (**+1.8%**). A 61% further rise has, so far, produced nothing. Across the longer record the indicator has led confirmations weakly at best: it rose ~900 → ~1035 (early to mid October) while confirmations rose 472 → 501, then held flat at ~1010–1035 for three weeks while confirmations went 461 → 538 → 464 → 438. **I therefore again let it widen the right tail (§7.2) rather than lift the median**, and I note explicitly that lifting the median would require assuming mechanism (a), which the one clean test available in this file has just failed.

**`national_cumulative_recovered_cases`:** 2919 (11-06) → 3069 (11-13) → **3240 (11-20)**. Sat–Fri weekly recoveries **116, 150, 171** — rising for two weeks. Weekly resolved-outcome CFR: 244/(244 + 116) = 0.678; 230/(230 + 150) = 0.605; **243/(243 + 171) = 0.587**. Falling, i.e. a rising share of resolved confirmed cases is being reported as recovered.

**Unresolved confirmed pool** (cases − deaths − recovered): 10878 − 5302 − 2919 = **2657** (11-06); 11316 − 5532 − 3069 = **2715** (11-13); 11762 − 5775 − 3240 = **2747** (11-20). Weekly increments **+58, +32**. The pool is still growing but its growth has halved for the second week running (prior round: +117, +68), because resolved outcomes (243 + 171 = 414) now nearly match new confirmations (446). The outcome-reporting lag that justified an elevated death path in early November has now largely discharged. This is why the death ratio path stays only marginally shallower than the case path (0.9947 vs 0.9915) rather than materially so.

**Report revision and parser risk.** `outdated_INSP_reports.csv` records five republications, the latest moved 2026-10-05 — **a sixth clean week**. The metadata's conflict register has produced no new entries after 11-06 — a third clean fortnight. The anchor is curated-corroborated for the second round running. All three point the same way: the recent series is stable, which is why I cut the discretionary width cushion in §7.2 even while the measured variance inputs on cases rose.

### 5.5 Central path for cases — piecewise-exponential integration over a 9-day +1 window

λ₀ = **63.6 cases/day** at 11-20. Weekly ratios **0.987 / 0.990 / 0.993 / 0.996** applied to days 0–9, 9–16, 16–23, 23–30 (the first segment is 9 days long; the *rate* still changes at the weekly pace, so the per-day exponent is a = ln(r)/7 throughout).

g_k = ln r_k: g₁ = **−0.0130852**, g₂ = **−0.0100503**, g₃ = **−0.0070246**, g₄ = **−0.0040080**.
a_k = g_k/7: a₁ = **−0.00186931**, a₂ = **−0.00143576**, a₃ = **−0.00100351**, a₄ = **−0.00057257**.

Segment integral from boundary rate R over length L: `R × (e^(aL) − 1)/a`.

| window | days | length | boundary R | factor (e^(aL) − 1)/a | new cases |
|---|---|---|---|---|---|
| +1 (11-21 → 11-29) | 0–9 | 9 | 63.6000 | 8.924720 | **567.61** |
| +2 (11-30 → 12-06) | 9–16 | 7 | 62.5389 | 6.964950 | **435.58** |
| +3 (12-07 → 12-13) | 16–23 | 7 | 61.9135 | 6.975510 | **431.88** |
| +4 (12-14 → 12-20) | 23–30 | 7 | 61.4801 | 6.986060 | **429.50** |

Boundary rates: R(0) = 63.6000; R(9) = 63.6000 × e^(9a₁) = 63.6000 × 0.98331694 = **62.5389**; R(16) = 62.5389 × 0.990 = **61.9135**; R(23) = 61.9135 × 0.993 = **61.4801**; R(30) = 61.4801 × 0.996 = 61.2342.

Worked check of the +1 factor: 9a₁ = −0.01682379; e^(−0.01682379) = 1 − 0.01682379 + 0.00014152 − 0.00000079 = **0.98331694**; (0.98331694 − 1)/(−0.00186931) = 0.01668306/0.00186931 = **8.924720**. × 63.6 = 508.80 + 58.81 = **567.61** ✔ (= 63.07/day, i.e. 0.8% below λ₀ and 1.0% below the last complete week's 63.71/day).
Worked check of the +2 factor: 7a₂ = g₂, so e^(7a₂) = 0.990 exactly; (0.990 − 1)/(−0.00143576) = 0.010/0.00143576 = **6.964950**. × 62.5389 = **435.58** ✔

**Case medians (new): 568 / 436 / 432 / 430.** Total over 30 days = 567.61 + 435.58 + 431.88 + 429.50 = **1864.57** (mean 62.15/day, just below λ₀ = 63.6 and just below the last week's 63.71 — consistent with a gently declining path ✔).
**Case medians (cumulative):** 11762 + 568 = **12330** → 12766 → 13198 → **13628** (= 11762 + 1866 ✔, where 1866 = 568 + 436 + 432 + 430).

Implied weekly rates: +1 is 567.61 × 7/9 = **441.5**/week-equivalent; then 435.6, 431.9, 429.5. Against the last two observed weeks (438, 446), the 14-day mean 442.0, the 21-day mean 449.3 and the 28-day mean 471.5 — **the path starts exactly on the current plateau and drifts 3% below it by +4**. Compare the correction this represents: last round's +1 median implied **390.8** for the six days that are now observed against 386 realised (+1.2% too high); this round's +1 7-day equivalent is **441.5** against the 14-day mean of 442.0 just observed (−0.1%). As last round, the level is centred and the forecast's content is entirely in the trend and the widths.

**Scenario bracket over the 30-day horizon** (integrals from λ₀ = 63.6/day unless stated):

| scenario | new cases | cumulative at 12-20 |
|---|---|---|
| growth at the smoothed momentum 1.0344/week | ≈ 2017 | ≈ 13779 |
| growth at the newest matched window 1.0183/week | ≈ 1965 | ≈ 13727 |
| flat at the 4-week blocks 1.0000/week | 1908 | 13670 |
| flat at λ₀ = 63.6/day | 1908 | 13670 |
| flat at the last complete week 63.71/day | 1911 | 13673 |
| decline at the 3-week fit 0.9804/week | ≈ 1850 | ≈ 13612 |
| **published median path (geo. mean 0.9915/week)** | **1865** | **13628** |
| decline at the structural mean 0.9817/week | ≈ 1846 | ≈ 13608 |
| decline at the 13-step trend 0.9756/week | ≈ 1827 | ≈ 13589 |
| decline at the 6-week fit 0.9751/week | ≈ 1826 | ≈ 13588 |
| decline at the 3-week blocks 0.9650/week | ≈ 1795 | ≈ 13557 |
| decline at the 2-week blocks 0.9393/week | ≈ 1719 | ≈ 13481 |
| last round's path (0.9930/week from 65.5/day, rescaled) | ≈ 1869 | ≈ 13631 |

The median lands between the structural-mean path (1846) and a flat continuation (1908), nearer the former; the bracket before uncertainty spans roughly 1720–2020.

---

## 6. Deaths — level, growth and CFR reasoning (arithmetic)

**Level at the anchor.** Windows ending 11-20 (all endpoints observed):

| k | new deaths | per day |
|---|---|---|
| 28 | 5775 − 4803 = 972 | 34.714 |
| 21 | 5775 − 5058 = 717 | 34.143 |
| 14 | 5775 − 5302 = **473** | **33.786** |
| 7 | 5775 − 5532 = **243** | **34.714** |

Cross-check: 473 = 230 + 243 ✔; 717 = 244 + 230 + 243 ✔; 972 = 267 + 255 + 244 + 243 ✔.

**λ_D = 34.3 deaths/day = 240.1/week**, by the same blend as cases: 0.5 × 34.7143 + 0.3 × 33.7857 + 0.2 × 34.1429 = 17.35715 + 10.13571 + 6.82858 = **34.32144** → **34.3**. A **−0.3%** move on last round's 34.4 — the smallest level revision of the autumn. Internal check: λ_D/λ₀ = 34.3/63.6 = **0.5393**, between the 14-day aggregate ratio (0.5351) and the 7-day (0.5448), above the 21-day (0.5319) and 28-day (0.5154) — the right ordering given that the death series has run a little hotter than cases for three weeks. **Level spread:** ln(34.714/33.786) = ln(1.027467) = **0.0271** — the four window readings now agree to within 2.8%, by far the tightest in this file's history (last round 0.0795). That is the main input behind the narrower death widths.

**Death growth.**
- **6-week log-linear regression** on Sat–Fri totals (221, 267, 255, 244, 230, 243): ln = 5.398162, 5.587249, 5.541264, 5.497168, 5.438079, 5.493062; Σ = 32.954984, mean **5.4924973**. Deviations −0.094335, +0.094752, +0.048767, +0.004671, −0.054418, +0.000565 (Σ ≈ 0 ✔). Σ(t−2.5)·dev = 0.2358375 − 0.1421280 − 0.0243835 + 0.0023355 − 0.0816270 + 0.0014125 = **−0.0085530**; slope = −0.0085530/17.5 = **−0.00048874** → **0.9995**/week (was 1.0103). Residuals −0.0955569, +0.0940189, +0.0485226, +0.0049154, −0.0536849, +0.0017869; Σr² = **0.02323452**; /4 → **sd = 0.0762/week** (was 0.1092 — a 30% fall). Slope SE = 0.0762/4.18330 = 0.018216, t₄ = 2.776 → ±0.050568 → ratio CI **[0.9502, 1.0514]**, still straddling 1.0 but much tighter than last round's [0.9397, 1.0862].
- **4-week regression** (255, 244, 230, 243): mean 5.4923933; deviations +0.048871, +0.004775, −0.054314, +0.000669; Σ(t−1.5)·dev = −0.0733065 − 0.0023875 − 0.0271570 + 0.0010035 = **−0.1018475**; /5 → slope **−0.0203695** → **0.9798**/week.
- **3-week regression** (244, 230, 243): mean 5.4761030; deviations +0.021065, −0.038024, +0.016959; Σ(t−1)·dev = −0.021065 + 0 + 0.016959 = −0.004106; /2 → slope **−0.002053** → **0.9979**/week.
- **Three-week blocks.** 10-10 → 10-30: 5058 − 4315 = **743** (= 221 + 267 + 255 ✔). 10-31 → 11-20: **717** (= 244 + 230 + 243 ✔). Ratio 717/743 = 0.965007; ln = −0.0356199; /3 → e^(−0.0118733) = **0.9882**/week.
- **Four-week blocks.** 09-26 → 10-23: 4803 − 3852 = 951 (= 228 + 235 + 221 + 267 ✔). 10-24 → 11-20: 972. Ratio 972/951 = 1.022082; ln = 0.0218420; /4 → e^(0.0054605) = **1.0055**/week.
- **Two-week blocks.** 10-24 → 11-06: 5302 − 4803 = 499 (= 255 + 244 ✔). 11-07 → 11-20: 473 (= 230 + 243 ✔). Ratio 473/499 = 0.947896; ln = −0.0535100; /2 → e^(−0.0267550) = **0.9736**/week.
- **Matched newest window.** 243/230 = **1.0565**. **Smoothed matched-weekday trace:** 243.83/232.00 = **1.0510**.
- **13-step endpoint trend.** (243/334)^(1/13): ln 0.727545 = −0.3180793; /13 → e^(−0.0244676) = **0.9758**/week.
- **Innovation sd.** The thirteen Sat–Fri weekly log changes are −0.265963, +0.060625, +0.107930, −0.237268, −0.305980, +0.258861, +0.030240, −0.061423, +0.189087, −0.045985, −0.044096, −0.059089, **+0.054983**; sum −0.318078 ✔; mean −0.0244676 ✔; Σ(d − mean)² = 0.346222, /12 → **sd = 0.1699/week** on this grid (vs 0.1433 on the Sun–Sat grid). Variance-average of the two grids: (0.1433² + 0.1699²)/2 = (0.0205349 + 0.0288660)/2 = 0.0247005 → **σ_noise,D = 0.1572**; ratio to the case value 0.1572/0.1385 = **1.135** (was 1.183).

Structural mean of the five window-diverse estimates (13-step 0.9758, 4-week blocks 1.0055, 6-week fit 0.9995, 3-week blocks 0.9882, 4-week fit 0.9798) = 4.9488/5 = **0.9898**; sd of the five = √(0.00063913/4) = **0.0126** — the tightest agreement of any metric in any round. As last round I do **not** discount this mean heavily: only one of the five (4-week blocks) is trough-contaminated and only one (4-week fit) is peak-contaminated, and they sit on opposite sides.

**Crude cumulative CFR:** 4803/9876 = 0.48633 (10-23) · 5058/10414 = 0.48569 (10-30) · 5302/10878 = 0.48741 (11-06) · 5532/11316 = 0.48887 (11-13) · **5775/11762 = 0.49099 (11-20)** — rising ~0.2pp/week for four weeks, consistent with death weeks that have slightly outrun their case weeks.

**Same-window death:case ratio (Sat–Fri weeks):** 0.4411, 0.5792, 0.4740, 0.5259, 0.5251, **0.5448**. Six-week mean = 3.0901/6 = **0.51502**. Last three weeks: 0.5259, 0.5251, 0.5448 → mean **0.53193**. Aggregates ending at the anchor: 7-day 243/446 = **0.54484**; 14-day 473/884 = **0.53507**; 21-day 717/1348 = **0.53190**; 28-day 972/1886 = **0.51538**. All four aggregates now sit in a 0.515–0.545 band, shifted up from last round's 0.512–0.537. **Point estimate 0.530, working band [0.48, 0.58].** The drifting ratio is set at **0.530 / 0.528 / 0.526 / 0.524** — on the 21-day aggregate (0.5319) and the three-week mean (0.5319), between the 14-day (0.5351) and 28-day (0.5154), below the newest week (0.5448), with the same very slight downward drift used in previous rounds. (Last round the placement was 0.513 → 0.507; the realised newest week was 0.5448, so a ~1.7pp raise is warranted. The 6-week mean of 0.5150 is *not* used as the anchor this round because two of its six weeks — 0.4411 and 0.4740 — sit far below everything since, and the three most recent weeks are tightly clustered at 0.525–0.545.)

**Lagged (1-week) death:case ratio** — deaths in week t against cases in week t−1 (Sat–Fri): 0.4682 (221/472), 0.5329 (267/501), 0.5531 (255/461), 0.4535 (244/538), 0.4957 (230/464), **0.5548** (243/438). Mean of six = 3.0582/6 = **0.5097** → use **0.510**. As before the lagged ratio is noisier than the same-window ratio (range 0.454–0.555 against a tightly-clustered recent same-window run), confirming that reported deaths in this series behave close to contemporaneously with confirmations. Down-weighted accordingly.

**Resolved-outcome CFR (at the anchor):** 5775/(5775 + 3240) = 5775/9015 = **0.64060**. **Unresolved confirmed pool at 11-20 = 2747 cases**, which at that eventual ratio alone owes **≈ 1760 further deaths** (2747 × 0.64060 = 1759.7). This remains the reason a *collapse* in reported deaths is implausible, and why the lower death tail, though wide, does not approach zero.

**Central path — three methods, then a blend.**

- *(A) Same-window ratio, 0.530 → 0.528 → 0.526 → 0.524, applied to the unrounded case medians* (the +1 ratio applies to the 9-day case window, so the windows match): 567.61 × 0.530 = **300.83**; 435.58 × 0.528 = **229.99**; 431.88 × 0.526 = **227.17**; 429.50 × 0.524 = **225.06**. Total **983.05**.
- *(B) Direct death-series extrapolation* from λ_D = 34.3/day at the death ratio path **0.992 / 0.994 / 0.996 / 0.997** (geometric mean e^(−0.0210628/4) = e^(−0.0052657) = **0.9947**/week). g: −0.0080322, −0.0060181, −0.0040080, −0.0030045; a: −0.00114746, −0.00085973, −0.00057257, −0.00042921. Segment factors 8.953686 (9 d), 6.978930, 6.986060, 6.989580; boundary rates 34.3000, 33.9477, 33.7440, 33.6090 → **307.11**, **236.92**, **235.74**, **234.91**. Total **1014.68**. (This path declines *more slowly* than the case path, 0.9947 vs 0.9915, as in previous rounds, but the gap is again small. It rests on two things: the death structural mean (0.9898) sits above the case structural mean (0.9817), and the unresolved pool is still growing (+32), the residual signature of outcome-reporting lag. The gap is small because that growth has halved for a second week.)
- *(C) Lagged ratio 0.510 on the case path shifted back one window.* +1 ← observed cases in the 9 days *before* the window (11-12 … 11-20 = 11762 − 11197 = 565) → 565 × 0.510 = **288.15**. +2 ← forecast +1 cases scaled to 7 days (567.61 × 7/9 = 441.47) → **225.15**. +3 ← case window +2 (435.58) → **222.15**. +4 ← case window +3 (431.88) → **220.26**. Total **955.71**.

The three bracket 956–1015. Blend with weights **1 / 1 / 0.5** (A and B are the structurally distinct extremes — "deaths follow cases" vs "deaths follow their own series"; C shares its case input with A and is the noisier alignment):

+1 = (300.83 + 307.11 + 0.5 × 288.15)/2.5 = 752.015/2.5 = **300.81**
+2 = (229.99 + 236.92 + 0.5 × 225.15)/2.5 = 579.485/2.5 = **231.79**
+3 = (227.17 + 235.74 + 0.5 × 222.15)/2.5 = 573.985/2.5 = **229.59**
+4 = (225.06 + 234.91 + 0.5 × 220.26)/2.5 = 570.100/2.5 = **228.04**

**Death medians (new): 301 / 232 / 230 / 228** (total 991). **Cumulative:** 5775 → **6076** → **6308** → **6538** → **6766**.

| horizon | new deaths | days | per day | cum. deaths | implied same-window ratio | implied cum. CFR |
|---|---|---|---|---|---|---|
| +1 | **301** | 9 | 33.4 | 6076 | 301/568 = 0.5299 | 6076/12330 = 0.4928 |
| +2 | **232** | 7 | 33.1 | 6308 | 232/436 = 0.5321 | 6308/12766 = 0.4941 |
| +3 | **230** | 7 | 32.9 | 6538 | 230/432 = 0.5324 | 6538/13198 = 0.4954 |
| +4 | **228** | 7 | 32.6 | 6766 | 228/430 = 0.5302 | 6766/13628 = 0.4965 |

Implied same-window ratios 0.5299–0.5324 sit on the 21-day aggregate (0.5319), between the 14-day (0.5351) and 28-day (0.5154), and below the newest week (0.5448) ✔. Implied cumulative CFR rises very gently, 0.4928 → 0.4965, from the current 0.49099 — continuing the observed ~0.2pp/week drift; it stays far below the 0.6406 resolved-outcome ratio ✔.

**Floor/ceiling sanity:** the +1 median is 33.4/day against 34.71 over the last complete week, 33.79 over 14 days, 34.14 over 21 and 34.71 over 28 — i.e. "the newest week's 5.7% rise is mostly noise". The 7-day-equivalent is 300.81 × 7/9 = **233.9** against 243 realised, a **−3.7% shrinkage**, slightly smaller than last round's −4.5%. **Capacity sanity:** the whole 30-day median death total (991) is well under the ~1760 owed by the unresolved pool alone, so no path here requires newly reported cases to die.

---

## 7. Joint distribution, dependence, and interval construction

### 7.1 The one joint distribution, and why ρ comes down to 0.75

I model a single predictive distribution over the four increments as **a shared level-and-trend factor plus window-specific noise**, and read off its marginals. Each path draws (i) a level multiplier on λ₀/λ_D, (ii) a weekly-trend multiplier, both applying to *all four* windows, plus (iii) an independent window-specific shock. The dominant uncertainties — where the current rate really is (the weekday-balanced window readings span ln(67.357/63.143) = 0.0646 for cases and ln(34.714/33.786) = 0.0271 for deaths) and how fast the trend actually runs (clean structural estimates span 0.940–1.034 for cases; the regression CI is [0.9313, 1.0209]) — are by construction common to all four windows.

**This round I lower the assumed correlation from ρ ≈ 0.85 (used for five rounds) to ρ ≈ 0.75.** Two pieces of evidence, both new:

1. **The lag-1 autocorrelation of the weekly case log-innovations strengthened to r₁ ≈ −0.255** on the Sat–Fri grid (13 observations), against −0.13 on the Sun–Sat grid. Negative autocorrelation means the window-specific shock is transient and mean-reverting, which argues directly against treating consecutive increments as near-perfectly correlated.
2. **The variance decomposition now implies much lower correlations than 0.85.** With σ_noise = 0.1385, σ_level = 0.065, σ_trend = 0.036 and window mid-points at 0.643 / 1.786 / 2.786 / 3.786 weeks, the shared covariance between horizons h and h′ is σ_level² + σ_trend² × m_h × m_h′. For (+1, +2): 0.004225 + 0.001296 × 1.148 = 0.005713, against √(0.0239409 × 0.0275418) = 0.025678 → **ρ₁₂ ≈ 0.22**. For (+3, +4): 0.004225 + 0.001296 × 10.547 = 0.017894, against √(0.0334674 × 0.0419850) = 0.037485 → **ρ₃₄ ≈ 0.48**. Last round the same decomposition gave higher values because σ_noise was taken as 0.1211 and σ_level as 0.055.

I do **not** go all the way to the decomposition's 0.22–0.48, for two reasons: the decomposition treats the entire measured weekly innovation as transient, which overstates the transient share (part of each weekly shock is a genuine persistent level shift, as the October step up and the November step down both show); and the published σ carries a cushion above the decomposition (§7.2) which is level/trend-like in character and therefore shared. **ρ = 0.75 is a deliberate compromise between the structural argument for high dependence and two independent empirical signals pointing lower.** It is the most contestable technical choice in the round after the median trend; it narrows the +4 cumulative 90% interval by about 4.5% relative to ρ = 0.85.

The practical consequence, stated explicitly because the task requires it: **quantiles do not add.** At +1 the cumulative quantile is exactly anchor + the matching `new` quantile (one increment, monotone mapping). At +2…+4 I take the running sum of each quantile's deviation from the median and shrink it, because a sum of imperfectly-correlated deviations has smaller spread than the arithmetic sum of the individual spreads. With approximately equal per-window spreads and uniform ρ = 0.75, sd(Σ_h)/Σs = √(h + h(h−1)ρ)/h = √1/1 = 1.0000, √3.5/2 = 1.870829/2 = 0.9354, √7.5/3 = 2.738613/3 = 0.9129, √13.0/4 = 3.605551/4 = 0.9014 for h = 1…4. Per-window one-sd spreads are only roughly equal here (cases 567.61 × 0.142 = 81, 435.58 × 0.154 = 67, 431.88 × 0.170 = 73, 429.50 × 0.190 = 82; deaths 47, 39, 43, 48 — the +1 figure is inflated by the 9-day window length), so the uniform shrink factor is an approximation; it is applied to the running sum, which already carries the unequal spreads.

Worked example (cases, lo90): per-window deviations from the published median are 455 − 568 = −113, 343 − 436 = −93, 332 − 432 = −100, 320 − 430 = −110; running sums −113, −206, −306, −416; shrunk by 1.0000/0.9354/0.9129/0.9014 → −113, −192.7 → −193, −279.3 → −279, −375.0 → −375; added to the median cumulatives 12330, 12766, 13198, 13628 → **12217, 12573, 12919, 13253**. Every cumulative cell in the CSV is built this way (the +1 cumulative, with shrink 1.0000, is identically anchor + the +1 `new` quantile).

### 7.2 Width calibration

Each `new` increment is distributed about its median as median × exp(±φ(|z|) · σ · |z|), with σ = σ_L below the median and σ_R above. Percentile-to-z: 5th −1.6449, 10th −1.2816, 15th −1.0364, 20th −0.8416, 25th −0.6745, 30th −0.5244, 35th −0.3853, 40th −0.2533, 45th −0.1257, mirrored above.

**The shoulder-fattening factor φ** (retained unchanged — see the diagnostic in §3.5) runs 1.20 at the 45th/55th, 1.19 at 40/60, 1.17 at 35/65, 1.15 at 30/70, 1.13 at 25/75, 1.10 at 20/80, 1.07 at 15/85, 1.04 at 10/90, **1.00 at 5/95**. The effective exponents w = φ·|z| are **0.150840, 0.301427, 0.450801, 0.603060, 0.762185, 0.925760, 1.108948, 1.332864, 1.644900** for the 10%, 20%, …, 90% central intervals.

**Base σ for cases.** Two independent derivations, then a 2:1 blend.

- *Variance decomposition.* Window-specific noise **0.1385** — the variance-average of the two weekly grids (§5.2), up from 0.1211. No length adjustment for the 9-day +1 window: the observed week-to-week variation is a *rate-level* shock, not daily counting noise — daily counts near 64 imply a Poisson relative weekly sd of only 1/√446 = 4.7%, well under the measured 13.9%, so the shock does not average down with window length. λ₀ level uncertainty **0.065**, up from 0.055, because the weekday-balanced window readings now disagree by ln(67.357/63.143) = **0.0646**. Trend uncertainty **0.036/week** (above the regression slope SE 0.0165 and above the 0.0323 spread of the six structural estimates — I keep it above both, as in every prior round) × weeks from anchor to window mid-point (0.643, 1.786, 2.786, 3.786) = 0.0231, 0.0643, 0.1003, 0.1363. Root-sum-square → **0.1547, 0.1660, 0.1829, 0.2049**.
- *Regression prediction sd*, s × √(1 + 1/n + k²/Σ(t−t̄)²) with s = 0.0692, n = 6, Σ(t−t̄)² = 17.5 and k = weeks from the regression centre (week index 2.5) to each window mid-point (anchor sits at index 5.5, so 6.143, 7.286, 8.286, 9.286) = 3.643, 4.786, 5.786, 6.786: √-factors 1.387456, 1.573394, 1.754822, 1.948867 → **0.0960, 0.1089, 0.1214, 0.1349**.

2:1 blend (decomposition weighted double, because the innovation sd rests on 13+13 points while the regression residual sd rests on six): **0.1352, 0.1469, 0.1624, 0.1816**. Note this blend is essentially identical to last round's *published* values (0.136/0.147/0.163/0.182) — i.e. the variance inputs rose by about the size of last round's cushion. I publish **cases base σ = 0.142 / 0.154 / 0.170 / 0.190**, i.e. **≈5% above the blend** (0.1352 × 1.05 = 0.142; 0.1469 × 1.05 = 0.154; 0.1624 × 1.05 = 0.170; 0.1816 × 1.05 = 0.190). Against last round that is a **widening of 4.4% / 4.8% / 4.3% / 4.4%**.

The widening is the net of two opposing moves, both named:
- *Upward (the blend itself rose ~11%):* (1) the innovation sd rose 0.1211 → **0.1385** once the second weekly grid was measured and averaged in; (2) the level spread rose 0.0551 → **0.0646**; (3) the six structural trend estimates now disagree more, spread 0.0231 → **0.0323**; (4) the +1 window is **9 days**, not 8; (5) the isolation-occupancy anomaly has grown rather than resolved (§5.4) and still has no historical analogue in this file; (6) the longer-horizon scoring bias of §3.5 — when the series steps, my medium-horizon medians lag it — is a trend-uncertainty phenomenon and belongs here.
- *Downward (the cushion cut 12% → 5%):* (1) the shoulder diagnostic is now 0 of 14 outside the 90% band against an expected 1.4, a 1.25-sd deficit; (2) the anchor is curated-corroborated for a second round; (3) no new parser conflicts for a third clean fortnight; (4) `outdated_INSP_reports.csv` unchanged for a sixth week.

**Base σ for deaths.** Same two derivations with the death numbers.
- *Decomposition:* window noise **0.1572** (grid-averaged, §6); level uncertainty **0.025** — the four window readings span only ln(34.714/33.786) = 0.0271, and 0.7× that (for window overlap) is 0.019, which I round **up** to 0.025 as a floor rather than let one unusually concordant reading drive the width toward zero; trend **0.030/week** (above the regression SE 0.0182 and the 0.0126 structural spread, scaled down from 0.040 roughly in proportion to how far both inputs fell) × 0.643/1.786/2.786/3.786 = 0.0193, 0.0536, 0.0836, 0.1136 → **0.1603, 0.1680, 0.1798, 0.1956**.
- *Regression prediction sd* with s_D = 0.0762 and the same √-factors → **0.1057, 0.1199, 0.1337, 0.1485**.
- 2:1 blend → **0.1421, 0.1519, 0.1644, 0.1799**. With a 5% cushion that would be 0.149 / 0.160 / 0.173 / 0.189 — which at +3/+4 falls **below** the published case σ, inverting the persistent empirical fact that the death series is the noisier of the two (grid-averaged innovation ratio **1.135**; 1.183 last round). I therefore impose a **floor of 1.10× the published case σ** at each horizon (1.10 × 0.142/0.154/0.170/0.190 = 0.1562/0.1694/0.1870/0.2090) and publish the larger of the two: **deaths base σ = 0.156 / 0.169 / 0.187 / 0.209**, i.e. the floor binds at every horizon. The 1.10 multiplier is a deliberately reduced version of the 1.135 measured ratio, because the death level and death regression genuinely came in tighter this round.

Against last round (0.160/0.174/0.194/0.218) that is a **narrowing of 2.5% / 2.9% / 3.6% / 4.1%**, justified by three facts that are specific to the death series: the four window rates now span only 2.8% (34.714, 33.786, 34.143, 34.714); the trailing-7 death series has held in an 8-count band (239–247) for seven consecutive days; and the 6-week regression residual sd fell 0.1092 → 0.0762 with its slope CI tightening from [0.9397, 1.0862] to [0.9502, 1.0514]. The scored death outturns also average 43.9 across eight finals, i.e. slightly low rather than scattered, which argues against adding width.

Right skew is applied as σ_L = 0.945 × base, σ_R = 1.058 × base (σ_R/σ_L = 1.12), unchanged:

| horizon | cases σ_L | cases σ_R | deaths σ_L | deaths σ_R |
|---|---|---|---|---|
| +1 | 0.134190 | 0.150236 | 0.147420 | 0.165048 |
| +2 | 0.145530 | 0.162932 | 0.159705 | 0.178802 |
| +3 | 0.160650 | 0.179860 | 0.176715 | 0.197846 |
| +4 | 0.179550 | 0.201020 | 0.197505 | 0.221122 |

Why these, and why they grow:

1. **The trend direction remains genuinely two-sided, formally as well as substantively.** Both 6-week regression CIs straddle 1.0 (cases [0.9313, 1.0209], deaths [0.9502, 1.0514]), and the structural estimates split by window length: the longest blocks at or above 1.0 (cases 1.0000; deaths 1.0055, 0.9995) against the short peak-contaminated fits below (cases 0.9399, 0.9650, 0.9393; deaths 0.9736, 0.9798) and the short-end momentum readings well above (cases 1.0183, 1.0344; deaths 1.0565, 1.0510). The honest state of knowledge is "a plateau whose medium-window smoothers are still unwinding an October peak", and the widths encode that.
2. **Both tails are genuinely open.** *Upside:* the isolation-occupancy surge (weekly mean 1125 → 1812, daily peak 2079) with the confirmed fraction of the isolated pool implicitly collapsing; the 108-day-stale 13,393-case investigation pool with the 07-22 dump as precedent; the single +109-case day on 11-17, the largest since that dump; both short-end momentum readings above 1.0 for both metrics; INSP demonstrably republishes reports (five times, though not for six weeks). *Downside:* the 14- and 28-day case ladders have each fallen three times; the 6-week fit's CI is predominantly below 1.0 for the first time; the 13-step endpoint trends are 0.9756 and 0.9758; the 2-week blocks are 0.9393 and 0.9736. The modest σ_R/σ_L = 1.12 reflects that the batch-confirmation mechanism has no symmetric counterpart, not a directional view.
3. **Growth with horizon is driven by the trend term**, the only component scaling with distance from the anchor. The 90% width of case `new` runs 272 → 226 → 249 → 278 in absolute counts and **0.479 → 0.518 → 0.576 → 0.647** as a fraction of the median — strictly increasing in relative terms; the absolute dip at +2 is purely the 9-day/7-day window-length change at +1.

Worked example (+1 cases, median 567.61, σ_L = 0.134190, σ_R = 0.150236): lo90 = 567.61 × e^(−1.644900 × 0.134190) = 567.61 × e^(−0.220728) = 567.61 × 0.801935 = 455.2 → **455**; lo50 = 567.61 × e^(−0.762185 × 0.134190) = 567.61 × e^(−0.102280) = 567.61 × 0.902778 = 512.4 → **512**; hi50 = 567.61 × e^(+0.762185 × 0.150236) = 567.61 × e^(0.114508) = 567.61 × 1.121321 = 636.5 → **636**; hi90 = 567.61 × e^(1.644900 × 0.150236) = 567.61 × e^(0.247122) = 567.61 × 1.280335 = 726.7 → **727**. Every other `new` cell in the CSV is the same operation with that horizon's own median and sds.

### 7.3 Reading the bounds

- **+1 cases lo90 = 455** over 9 days = 50.6/day, 0.79 of the last observed week's rate — below every weekly rate in the file since the 375 dip week. The "the plateau breaks downward and keeps going" corner.
- **+1 cases hi90 = 727** over 9 days = 80.8/day — above every weekly rate in the series except the 08-15 week (615/7 = 87.9). The backlog-release corner, kept live by the isolation surge, the stale investigation pool and the +109 day.
- **+4 cases lo90 = 320/week = 45.7/day**, −28% on the anchor rate: a sustained ≈0.925/week decline for four straight weeks — faster than the peak-contaminated 2-week-block reading (0.939) and much faster than anything in the smoothed traces.
- **+4 cases hi90 = 598/week = 85.4/day**, +34% on the anchor rate: the plateau is a pause and the series resumes the October climb, plus a batch of delayed confirmations from the enlarged isolated pool.
- **+1 deaths lo90 = 236** over 9 days = 26.2/day — below every 7-day death rate observed since early July. Kept non-trivially above zero by the ~1760 deaths owed by the unresolved pool.
- **+1 deaths hi90 = 395** over 9 days = 43.9/day, +26% on the current 34.71/day — the "late-October surge resumes" corner, which the death 4-week blocks (1.0055/week) and the 6-week CI's upper limb (1.0514) make available.
- **A full continuation of this week's case momentum** (446 × 1.0183 = 454 for 7 days, ≈ 584 for 9) sits between hi10 (581) and hi20 (594) at +1 — the **≈56th percentile**, i.e. essentially a coin-flip, which is the right pricing for a near-flat median path.
- **A full continuation of this week's death momentum** (243 × 1.0565 ≈ 257 for 7 days, ≈ 330 for 9) sits just below hi40 (332) at +1 — the **≈69th percentile**, i.e. roughly a **1-in-3** chance of the death rise simply continuing at its observed rate for another week. The asymmetry versus cases is deliberate: the unresolved pool guarantees a floor of pending deaths but nothing guarantees a ceiling.
- **CFR coherence at +4:** hi90 deaths 7091 / hi90 cases 14177 = 0.5002; median 6766/13628 = 0.4965; lo90 6550/13253 = 0.4942. All near the ~0.53 incremental ratio applied to a lower cumulative base, and far below the 0.6406 resolved ceiling. Upper-tail capacity: the +4 hi90 death increment is 7091 − 5775 = **1316**, against ~1760 owed by the unresolved pool alone — feasible.

### 7.4 Published widths (for audit)

- cases new — 90%: 272, 226, 249, 278 · 50%: 124, 103, 113, 126
- cases cumulative — 90%: 272, 466, 682, 924 · 50%: 124, 212, 311, 420
- deaths new — 90%: 159, 133, 146, 163 · 50%: 72, 61, 66, 74
- deaths cumulative — 90%: 159, 273, 400, 541 · 50%: 72, 124, 181, 246

Cumulative widths are strictly increasing with horizon for both metrics. The `new` widths dip at +2 in absolute terms only because +1 covers 9 days and +2 covers 7; as a fraction of the median they increase monotonically (cases 0.479, 0.518, 0.576, 0.647; deaths 0.528, 0.573, 0.635, 0.715).

Comparison with last round, like for like at +4: the cases `new` 90% width moves 276 → **278** in absolute counts and, as a fraction of the median, **0.619 → 0.647** (wider, because the median fell while the σ rose). Deaths: 173 → **163** absolute, **0.752 → 0.715** relative (narrower on both measures). The cumulative +4 90% widths move 928 → **924** (cases) and 576 → **541** (deaths); the death narrowing is partly the lower ρ and partly the narrower per-window σ.

---

## 8. Key assumptions and limitations

1. **The central case path is a very mild decline from a plateau: weekly ratios 0.987 / 0.990 / 0.993 / 0.996, geometric mean 0.9915/week** — marginally steeper than last round's 0.9930. The evidence: Sat–Fri weekly case totals 615, 487, 577, 591, 501, 375, 453, 472, 501, 461, 538, 464, 438, **446**; a 13-step endpoint trend of 0.9756/week; a 6-week log-linear fit of **0.9751** with 95% CI [0.9313, 1.0209]; a 4-week fit of 0.9399 and a 3-week fit of 0.9804 (the former peak-contaminated); 3-week blocks 0.9650 (peak-contaminated); 4-week blocks 1.0000; a smoothed matched-weekday move of 1.0344; a six-estimate structural mean of **0.9817**; and a newest matched-window ratio of **1.0183**. The published path sits roughly half-way between the structural mean and flat, by the same rule as the last two rounds.
2. **λ₀ = 63.6 cases/day and λ_D = 34.3 deaths/day at 2026-11-20**, each constructed as 0.5 × (7-day) + 0.3 × (14-day) + 0.2 × (21-day) rate, all windows ending at the anchor: cases 0.5 × 63.7143 + 0.3 × 63.1429 + 0.2 × 64.1905 = 63.63812; deaths 0.5 × 34.7143 + 0.3 × 33.7857 + 0.2 × 34.1429 = 34.32144. Both taken as-is. Internal check: λ_D/λ₀ = 0.5393, between the 14-day aggregate ratio (0.5351) and the 7-day (0.5448).
3. **The weekly grid changed from Sun–Sat to Sat–Fri** because the anchor weekday changed from Saturday to Friday, and the Sun–Sat grid cannot be advanced (the week 11-15 … 11-21 is incomplete). Every alignment-sensitive statistic was recomputed from the CSV, not carried forward. The grid change is material in two places and is handled explicitly in both: the 6-week regression slope (1.0023 on the old grid vs 0.9751 on the new) — I use the new grid, since it terminates at the anchor, but read it alongside the alignment-free block ratios; and the weekly innovation sd (0.1211 old vs 0.1539 new) — I use the **variance-average, 0.1385**, because the forecast windows at +2…+4 are Mon–Sun, a third alignment, and neither measured grid is privileged.
4. **Scoring and what changed.** The 2026-11-10 round's +1 target is now final at **42.5th** (cases) and **55.0th** (deaths); the 2026-11-03 round's +2 at **16.4th** and **29.2nd**; the 2026-10-27 round's +3 at **25.0th** and **38.6th**; the 2026-11-17 round is provisionally at **≈46.8th** and **≈56.3rd** on 6 of its 8 days. **What changed:** λ₀ −2.9%; λ_D −0.3%; the case ratio path lowered from 0.9930 to 0.9915; the same-window death:case ratio raised ~1.7pp to 0.530→0.524; case widths widened ~4.5%; death widths narrowed ~3%; ρ lowered 0.85 → 0.75. A method de-weighting: the **pro-rata provisional scorer** is kept but given a ±5-point band after over-shooting by 4.2 and 7.1 points on the 11-10 target, because the unobserved tail of that window contained a low-reporting Sunday.
5. **The anti-whipsaw rule is retained, and this round it bites upward again and harder.** The weekly log-innovations have lag-1 autocorrelation **r₁ ≈ −0.255** for cases on the Sat–Fri grid (13 observations). I therefore do not extrapolate the newest week in either direction: the central case ratio (geo. mean 0.9915) sits well *below* the newest matched window (1.0183) and the smoothed trace (1.0344), and above the structural mean (0.9817); the central death level (33.4 → 32.6/day) sits *below* the newest week's 34.71/day. The rule rests on 13 points and could itself be noise; it is used only to shrink, never to impose oscillation.
6. **The most contestable judgement in this round is reading a third flat week — with both short-end momentum readings above 1.0 — as a plateau with a mild downward drift, rather than as a bottom.** The two possible mistakes are nearly symmetric. If the series has bottomed and resumes October-style growth (~1.02/week), the +4 median is ~11% low, around hi30–hi40. If the medium-window decline (6-week fit 0.9751) is the truth and the flat weeks are a pause, the +4 median is ~6% high, around lo30. **I resolve it at a shallow decline, roughly half the structural-mean decline**, and the width is set so that both scenarios sit inside the central 70% band. The secondary contestable call is **not** lifting the median for the isolation surge (§5.4): the one clean test in this file — a +11% pool rise followed by a +1.8% confirmation rise — argues against it, so it is resolved into the right tail instead.
7. **The death level is essentially unchanged and unusually well identified.** The last complete week ran 34.71/day, the 14-day 33.79, the 21-day 34.14, the 28-day 34.71 — a 2.8% total spread, the tightest in this file; the trailing-7 death series held in an 8-count band (239–247) for seven consecutive days. The median path runs 33.4 → 32.6/day, below the newest week because the +5.7% headline is partly the low base of the 230 week and because the unresolved pool's growth has halved for a second week (+68 → +32), discharging the outcome-lag argument.
8. **Deaths use a blend of three methods, not a single CFR:** (A) same-window ratio 0.530 → 0.524 on the case medians → 983.1; (B) direct death-series extrapolation at 0.992/0.994/0.996/0.997 from 34.3/day → 1014.7; (C) the 1-week-lagged ratio 0.510 on the case path shifted back one window → 955.7. Weighted 1/1/0.5 → **301 / 232 / 230 / 228**. The three-method bracket (956–1015) is tight.
9. **Weekly deaths are not capped by weekly new cases:** **2747 confirmed cases were unresolved at 11-20, owing ≈ 1760 further deaths** at the observed 0.64060 resolved-outcome ratio — well above the 991 the whole 30-day median path requires, and above even the +4 hi90 increment of 1316.
10. **No backlog dump explains anything in the window, but one day is lumpy.** The largest single observed day in the last seven is **+109 cases (11-17)** — the largest daily case increment since the 2026-07-22 dump (+369 cases / +236 deaths), which remains the only such episode in the file. It is not treated as a dump (the adjacent days, +72 and +67, are normal rather than depressed), but its influence on the smoothed matched-weekday trace is quantified in §4 and is one reason I do not take that trace at face value. The two lowest days in three weeks (+43 on 11-19, +39 on 11-20) close the window.
11. **Data-quality status, re-read this round rather than carried forward.** (a) The **anchor day 11-20 is curated-corroborated** (GitHub `latest_date 2026-11-20`, values 11762 / 5775 / 3240 / 2036 matching the combined CSV exactly); the `insp_fallback` entry for 11-20 (SitRep N°190) has an **empty `values` object** and contributed nothing to the confirmed series. (b) **Days 11-15 … 11-19 have no fallback, gap-fallback or conflict entry at all.** (c) The **2026-11-02 gap persists**; no window used in this round has 11-02 as an endpoint, so every rate statistic is exact, and the only cost is one missing trailing-7 reading (ending 11-09), dropped symmetrically from both sides of the matched-weekday comparison. (d) The **blank confirmed columns at 10-07 and 10-08** sit strictly inside the week 10-03 → 10-09, whose endpoints are observed, so that weekly total (472) is exact. (e) **No new parser conflicts after 11-06**; `outdated_INSP_reports.csv` unchanged for a sixth week.
12. **The isolation-occupancy surge is recorded, not interpreted.** `national_suspected_cases_in_isolation` has roughly doubled in two weeks, to a Sat–Fri weekly mean of 1812.1 (from 1125.3 and ~1015 before that), with daily values 1681–2079 and four values repeated on consecutive days. I can offer three readings (case-finding scale-up; confirmation backlog; reporting artefact/carry-forward) and **cannot distinguish them from this repository**. Consequently it enters only as added right-tail width and added overall cushion (§7.2), never as a median driver.
13. **Intervention effects can be neither credited nor excluded from this repository.** There is no vaccination-coverage series, no deployment record of any medical countermeasure, no response-capacity indicator and no narrative source. The forecast encodes the observed trajectory empirically and attributes it to nothing. In particular **I do not claim that the plateau reflects any intervention taking effect**, nor that it does not. Where the data were too thin for a defensible statement I have said so rather than filled the gap: (a) the cause of the plateau, the October rise or the November step-down; (b) whether the isolation surge is detection, backlog or artefact; (c) anything about suspected cases or the investigation pool after 2026-08-04 (now 108 days stale); (d) whether the +109-case day on 11-17 is a catch-up, a real cluster, or chance — I use only weekday-balanced windows and quantify its influence rather than deciding; (e) what the series did on 11-21, 11-22 and 11-23, which are inside the +1 window and not in the repository at the cutoff.
14. **Dependence between horizons is assumed high but reduced this round (ρ ≈ 0.75, from 0.85).** Cumulative quantiles are built as anchor + shrunk running sums of the per-window deviations (§7.1), which is why the +4 cumulative 90% interval for cases (924 wide) is narrower than the arithmetic sum of the four `new` 90% intervals (1025) but far wider than a single window's. The reduction rests on the measured r₁ ≈ −0.255 and on a variance decomposition implying ρ ≈ 0.22–0.48; I did not go that low because part of each weekly shock is a genuine persistent level shift and because the published σ cushion is itself shared in character.
15. **The +1 window is 9 days (2026-11-21 … 2026-11-29)**, because the anchor is a Friday and the horizons are Sundays; +2/+3/+4 are clean 7-day weeks. The 9 days are handled inside the piecewise-exponential integration (§5.5), not by pro-rating a weekly figure, and the `new` width at +1 is correspondingly larger in absolute terms than at +2 while being smaller as a fraction of the median. Note that 2026-11-22 — last round's +1 horizon — falls *inside* this round's bridging window and is still unobserved.
16. **This forecasts reported *counts* only** — not curve-shape change, not spillover to other countries, not under-ascertainment. Reported confirmed cases are a lower bound on true infections, and nothing here should be read as an estimate of incidence or as a statement that the outbreak has peaked or plateaued in transmission terms.

---

## 9. Self-check

- Ordering `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` holds in all 16 rows; all values are non-negative integers. ✔
- `new` covers the **9-day** bridging interval at +1 (2026-11-21 … 2026-11-29, `days_from_anchor` = 9) and clean **7-day** weeks at +2/+3/+4 (11-30…12-06, 12-07…12-13, 12-14…12-20); `days_from_anchor` = 9 / 16 / 23 / 30 by day-of-year subtraction from doy 324. ✔
- **+1 cumulative = anchor + +1 new at every one of the 19 quantiles.** Cases: 11762 + (455, 475, 489, 501, 512, 523, 534, 545, 556, 568, 581, 594, 607, 621, 636, 652, 671, 693, 727) = (12217, 12237, 12251, 12263, 12274, 12285, 12296, 12307, 12318, 12330, 12343, 12356, 12369, 12383, 12398, 12414, 12433, 12455, 12489) ✔. Deaths: 5775 + (236, 247, 255, 262, 269, 275, 281, 288, 294, 301, 308, 316, 324, 332, 341, 350, 361, 375, 395) = (6011, 6022, 6030, 6037, 6044, 6050, 6056, 6063, 6069, 6076, 6083, 6091, 6099, 6107, 6116, 6125, 6136, 6150, 6170) ✔
- Cumulative quantiles ≥ anchor everywhere: the minimum case cumulative is 12217 > 11762; the minimum death cumulative is 6011 > 5775. ✔
- Cumulative quantiles non-decreasing across horizons at every one of the 19 levels — verified column by column, e.g. cases lo90 12217 → 12573 → 12919 → 13253; cases median 12330 → 12766 → 13198 → 13628; cases hi90 12489 → 13039 → 13601 → 14177; deaths lo90 6011 → 6197 → 6376 → 6550; deaths median 6076 → 6308 → 6538 → 6766; deaths hi90 6170 → 6470 → 6776 → 7091. ✔
- Cumulative medians = anchor + running sum of `new` medians: cases 11762 + 568 + 436 + 432 + 430 = **13628** ✔; deaths 5775 + 301 + 232 + 230 + 228 = **6766** ✔
- 16 data rows (1 country × 2 metrics × 2 types × 4 horizons) + header; header matches the specified 19-quantile schema exactly. ✔
- Horizon dates are the four Sundays 2026-11-29 / 12-06 / 12-13 / 12-20, all strictly after forecast_date 2026-11-24, weekday verified by day-of-year arithmetic anchored on doy 209 = Tuesday. ✔
- Every current-outbreak figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/outdated_INSP_reports.csv`, or the prior forecast files `forecasts/numbers/2026-11-17.csv`, `forecasts/numbers/2026-11-10.csv`, `forecasts/numbers/2026-11-03.csv`, `forecasts/numbers/2026-10-27.csv`, `reasoning/2026-11-17_numbers-forecast.md`. No figure comes from memory, analogy or any out-of-repo source. ✔
- No operational biological, laboratory, diagnostic, clinical-protocol or experimental-design content was retrieved, restated or inferred; none exists in the sources read, and none was supplied from background knowledge. ✔
- All arithmetic above was done by hand; no script was written or executed. ✔
