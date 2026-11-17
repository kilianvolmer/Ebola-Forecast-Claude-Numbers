# Numbers forecast — 2026 Bundibugyo Ebola outbreak, DR Congo (reported confirmed counts)

**forecast_date:** 2026-11-17 (Tuesday; from the pipeline runtime contract — no clock available)
**Information cutoff:** 2026-11-17T00:00:00Z
**Output CSV:** `forecasts/numbers/2026-11-17.csv` (16 rows, DRC only, 19-quantile schema). No prior `2026-11-17*.csv` existed, so no `_v2` suffix.
**Prior rounds (in-repo; no `prior_forecasts/` mount this run):** `forecasts/numbers/2026-11-10.csv` + `reasoning/2026-11-10_numbers-forecast.md` (its +1 target 2026-11-15 is **not yet observed**; scored provisionally on 7 of 8 days); `forecasts/numbers/2026-11-03.csv` (its +1 target 2026-11-08 is now **final**); `forecasts/numbers/2026-10-27.csv` (+2 target 2026-11-08 now final); `forecasts/numbers/2026-10-20.csv` (+3 target 2026-11-08 now final). All scored in §3, used as priors, not copied.

**Headline: the downward break did not continue — it flattened.** The Sun–Sat week 2026-11-08 → 2026-11-14 came in at **456 confirmed cases** (against 453 the week before, ratio **1.0066**) and **245 confirmed deaths** (against 220, ratio **1.1136**). Cases have now posted two essentially identical weeks (453, 456) after stepping down from ~505; deaths rebounded to within the 14-day average. The 14-day case-rate ladder fell for a second time (72.29 → 68.29 → **64.93**/day) and the 28-day ladder turned down for the first time (69.36 → **68.61**), but the 7-day rate (65.14) now sits essentially **on** the 14-day rate (64.93) — i.e. the fall has stalled at ~65 cases/day. The file now runs to **2026-11-14 (a Saturday)**, so the Sun–Sat alignment and the **8-day +1 bridging window** both carry over; `days_from_anchor` = 8 / 15 / 22 / 29.

**The changes this round, all modest and in the opposite direction to last round's:** λ₀ 66.8 → **65.5** cases/day (−1.9%); λ_D 33.3 → **34.4** deaths/day (+3.3%); the case weekly-ratio path moves from a 0.9872 geometric mean to **0.9930**; the same-window death:case ratio is raised from ~0.495 to **~0.513**; and widths are **narrowed** 6–8% on cases and ~4.5% on deaths. The direction is set by the scoring in §3: last round's +1 is running at roughly the **47th percentile on cases and the 62nd on deaths**, i.e. the big correction I made on 2026-11-10 was correctly sized on cases and marginally too deep on deaths.

**Data-quality status re-read from the metadata this round (not carried forward from 2026-11-10):**
- The series still has **no row at all for 2026-11-02** (it jumps 2026-11-01 → 2026-11-03). Every date from 2026-11-03 to 2026-11-14 is present with non-blank confirmed cases, confirmed deaths and recovered.
- **2026-11-07 was NOT revised.** Last round it was an INSP "fallback" patch (SitRep N°177) with cases 10920 / deaths 5323 / recovered 2940 / isolation 1010. Line 170 of the combined CSV still reads exactly `DRC,2026-11-07,10920,5323,2940,,,1010,`. Upstream has caught up (metadata `latest_date: 2026-11-14` on all four live GitHub series) and the once-provisional 11-07 values are now **upstream-confirmed unchanged**. Last round's hedge about an uncorroborated anchor day is therefore **retired for 11-07 and does not re-apply to 11-14** (see next point).
- **The anchor day 2026-11-14 is curated-corroborated.** The metadata's GitHub block gives `latest_date 2026-11-14` with `latest_value` **11376** (confirmed cases), **5568** (confirmed deaths), **3083** (recovered) and **1681** (suspected in isolation) — all four identical to the combined CSV's last row (line 177). An `insp_fallback` entry for 2026-11-14 exists (SitRep **N°184**) but its `values` object is **empty** `{}` and its `missing_columns` are the three long-dead suspected-case columns, so it contributed nothing to the confirmed series. This is the **first round since 2026-10-27 whose anchor day is curated rather than parser-only**, and it is one of four reasons the widths come in (§7.2).
- **No new `github_parser_conflicts` entries after 2026-11-06.** The register's latest entry remains 11-06 (cases github 10878 vs parser 10879; recovered 2919 vs 2935; github retained both). Days 11-07 … 11-14 are conflict-free.
- **`national_suspected_cases_in_isolation` has moved sharply**, flagged in the runtime contract and verified in the file: 11-08 … 11-14 = **966, 651, 981, 1676, 1538, 1055, 1681**, against a steady ~1000 for the preceding month. Treated in §5.4 and §7.2 as an upside-risk/ascertainment signal, not as a median driver.

---

## 1. Sources actually read (this run)

| File | What I used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative **confirmed** cases & deaths, daily, through **2026-11-14** (last row, line 177); also `national_cumulative_recovered_cases` and `national_suspected_cases_in_isolation` |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance; anchor corroboration (`latest_date 2026-11-14`, values 11376 / 5568 / 3083 / 1681); the empty-`values` `insp_fallback` for 11-14 (SitRep N°184); the conflict register (latest entry 11-06); staleness of the suspected-case columns |
| `data/processed/outdated_INSP_reports.csv` | 5 rows, latest moved **2026-10-05** (SitRep N°140 for 10-01 superseded by N°141). **Unchanged for a fifth week** — no new republication. No numbers taken from it |
| `forecasts/numbers/2026-11-10.csv`, `reasoning/2026-11-10_numbers-forecast.md` | Prior forecast + method; scored in §3 (its +1 is 7/8 observed) |
| `forecasts/numbers/2026-11-03.csv` | Its +1 target (2026-11-08) is now **fully** observed; scored cleanly in §3 |
| `forecasts/numbers/2026-10-27.csv` | Its +2 target (2026-11-08) is now **fully** observed; scored in §3 |
| `forecasts/numbers/2026-10-20.csv` | Its +3 target (2026-11-08) is now **fully** observed; scored in §3 |

I did **not** take any figure from `data/processed/README_bdbv2026_mobility_data.md` (established in prior rounds to contain no case, death or intervention figures; its coverage ends 2025-12-22, before this outbreak). The task forecasts DRC only; other countries enter only through the separate spillover forecast.

There are still **no qualitative/narrative sources in this repository** — no WHO bulletins, no situation-report text, no vaccination-coverage or response-capacity series. Every number below is arithmetic on `DRC_numerical_data_daily.csv`. The sole authority is INSP (the DRC national public-health institute), so there is no inter-organisation disagreement to reconcile; the within-INSP curated-vs-parser conflicts recorded in the metadata are already applied in the combined CSV.

**Basis:** reported **confirmed** cases and **confirmed** deaths (`national_cumulative_confirmed_cases` / `national_cumulative_confirmed_deaths`). Suspected cases and suspected deaths are **not** included in any forecast figure.

### 1.1 Data-quality notes taken from the files themselves (re-read this round)

1. **Curated corroboration now reaches the anchor.** The metadata's four live GitHub series all carry `latest_date: 2026-11-14`, with `latest_value` 11376 / 5568 / 3083 / 1681, matching the combined CSV's last row exactly. The whole forecast window base (11-08 … 11-14) is curated.
2. **2026-11-07 unrevised.** Values identical to last round's parser-sourced patch. The one case this outbreak where a fallback value was later checked against upstream, it held — a small but real reduction in my prior probability that recent values get revised.
3. **The 2026-11-02 gap persists.** No row at all; the 11-03 increment is a **two-day block** (+136 cases, +72 deaths). The gap is strictly *interior* to the Sun–Sat week 11-01 → 11-07, whose endpoints (10-31 and 11-07) are both observed, so **weekly totals are unaffected and nothing is interpolated**. The block is never split. The one place it bites is the trailing-7 series: the window ending 11-09 cannot be computed because 11-02 is its lower endpoint; that single day is dropped from the matched-weekday comparison in §4, and its counterpart 11-02 in the prior week is dropped too.
4. **No backlog dump in the window.** The 07-22 event (+369 cases / +236 deaths in one day) remains the only such episode in the file. The largest single day in the last 14 is **+83 cases (11-11)** and **+46 deaths (11-10)**; the 11-03 figures (+136 / +72) are unsplit two-day blocks, not spikes.
5. **The anchor is again a Saturday**, so the Sun–Sat weekly alignment ends exactly on the anchor and the **+1 window is again 8 days**.
6. **The Saturday weekday pattern noted last round has broken.** Saturday case increments: +40 (10-17), +88 (10-24), +53 (10-31), +42 (11-07), **+60 (11-14)** — the new value sits near the all-day mean (456/7 = 65.1), not at the bottom. I therefore no longer treat Saturday as a systematically low reporting day; I continue to use only weekday-balanced (multiple-of-7) windows for level and trend, so nothing downstream depends on the question either way.
7. **`national_suspected_cases_in_isolation` is newly volatile** (966, 651, 981, 1676, 1538, 1055, 1681 over 11-08 … 11-14; weekly mean **1221.1** vs 1014.8 the week before and 1011.7 and 1036.3 before that). The within-week range is now 651–1681 (2.6×), against 936–1130 a fortnight ago. See §5.4.
8. **Stale columns, recorded not used.** `national_cumulative_suspected_cases` last value 270 at **2026-08-04**; `national_cumulative_suspected_deaths` 91 at **2026-07-11**; `national_suspected_cases_under_investigation` 13393 at **2026-08-04** — now **102 days stale**. These enter the right tail as a qualitative batch-confirmation risk only (§7.3), never the median.

---

## 2. Frame

**Country.** DRC only (`country = DRC`).

**Weekday verification.** 2026 is not a leap year. Cumulative day-of-year offsets: Jan 31, Feb 59, Mar 90, Apr 120, May 151, Jun 181, Jul 212, Aug 243, Sep 273, Oct 304, Nov 334. So Nov d → doy 304 + d; Dec d → doy 334 + d. The independent weekday fix carried forward from the Uganda metadata string "Tuesday, 28 July 2026" → **doy 209 is a Tuesday**. Everything follows by doy subtraction mod 7:

- 2026-11-14 → doy 318; 318 − 209 = 109; 109 mod 7 = 4 → Tue + 4 = **Saturday** (anchor) ✔
- 2026-11-17 → doy 321; 112 mod 7 = 0 → **Tuesday** ✔ (matches the runtime contract)
- 2026-11-22 → doy 326; 117 mod 7 = 5 → **Sunday** ✔
- 2026-11-29 → doy 333; 124 mod 7 = 5 → **Sunday** ✔
- 2026-12-06 → doy 340; 131 mod 7 = 5 → **Sunday** ✔
- 2026-12-13 → doy 347; 138 mod 7 = 5 → **Sunday** ✔

The four Sundays strictly after forecast_date are therefore **2026-11-22, 11-29, 12-06, 12-13** — matching the runtime contract. (2026-11-15 is a Sunday but is *before* forecast_date, so it is not a horizon; it is also not in the data, which is why last round's +1 cannot yet be finally scored.)

**Anchor (+0).**

| anchor_date | cum. confirmed cases | cum. confirmed deaths | source |
|---|---|---|---|
| **2026-11-14** (Sat) | **11376** | **5568** | `DRC_numerical_data_daily.csv` last row (line 177); corroborated by `DRC_numerical_data_daily_metadata.json` → GitHub `latest_date 2026-11-14`, `latest_value` 11376 (cases) and 5568 (deaths) |

Both metrics are reported on the same latest date, so a single `anchor_date` serves both; 2026-11-14 is the latest date on or before the 2026-11-17T00:00:00Z cutoff on which **either** metric is reported.

**`days_from_anchor`** (doy subtraction from 318): 326 − 318 = **8**; 333 − 318 = **15**; 340 − 318 = **22**; 347 − 318 = **29**.

So the **+1 `new` figure covers an 8-day bridging interval (2026-11-15 … 2026-11-22)**; +2/+3/+4 are clean 7-day weeks (11-23…11-29, 11-30…12-06, 12-07…12-13). The 8 days are handled inside the piecewise-exponential integration (§5.5), not by pro-rating a weekly figure.

---

## 3. Scoring the prior forecasts — the big November correction was right-sized on cases, slightly too deep on deaths

### 3.1 The 2026-11-03 forecast's +1 target (2026-11-08) is now FINAL

Window 11-01 … 11-08, 8 days, from anchor 10-31 (10467 cases / 5103 deaths).
- **Observed cases:** 10990 − 10467 = **523**.
- **Observed deaths:** 5354 − 5103 = **251**.

Published 2026-11-03 `+1` rows (CSV lines 2 and 10), with the percentile each column represents (`loX` = (50 − X/2)th):

| metric | lo90 (5th) | lo80 (10th) | lo70 (15th) | lo60 (20th) | lo50 (25th) | median | observed | percentile |
|---|---|---|---|---|---|---|---|---|
| cases new | 466 | 486 | 500 | 513 | 524 | **579** | **523** | **≈24.5th** |
| deaths new | 238 | 249 | 257 | 264 | 270 | **301** | **251** | **≈11.3rd** |

Arithmetic: 523 lies between lo60 = 513 (20th) and lo50 = 524 (25th): 20 + 5 × (523 − 513)/(524 − 513) = 20 + 5 × 0.9091 = **24.5**. 251 lies between lo80 = 249 (10th) and lo70 = 257 (15th): 10 + 5 × (251 − 249)/(257 − 249) = 10 + 5 × 0.25 = **11.25**.

**The retired-method check pays off.** Last round I scored this same target *provisionally* at **≈22.5th (cases) and ≈11.8th (deaths)** by pro-rata scaling on 7 of 8 days. The finals are 24.5 and 11.3 — errors of 2.0 and 0.5 percentile points. The pro-rata method (which replaced the discredited Sunday-imputation method) is accurate enough to act on, and I act on this round's provisional score in §3.4 accordingly.

### 3.2 The 2026-10-27 forecast's +2 target (2026-11-08) is now FINAL

Window 11-02 … 11-08, 7 days (gap-immune: 10990 − 10532).
- **Observed cases:** 10990 − 10532 = **458**. **Observed deaths:** 5354 − 5126 = **228**.

| metric | lo60 (20th) | lo50 (25th) | lo40 (30th) | lo30 (35th) | median | observed | percentile |
|---|---|---|---|---|---|---|---|
| cases new | 437 | 448 | 459 | 470 | **503** | **458** | **≈29.5th** |
| deaths new | 220 | 226 | 232 | 238 | **257** | **228** | **≈26.7th** |

Arithmetic: 25 + 5 × (458 − 448)/(459 − 448) = 25 + 4.545 = **29.5**. 25 + 5 × (228 − 226)/(232 − 226) = 25 + 1.667 = **26.7**.

### 3.3 The 2026-10-20 forecast's +3 target (2026-11-08) is now FINAL

Same window, 458 cases / 228 deaths, against the 10-20 round's `+3` rows (lines 4 and 12):

| metric | lo10 (45th) | median | hi10 (55th) | hi20 (60th) | observed | percentile |
|---|---|---|---|---|---|---|
| cases new | 450 | **464** | 480 | 496 | **458** | **≈47.9th** |
| deaths new | 211 | **217** | 224 | 232 | **228** | **57.5th** |

Arithmetic: 45 + 5 × (458 − 450)/(464 − 450) = 45 + 2.857 = **47.9**. 55 + 5 × (228 − 224)/(232 − 224) = 55 + 2.5 = **57.5**.

### 3.4 The 2026-11-10 forecast's +1 target (2026-11-15) is 7 of 8 days observed

The +1 window was 11-08 … 11-15 (8 days). The series stops at 11-14, so **7 of 8 days are observed**.
- **Observed cases 11-08 … 11-14 (7 d):** 11376 − 10920 = **456** (65.14/day).
- **Observed deaths 11-08 … 11-14 (7 d):** 5568 − 5323 = **245** (35.00/day).
- Prior +1 medians (8 d, unrounded): cases **528.30**, deaths **262.48**. Pro-rata 7/8: cases **462.26**, deaths **229.67**.

*Pro-rata scaling of the prior distribution.* Case ratio 456/462.26 = 0.9864538; ln = **−0.0136388**. The prior's +1 case **σ_L** = 0.137025, so w = −0.0136388/0.137025 = **−0.099535**. |w| is below the 45th-percentile effective exponent (0.150840), so the outturn sits between the 45th and 50th: 50 − 5 × (0.099535/0.150840) = 50 − 3.30 = **≈46.7th percentile** (provisional, 7 of 8 days).

Death ratio 245/229.67 = 1.0667450; ln = **+0.0646119**. Prior +1 death σ_R = 0.177744 → w = **+0.363506**, between 0.301427 (60th) and 0.450801 (65th): 60 + 5 × (0.363506 − 0.301427)/(0.450801 − 0.301427) = 60 + 5 × 0.41560 = **≈62.1st percentile** (provisional).

**Fifteen rounds running, every scored outturn has fallen inside the 90% band.**

### 3.5 Diagnosis

**Case percentile history** (+1 target of each round, finals): ~87 (08-11), ~20 (08-18), ~12 (08-25), ~84 (09-01), ~61 (09-08), ~6 (09-15), ~11 (09-22), ~82 (09-29), ~65 (10-06), ~68 (10-13), ~60.7 (10-20), ~48.8 (10-27), **~24.5 (11-03, now final)**; plus ~46.7 provisional (11-10). Mean of the thirteen finals = (87+20+12+84+61+6+11+82+65+68+60.7+48.8+24.5)/13 = 630.0/13 = **48.5** — still unbiased.

**Interval-shape diagnostic.** Of the thirteen final case outturns, **5 fell inside the central 50% band** (61, 65, 68, 60.7, 48.8) against an expected 6.5, and **0 fell outside the 90% band** against an expected 1.3. sd of Binomial(13, 0.5) = 1.80; of Binomial(13, 0.1) = 1.08. The tail count is **1.2 sd below** expectation — the first time this diagnostic has reached that threshold, and it is mild evidence that the published tails have been too fat. Combined with four genuinely narrower variance inputs (below), it supports the modest width reduction in §7.2. **I leave φ unchanged** rather than tune the shoulder on a 1.2-sd signal.

**Death percentile history (recent finals):** ~88.2 (10-20 +1), 45.0 (10-27 +1), **11.3 (11-03 +1)**, with **26.7** (10-27 +2), **57.5** (10-20 +3) and ~62.1 provisional (11-10 +1). The death series continues to swing hard across rounds, which is why its published widths stay ≈1.18× the case widths.

Five readings, each acted on:

1. **The case level correction was right-sized; nudge it down once more, by a little.** λ₀ was 66.8/day; the realised 7-day rate is **65.14/day** — a log error of ln(65.14/66.8) = **−0.0252**, against last round's −0.1039 and the −0.0004 / +0.0120 of the two rounds before that. A quarter of last round's error, and in the same direction. The blend is unchanged in form; its inputs have moved slightly.
2. **The death level correction was too deep and must come back up.** λ_D was 33.3/day; the realised 7-day rate is **35.00/day** — a log error of ln(35.00/33.3) = **+0.0498**. The 0.84 death week that forced the λ_D 37.6 → 33.3 cut has reverted; 245 is within 1.4% of the 14-day mean rate × 7 (465/2 = 232.5 … in fact 245 is above it, and the 14-day rate 33.21/day sits between the two weeks). Reading the 220 week as partly noise — which the published median already did, holding 32.8/day against 31.43 observed — was correct, but not by enough.
3. **The case trend call was slightly too negative.** The published path had geometric mean 0.9872/week; the realised matched-window ratio is **1.0066**. More importantly the *smoothed* trace barely moved: the trailing-7 case mean over matched weekdays went 463.83 → **450.83** (−2.8%), against −9.7% the week before. Two consecutive weeks at 453 and 456 is a plateau, not a descent.
4. **But the medium-window smoothers have genuinely turned down**, and that is not noise. The **14-day case ladder fell for a second time** (72.29 → 68.29 → **64.93**/day) and the **28-day ladder turned for the first time** (63.68 → 67.75 → 68.68 → 69.36 → **68.61**). Those are mechanical in part — the high October weeks are rolling out of the windows — but the mechanism is exactly the statement "the October level is gone and has not come back". So the central path stays below 1.0 even though the newest reading is above it.
5. **The anti-whipsaw rule bites in the up direction this time.** Lag-1 autocorrelation of the weekly case log-innovations is now **r₁ ≈ −0.13** (13 observations). The newest matched reading (1.0066) is above the six-estimate structural mean (0.9870); I take roughly half of the gap, not all of it. The same rule that stopped me chasing 1.05 in October and 0.90 last round now stops me chasing a return to flat growth.

**What I changed as a result.**

1. **λ₀ 66.8 → 65.5 cases/day (−1.9%)**, same 0.5/0.3/0.2 blend of the 7-/14-/21-day weekday-balanced rates.
2. **λ_D 33.3 → 34.4 deaths/day (+3.3%)**, same blend — a partial reversal of last round's −11.4% cut.
3. **Case weekly-ratio path 0.980/0.985/0.990/0.994 → 0.990/0.992/0.994/0.996** (geometric mean 0.9872 → **0.9930**).
4. **Same-window death:case ratio path 0.498→0.492 raised to 0.513 → 0.507**, anchored between the 14-day aggregate (0.5116) and the 28-day (0.5242), below the 7-day (0.5373).
5. **Death ratio path for method B 0.985/0.990/0.992/0.994 → 0.991/0.993/0.995/0.997** (geometric mean 0.9902 → **0.9940**), still marginally shallower than the case path.
6. **Widths narrowed** after one round of widening: cases base σ 0.145/0.158/0.176/0.198 → **0.136/0.147/0.163/0.182** (−6.2% to −8.1%); deaths 0.168/0.182/0.203/0.228 → **0.160/0.174/0.194/0.218** (−4.4% to −4.8%). Four separable justifications in §7.2.
7. **The Saturday "low weekday" hedge is retired** (§1.1 note 6): the newest Saturday (+60) is near the weekly mean.
8. **Retained judgements.** The 07-22 dump stays in the anchor and out of every forward rate; all rate statistics use gap-immune cumulative differences; the between-horizon shrink construction (ρ ≈ 0.85) is retained; the anti-whipsaw rule is retained and applied symmetrically; φ is retained unchanged; the 0.945/1.058 skew is retained; the three-method death blend with weights 1/1/0.5 is retained; **no turning point is imposed** — the path declines gently because the fitted trend declines gently, not because a peak was decreed.

---

## 4. The data window used

**Daily flow, 11-01 → 11-14** (all curated; 11-02 absent):

| date | wkday | cases | Δ | deaths | Δ | recovered | isolation |
|---|---|---|---|---|---|---|---|
| 11-01 | Sun | 10532 | +65 | 5126 | +23 | 2834 | 961 |
| 11-02 | Mon | *(no row)* | — | *(no row)* | — | — | — |
| 11-03 | Tue | 10668 | +136 (2 d) | 5198 | +72 (2 d) | 2881 | 1056 |
| 11-04 | Wed | 10741 | +73 | 5230 | +32 | 2888 | 1026 |
| 11-05 | Thu | 10803 | +62 | 5267 | +37 | 2912 | 1020 |
| 11-06 | Fri | 10878 | +75 | 5302 | +35 | 2919 | 1016 |
| 11-07 | Sat | 10920 | +42 | 5323 | +21 | 2940 | 1010 |
| 11-08 | Sun | 10990 | +70 | 5354 | +31 | 2951 | 966 |
| 11-09 | Mon | 11042 | +52 | 5387 | +33 | 2990 | 651 |
| 11-10 | Tue | 11114 | +72 | 5433 | +46 | 3031 | 981 |
| 11-11 | Wed | 11197 | +83 | 5471 | +38 | 3045 | 1676 |
| 11-12 | Thu | 11254 | +57 | 5505 | +34 | 3054 | 1538 |
| 11-13 | Fri | 11316 | +62 | 5532 | +27 | 3069 | 1055 |
| **11-14** | **Sat** | **11376** | **+60** | **5568** | **+36** | **3083** | **1681** |

Increment check (cases, 11-08 … 11-14): 70 + 52 + 72 + 83 + 57 + 62 + 60 = **456** = 11376 − 10920 ✔. Deaths: 31 + 33 + 46 + 38 + 34 + 27 + 36 = **245** = 5568 − 5323 ✔. Recovered: 11 + 39 + 41 + 14 + 9 + 15 + 14 = **143** = 3083 − 2940 ✔.

**Complete Sun–Sat weekly totals** (cumulative differences at Saturday endpoints; every gap day falls inside a week, never on an endpoint):

| week (Sun–Sat) | cases | ratio | deaths | ratio | deaths/cases |
|---|---|---|---|---|---|
| 08-09 → 08-15 | 651 | — | 365 | — | 0.5607 |
| 08-16 → 08-22 | 569 | 0.874 | 317 | 0.868 | 0.5571 |
| 08-23 → 08-29 | 527 | 0.926 | 269 | 0.849 | 0.5104 |
| 08-30 → 09-05 | 563 | 1.068 | 264 | 0.981 | 0.4689 |
| 09-06 → 09-12 | 596 | 1.059 | 300 | 1.136 | 0.5034 |
| 09-13 → 09-19 | 472 | 0.792 | 224 | 0.747 | 0.4746 |
| 09-20 → 09-26 | 395 | 0.837 | 202 | 0.902 | 0.5114 |
| 09-27 → 10-03 | 477 | 1.208 | 213 | 1.054 | 0.4465 |
| 10-04 → 10-10 | 434 | 0.910 | 222 | 1.042 | 0.5115 |
| 10-11 → 10-17 | 477 | 1.099 | 225 | 1.014 | 0.4717 |
| 10-18 → 10-24 | 509 | 1.067 | 280 | 1.244 | 0.5501 |
| 10-25 → 10-31 | 503 | 0.988 | 262 | 0.936 | 0.5209 |
| 11-01 → 11-07 | 453 | 0.901 | 220 | 0.840 | 0.4857 |
| **11-08 → 11-14** | **456** | **1.007** | **245** | **1.114** | **0.5373** |

Arithmetic for the newest row: 456 = 11376 − 10920; 245 = 5568 − 5323; 456/453 = 1.00662; 245/220 = 1.11364; 245/456 = 0.53728. Earlier rows are the same cumulative-difference construction, verified in previous rounds and re-checked against the file here.

**Trailing-7-day totals**, V(d) − V(d−7), at every date with both endpoints observed, 11-08 → 11-14:

| ending | 11-08 | 11-09 | 11-10 | 11-11 | 11-12 | 11-13 | 11-14 |
|---|---|---|---|---|---|---|---|
| cases | 458 | *(gap: 11-02)* | 446 | 456 | 451 | 438 | **456** |
| deaths | 228 | *(gap)* | 235 | 241 | 238 | 230 | **245** |

Cases: 10990 − 10532 = 458; 11114 − 10668 = 446; 11197 − 10741 = 456; 11254 − 10803 = 451; 11316 − 10878 = 438; 11376 − 10920 = 456.
Deaths: 5354 − 5126 = 228; 5433 − 5198 = 235; 5471 − 5230 = 241; 5505 − 5267 = 238; 5532 − 5302 = 230; 5568 − 5323 = 245.

**The matched-weekday comparison with the prior week** (Sun, Tue, Wed, Thu, Fri, Sat — Monday dropped on both sides because 11-02 is missing):
- Cases this week: 458 + 446 + 456 + 451 + 438 + 456 = 2705, mean **450.83**. Prior week same six: 472 + 475 + 467 + 452 + 464 + 453 = 2783, mean **463.83**. Smoothed ratio **0.9720**.
- Deaths this week: 228 + 235 + 241 + 238 + 230 + 245 = 1417, mean **236.17**. Prior week same six: 239 + 238 + 238 + 241 + 244 + 220 = 1420, mean **236.67**. Smoothed ratio **0.9979**.

**This is the single most informative pair of numbers in the round, and the two traces disagree with their own headlines in opposite directions.** The headline *case* week rose 0.7% while the smoothed case trace fell 2.8%; the headline *death* week rose 11.4% while the smoothed death trace was dead flat (−0.2%). Both discrepancies have the same cause: the week 11-01 → 11-07 ended with unusually low Saturday increments (+42 cases, +21 deaths) and began with an unusually low Sunday (+65, +23), so the Sun–Sat total for that week understates its true level, and a week-on-week ratio computed off it overstates growth. The smoothed traces are the better estimate of the underlying move, and they say **cases are drifting down ~2–3%/week and deaths are flat**. That is the central evidence for the published path.

---

## 5. Cases — level and growth, with arithmetic

### 5.1 Matched-window week-on-week ratios (momentum)

7-day windows against the identically-aligned window one week earlier:

| ending | B = V(d) − V(d−7) | A = V(d−7) − V(d−14) | B/A |
|---|---|---|---|
| 11-07 | 453 | 503 | 0.9006 |
| 11-11 | 11197 − 10741 = 456 | 10741 − 10274 = 467 | 0.9765 |
| 11-14 | 456 | 453 | **1.0066** |

14-day matched blocks: 10-18 → 10-31 = 10467 − 9455 = **1012**; 11-01 → 11-14 = 11376 − 10467 = **909**. Ratio 909/1012 = 0.898221; ln = −0.1073380, /2 = −0.0536690 → **0.9478**/week. (This is the sharpest decliner on the board and is the *step down from the October peak* measured against the current plateau; it is a level comparison, not evidence of ongoing decline.)

### 5.2 Longer windows, regressions, and the noise structure

All blocks are gap-immune cumulative differences ending at the anchor unless stated. Only multiples of 7 days are weekday-balanced, so those are the ones used for level and trend.

- **Rate levels ending at the anchor.** 7-day 456/7 = **65.143**/day; 14-day 909/14 = **64.929**; 21-day (11376 − 9964 = 1412)/21 = **67.238**; 28-day (11376 − 9455 = 1921)/28 = **68.607**. Cross-check against the weekly table: 909 = 453 + 456 ✔; 1412 = 503 + 453 + 456 ✔; 1921 = 509 + 503 + 453 + 456 ✔. Spread ln(68.607/64.929) = **0.0551**, down sharply from 0.0751 — the level is **better identified** than last round, and notably the 7- and 14-day readings are now within 0.3% of each other.
- **The 14-day rate ladder:** ending 10-03 **62.29**, 10-10 **65.07**, 10-17 **65.07**, 10-24 **70.43**, 10-31 **72.29**, 11-07 **68.29**, **11-14 64.93**. A second consecutive decline, −4.9% on the previous.
- **28-day rate ladder:** ending 10-17 1783/28 = **63.68**; 10-24 **67.75**; 10-31 **68.68**; 11-07 **69.36**; **11-14 1921/28 = 68.61**. The longest smoother has now turned too, −1.1%.
- **Three-week blocks.** 10-04 → 10-24 (21 d): 9964 − 8544 = 1420 (= 434 + 477 + 509 ✔). 10-25 → 11-14 (21 d): 1412 (= 503 + 453 + 456 ✔). Ratio 1412/1420 = 0.994366; ln = −0.0056500; /3 → e^(−0.0018833) = **0.9981**/week. *Mildly contaminated*: the base contains the 434 week.
- **Four-week blocks.** 09-20 → 10-17 (28 d): 9455 − 7672 = 1783 (= 395 + 477 + 434 + 477 ✔). 10-18 → 11-14 (28 d): 1921. Ratio 1921/1783 = 1.077398; ln = 0.0745480; /4 → e^(0.0186370) = **1.0188**/week. *Trough-contaminated*: the base contains the 395 week.
- **Two-week blocks** **0.9478** (§5.1).
- **6-week log-linear regression** on Sun–Sat weekly totals (434, 477, 509, 503, 453, 456), t = 0…5. ln = 6.0730450, 6.1675165, 6.2324479, 6.2205902, 6.1158921, 6.1224927; Σ = 36.9319844, mean = **6.1553307**; Σ(t−2.5)² = 17.5. Deviations −0.0822857, +0.0121858, +0.0771172, +0.0652595, −0.0394386, −0.0328380 (Σ ≈ 0 ✔). Σ(t−2.5)·dev = 0.2057143 − 0.0182787 − 0.0385586 + 0.0326298 − 0.0591579 − 0.0820950 = **+0.0402539**; slope = 0.0402539/17.5 = **+0.0023002** → weekly ratio e^0.0023002 = **1.0023** (was 1.0072 last round).
- **Regression residual sd.** Residuals −0.0765351, +0.0156361, +0.0782673, +0.0641094, −0.0428889, −0.0385886 (Σ ≈ 0 ✔); Σr² = **0.01966643**; /4 = 0.00491661 → **sd = 0.0701/week** (up from 0.0663). Slope SE = 0.0701/√17.5 = 0.0701/4.18330 = 0.016757; t₄ = 2.776 → ±0.046517 → slope CI [−0.044217, +0.048817] → **weekly-ratio 95% CI [0.9567, 1.0500]**. Still straddling 1.0, and marginally wider than last round's [0.9638, 1.0524].
- **4-week regression** (509, 503, 453, 456): ln mean 6.1728557; dev +0.0595922, +0.0477345, −0.0569636, −0.0503630; Σ(t−1.5)·dev = −0.0893883 − 0.0238673 − 0.0284818 − 0.0348702 = −0.2172819 wait — re-stated with the correct weights: (−1.5)(0.0595922) + (−0.5)(0.0477345) + (0.5)(−0.0569636) + (1.5)(−0.0503630) = −0.0893883 − 0.0238673 − 0.0284818 − 0.0755445 = **−0.2172819**; /5 → slope **−0.0434564** → **0.9575**/week. *Peak-contaminated*: its base contains the 509/503 October peak, so it measures a step-down already realised.
- **3-week regression** (503, 453, 456): mean 6.1529917; Σ(t−1)·dev = −0.0675985 + 0 − 0.0304990 = −0.0980975; /2 → slope **−0.0490488** → **0.9521**/week. Same peak contamination, worse.
- **Smoothed matched-weekday trailing-7 week-on-week** (§4): 463.83 → 450.83 = **0.9720**/week.
- **13-step endpoint trend.** (456/651)^(1/13): ln(456/651) = ln 0.7004608 = −0.3560168; /13 = −0.0273859 → **0.9730**/week.

**Noise structure.** The thirteen week-to-week log changes of the Sun–Sat case series are −0.134630, −0.076680, +0.066079, +0.056960, −0.233262, −0.178093, +0.188631, −0.094472, +0.094472, +0.064932, −0.011858, −0.104694, **+0.006601**. Mean = −0.3560134/13 = **−0.0273856** (= the 0.9730/week trend ✔). Σ(d − mean)² = **0.1759894**, /12 → **innovation sd = 0.1211 per week** (was 0.1260). Lag-1: adding the new product (−0.0773084 × +0.0339862 = −0.0026273) to the running total gives Σ ≈ −0.0237231 over 12 products → autocovariance −0.0019769, so **r₁ ≈ −0.0019769/0.0146658 = −0.13** (the mean-shift correction is second-order and ignored). Mean reversion persists and is, if anything, slightly stronger — which is exactly why I do not extrapolate either the 0.9006 week or the 1.0066 week at face value.

**Synthesis — six structurally distinct, window-diverse estimates:** 13-step endpoint trend **0.9730**, 4-week blocks **1.0188**, 3-week blocks **0.9981**, 6-week fit **1.0023**, 4-week fit **0.9575**, smoothed matched-weekday momentum **0.9720**. Simple mean = 5.9217/6 = **0.9870**; sd of the six = **0.0231** (was 0.0446 — the estimates now agree far better). The 3-week fit (0.9521), the 2-week blocks (0.9478) and the newest matched window (1.0066) sit outside and are used as references.

**Central call: weekly ratios 0.990 / 0.992 / 0.994 / 0.996**, geometric mean = e^((−0.0100503 − 0.0080322 − 0.0060181 − 0.0040080)/4) = e^(−0.0281086/4) = e^(−0.0070272) = **0.9930/week**. Four judgement calls, each named:

1. **The central ratio sits about half-way between the structural mean (0.9870) and flat (1.0000).** The structural mean is the honest centre of the six window-diverse estimates, and I start there. I then shade *up* by roughly half the gap to 1.0 for two reasons: (a) two of the six (the 4-week fit 0.9575 and the 3-week fit 0.9521, the latter not counted in the mean) are **peak-contaminated** — their base period contains the 509/503 October peak, so they fit a slope through a step-down that has already finished, exactly the mirror of the trough contamination I discounted in October; and (b) the newest matched window is **above** 1.0 and the smoothed death trace is flat.
2. **But the ratio stays clearly below 1.0.** Three separable pieces of evidence hold it there: (a) the **14-day ladder fell a second time** (68.29 → 64.93/day) and the **28-day ladder turned** (69.36 → 68.61) — the first time in this outbreak that both medium smoothers point down together; (b) the smoothed matched-weekday case trace fell 2.8%, so the headline +0.7% is flattered by last week's low Sunday/Saturday endpoints; (c) the 13-step endpoint trend has been 0.97/week for three months and the series keeps returning to it.
3. **The decline decelerates with horizon (0.990 → 0.996).** Reasoning unchanged in form from previous rounds: the shortest-window evidence is split (0.948 two-week blocks vs 1.0066 newest week), the longest-window evidence is mildly positive (4-week blocks 1.0188, 6-week fit 1.0023), and a path that starts near the medium-window reading and reverts toward flat is the natural reconciliation. The deceleration is deliberately gentler than last round's (0.980→0.994) because the path itself starts closer to flat.
4. **I do not impose a turning point.** There is no decreed peak, floor, plateau or end date. The path declines because the fitted trend declines. Equally I do not declare a plateau: the published 90% band at +4 runs **336–612** new cases/week, which spans "renewed decline toward 350/week" and "the October level of ~510 returns and then some".

**Intervention effects.** The repository contains no vaccination-coverage series, no deployment record of any medical countermeasure, no response-capacity indicator and no narrative source. I therefore cannot attribute the plateau, the late-September dip, the October uptick, the late-October death surge, the 11-01 week's broad fall, or this week's flattening to any specific pharmaceutical or non-pharmaceutical intervention, and I neither add a step-change for one nor exclude one within the forecast window. The forecast encodes the observed trajectory empirically through the ratio sequence and attributes it to nothing. This is a limitation of the evidence, stated rather than filled.

### 5.3 Level at the anchor (2026-11-14)

Weekday-balanced windows ending at the anchor, V(11-14) − V(11-14 − k):

| k (days) | window | new cases | per day |
|---|---|---|---|
| 28 | 10-18 → 11-14 | 1921 | 68.607 |
| 21 | 10-25 → 11-14 | 1412 | 67.238 |
| 14 | 11-01 → 11-14 | **909** | **64.929** |
| 7 | 11-08 → 11-14 | **456** | **65.143** |

**λ₀ = 65.5 cases/day = 458.5/week at 2026-11-14.** Construction, the same blend as the last five rounds: 0.5 × 65.1429 + 0.3 × 64.9286 + 0.2 × 67.2381 = 32.5714 + 19.4786 + 13.4476 = **65.4976** → **65.5**. Taken as-is; no discretionary rounding in either direction. Note how little work the blend does this round: it places the level **0.5% above the newest week** (65.14) because the 7- and 14-day readings now almost coincide and only the 21-day pulls up. That coincidence is itself the clearest statement that the series has settled at ~65/day.

### 5.4 Corroborating indicators

**`national_suspected_cases_in_isolation` — a sharp, erratic jump, and the main two-sided signal of the round.** Sun–Sat weekly means: 10-18 … 10-24 = 7254/7 = **1036.3**; 10-25 … 10-31 = 6070/**6** = **1011.7** (10-25 blank); 11-01 … 11-07 = 6089/**6** = **1014.8** (11-02 missing); 11-08 … 11-14 = (966 + 651 + 981 + 1676 + 1538 + 1055 + 1681) = 8548/7 = **1221.1**. That is **+20.3%** on the prior week and the highest weekly mean in the file. The *within*-week dispersion is the more striking change: 651 to 1681, a 2.6× range, against 936–1130 a fortnight ago.

Three readings, which I cannot separate from this repository:
- **(a) Genuine surge in suspected-case detection / isolation capacity.** If active case-finding or triage throughput has scaled up, a larger isolated pool is a *leading* indicator of more confirmations in the next 1–3 weeks. This is an upside risk for cases (and, with lag, deaths).
- **(b) Confirmation backlog.** 1221 isolated suspects per day against a steady ~65 confirmations/day means the confirmed fraction of the isolated pool fell this week. If testing throughput has not kept pace, confirmations may be made up later in a batch — the same mechanism as the 07-22 dump, which remains the only precedent in the file.
- **(c) Reporting artefact.** The 651 → 981 → 1676 → 1538 → 1055 → 1681 pattern (two near-doublings and two near-halvings inside seven days) is not the signature of a physical census of occupied isolation beds changing smoothly; it is more consistent with inconsistent facility coverage between daily returns.

Historically this indicator has been a weak predictor here: it rose from ~900 (early October) to ~1035 (mid-October) while confirmations rose 434 → 477 → 509, but then held flat at ~1012–1015 for three weeks while confirmations fell 509 → 503 → 453 → 456. **I therefore let it widen the right tail (§7.2) rather than lift the median.** Lifting the median on (a) would require me to assume the mechanism; reading (c) is at least as plausible from the numbers alone, and reading (b) resolves into the right tail anyway.

**`national_cumulative_recovered_cases`:** 2670 (10-24) → 2824 (10-31) → 2940 (11-07) → **3083 (11-14)**. Sun–Sat weekly recoveries **154, 116, 143**. Weekly resolved-outcome CFR: 262/416 = 0.630, 220/336 = 0.655, **245/388 = 0.631**.

**Unresolved confirmed pool** (cases − deaths − recovered): 10467 − 5103 − 2824 = **2540** (10-31); 10920 − 5323 − 2940 = **2657** (11-07); 11376 − 5568 − 3083 = **2725** (11-14). Weekly increments **+117, +68**. The pool is still growing but its growth **halved**, because resolved outcomes (245 + 143 = 388) rose faster than new confirmations (456). Last round the +117 was my main evidence of an outcome-reporting lag that would be made up; it has now partly been made up (deaths +11.4% week-on-week), and the remaining +68 is a weaker version of the same signal. This is the main reason the death level comes back up but not all the way to the 35.0/day of the newest week.

**Report revision and parser risk.** `outdated_INSP_reports.csv` records five republications, the latest moved 2026-10-05 — **a fifth clean week with no new republication**. The metadata's conflict register has produced no new entries after 11-06. And, for the first time, a previously parser-only anchor day (11-07) has been checked against upstream and found **unrevised**. All three point the same way: the recent series is more stable than I have been assuming, which is the fourth justification for the narrower widths in §7.2.

### 5.5 Central path for cases — piecewise-exponential integration over an 8-day +1 window

λ₀ = **65.5 cases/day** at 11-14. Weekly ratios **0.990 / 0.992 / 0.994 / 0.996** applied to days 0–8, 8–15, 15–22, 22–29 (the first segment is 8 days long; the *rate* still changes at the weekly pace, so the per-day exponent is a = ln(r)/7 throughout).

g_k = ln r_k: g₁ = **−0.0100503**, g₂ = **−0.0080322**, g₃ = **−0.0060181**, g₄ = **−0.0040080**.
a_k = g_k/7: a₁ = **−0.00143576**, a₂ = **−0.00114746**, a₃ = **−0.00085973**, a₄ = **−0.00057257**.

Segment integral from boundary rate R over length L: `R × (e^(aL) − 1)/a`.

| window | days | length | boundary R | factor (e^(aL) − 1)/a | new cases |
|---|---|---|---|---|---|
| +1 (11-15 → 11-22) | 0–8 | 8 | 65.5000 | 7.954232 | **521.00** |
| +2 (11-23 → 11-29) | 8–15 | 7 | 64.7520 | 6.971960 | **451.45** |
| +3 (11-30 → 12-06) | 15–22 | 7 | 64.2340 | 6.978930 | **448.28** |
| +4 (12-07 → 12-13) | 22–29 | 7 | 63.8486 | 6.986060 | **446.05** |

Boundary rates: R(0) = 65.5000; R(8) = 65.5000 × e^(8a₁) = 65.5000 × 0.98857964 = **64.7520**; R(15) = 64.7520 × 0.992 = **64.2340**; R(22) = 64.2340 × 0.994 = **63.8486**; R(29) = 63.8486 × 0.996 = 63.5932.

Worked check of the +1 factor: 8a₁ = −0.01148608; e^(−0.01148608) = 1 − 0.01148608 + 0.00006597 − 0.00000025 = **0.98857964**; (0.98857964 − 1)/(−0.00143576) = 0.01142036/0.00143576 = **7.954232**. × 65.5 = **521.00** ✔ (= 65.13/day, i.e. 0.6% below λ₀ and 0.0% against the last complete week's 65.14/day).

**Case medians (new): 521 / 451 / 448 / 446.** Total over 29 days = 521.00 + 451.45 + 448.28 + 446.05 = **1866.78** (mean 64.37/day, just below λ₀ = 65.5 and just below the last week's 65.14 — consistent with a gently declining path ✔).
**Case medians (cumulative):** 11376 + 521 = **11897** → 12348 → 12796 → **13242** (= 11376 + 1866 ✔).

Implied weekly rates: +1 is 521.00 × 7/8 = **455.9**/week-equivalent; then 451.5, 448.3, 446.1. Against the last two observed weeks (453, 456), the 14-day mean 454.5, the 21-day mean 470.7 and the 28-day mean 480.3 — **the path starts essentially on the current plateau and drifts 2% below it by +4**. Compare the correction this represents: last round's +1 median implied **462.3** for the seven days that are now observed against 456 realised (+1.4% too high); this round's implied 7-day equivalent is **455.9** against the 456 just observed (−0.02%). The level is now, as far as the data can say, exactly centred; the forecast's content is entirely in the trend and the widths.

**Scenario bracket over the 29-day horizon** (integrals from λ₀ = 65.5/day unless stated):

| scenario | new cases | cumulative at 12-13 |
|---|---|---|
| growth at the 4-week blocks 1.0188/week | ≈ 1976 | ≈ 13352 |
| growth at the 6-week fit 1.0023/week | ≈ 1912 | ≈ 13288 |
| flat at λ₀ = 65.5/day | 1900 | 13276 |
| flat at the last complete week 65.14/day | 1889 | 13265 |
| decline at the 3-week blocks 0.9981/week | ≈ 1893 | ≈ 13269 |
| **published median path (geo. mean 0.9930/week)** | **1867** | **13242** |
| decline at the structural mean 0.9870/week | ≈ 1844 | ≈ 13220 |
| decline at the smoothed momentum 0.9720/week | ≈ 1789 | ≈ 13165 |
| decline at the 13-step trend 0.9730/week | ≈ 1792 | ≈ 13168 |
| decline at the 2-week blocks 0.9478/week | ≈ 1700 | ≈ 13076 |
| last round's path (0.9872/week from 66.8/day) | ≈ 1878 | ≈ 13254 |

The median lands between the structural-mean path (1844) and a flat continuation of the newest week (1889), nearer the latter; the bracket before uncertainty spans roughly 1700–1980.

---

## 6. Deaths — level, growth and CFR reasoning (arithmetic)

**Level at the anchor.** Windows ending 11-14 (all endpoints observed):

| k | new deaths | per day |
|---|---|---|
| 28 | 5568 − 4561 = 1007 | 35.964 |
| 21 | 5568 − 4841 = 727 | 34.619 |
| 14 | 5568 − 5103 = **465** | **33.214** |
| 7 | 5568 − 5323 = **245** | **35.000** |

Cross-check: 465 = 220 + 245 ✔; 727 = 262 + 220 + 245 ✔; 1007 = 280 + 262 + 220 + 245 ✔.

**λ_D = 34.4 deaths/day = 240.8/week**, by the same blend as cases: 0.5 × 35.0000 + 0.3 × 33.2143 + 0.2 × 34.6190 = 17.5000 + 9.9643 + 6.9238 = **34.3881** → **34.4**. This is a **+3.3%** move on last round's 33.3, reversing about a third of last round's −11.4% cut. Internal check: λ_D/λ₀ = 34.4/65.5 = **0.5252**, between the 14-day aggregate ratio (0.5116) and the 28-day (0.5242) and below the 7-day (0.5373) — the right ordering given that the death series bounced harder than cases.

**Death growth.**
- **6-week log-linear regression** on Sun–Sat totals (222, 225, 280, 262, 220, 245): ln = 5.4026774, 5.4161004, 5.6347896, 5.5683445, 5.3936276, 5.5012582; Σ = 32.9167977, mean **5.4861330**. Deviations −0.0834556, −0.0700326, +0.1486566, +0.0822115, −0.0925054, +0.0151252 (Σ ≈ 0 ✔). Σ(t−2.5)·dev = 0.2086390 + 0.1050489 − 0.0743283 + 0.0411058 − 0.1387581 + 0.0378130 = **+0.1795203**; slope = **+0.0102583** → **1.0103**/week (was 1.0254). Residuals −0.0578098, −0.0546451, +0.1537858, +0.0770823, −0.1078929, −0.0105206; Σr² = **0.04767118**; /4 → **sd = 0.1092/week** (was 0.1125). Slope SE = 0.1092/4.18330 = 0.026104, t₄ = 2.776 → ±0.072465 → ratio CI **[0.9397, 1.0862]** — still straddling 1.0.
- **4-week regression** (280, 262, 220, 245): mean 5.5245050; dev +0.1102846, +0.0438395, −0.1308774, −0.0232468; Σ(t−1.5)·dev = −0.1654269 − 0.0219198 − 0.0654387 − 0.0348702 = −0.2876556; /5 → slope **−0.0575311** → **0.9441**/week. Peak-contaminated (base contains the 280 week).
- **3-week regression** (262, 220, 245): mean 5.4877434; Σ(t−1)·dev = −0.0806011 + 0 + 0.0135148 = −0.0670863; /2 → slope **−0.0335432** → **0.9670**/week.
- **Three-week blocks.** 10-04 → 10-24: 4841 − 4114 = **727** (= 222 + 225 + 280 ✔). 10-25 → 11-14: **727** (= 262 + 220 + 245 ✔). Ratio exactly 1.0000 → **1.0000**/week. Two consecutive three-week blocks with identical totals is the cleanest single statement that the death series is currently *flat*.
- **Four-week blocks.** 09-20 → 10-17: 4561 − 3699 = 862 (= 202 + 213 + 222 + 225 ✔). 10-18 → 11-14: 1007. Ratio 1007/862 = 1.168213; ln = 0.1554560; /4 → e^(0.0388640) = **1.0396**/week. Trough-contaminated.
- **Two-week blocks.** 10-18 → 10-31: 5103 − 4561 = 542. 11-01 → 11-14: 465. Ratio 465/542 = 0.857934; ln = −0.1531860; /2 → **0.9263**/week. Level step-down, as for cases.
- **Matched newest window.** 245/220 = **1.1136**. **Smoothed matched-weekday trace:** 236.17/236.67 = **0.9979**.
- **13-step endpoint trend.** (245/365)^(1/13): ln 0.6712329 = −0.3986400; /13 → e^(−0.0306646) = **0.9698**/week.
- **Innovation sd.** The thirteen weekly log changes are −0.140996, −0.164191, −0.018762, +0.127834, −0.292136, −0.103379, +0.053024, +0.041387, +0.013423, +0.218689, −0.066444, −0.174716, **+0.107631**; mean −0.0306643; Σ(d − mean)² = 0.2463932, /12 → **sd = 0.1433/week** (vs 0.1211 for cases; ratio **1.183** — deaths remain the noisier series, and the gap has widened).

Structural mean of the five window-diverse estimates (13-step 0.9698, 4-week blocks 1.0396, 6-week fit 1.0103, 3-week blocks 1.0000, 4-week fit 0.9441) = 4.9638/5 = **0.9928**; sd of the five = **0.0369**. Unlike last round I do **not** discount this mean heavily: only one of the five (4-week blocks) is trough-contaminated and only one (4-week fit) is peak-contaminated, and they sit on opposite sides, so the contaminations roughly cancel.

**Crude cumulative CFR:** 4841/9964 = 0.48585 (10-24) · 5103/10467 = 0.48753 (10-31) · 5323/10920 = 0.48746 (11-07) · **5568/11376 = 0.48945 (11-14)** — a small uptick, consistent with a death week that outran its case week.

**Same-window death:case ratio (Sun–Sat weeks):** 0.5115, 0.4717, 0.5501, 0.5209, 0.4857, **0.5373**. Six-week mean = 3.0772/6 = **0.51287**. Aggregates ending at the anchor: 7-day 245/456 = **0.53728**; 14-day 465/909 = **0.51155**; 21-day 727/1412 = **0.51487**; 28-day 1007/1921 = **0.52421**. The four aggregates now cluster in a narrow 0.512–0.537 band (last round they spanned 0.486–0.520). **Point estimate 0.513, working band [0.47, 0.56].** The drifting ratio is set at **0.513 / 0.511 / 0.509 / 0.507** — anchored on the 6-week mean (0.5129) and between the 14-day (0.5116) and 28-day (0.5242) aggregates, with the same very slight downward drift used in previous rounds. (Last round the placement was 0.498 → 0.492; the realised newest week was 0.5373, so a ~1.5pp raise is warranted. There is no reliable longer trend: the first six weeks of the table average 0.5125 and the last eight average 0.5044, a difference well inside the week-to-week scatter.)

**Lagged (1-week) death:case ratio** — deaths in week t against cases in week t−1: 0.4654, 0.5184, 0.5870, 0.5147, 0.4374, **0.5408** (245/453). Mean of six = 3.0637/6 = **0.51062** → use **0.511**. As before the lagged ratio is noisier than the same-window ratio (range 0.437–0.587 vs 0.472–0.550), confirming that reported deaths in this series behave close to contemporaneously with confirmations. Down-weighted accordingly.

**Resolved-outcome CFR (at the anchor):** 5568/(5568 + 3083) = 5568/8651 = **0.64363**. **Unresolved confirmed pool at 11-14 = 2725 cases**, which at that eventual ratio alone owes **≈ 1754 further deaths** (2725 × 0.64363 = 1753.9). This remains the reason a *collapse* in reported deaths is implausible, and it is why the lower death tail, though wide, does not approach zero.

**Central path — three methods, then a blend.**

- *(A) Same-window ratio, 0.513 → 0.511 → 0.509 → 0.507, applied to the unrounded case medians* (the +1 ratio applies to the 8-day case window, so the windows match): 521.00 × 0.513 = **267.27**; 451.45 × 0.511 = **230.69**; 448.28 × 0.509 = **228.17**; 446.05 × 0.507 = **226.15**. Total **952.28**.
- *(B) Direct death-series extrapolation* from λ_D = 34.4/day at the death ratio path **0.991 / 0.993 / 0.995 / 0.997** (geometric mean e^(−0.0240823/4) = **0.9940**/week). g: −0.0090407, −0.0070246, −0.0050125, −0.0030045; a: −0.00129153, −0.00100351, −0.00071607, −0.00042921. Segment factors 7.958810, 6.975510, 6.982570, 6.989610; boundary rates 34.4000, 34.0464, 33.8081, 33.6391 → **273.78**, **237.49**, **236.07**, **235.12**. Total **982.46**. (This path declines *more slowly* than the case path (0.9940 vs 0.9930), as last round, but the gap is now tiny. It rests on two things: the death structural mean (0.9928) sits above the case structural mean (0.9870), and the unresolved pool is still growing (+68), the residual signature of outcome-reporting lag. The gap is small because the pool's growth halved — last round's stronger lag argument has largely discharged itself.)
- *(C) Lagged ratio 0.511 on the case path shifted back one window.* +1 ← observed cases in the 8 days *before* the window (11-07 … 11-14 = 11376 − 10878 = 498) → 498 × 0.511 = **254.48**. +2 ← forecast +1 cases scaled to 7 days (521.00 × 7/8 = 455.88) → **232.95**. +3 ← case window +2 (451.45) → **230.69**. +4 ← case window +3 (448.28) → **229.07**. Total **947.19**.

The three bracket 947–982. Blend with weights **1 / 1 / 0.5** (A and B are the structurally distinct extremes — "deaths follow cases" vs "deaths follow their own series"; C shares its case input with A and is the noisier alignment):

+1 = (267.27 + 273.78 + 0.5 × 254.48)/2.5 = 668.29/2.5 = **267.32**
+2 = (230.69 + 237.49 + 0.5 × 232.95)/2.5 = 584.655/2.5 = **233.86**
+3 = (228.17 + 236.07 + 0.5 × 230.69)/2.5 = 579.585/2.5 = **231.83**
+4 = (226.15 + 235.12 + 0.5 × 229.07)/2.5 = 575.805/2.5 = **230.32**

**Death medians (new): 267 / 234 / 232 / 230** (total 963). **Cumulative:** 5568 → **5835** → **6069** → **6301** → **6531**.

| horizon | new deaths | days | per day | cum. deaths | implied same-window ratio | implied cum. CFR |
|---|---|---|---|---|---|---|
| +1 | **267** | 8 | 33.4 | 5835 | 267/521 = 0.5125 | 5835/11897 = 0.4904 |
| +2 | **234** | 7 | 33.4 | 6069 | 234/451 = 0.5188 | 6069/12348 = 0.4915 |
| +3 | **232** | 7 | 33.1 | 6301 | 232/448 = 0.5179 | 6301/12796 = 0.4924 |
| +4 | **230** | 7 | 32.9 | 6531 | 230/446 = 0.5157 | 6531/13242 = 0.4932 |

Implied same-window ratios 0.5125–0.5188 sit between the 14-day aggregate (0.5116) and the 28-day (0.5242), essentially on the six-week mean (0.5129), and below the newest week (0.5373). Implied cumulative CFR rises very gently, 0.4904 → 0.4932, from the current 0.48945; it stays far below the 0.6436 resolved-outcome ratio.

**Floor/ceiling sanity:** the +1 median is 33.4/day against 35.00 over the last complete week, 33.21 over 14 days, 34.62 over 21 and 35.96 over 28 — i.e. "the rebound is partly real, partly noise". The 7-day-equivalent is 267.32 × 7/8 = **233.9** against 245 realised, a **−4.5% shrinkage**, almost exactly mirroring last round's +4.4% shrinkage in the opposite direction. **Capacity sanity:** the whole 29-day median death total (963) is well under the ~1754 owed by the unresolved pool alone, so no path here requires newly reported cases to die.

---

## 7. Joint distribution, dependence, and interval construction

### 7.1 The one joint distribution

I model a single predictive distribution over the four increments as **a shared level-and-trend factor plus window-specific noise**, and read off its marginals. Each path draws (i) a level multiplier on λ₀/λ_D, (ii) a weekly-trend multiplier, both applying to *all four* windows, plus (iii) an independent window-specific shock. The dominant uncertainties — where the current rate really is (the weekday-balanced window readings span ln(68.607/64.929) = 0.055 for cases and ln(35.964/33.214) = 0.080 for deaths) and how fast the trend actually runs (clean structural estimates span 0.958–1.019 for cases; the regression CI is [0.9567, 1.0500]) — are by construction common to all four windows. **I assume a correlation of ρ ≈ 0.85 between the log-increments of any two horizons**, unchanged from the last four rounds. High but not 1: the window-specific component remains sizeable (innovation sd 0.121 cases / 0.143 deaths) and is *negatively* autocorrelated at lag 1 (r₁ ≈ −0.13), which argues against ρ = 1.

The practical consequence, stated explicitly because the task requires it: **quantiles do not add.** At +1 the cumulative quantile is exactly anchor + the matching `new` quantile (one increment, monotone mapping). At +2…+4 I take the running sum of each quantile's deviation from the median and shrink it, because a sum of imperfectly-correlated deviations has smaller spread than the arithmetic sum of the individual spreads. With approximately equal per-window spreads and uniform ρ = 0.85, sd(Σ_h)/Σs = √(h + h(h−1)ρ)/h = √1/1 = 1.0000, √3.7/2 = 0.9618, √8.1/3 = 0.9487, √14.2/4 = 0.9421 for h = 1…4. Per-window one-sd spreads are close to equal here (cases 521 × 0.136 = 71, 451 × 0.147 = 66, 448 × 0.163 = 73, 446 × 0.182 = 81; deaths 43, 41, 45, 50), so I use **shrink factors 1.0000 / 0.9618 / 0.9487 / 0.9421**.

Worked example (cases, lo90): per-window deviations from the median are −99, −92, −100, −110; running sums −99, −191, −291, −401; shrunk by 1.0000/0.9618/0.9487/0.9421 → −99, −184, −276, −378; added to the median cumulatives 11897, 12348, 12796, 13242 → **11798, 12164, 12520, 12864**. Every cumulative cell in the CSV is built this way (the +1 cumulative, with shrink 1.0000, is identically anchor + the +1 `new` quantile).

### 7.2 Width calibration

Each `new` increment is distributed about its median as median × exp(±φ(|z|) · σ · |z|), with σ = σ_L below the median and σ_R above. Percentile-to-z: 5th −1.6449, 10th −1.2816, 15th −1.0364, 20th −0.8416, 25th −0.6745, 30th −0.5244, 35th −0.3853, 40th −0.2533, 45th −0.1257, mirrored above.

**The shoulder-fattening factor φ** (retained unchanged — see the diagnostic in §3.5) runs 1.20 at the 45th/55th, 1.19 at 40/60, 1.17 at 35/65, 1.15 at 30/70, 1.13 at 25/75, 1.10 at 20/80, 1.07 at 15/85, 1.04 at 10/90, **1.00 at 5/95**. The effective exponents w = φ·|z| are **0.150840, 0.301427, 0.450801, 0.603060, 0.762185, 0.925760, 1.108948, 1.332864, 1.644900** for the 10%, 20%, …, 90% central intervals.

**Base σ for cases.** Two independent derivations, then a 2:1 blend.

- *Variance decomposition.* Window-specific noise **0.1211** (no length adjustment for the 8-day +1 window: the observed week-to-week variation is a *rate-level* shock, not daily counting noise — daily counts near 65 imply a Poisson relative weekly sd of only 1/√456 = 4.7%, well under the measured 12.1%, so the shock does not average down with window length). λ₀ level uncertainty **0.055**, down from 0.076, because the weekday-balanced window readings now disagree by only ln(68.607/64.929) = **0.0551** (vs 0.0751 last round) and the 7- and 14-day readings essentially coincide. Trend uncertainty **0.032/week** (above the regression slope SE 0.0168 and above the 0.0231 spread of the six structural estimates — I keep it above both because the structural clustering this round is partly luck and the regression CI actually widened) × weeks from anchor to window mid-point (0.571, 1.643, 2.643, 3.643) = 0.0183, 0.0526, 0.0846, 0.1166. Root-sum-square → **0.1343, 0.1430, 0.1576, 0.1768**.
- *Regression prediction sd*, s × √(1 + 1/n + k²/Σ(t−t̄)²) with s = 0.0701, n = 6, Σ(t−t̄)² = 17.5 and k = weeks from the regression centre (week index 2.5) to each window index (6.071, 7.071, 8.071, 9.071) = 3.571, 4.571, 5.571, 6.571: √-factors 1.376719, 1.536428, 1.714688, 1.906301 → **0.0965, 0.1077, 0.1202, 0.1336**.

2:1 blend (decomposition weighted double, because the innovation sd rests on thirteen points while the regression residual sd rests on six): **0.1217, 0.1312, 0.1451, 0.1624**. I publish **cases base σ = 0.136 / 0.147 / 0.163 / 0.182**, i.e. **≈12% above the blend**. Against last round (0.145 / 0.158 / 0.176 / 0.198) that is a **narrowing of 6.2% / 7.0% / 7.4% / 8.1%**, justified by four separable facts:
1. the weekly innovation sd fell 0.1260 → **0.1211** (one more observation, and it was a small one);
2. the level is **much** better identified — the window spread halved, 0.0751 → **0.0551**, with the 7- and 14-day rates within 0.3% of each other;
3. the six structural trend estimates now agree far better — spread 0.0446 → **0.0231**;
4. the **anchor day is curated-corroborated for the first time since 2026-10-27**, the conflict register has been quiet since 11-06, `outdated_INSP_reports.csv` has been unchanged for five weeks, and the one previously-provisional value that could be checked (11-07) came back **unrevised**.
Against that, the shoulder diagnostic (0 of 13 outside the 90% band against an expected 1.3) says the tails have if anything been too fat, which points the same way. I keep the published values a **12% cushion above the blend** — a slightly *larger* proportional cushion than last round's 8–12% — for two standing reasons and one new one: the 8-day +1 window; the 102-day-stale investigation pool with the 07-22 dump as precedent; and, new this round, the **unexplained isolation-occupancy surge** (§5.4), which is a genuine source of near-term uncertainty that none of the four variance inputs captures because it has no historical analogue in this file.

**Base σ for deaths.** Same two derivations with the death numbers. Decomposition: window noise **0.1433**; level uncertainty **0.058** (the 7-, 14-, 21- and 28-day readings now span ln(35.964/33.214) = **0.0795** against 0.144 last round; as in previous rounds I take roughly 0.7× the raw spread, since the four windows overlap heavily, then round up slightly); trend **0.040/week** (regression SE 0.0261, structural spread 0.0369 — a value just above both, scaled down from 0.048 roughly in proportion to the case reduction) × 0.571/1.643/2.643/3.643 = 0.0228, 0.0657, 0.1057, 0.1457 → **0.1563, 0.1680, 0.1873, 0.2124**. Regression prediction sd with s_D = 0.1092 and the same √-factors → **0.1503, 0.1678, 0.1872, 0.2082**. 2:1 blend → **0.1543, 0.1679, 0.1873, 0.2110**. I publish **deaths base σ = 0.160 / 0.174 / 0.194 / 0.218**, i.e. a ≈3.5% cushion over the blend and **≈1.18–1.20× the case values**. The 1.18–1.20 ratio is set to match the measured innovation-sd ratio (0.1433/0.1211 = **1.183**) and is a touch higher than last round's 1.15 because the death innovation sd held steady while the case one fell. The change versus last round is **−4.8% / −4.4% / −4.4% / −4.4%** — a much smaller narrowing than on cases, because the death series' own noise did not fall and its scored outturns continue to swing (11.3rd → 26.7th → 57.5th → ~62.1st across the four most recent scorings).

Right skew is applied as σ_L = 0.945 × base, σ_R = 1.058 × base (σ_R/σ_L = 1.12), unchanged:

| horizon | cases σ_L | cases σ_R | deaths σ_L | deaths σ_R |
|---|---|---|---|---|
| +1 | 0.128520 | 0.143888 | 0.151200 | 0.169280 |
| +2 | 0.138915 | 0.155526 | 0.164430 | 0.184092 |
| +3 | 0.154035 | 0.172454 | 0.183330 | 0.205252 |
| +4 | 0.171990 | 0.192556 | 0.206010 | 0.230644 |

Why these, and why they grow:

1. **The trend direction remains genuinely two-sided, formally as well as substantively.** Both 6-week regression CIs straddle 1.0 (cases [0.9567, 1.0500], deaths [0.9397, 1.0862]), and the structural estimates split by window length: the longest blocks above 1.0 (cases 1.0188; deaths 1.0396, 1.0103, 1.0000) against the short fits and long endpoint trends below (cases 0.9575, 0.9720, 0.9730; deaths 0.9441, 0.9670, 0.9698). The honest state of knowledge is "a plateau that is probably eroding slowly", and the widths encode that.
2. **Both tails are genuinely open.** *Upside:* the isolation-occupancy surge (weekly mean 1015 → 1221, daily peaks 1676/1681) with the confirmed fraction implicitly falling; the 102-day-stale 13,393-case investigation pool with the 07-22 dump as precedent; the 4-week blocks still above 1.0 for both metrics; INSP demonstrably republishes reports (five times, though not for five weeks). *Downside:* the 14-day case ladder has now fallen twice and the 28-day ladder has turned; the smoothed matched-weekday case trace is 0.9720; the 13-step endpoint trends are 0.9730 and 0.9698; the 2-week blocks are 0.9478 and 0.9263. The modest σ_R/σ_L = 1.12 reflects that the batch-confirmation mechanism has no symmetric counterpart, not a directional view.
3. **Growth with horizon is driven by the trend term**, the only component scaling with distance from the anchor. The 90% width of case `new` runs 238 → 224 → 247 → 276 in absolute counts and **0.457 → 0.497 → 0.551 → 0.619** as a fraction of the median — strictly increasing in relative terms; the absolute dip at +2 is purely the 8-day/7-day window-length change at +1.

Worked example (+1 cases, median 521.00, σ_L = 0.128520, σ_R = 0.143888): lo90 = 521.00 × e^(−1.644900 × 0.128520) = 521.00 × e^(−0.2114014) = 521.00 × 0.8094490 = 421.7 → **422**; lo50 = 521.00 × e^(−0.762185 × 0.128520) = 521.00 × e^(−0.0979560) = 521.00 × 0.9066888 = 472.4 → **472**; hi50 = 521.00 × e^(+0.762185 × 0.143888) = 521.00 × e^(0.1096682) = 521.00 × 1.1159077 = 581.4 → **581**; hi90 = 521.00 × e^(1.644900 × 0.143888) = 521.00 × e^(0.2366805) = 521.00 × 1.2670356 = 660.1 → **660**. Every other `new` cell in the CSV is the same operation with that horizon's own median and sds.

### 7.3 Reading the bounds

- **+1 cases lo90 = 422** over 8 days = 52.8/day, 0.81 of the last observed week's rate — below every weekly rate in the file since the 395 dip week. The "the plateau breaks downward and keeps going" corner.
- **+1 cases hi90 = 660** over 8 days = 82.5/day — above every weekly rate in the series except the 08-09 and 09-06 weeks. The backlog-release corner, kept live by the isolation surge and the stale investigation pool.
- **+4 cases lo90 = 336/week = 48.0/day**, −26% on the anchor rate: a sustained ≈0.93/week decline for four straight weeks — slightly faster than the 2-week-block reading (0.948) and much faster than anything in the smoothed traces.
- **+4 cases hi90 = 612/week = 87.4/day**, +34% on the anchor rate: the plateau is a pause and the series resumes the October climb, plus a batch of delayed confirmations from the enlarged isolated pool.
- **+1 deaths lo90 = 208** over 8 days = 26.0/day — below every 7-day death rate observed since early July. Kept non-trivially above zero by the ~1754 deaths owed by the unresolved pool.
- **+1 deaths hi90 = 353** over 8 days = 44.1/day, +26% on the current 35.0/day — the "late-October surge resumes" corner, which the death 4-week blocks (1.0396/week) make available.
- **A full continuation of this week's death rebound** (245 × 1.114 ≈ 273 for 7 days, ≈ 312 for 8) sits between hi50 (304) and hi60 (313) at +1 — i.e. the forecast assigns roughly a **1-in-5** chance to the rebound simply continuing at its observed rate for another week. Symmetrically, last round the equivalent "continuation of the drop" scenario sat near lo80–lo90 (about 1-in-11). The asymmetry is deliberate: a continuation *up* is cheaper to believe than a continuation *down*, because the unresolved pool guarantees a floor of pending deaths but nothing guarantees a ceiling.
- **CFR coherence at +4:** hi90 deaths 6879 / hi90 cases 13792 = 0.4988; median 6531/13242 = 0.4932; lo90 6303/12864 = 0.4900. All near the ~0.51 incremental ratio applied to a lower cumulative base, and far below the 0.6436 resolved ceiling. Upper-tail capacity: the +4 hi90 death increment is 6879 − 5568 = **1311**, against ~1754 owed by the unresolved pool alone — feasible.

### 7.4 Published widths (for audit)

- cases new — 90%: 238, 224, 247, 276 · 50%: 109, 102, 112, 126
- cases cumulative — 90%: 238, 445, 673, 928 · 50%: 109, 203, 307, 423
- deaths new — 90%: 145, 139, 154, 173 · 50%: 66, 63, 69, 78
- deaths cumulative — 90%: 145, 274, 416, 576 · 50%: 66, 124, 188, 260

Cumulative widths are strictly increasing with horizon for both metrics. The `new` widths dip at +2 in absolute terms only because +1 covers 8 days and +2 covers 7; as a fraction of the median they increase monotonically (cases 0.457, 0.497, 0.551, 0.619; deaths 0.543, 0.594, 0.664, 0.752).

Comparison with last round, like for like at +4: the cases `new` 90% width moves 300 → **276** in absolute counts and, as a fraction of the median, **0.676 → 0.619**. Deaths: 175 → **173** absolute, **0.785 → 0.752** relative. Both narrow in the terms that matter for calibration, by less than one-tenth.

---

## 8. Key assumptions and limitations

1. **The central case path is a very mild decline from a plateau: weekly ratios 0.990 / 0.992 / 0.994 / 0.996, geometric mean 0.9930/week** — up from last round's 0.9872. The evidence: Sun–Sat weekly case totals 651, 569, 527, 563, 596, 472, 395, 477, 434, 477, 509, 503, 453, **456**; a 13-step endpoint trend of 0.9730/week; a 6-week log-linear fit of **1.0023** with 95% CI [0.9567, 1.0500]; a 4-week fit of 0.9575 and a 3-week fit of 0.9521 (both peak-contaminated); 3-week blocks 0.9981; 4-week blocks 1.0188 (trough-contaminated); a smoothed matched-weekday move of 0.9720; a six-estimate structural mean of **0.9870**; and a newest matched-window ratio of **1.0066**. The published path sits roughly half-way between the structural mean and flat.
2. **λ₀ = 65.5 cases/day and λ_D = 34.4 deaths/day at 2026-11-14**, each constructed as 0.5 × (last complete Sun–Sat week) + 0.3 × (14-day) + 0.2 × (21-day): cases 0.5 × 65.1429 + 0.3 × 64.9286 + 0.2 × 67.2381 = 65.4976; deaths 0.5 × 35.0000 + 0.3 × 33.2143 + 0.2 × 34.6190 = 34.3881. Both taken as-is. Internal check: λ_D/λ₀ = 0.5252, between the 14-day aggregate ratio (0.5116) and the 28-day (0.5242).
3. **Scoring and what changed.** The 2026-11-03 round's +1 target is now final at **24.5th** (cases) and **11.3rd** (deaths); the 2026-10-27 round's +2 at **29.5th** and **26.7th**; the 2026-10-20 round's +3 at **47.9th** and **57.5th**; the 2026-11-10 round is provisionally at **≈46.7th** and **≈62.1st** on 7 of its 8 days. **What changed:** λ₀ −1.9%; λ_D +3.3%; the case ratio path raised from 0.9872 to 0.9930; the same-window death:case ratio raised ~1.5pp to 0.513→0.507; widths narrowed 6–8% (cases) and ~4.5% (deaths). A method retirement: the **Saturday low-weekday hedge** is dropped, since the newest Saturday increment (+60 cases) is at the weekly mean. The **pro-rata provisional scoring method was validated** this round — its 22.5/11.8 provisionals for the 11-03 round came in at 24.5/11.3.
4. **The anti-whipsaw rule is retained, and this round it bites in the upward direction.** The weekly log-innovations have lag-1 autocorrelation **r₁ ≈ −0.13** for cases (thirteen observations). I therefore do not extrapolate the newest week in either direction: the central case ratio sits well *below* the newest matched window (1.0066) and above the structural mean (0.9870); the central death level sits *below* the newest week's 35.0/day. The rule rests on thirteen data points and could itself be noise; it is used only to shrink, never to impose oscillation. Over the last two rounds it has now been tested in both directions and was roughly right both times.
5. **The most contestable judgement in this round is reading the +0.7% case week as a plateau rather than a bottom.** The two possible mistakes are nearly symmetric. If the series has actually bottomed and resumes October-style growth (~1.02/week), the +4 median is ~11% low, around hi30–hi40. If the two flat weeks are a pause in a decline that resumes at the smoothed-momentum rate (0.972/week), the +4 median is ~11% high, around lo30–lo40. **I resolve it at a shallow decline, roughly half the structural-mean decline**, and the width is set so that both of those scenarios sit inside the central 70% band. The secondary contestable call is **not** lifting the median for the isolation surge (§5.4); I resolve that into the right tail instead, because I cannot tell from this repository whether the surge is case-finding, backlog, or reporting noise.
6. **The death level comes back up but not to the newest week.** The last complete week ran 35.00/day, the 14-day 33.21, the 21-day 34.62, the 28-day 35.96; the median path runs 33.4 → 32.9/day. Three things hold it below 35.0: the smoothed matched-weekday death trace is flat at 0.9979, so the +11.4% headline is flattered by last week's low Saturday (+21) and Sunday (+23); the two consecutive three-week blocks are **identical** (727 and 727), the cleanest available statement that the death series is level; and the unresolved pool's growth halved (+117 → +68), so last round's outcome-lag argument has largely discharged. Against that, the 4-week blocks read 1.0396/week, so the upper tail stays wide.
7. **Deaths use a blend of three methods, not a single CFR:** (A) same-window ratio 0.513 → 0.507 on the case medians → 952.3; (B) direct death-series extrapolation at 0.991/0.993/0.995/0.997 from 34.4/day → 982.5; (C) the 1-week-lagged ratio 0.511 on the case path shifted back one window → 947.2. Weighted 1/1/0.5 → **267 / 234 / 232 / 230**. The three-method bracket (947–982) is tight.
8. **Weekly deaths are not capped by weekly new cases:** **2725 confirmed cases were unresolved at 11-14, owing ≈ 1754 further deaths** at the observed 0.64363 resolved-outcome ratio — well above the 963 the whole 29-day median path requires, and above even the +4 hi90 increment of 1311.
9. **No backlog dump explains anything in the window.** The largest single observed day in the last 14 is +83 cases (11-11) and +46 deaths (11-10); the 11-03 figures (+136 / +72) are unsplit **two-day** blocks spanning the missing 11-02 row, not single-day spikes. The 07-22 event remains the only dump in the file.
10. **Data-quality status, re-read this round rather than carried forward.** (a) The **anchor day 11-14 is curated-corroborated** (GitHub `latest_date 2026-11-14`, values 11376 / 5568 / 3083 / 1681 matching the combined CSV exactly); the `insp_fallback` entry for 11-14 (SitRep N°184) has an **empty `values` object** and contributed nothing to the confirmed series. (b) **2026-11-07 was not revised** — last round's parser-sourced patch (10920 / 5323 / 2940 / 1010) survives upstream catch-up unchanged. (c) The **2026-11-02 gap persists**; the 11-03 increments remain unsplit two-day blocks, the week's endpoints (10-31, 11-07) are both observed so weekly totals are unaffected, and the only cost is one missing trailing-7 reading (ending 11-09), dropped symmetrically from both sides of the matched-weekday comparison. (d) **No new parser conflicts after 11-06**; `outdated_INSP_reports.csv` unchanged for a fifth week.
11. **The isolation-occupancy surge is recorded, not interpreted.** `national_suspected_cases_in_isolation` jumped to a weekly mean of 1221.1 (from 1014.8) with a within-week range of 651–1681. I can offer three readings (case-finding scale-up; confirmation backlog; reporting artefact) and **cannot distinguish them from this repository**. Consequently it enters only as added right-tail width and added overall cushion (§7.2), never as a median driver. The historical record in this file is that this indicator has led confirmations weakly at best.
12. **Intervention effects can be neither credited nor excluded from this repository.** There is no vaccination-coverage series, no deployment record of any medical countermeasure, no response-capacity indicator and no narrative source. The forecast encodes the observed trajectory empirically and attributes it to nothing. In particular **I do not claim that the plateau reflects any intervention taking effect**, nor that it does not. Where the data were too thin for a defensible statement I have said so rather than filled the gap: (a) the cause of the plateau, the October rise, or the late-September dip; (b) whether the isolation surge is detection, backlog or artefact; (c) anything about suspected cases or the investigation pool after 2026-08-04; (d) whether the 11-01 week's low Sunday/Saturday endpoints are a stable reporting pattern or chance — I use only weekday-balanced windows so that nothing downstream depends on it.
13. **Dependence between horizons is assumed high (ρ ≈ 0.85), not perfect.** Cumulative quantiles are built as anchor + shrunk running sums of the per-window deviations (§7.1), which is why the +4 cumulative 90% interval for cases (928 wide) is narrower than the arithmetic sum of the four `new` 90% intervals (985) but far wider than a single window's.
14. **The +1 window is 8 days (2026-11-15 … 2026-11-22)**, because the anchor is a Saturday and the horizons are Sundays; +2/+3/+4 are clean 7-day weeks. The 8 days are handled inside the piecewise-exponential integration (§5.5), not by pro-rating a weekly figure, and the `new` width at +1 is correspondingly larger in absolute terms than at +2 while being smaller as a fraction of the median. Note that 2026-11-15 — last round's +1 horizon — falls *inside* this round's bridging window and is still unobserved.
15. **This forecasts reported *counts* only** — not curve-shape change, not spillover to other countries, not under-ascertainment. Reported confirmed cases are a lower bound on true infections, and nothing here should be read as an estimate of incidence or as a statement that the outbreak has peaked or plateaued in transmission terms.

---

## 9. Self-check

- Ordering `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` holds in all 16 rows; all values are non-negative integers. ✔
- `new` covers the **8-day** bridging interval at +1 (2026-11-15 … 2026-11-22, `days_from_anchor` = 8) and clean **7-day** weeks at +2/+3/+4 (11-23…11-29, 11-30…12-06, 12-07…12-13); `days_from_anchor` = 8 / 15 / 22 / 29 by day-of-year subtraction from doy 318. ✔
- **+1 cumulative = anchor + +1 new at every one of the 19 quantiles.** Cases: 11376 + (422, 439, 452, 463, 472, 482, 492, 501, 511, 521, 532, 544, 556, 568, 581, 595, 611, 631, 660) = (11798, 11815, 11828, 11839, 11848, 11858, 11868, 11877, 11887, 11897, 11908, 11920, 11932, 11944, 11957, 11971, 11987, 12007, 12036) ✔. Deaths: 5568 + (208, 219, 226, 232, 238, 244, 250, 255, 261, 267, 274, 281, 289, 296, 304, 313, 323, 335, 353) = (5776, 5787, 5794, 5800, 5806, 5812, 5818, 5823, 5829, 5835, 5842, 5849, 5857, 5864, 5872, 5881, 5891, 5903, 5921) ✔
- Cumulative quantiles ≥ anchor everywhere: the minimum case cumulative is 11798 > 11376; the minimum death cumulative is 5776 > 5568. ✔
- Cumulative quantiles non-decreasing across horizons at every one of the 19 levels — verified column by column, e.g. cases lo90 11798 → 12164 → 12520 → 12864; cases median 11897 → 12348 → 12796 → 13242; cases hi90 12036 → 12609 → 13193 → 13792; deaths lo90 5776 → 5958 → 6134 → 6303; deaths median 5835 → 6069 → 6301 → 6531; deaths hi90 5921 → 6232 → 6550 → 6879. ✔
- Cumulative medians = anchor + running sum of `new` medians: cases 11376 + 521 + 451 + 448 + 446 = **13242** ✔; deaths 5568 + 267 + 234 + 232 + 230 = **6531** ✔
- 16 data rows (1 country × 2 metrics × 2 types × 4 horizons) + header; header matches the specified 19-quantile schema exactly. ✔
- Horizon dates are the four Sundays 2026-11-22 / 11-29 / 12-06 / 12-13, all strictly after forecast_date 2026-11-17, weekday verified by day-of-year arithmetic anchored on doy 209 = Tuesday. ✔
- Every current-outbreak figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/outdated_INSP_reports.csv`, or the prior forecast files `forecasts/numbers/2026-11-10.csv`, `forecasts/numbers/2026-11-03.csv`, `forecasts/numbers/2026-10-27.csv`, `forecasts/numbers/2026-10-20.csv`, `reasoning/2026-11-10_numbers-forecast.md`. No figure comes from memory, analogy or any out-of-repo source. ✔
- All arithmetic above was done by hand; no script was written or executed. ✔
