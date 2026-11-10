# Numbers forecast — 2026 Bundibugyo Ebola outbreak, DR Congo (reported confirmed counts)

**forecast_date:** 2026-11-10 (Tuesday; from the pipeline runtime contract — no clock available)
**Information cutoff:** 2026-11-10T00:00:00Z
**Output CSV:** `forecasts/numbers/2026-11-10.csv` (16 rows, DRC only, 19-quantile schema). No prior `2026-11-10*.csv` existed, so no `_v2` suffix.
**Prior rounds (in-repo; no `prior_forecasts/` mount this run):** `forecasts/numbers/2026-11-03.csv` + `reasoning/2026-11-03_numbers-forecast.md`; `forecasts/numbers/2026-10-27.csv` (its +1 target is now **fully** observed); `forecasts/numbers/2026-10-20.csv` (+1 and +2 fully observed). All scored in §3, used as priors, not copied.

**Headline: the plateau broke downward. The Sun–Sat week 2026-11-01 → 2026-11-07 came in at 453 confirmed cases and 220 confirmed deaths, against 503 and 262 the week before — ratios 0.901 and 0.840 — and the 14-day case-rate ladder fell for the first time in six readings (72.29 → 68.29/day).** The file now runs to **2026-11-07 (a Saturday)**, so the Sun–Sat alignment and the **8-day +1 bridging window** both carry over; `days_from_anchor` = 8 / 15 / 22 / 29. Complete Sun–Sat confirmed-case weeks now read **651 · 569 · 527 · 563 · 596 · 472 · 395 · 477 · 434 · 477 · 509 · 503 · 453**; deaths **365 · 317 · 269 · 264 · 300 · 224 · 202 · 213 · 222 · 225 · 280 · 262 · 220**. **The changes this round are large and all in the same direction: λ₀ 71.8 → 66.8 cases/day; λ_D 37.6 → 33.3 deaths/day; the case weekly-ratio path moves from a 1.0052 geometric mean to 0.9872; the same-window death:case ratio drops from ~0.517 to ~0.495; and widths are *widened* 4–9% on cases and 10–14% on deaths after three rounds of trimming.** The direction is forced by the scoring in §3: the 2026-11-03 round is running at roughly the **22nd percentile on cases and the 10th–12th on deaths** against the seven days already observed — the first clearly low-side round since the September whipsaw.

**Data-quality status re-read from the metadata this round (not carried forward):** the **2026-10-30 deaths cell is now populated at 5058** — the metadata's `github_parser_conflicts` entry for 2026-10-30 records github **5058** vs parser **5372**, `resolution: github_retained`, so the impossible 5372 was rejected upstream and the curated value is now in the series. Last round's hedge about that blank is **retired**. A **new interior gap** replaces it: the series has **no row at all for 2026-11-02** (it jumps 2026-11-01 → 2026-11-03).

---

## 1. Sources actually read (this run)

| File | What I used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative **confirmed** cases & deaths, daily, through **2026-11-07** (last row, line 170); also `national_cumulative_recovered_cases` and `national_suspected_cases_in_isolation` |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance; anchor corroboration; curated-vs-parser status of recent days; the **resolved 10-30 deaths conflict (github 5058 retained over parser 5372)**; the new 11-06 conflict; staleness of the suspected-case columns |
| `data/processed/outdated_INSP_reports.csv` | 5 rows, latest moved **2026-10-05** (SitRep N°140 for 10-01 superseded by N°141). **Unchanged for a fourth week** — no new republication. No numbers taken from it |
| `forecasts/numbers/2026-11-03.csv`, `reasoning/2026-11-03_numbers-forecast.md` | Prior forecast + method; scored in §3 (its +1 is 7/8 observed) |
| `forecasts/numbers/2026-10-27.csv` | Its +1 target (2026-11-01) is now **fully** observed; scored cleanly in §3 |
| `forecasts/numbers/2026-10-20.csv` | Its +1 (2026-10-25) and +2 (2026-11-01) targets are now **fully** observed; scored in §3 |

I did **not** take any figure this round from `data/processed/README_bdbv2026_mobility_data.md` (established in prior rounds to contain no case, death or intervention figures; its coverage ends 2025-12-22, before this outbreak). The task forecasts DRC only; other countries enter only through the separate spillover forecast.

There are still **no qualitative/narrative sources in this repository** — no WHO bulletins, no situation-report text, no vaccination-coverage or response-capacity series. Every number below is arithmetic on `DRC_numerical_data_daily.csv`. The sole authority is INSP (the DRC national public-health institute), so there is no inter-organisation disagreement to reconcile; the within-INSP curated-vs-parser conflicts recorded in the metadata are already applied in the combined CSV.

**Basis:** reported **confirmed** cases and **confirmed** deaths (`national_cumulative_confirmed_cases` / `national_cumulative_confirmed_deaths`). Suspected cases and suspected deaths are **not** included in any forecast figure.

### 1.1 Data-quality notes taken from the files themselves (re-read this round)

1. **Curated-vs-parser split.** The metadata records the curated GitHub CSVs at `latest_date: 2026-11-06` with `latest_value` **10878 / 5302 / 2919 / 1016** (cases / deaths / recovered / isolation); all four match the combined CSV's 2026-11-06 row (line 169) exactly. The series is therefore curated-corroborated through **11-06**. Only the **anchor day 11-07** comes from the INSP SitRep parser (`insp_fallback`, SitRep **N°177**, `post_url` `insp.cd/sitrep-n177-mve-bdbv-07-11-2026/`, pdf filename `..._final_corrige.pdf`), values cases 10920 / deaths 5323 / recovered 2940 / isolation 1010 — identical to the combined CSV's last row.
2. **The 2026-10-30 deaths blank is resolved.** The `github_parser_conflicts` register now carries a 2026-10-30 entry: `national_cumulative_confirmed_deaths` github **5058** vs parser **5372**, `resolution: github_retained`. 5058 is internally coherent (+32 from 10-29's 5026, +45 to 10-31's 5103) and the impossible 5372 is used nowhere. **I therefore retire last round's hedge and can now compute the 10-30 trailing-7 death figure (255), which I could not last round.**
3. **A new interior gap: there is no 2026-11-02 row at all.** The series runs 11-01 → 11-03. The 11-03 increment is therefore a **two-day block** (+136 cases, +72 deaths, i.e. 68.0 and 36.0/day). The gap is strictly *interior* to the Sun–Sat week 11-01 → 11-07, whose endpoints (10-31 and 11-07) are both observed, so **the weekly totals are unaffected and nothing is interpolated**. The two-day block is never split.
4. **A new, minor parser conflict at 2026-11-06:** cases github **10878** vs parser 10879; recovered github **2919** vs parser 2935; github retained in both cases. Sub-unit on cases; the recovered discrepancy (16) is used only in the corroborating-indicator section, never in a forecast figure.
5. **No interpolation anywhere.** Every rate below is a gap-immune difference between two *observed* cumulative endpoints. The old interior gaps (10-07, 10-08, both metrics) and the new 11-02 gap all fall strictly *inside* the windows I use, never on an endpoint.
6. **No backlog dump in the window.** The 07-22 event (+369 cases / +236 deaths in one day) remains the only such episode in the file. The largest single day in the last 14 is **+81 cases (10-28)**, or +136 if the two-day 11-03 block is (wrongly) read as one day. The largest single death day in the last 14 is **+45 (10-31)**, or +72 for the two-day block.
7. **The anchor is again a Saturday**, so the Sun–Sat weekly alignment continues to end exactly on the anchor, and the **+1 window is again 8 days**.
8. **A weekday pattern is now visible and worth recording.** Saturday increments in the last four weeks: +40 (10-17), +88 (10-24), +53 (10-31), **+42 (11-07)** — mean 55.75, the lowest weekday mean in the window. Sundays: +88, +97, +96, +65 — the highest. **The low +42 on the anchor day is therefore not evidence of truncation**; it is the weekday the anchor happens to fall on. Because complete Sun–Sat weeks are weekday-balanced, the weekly totals used for level and trend are unaffected; only the raw last-day increment would be misleading, and it is used nowhere.
9. **Stale columns, recorded not used.** `national_cumulative_suspected_cases` last value 270 at **2026-08-04**; `national_cumulative_suspected_deaths` 91 at **2026-07-11**; `national_suspected_cases_under_investigation` 13393 at **2026-08-04** — now **95 days stale**. These enter the right tail as a qualitative batch-confirmation risk only (§7.3), never the median.

---

## 2. Frame

**Country.** DRC only (`country = DRC`).

**Weekday verification.** 2026 is not a leap year. Cumulative day-of-year offsets: Jan 31, Feb 59, Mar 90, Apr 120, May 151, Jun 181, Jul 212, Aug 243, Sep 273, Oct 304, Nov 334. So Oct d → doy 273 + d; Nov d → doy 304 + d; Dec d → doy 334 + d. The independent weekday fix carried forward from the Uganda metadata string "Tuesday, 28 July 2026" → **doy 209 is a Tuesday**. Everything follows by doy subtraction mod 7:

- 2026-11-07 → doy 311; 311 − 209 = 102; 102 mod 7 = 4 → Tue + 4 = **Saturday** (anchor).
- 2026-11-10 → doy 314; 105 mod 7 = 0 → **Tuesday** ✔ (matches the runtime contract).
- 2026-11-15 → doy 319; 110 mod 7 = 5 → **Sunday** ✔
- 2026-11-22 → doy 326; 117 mod 7 = 5 → **Sunday** ✔
- 2026-11-29 → doy 333; 124 mod 7 = 5 → **Sunday** ✔
- 2026-12-06 → doy 340; 131 mod 7 = 5 → **Sunday** ✔

The four Sundays strictly after forecast_date are therefore **2026-11-15, 11-22, 11-29, 12-06** — matching the runtime contract. (2026-11-08 is a Sunday but is *before* forecast_date, so it is not a horizon; it is also not in the data.)

**Anchor (+0).**

| anchor_date | cum. confirmed cases | cum. confirmed deaths | source |
|---|---|---|---|
| **2026-11-07** (Sat) | **10920** | **5323** | `DRC_numerical_data_daily.csv` last row (line 170); corroborated by `DRC_numerical_data_daily_metadata.json` → `insp_fallback` for 2026-11-07 (SitRep N°177), `values` = cases 10920, deaths 5323, recovered 2940, isolation 1010 |

Both metrics are reported on the same latest date, so a single `anchor_date` serves both; 2026-11-07 is the latest date on or before the 2026-11-10T00:00:00Z cutoff on which **either** metric is reported.

**`days_from_anchor`** (doy subtraction from 311): 319 − 311 = **8**; 326 − 311 = **15**; 333 − 311 = **22**; 340 − 311 = **29**.

So the **+1 `new` figure covers an 8-day bridging interval (2026-11-08 … 2026-11-15)**; +2/+3/+4 are clean 7-day weeks. The 8 days are handled inside the piecewise-exponential integration (§5.5), not by pro-rating a weekly figure.

---

## 3. Scoring the prior forecasts — the level was too high, on both metrics

### 3.1 The 2026-10-20 forecast's +1 and +2 targets are now fully observed

- **+1, window 10-19 … 10-25 (7 d):** cases 10060 − 9552 = **508**; deaths 4887 − 4602 = **285**. Scored last round as **≈60.7th** (cases) and **≈88.2nd** (deaths) — unchanged, re-verified.
- **+2, window 10-26 … 11-01 (7 d):** cases 10532 − 10060 = **472**; deaths 5126 − 4887 = **239**.

Published 2026-10-20 `+2` rows (`forecasts/numbers/2026-10-20.csv` lines 3 and 11):

| metric | lo20 | lo10 | median | hi10 | hi20 | hi30 | observed | percentile |
|---|---|---|---|---|---|---|---|---|
| cases new | 448 | 460 | **473** | 488 | 503 | 519 | **472** | **≈49.6th** |
| deaths new | 209 | 215 | **221** | 228 | 235 | 242 | **239** | **≈62.9th** |

Arithmetic: 472 lies between lo10 = 460 (45th pct) and the median 473 (50th): 45 + 5 × (472 − 460)/(473 − 460) = 45 + 5 × 0.9231 = **49.6**. 239 lies between hi20 = 235 (60th) and hi30 = 242 (65th): 60 + 5 × (239 − 235)/(242 − 235) = 60 + 5 × 0.5714 = **62.9**.

### 3.2 The 2026-10-27 forecast's +1 target (2026-11-01) is now fully observed

Window 10-25 … 11-01, 8 days.
- **Observed cases:** 10532 − 9964 = **568**.
- **Observed deaths:** 5126 − 4841 = **285**.

Published 2026-10-27 `+1` rows (lines 2 and 10):

| metric | lo90 | lo20 | lo10 | median | hi10 | hi90 | observed | percentile |
|---|---|---|---|---|---|---|---|---|
| cases new | 452 | 547 | 559 | **571** | 585 | 742 | **568** | **≈48.8th** |
| deaths new | 226 | 278 | **285** | **292** | 299 | 389 | **285** | **45.0th** |

Arithmetic: 568 lies between lo10 = 559 (45th) and the median 571 (50th): 45 + 5 × (568 − 559)/(571 − 559) = 45 + 5 × 0.75 = **48.8**. 285 equals lo10 exactly → **45.0**.
Cumulative cross-check: cases cum 10532 sits between lo10 = 10523 and the median 10535 → 48.8 ✔; deaths cum 5126 = lo10 exactly → 45.0 ✔.

**Lesson, recorded.** Last round I scored this same target *provisionally* at ≈51st–59th (cases) and ≈55th–59th (deaths) using two methods, one of which imputed the missing Sunday 11-01 at +93 cases / +44 deaths from recent Sundays. The actual 11-01 was **+65 cases / +23 deaths**. The imputation overshot by 43% and 91%, and dragged the provisional score up by ~8 percentile points on cases and ~12 on deaths. **The Sunday-imputation method is retired**; from this round I report the pro-rata scaling method only, and treat any partial score as a *provisional point estimate with wide error*, not a bound in either direction.

### 3.3 The 2026-11-03 forecast's +1 target (2026-11-15 ... no: 2026-11-08) is 7 of 8 days observed

The prior +1 window was 11-01 … 11-08 (8 days). The series stops at 11-07, so **7 of 8 days are observed**.

- **Observed cases 11-01 … 11-07 (7 d):** 10920 − 10467 = **453** (64.71/day).
- **Observed deaths 11-01 … 11-07 (7 d):** 5323 − 5103 = **220** (31.43/day).
- Prior +1 medians (8 d): cases **579**, deaths **301**. Pro-rata 7/8: cases **506.63**, deaths **263.38**.

*Pro-rata scaling of the prior distribution.* Case ratio 453/506.63 = 0.894143; ln = **−0.111890**. The prior's +1 case **σ_L** = 0.132300 (below-median branch), so w = −0.111890/0.132300 = **−0.845725**. The published effective-exponent grid puts w = 0.762185 at the 25th percentile and 0.925760 at the 20th: 25 − 5 × (0.845725 − 0.762185)/(0.925760 − 0.762185) = 25 − 5 × 0.51073 = **≈22.5th percentile** (provisional, 7 of 8 days).

Death ratio 220/263.38 = 0.835295; ln = **−0.179970**. Prior +1 death σ_L = 0.143640 → w = −1.252928, between 1.108948 (15th) and 1.332864 (10th): 15 − 5 × (1.252928 − 1.108948)/(1.332864 − 1.108948) = 15 − 5 × 0.64301 = **≈11.8th percentile** (provisional).

**Fourteen rounds running, every scored outturn has fallen inside the 90% band** — but this is the closest a death reading has come to the lower shoulder.

### 3.4 Diagnosis

**Case percentile history** (+1 target of each round, finals): ~87 (08-11), ~20 (08-18), ~12 (08-25), ~84 (09-01), ~61 (09-08), ~6 (09-15), ~11 (09-22), ~82 (09-29), ~65 (10-06), ~68 (10-13), ~60.7 (10-20), **~48.8 (10-27, now final)**; plus ~22.5 provisional (11-03). Mean of the twelve finals = (87+20+12+84+61+6+11+82+65+68+60.7+48.8)/12 = 605.5/12 = **50.5** — still unbiased.

**Interval-shape diagnostic.** Of the twelve final case outturns, **5 fell inside the central 50% band** against an expected 6.0 (last round: 4 of 11 against 5.5 — improved), and **0 fell outside the 90% band** against an expected 1.2. Both deviations remain within one binomial sd (sd of Binomial(12,0.5) = 1.73; of Binomial(12,0.1) = 1.04). **I leave φ unchanged** rather than tune on noise.

**Death percentile history (recent finals):** ~88.2 (10-20), **45.0 (10-27)**, with ~11.8 provisional (11-03). That is a swing of 76 percentile points across three consecutive rounds. **The death series is the noisier of the two and is currently swinging hard; that is the single clearest justification for the width increase below.**

Four readings, each acted on:

1. **The case level was too high and must come down.** λ₀ was 71.8/day; the realised 7-day rate is **64.71/day** — a log error of ln(64.71/71.8) = **−0.1039**, the largest level miss since the September whipsaw and far outside the +0.0120 / +0.0004 of the previous two rounds. The blend is unchanged in form; its inputs have moved.
2. **The death level was too high by more.** λ_D was 37.6/day; the realised 7-day rate is **31.43/day** — a log error of ln(31.43/37.6) = **−0.1793**. The late-October surge that forced the λ_D 32.0 → 37.7 correction two rounds ago has now unwound completely and then some.
3. **The trend call was wrong in sign, and for the first time the medium-window evidence agrees.** The published path had geometric mean 1.0052/week; the realised matched-window ratio is **0.9006** (cases) and **0.8397** (deaths). More importantly the *smoothed* level fell too: the trailing-7 case mean over matched weekdays went 513.67 → **463.83** (−9.7%), and the **14-day rate ladder fell for the first time in six readings** (62.29 → 65.07 → 65.07 → 70.43 → 72.29 → **68.29**/day). Last round I wrote that the monotone 14-day ladder was "the single strongest piece of evidence that the October rise is real"; that evidence has now reversed, and I follow it.
4. **The anti-whipsaw rule now cuts the other way, and I apply it symmetrically.** Three rounds running I shaded *below* up-pointing estimates and was proved roughly right each time. This round the newest readings point sharply *down* (0.90 cases, 0.84 deaths) and the medium-window estimates still point mildly up (3-week blocks 1.0182, 4-week blocks 1.0223 — both with the 395/434 trough weeks in the base). The same rule that stopped me chasing 1.05 now stops me chasing 0.90. **I settle at a geometric mean of 0.9872/week for cases.**

**What I changed as a result.**

1. **λ₀ 71.8 → 66.8 cases/day (−7.0%)**, same 0.5/0.3/0.2 blend of the 7-/14-/21-day weekday-balanced rates.
2. **λ_D 37.6 → 33.3 deaths/day (−11.4%)**, same blend.
3. **Case weekly-ratio path 1.015/1.008/1.002/0.996 → 0.980/0.985/0.990/0.994** (geometric mean 1.0052 → **0.9872**).
4. **Same-window death:case ratio path 0.520→0.514 replaced by 0.498 → 0.492**, anchored between the 7-day aggregate (0.4857) and the 14-/28-day (0.5042, 0.5082).
5. **Death ratio path for method B 1.005/1.000/0.995/0.990 → 0.985/0.990/0.992/0.994** — "the surge has unwound; the level eases gently from here", deliberately a shallower decline than the case path (§6).
6. **Widths *widened*** after three rounds of trimming: cases base σ 0.140/0.150/0.164/0.182 → **0.145/0.158/0.176/0.198** (+3.6% to +8.8%); deaths 0.152/0.164/0.180/0.200 → **0.168/0.182/0.203/0.228** (+10.5% to +14.0%).
7. **The Sunday-imputation scoring method is retired** (§3.2); provisional scores are reported from pro-rata scaling only.
8. **Retained judgements.** The 07-22 dump stays in the anchor and out of every forward rate; all rate statistics use gap-immune cumulative differences; the between-horizon shrink construction (ρ ≈ 0.85) is retained; the anti-whipsaw rule is retained and applied symmetrically; φ is retained unchanged; the 0.945/1.058 skew is retained; **no turning point is imposed** — the path declines because the fitted trend declines, not because a peak was decreed.

---

## 4. The data window used

**Daily flow, 10-25 → 11-07** (curated GitHub through 11-06; parser for 11-07):

| date | wkday | cases | Δ | deaths | Δ | recovered | isolation |
|---|---|---|---|---|---|---|---|
| 10-25 | Sun | 10060 | — | 4887 | — | 2684 | — |
| 10-26 | Mon | 10141 | +81 | 4928 | +41 | 2708 | 999 |
| 10-27 | Tue | 10193 | +52 | 4960 | +32 | 2749 | 936 |
| 10-28 | Wed | 10274 | +81 | 4992 | +32 | 2766 | 1052 |
| 10-29 | Thu | 10351 | +77 | 5026 | +34 | 2788 | 1101 |
| 10-30 | Fri | 10414 | +63 | **5058** | **+32** | 2803 | 1002 |
| 10-31 | Sat | 10467 | +53 | 5103 | +45 | 2824 | 980 |
| 11-01 | Sun | 10532 | +65 | 5126 | +23 | 2834 | 961 |
| 11-02 | Mon | *(no row)* | — | *(no row)* | — | — | — |
| 11-03 | Tue | 10668 | +136 (2 d) | 5198 | +72 (2 d) | 2881 | 1056 |
| 11-04 | Wed | 10741 | +73 | 5230 | +32 | 2888 | 1026 |
| 11-05 | Thu | 10803 | +62 | 5267 | +37 | 2912 | 1020 |
| 11-06 | Fri | 10878 | +75 | 5302 | +35 | 2919 | 1016 |
| **11-07** | **Sat** | **10920** | **+42** | **5323** | **+21** | **2940** | **1010** |

Increment check (cases, 11-01 … 11-07): 65 + 136 + 73 + 62 + 75 + 42 = **453** = 10920 − 10467 ✔. Deaths: 23 + 72 + 32 + 37 + 35 + 21 = **220** = 5323 − 5103 ✔ (the +136/+72 are the unsplit 11-02/11-03 two-day blocks).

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
| **11-01 → 11-07** | **453** | **0.901** | **220** | **0.840** | **0.4857** |

Arithmetic (cases): 453 = 10920 − 10467; 503 = 10467 − 9964; 509 = 9964 − 9455; 477 = 9455 − 8978; 434 = 8978 − 8544; 477 = 8544 − 8067; 395 = 8067 − 7672; 472 = 7672 − 7200; 596 = 7200 − 6604; 563 = 6604 − 6041; 527 = 6041 − 5514; 569 = 5514 − 4945; 651 = 4945 − 4294.
(Deaths): 220 = 5323 − 5103; 262 = 5103 − 4841; 280 = 4841 − 4561; 225 = 4561 − 4336; 222 = 4336 − 4114; 213 = 4114 − 3901; 202 = 3901 − 3699; 224 = 3699 − 3475; 300 = 3475 − 3175; 264 = 3175 − 2911; 269 = 2911 − 2642; 317 = 2642 − 2325; 365 = 2325 − 1960.

Over the thirteen weeks the net is 651 → 453: ln(453/651) = ln 0.6958525 = −0.3626680; /12 = −0.0302223 → e^ = **0.9702/week**. **The newest weekly total sits almost exactly on that 13-week trend line** — 651 × 0.9702¹² = 453 by construction — which is the cleanest single statement of what happened: the October bump was a deviation above the long-run path, and the series has returned to it.

**Trailing-7-day totals**, V(d) − V(d−7), at every date with both endpoints observed, 11-01 → 11-07:

| ending | 11-01 | 11-02 | 11-03 | 11-04 | 11-05 | 11-06 | 11-07 |
|---|---|---|---|---|---|---|---|
| cases | 472 | *(gap)* | 475 | 467 | 452 | 464 | **453** |
| deaths | 239 | *(gap)* | 238 | 238 | 241 | 244 | **220** |

Cases: 10532 − 10060 = 472; 10668 − 10193 = 475; 10741 − 10274 = 467; 10803 − 10351 = 452; 10878 − 10414 = 464; 10920 − 10467 = 453.
Deaths: 5126 − 4887 = 239; 5198 − 4960 = 238; 5230 − 4992 = 238; 5267 − 5026 = 241; 5302 − 5058 = 244; 5323 − 5103 = 220.

**The matched-weekday comparison with the prior week** (excluding the Monday that is missing this week, and its counterpart 10-26):
- Cases this week (Sun, Tue, Wed, Thu, Fri, Sat): 472 + 475 + 467 + 452 + 464 + 453 = 2783, mean **463.83**. Prior week same six: 508 + 489 + 509 + 535 + 538 + 503 = 3082, mean **513.67**. Smoothed ratio **0.9030**.
- Deaths this week: 239 + 238 + 238 + 241 + 244 + 220 = 1420, mean **236.67**. Prior week same six (now including the restored 10-30 = 5058 − 4803 = 255): 285 + 273 + 265 + 269 + 255 + 262 = 1609, mean **268.17**. Smoothed ratio **0.8826**.

**Both traces now tell the same story, which they did not last round.** Cases are down ~10% on both the headline and the smoothed reading; deaths down ~12–16%. When the headline week and the smoothed trace agree, the signal is much harder to dismiss as a single noisy week — and that is the main reason the central path moves below 1.0 rather than staying flat.

---

## 5. Cases — level and growth, with arithmetic

### 5.1 Matched-window week-on-week ratios (momentum)

7-day windows against the identically-aligned window one week earlier:

| ending | B = V(d) − V(d−7) | A = V(d−7) − V(d−14) | B/A |
|---|---|---|---|
| 10-31 | 503 | 509 | 0.9882 |
| 11-04 | 10741 − 10274 = 467 | 10274 − 9765 = 509 | 0.9175 |
| 11-07 | 10920 − 10467 = 453 | 10467 − 9964 = 503 | **0.9006** |

14-day matched: 10-11 → 10-24 = 9964 − 8978 = 986; 10-25 → 11-07 = 10920 − 9964 = 956. Ratio 956/986 = 0.969574 → per week √0.969574: ln = −0.030897, /2 = −0.015449 → **0.9847**. Unlike the last three rounds, the short and medium momentum readings now point the *same* way (0.90, 0.918, 0.985) rather than in two directions.

### 5.2 Longer windows, regressions, and the noise structure

All blocks are gap-immune cumulative differences ending at the anchor unless stated. Only multiples of 7 days are weekday-balanced, so those are the ones used for level and trend.

- **Rate levels ending at the anchor.** 7-day 453/7 = **64.71**/day; 14-day 956/14 = **68.29**; 21-day (10920 − 9455 = 1465)/21 = **69.76**; 28-day (10920 − 8978 = 1942)/28 = **69.36**. Spread ln(69.76/64.71) = **0.0751**, up from 0.0512 — the level is *less* well identified than last round, because the newest week has pulled away from the longer windows.
- **The 14-day rate ladder:** ending 10-03 **62.29**, 10-10 **65.07**, 10-17 **65.07**, 10-24 **70.43**, 10-31 **72.29**, **11-07 68.29**. Arithmetic: (10920 − 9964)/14 = 956/14 = 68.286. **This is the first decline in six readings, −5.5% on the previous.** It is the mirror image of last round's key evidence and is given the same weight.
- **28-day rate ladder:** ending 10-17 1783/28 = **63.68**; 10-24 1897/28 = **67.75**; 10-31 1923/28 = **68.68**; 11-07 **1942/28 = 69.36**. Still rising but only **+1.0%**, and flattening (prior steps +6.4%, +1.4%, +1.0%). The longest smoother has not yet turned; the medium one has.
- **Three-week blocks.** 09-27 → 10-17 (21 d): 9455 − 8067 = 1388. 10-18 → 11-07 (21 d): 1465. Ratio 1465/1388 = 1.055476; ln = 0.053991; /3 → e^(0.017997) = **1.0182**/week. *Trough-contaminated*: the base contains the 395 week.
- **Four-week blocks.** 09-13 → 10-10 (28 d): 8978 − 7200 = 1778. 10-11 → 11-07 (28 d): 1942. Ratio 1942/1778 = 1.092238; ln = 0.088221; /4 → e^(0.022055) = **1.0223**/week. *Trough-contaminated*: the base contains 395 and 434.
- **Two-week blocks** **0.9847** (§5.1).
- **6-week log-linear regression** on Sun–Sat weekly totals (477, 434, 477, 509, 503, 453), t = 0…5. ln = 6.1675165, 6.0730445, 6.1675165, 6.2324479, 6.2205902, 6.1158921; Σ = 36.9770077, mean = **6.1628346**; Σ(t−2.5)² = 17.5. Deviations +0.0046819, −0.0897901, +0.0046819, +0.0696133, +0.0577556, −0.0469425 (Σ ≈ 0 ✔). Σ(t−2.5)·dev = −0.0117048 + 0.1346852 − 0.0023410 + 0.0348067 + 0.0866334 − 0.1173563 = **+0.1247232**; slope = 0.1247232/17.5 = **+0.0071270** → weekly ratio e^0.007127 = **1.0072** (was 1.0437 last round).
- **Regression residual sd.** Residuals +0.0224995, −0.0790995, +0.0082454, +0.0660498, +0.0470650, −0.0647601 (Σ ≈ 0 ✔); Σr² = **0.01760251**; /4 = 0.00440063 → **sd = 0.0663/week** (up from 0.0611). Slope SE = 0.0663/√17.5 = 0.0663/4.18330 = 0.015849; t₄ = 2.776 → ±0.044 → slope CI [−0.0369, +0.0511] → **weekly-ratio 95% CI [0.9638, 1.0524]**. **This CI now straddles 1.0**, where last round's excluded it: the formal evidence for growth has evaporated.
- **4-week regression** (477, 509, 503, 453): ln mean 6.1841117; dev −0.0165952, +0.0483362, +0.0364785, −0.0682196; Σ(t−1.5)·dev = 0.0248928 − 0.0241681 + 0.0182393 − 0.1023294 = −0.0833654; /5 → slope **−0.0166731** → **0.9835**/week.
- **3-week regression** (509, 503, 453): mean 6.1896434; Σ(t−1)·dev = −0.0428045 + 0 − 0.0737513 = −0.1165558; /2 → slope **−0.0582779** → **0.9434**/week.
- **Smoothed trailing-7 week-on-week** (§4): 513.67 → 463.83 = **0.9030**/week.
- **13-week endpoint trend.** (453/651)^(1/12) = **0.9702**/week.

**Noise structure.** The twelve week-to-week log changes of the Sun–Sat case series are −0.134630, −0.076680, +0.066079, +0.056960, −0.233262, −0.178093, +0.188631, −0.094472, +0.094472, +0.064932, −0.011858, **−0.104694**. Mean = −0.362614/12 = **−0.0302178** (= the 0.9702/week trend ✔). Deviations give Σd² = **0.174738**, /11 → **innovation sd = 0.1260 per week** (was 0.1302). Lag-1 autocovariance = −0.0211/11 = −0.0019178, so **r₁ = −0.0019178/0.0158853 = −0.121** (was −0.123). Mean reversion persists, essentially unchanged — which is exactly why I do not extrapolate the 0.9006 week at face value.

**Synthesis — six structurally distinct, window-diverse estimates:** 13-week endpoint trend **0.9702**, 4-week blocks **1.0223**, 3-week blocks **1.0182**, 6-week fit **1.0072**, 4-week fit **0.9835**, smoothed trailing-7 momentum **0.9030**. Simple mean = 5.9044/6 = **0.9841**; sd of the six = **0.0446** (was 0.0329 — the estimates now disagree more). The 3-week fit (0.9434), the 2-week blocks (0.9847) and the newest matched window (0.9006) sit inside or below and are used as references.

**Central call: weekly ratios 0.980 / 0.985 / 0.990 / 0.994**, geometric mean = e^((−0.0202027 − 0.0151136 − 0.0100503 − 0.0060181)/4) = e^(−0.0513847/4) = e^(−0.0128462) = **0.9872/week**. Four judgement calls, each named:

1. **The central ratio sits just above the structural mean (0.9841) and far above the newest readings (0.90).** The anti-whipsaw rule, applied symmetrically: with r₁ = −0.12 a single down-week is as likely to be followed by a partial rebound as by continuation. Historically this series has bounced after every big drop (395 → 477; 434 → 477). I therefore take roughly one-quarter of the observed −10% move into the forward path rather than all of it.
2. **But the ratio is clearly below 1.0, unlike last round.** Three separable pieces of evidence force it: (a) the **14-day ladder turned** (72.29 → 68.29/day) after five monotone rises; (b) the smoothed matched-weekday trace fell 9.7%, so the drop is not a single-day artefact; (c) the **regression CI now straddles 1.0** ([0.9638, 1.0524]) where last round it excluded it. Two of the six structural estimates still exceed 1.0 (3- and 4-week blocks), but **both have the 395/434 trough weeks in their base period** and therefore measure a level restoration that has already happened, not an ongoing process — the same dip-contamination argument I used last round, now pointing the other way.
3. **The decline decelerates with horizon (0.980 → 0.994).** Reasoning: the most recent, shortest-window evidence is the most negative (0.90–0.94) and the longest-window evidence is the least (28-day ladder still +1.0%, 4-week blocks 1.022). A path that starts near the medium-window reading and reverts toward flat is the natural reconciliation, and it matches the shape I have used in both directions in previous rounds.
4. **I do not impose a turning point.** There is no decreed peak, floor, plateau or end date. The path declines because the fitted trend declines. Equally I do not declare the epidemic to be in sustained decline on the strength of one week: the published 90% band at +4 runs 327–627 new cases/week, which spans both "steady fall" and "the October level returns".

**Intervention effects.** The repository contains no vaccination-coverage series, no deployment record of any medical countermeasure, no response-capacity indicator and no narrative source. I therefore cannot attribute the plateau, the late-September dip, the October uptick, the late-October death surge, or this week's broad fall in both metrics to any specific pharmaceutical or non-pharmaceutical intervention, and I neither add a step-change for one nor exclude one within the forecast window. The forecast encodes the observed trajectory empirically through the ratio sequence and attributes it to nothing. This is a limitation of the evidence, stated rather than filled.

### 5.3 Level at the anchor (2026-11-07)

Weekday-balanced windows ending at the anchor, V(11-07) − V(11-07 − k):

| k (days) | window | new cases | per day |
|---|---|---|---|
| 28 | 10-11 → 11-07 | 1942 | 69.36 |
| 21 | 10-18 → 11-07 | 1465 | 69.76 |
| 14 | 10-25 → 11-07 | **956** | **68.29** |
| 7 | 11-01 → 11-07 | **453** | **64.71** |

**λ₀ = 66.8 cases/day = 467.6/week at 2026-11-07.** Construction, the same blend as the last four rounds: 0.5 × 64.7143 + 0.3 × 68.2857 + 0.2 × 69.7619 = 32.3571 + 20.4857 + 13.9524 = **66.7952** → **66.8**. Taken as-is; no discretionary rounding in either direction. Note what the blend does here: it places the level **3.2% above the newest week** (64.71), which is the formal expression of the anti-whipsaw shrinkage. Unbalanced windows ending at the anchor, as a sanity check: 10-day (10920 − 10351)/10 = 56.90; 11-day (10920 − 10274)/11 = 58.73; 13-day (10920 − 10060)/13 = 66.15. The 10-/11-day readings sit well below λ₀ **because they end on the low-Saturday weekday pattern without balancing it** (§1.1 note 8); the balanced 13-day reading is within 1% of λ₀. I use only balanced windows.

### 5.4 Corroborating indicators

**`national_suspected_cases_in_isolation` — flat at a near-record level, and this is the main counter-signal.** Sun–Sat weekly means: 10-18 … 10-24 = 7254/7 = **1036.3**; 10-25 … 10-31 = 6070/**6** = **1011.7** (10-25 blank); 11-01 … 11-07 = (961 + 1056 + 1026 + 1020 + 1016 + 1010) = 6089/**6** = **1014.8** (11-02 missing). So occupancy went 1036 → 1012 → **1015**: essentially unchanged, and still the second-highest level in the file. **Confirmations fell ~10% while isolation occupancy did not fall at all.** That is either a genuine drop in the confirmed fraction of a steady suspected-case flow, or a confirmation/reporting lag that will be made up later. I cannot separate those two from this repository, and the inability to separate them is a substantial part of why I widened the intervals rather than simply lowering the median to the newest week.

**`national_cumulative_recovered_cases`:** 2530 (10-17) → 2670 (10-24) → 2824 (10-31) → 2940 (11-07). Sun–Sat weekly recoveries **140, 154, 116**. Weekly resolved-outcome CFR: 280/420 = 0.667, 262/416 = 0.630, **220/336 = 0.655**.

**Unresolved confirmed pool** (cases − deaths − recovered): 9964 − 4841 − 2670 = **2453** (10-24); 10467 − 5103 − 2824 = **2540** (10-31); 10920 − 5323 − 2940 = **2657** (11-07). Weekly increments **+87, +117**. The pool is not only still growing, it grew **faster** this week — because resolved outcomes (336) fell more than new confirmations (453). **That is the signature of an outcome-reporting lag**, and it is the main reason I hold the death level above the newest week (§6) rather than extrapolating the 0.84 drop.

**Report revision and parser risk.** `outdated_INSP_reports.csv` records five republications, the latest moved 2026-10-05 — **a fourth clean week with no new republication**. Against that, the metadata's conflict register keeps producing parser mis-reads (10-30 deaths 5372, 10-27 isolation 36, 11-06 recovered 2935), all resolved in favour of the curated GitHub values; and the anchor day 11-07 is again parser-only, with no curated corroboration.

### 5.5 Central path for cases — piecewise-exponential integration over an 8-day +1 window

λ₀ = **66.8 cases/day** at 11-07. Weekly ratios **0.980 / 0.985 / 0.990 / 0.994** applied to days 0–8, 8–15, 15–22, 22–29 (the first segment is 8 days long; the *rate* still changes at the weekly pace, so the per-day exponent is a = ln(r)/7 throughout).

g_k = ln r_k: g₁ = **−0.0202027**, g₂ = **−0.0151136**, g₃ = **−0.0100503**, g₄ = **−0.0060181**.
a_k = g_k/7: a₁ = **−0.00288610**, a₂ = **−0.00215909**, a₃ = **−0.00143576**, a₄ = **−0.00085973**.

Segment integral from boundary rate R over length L: `R × (e^(aL) − 1)/a`.

| window | days | length | boundary R | factor (e^(aL) − 1)/a | new cases |
|---|---|---|---|---|---|
| +1 (11-08 → 11-15) | 0–8 | 8 | 66.8000 | 7.908662 | **528.30** |
| +2 (11-16 → 11-22) | 8–15 | 7 | 65.2753 | 6.947373 | **453.49** |
| +3 (11-23 → 11-29) | 15–22 | 7 | 64.2962 | 6.965240 | **447.84** |
| +4 (11-30 → 12-06) | 22–29 | 7 | 63.6532 | 6.978930 | **444.23** |

Boundary rates: R(0) = 66.8000; R(8) = 66.8000 × e^(8a₁) = 66.8000 × 0.9771757 = 65.2753; R(15) = 65.2753 × 0.985 = 64.2962; R(22) = 64.2962 × 0.990 = 63.6532; R(29) = 63.6532 × 0.994 = 63.2713.

Worked check of the +1 factor: 8a₁ = −0.02308880; e^(−0.0230888) = 1 − 0.0230888 + 0.00026655 − 0.00000205 = **0.9771757**; (0.9771757 − 1)/(−0.00288610) = 0.0228243/0.00288610 = **7.908662**. × 66.8 = **528.30** ✔ (= 66.04/day, i.e. 1.1% below λ₀ and 2.1% above the last complete week's 64.71/day).

**Case medians (new): 528 / 453 / 448 / 444.** Total over 29 days = 528.30 + 453.49 + 447.84 + 444.23 = **1873.86** (mean 64.62/day, just below λ₀ = 66.8 and just below the last week's 64.71 — consistent with a gently declining path ✔).
**Case medians (cumulative):** 10920 + 528 = **11448** → 11901 → 12349 → **12793** (= 10920 + 1873 ✔).

Implied weekly rates: +1 is 528.30 × 7/8 = **462.3**/week-equivalent; then 453.5, 447.8, 444.2. Against the last observed week 453, the 14-day mean 478, the 21-day mean 488.3 and the 28-day mean 485.5 — **the path starts 2.0% above the newest week and ends 1.9% below it**. Compare the correction this represents: last round's +1 median implied **506.6** for the same seven days against 453 realised (+11.8% too high); this round's implied 7-day equivalent is **462.3** against 453 (+2.0%). The level overshoot has been cut by a factor of six while still respecting the mean-reversion shrinkage.

**Scenario bracket over the 29-day horizon** (integrals from λ₀ = 66.8/day unless stated):

| scenario | new cases | cumulative at 12-06 |
|---|---|---|
| growth at the 4-week blocks 1.0223/week | ≈ 2029 | ≈ 12949 |
| growth at the 3-week blocks 1.0182/week | ≈ 2017 | ≈ 12937 |
| growth at the 6-week fit 1.0072/week | ≈ 1954 | ≈ 12874 |
| flat at λ₀ = 66.8/day | 1937 | 12857 |
| **published median path (geo. mean 0.9872/week)** | **1874** | **12793** |
| decline at the structural mean 0.9841/week | 1874 | 12794 |
| flat at the last complete week 64.71/day | 1877 | 12797 |
| decline at the 13-week trend 0.9702/week | ≈ 1821 | ≈ 12741 |
| decline at the smoothed momentum 0.9030/week | ≈ 1580 | ≈ 12500 |
| last round's path (1.0052/week from 71.8/day) | ≈ 2124 | ≈ 13044 |

The median lands essentially **on** the structural-mean path (1874 vs 1874) and within 0.2% of a flat continuation of the newest week (1877) — two independent constructions agreeing is a useful check. The bracket before uncertainty spans roughly 1580–2030.

---

## 6. Deaths — level, growth and CFR reasoning (arithmetic)

**Level at the anchor.** Windows ending 11-07 (all endpoints observed):

| k | new deaths | per day |
|---|---|---|
| 28 | 5323 − 4336 = 987 | 35.25 |
| 21 | 5323 − 4561 = 762 | 36.29 |
| 14 | 5323 − 4841 = **482** | **34.43** |
| 7 | 5323 − 5103 = **220** | **31.43** |

**λ_D = 33.3 deaths/day = 233.1/week**, by the same blend as cases: 0.5 × 31.4286 + 0.3 × 34.4286 + 0.2 × 36.2857 = 15.7143 + 10.3286 + 7.2571 = **33.3000** → **33.3**. This is a **−11.4%** move on last round's 37.6. Internal check: λ_D/λ₀ = 33.3/66.8 = **0.4985**, between the 7-day aggregate ratio (0.4857) and the 14-day (0.5042) — the right ordering given that both series fell and deaths fell further.

**Death growth.**
- **6-week log-linear regression** on Sun–Sat totals (213, 222, 225, 280, 262, 220): ln = 5.3612922, 5.4026774, 5.4161004, 5.6347896, 5.5683445, 5.3936276; Σ = 32.7768317, mean **5.4628053**. Deviations −0.1015131, −0.0601279, −0.0467049, +0.1719843, +0.1055392, −0.0691777 (Σ ≈ 0 ✔). Σ(t−2.5)·dev = 0.2537828 + 0.0901919 + 0.0233525 + 0.0859922 + 0.1583088 − 0.1729443 = **+0.4386839**; slope = **+0.0250677** → **1.0254**/week (was 1.0629). Residuals −0.0388440, −0.0225264, −0.0341711, +0.1594505, +0.0679377, −0.1318468; Σr² = **0.05060753**; /4 → **sd = 0.1125/week** (was 0.0600 — nearly doubled, because the 280 and 220 weeks are large opposite-signed outliers). Slope SE = 0.026894, t₄ = 2.776 → ±0.074658 → ratio CI **[0.9516, 1.1049]** — now straddling 1.0.
- **4-week regression** (225, 280, 262, 220): mean 5.5032155; Σ(t−1.5)·dev = 0.1306727 − 0.0657871 + 0.0325645 − 0.1643819 = −0.0669318; /5 → slope **−0.0133864** → **0.9867**/week.
- **3-week regression** (280, 262, 220): mean 5.5322539; Σ(t−1)·dev = −0.1025357 + 0 − 0.1386263 = −0.2411620; /2 → slope **−0.1205810** → **0.8864**/week — lower reference.
- **Three-week blocks.** 09-27 → 10-17: 4561 − 3901 = 660. 10-18 → 11-07: 762. Ratio 762/660 = 1.154545; ln = 0.143704; /3 → e^(0.047901) = **1.0491**/week. Trough-contaminated (base contains 202, 213).
- **Four-week blocks.** 09-13 → 10-10: 4336 − 3475 = 861. 10-11 → 11-07: 987. Ratio 987/861 = 1.146341; ln = 0.136576; /4 → e^(0.034144) = **1.0347**/week. Trough-contaminated.
- **Two-week blocks.** 10-11 → 10-24: 4841 − 4336 = 505. 10-25 → 11-07: 482. Ratio 0.954455; ln = −0.046623; /2 → **0.9770**/week.
- **Matched newest window.** 220/262 = **0.8397**. **Smoothed matched-weekday trace:** 236.67/268.17 = **0.8826**.
- **13-week endpoint trend.** (220/365)^(1/12): ln 0.6027397 = −0.5062693; /12 → e^(−0.0421891) = **0.9587**/week.
- **Innovation sd.** The twelve weekly log changes are −0.140996, −0.164191, −0.018762, +0.127834, −0.292136, −0.103379, +0.053024, +0.041387, +0.013423, +0.218689, −0.066444, **−0.174716**; mean −0.0421889; Σd² = 0.225675, /11 → **sd = 0.1432/week** (vs 0.1260 for cases; ratio **1.137** — deaths remain the noisier series).

Structural mean of the five window-diverse estimates (13-week 0.9587, 4-week blocks 1.0347, 6-week fit 1.0254, 3-week blocks 1.0491, 4-week fit 0.9867) = 5.0546/5 = **1.0109**; sd of the five = **0.0372**. **I discount this mean heavily**: three of the five have the 202/213 trough weeks in the base period, and the two cleanest medium-window readings (4-week fit 0.9867, 2-week blocks 0.9770) sit just below 1.0, while every newest-window reading is 0.84–0.89.

**Crude cumulative CFR:** 4841/9964 = 0.48585 (10-24) · 5103/10467 = 0.48753 (10-31) · **5323/10920 = 0.48746 (11-07)** — the run of upticks has stopped.

**Same-window death:case ratio (Sun–Sat weeks):** 0.4465, 0.5115, 0.4717, 0.5501, 0.5209, **0.4857**. Six-week mean = 2.9864/6 = **0.49773**. Aggregates ending at the anchor: 7-day 220/453 = **0.48565**; 14-day 482/956 = **0.50418**; 21-day 762/1465 = **0.52014**; 28-day 987/1942 = **0.50824**. **Point estimate 0.495, working band [0.45, 0.55].** The drifting ratio is set at **0.498 / 0.496 / 0.494 / 0.492** — anchored between the 7-day (0.486) and the 14-/28-day (0.504, 0.508), with a very slight downward drift carrying the same shape as previous rounds. (Last round the placement was 0.520 → 0.514; the realised newest week was 0.4857, so a ~2pp cut is warranted.)

**Lagged (1-week) death:case ratio** — deaths in week t against cases in week t−1: 0.5392, 0.4654, 0.5184, 0.5870, 0.5147, **0.4374**. Mean of six = 3.0621/6 = **0.51035** → use **0.510**. As before the lagged ratio is noisier than the same-window ratio (range 0.437–0.587 vs 0.447–0.550), confirming that reported deaths in this series behave close to contemporaneously with confirmations. Down-weighted accordingly.

**Resolved-outcome CFR (at the anchor):** 5323/(5323 + 2940) = 5323/8263 = **0.64420**. **Unresolved confirmed pool at 11-07 = 2657 cases**, which at that eventual ratio alone owes **≈ 1712 further deaths** (2657 × 0.64420 = 1711.6). This is why a *collapse* in reported deaths is less plausible than a collapse in reported cases, and why the median does not follow the 0.84 week down.

**Central path — three methods, then a blend.**

- *(A) Same-window ratio, 0.498 → 0.496 → 0.494 → 0.492, applied to the unrounded case medians* (the +1 ratio applies to the 8-day case window, so the windows match): 528.30 × 0.498 = **263.09**; 453.49 × 0.496 = **224.93**; 447.84 × 0.494 = **221.23**; 444.23 × 0.492 = **218.56**. Total **927.81**.
- *(B) Direct death-series extrapolation* from λ_D = 33.3/day at the death ratio path **0.985 / 0.990 / 0.992 / 0.994** (geometric mean e^(−0.0392142/4) = **0.9902**/week). g: −0.0151136, −0.0100503, −0.0080322, −0.0060181; a: −0.00215909, −0.00143576, −0.00114746, −0.00085973. Segment factors 7.930377, 6.965240, 6.971040, 6.978930; boundary rates 33.3000, 32.7297, 32.4024, 32.1432 → **264.08**, **227.97**, **225.88**, **224.33**. Total **942.26**. (This path declines *more slowly* than the case path (0.9902 vs 0.9872) even though the realised death week fell further. That is deliberate and rests on two things: the unresolved pool grew **+117** this week, its fastest recent rate, which is the signature of outcome-reporting lag; and the 21-day death aggregate rate (36.29/day) sits 15% above the newest week, so the mean-reversion pull is stronger on deaths than on cases.)
- *(C) Lagged ratio 0.510 on the case path shifted back one window.* +1 ← observed cases in the 8 days *before* the window (10-31 … 11-07 = 10920 − 10414 = 506) → 506 × 0.510 = **258.06**. +2 ← forecast +1 cases scaled to 7 days (528.30 × 7/8 = 462.26) → **235.75**. +3 ← case window +2 (453.49) → **231.28**. +4 ← case window +3 (447.84) → **228.40**. Total **953.49**.

The three bracket 928–953. Blend with weights **1 / 1 / 0.5** (A and B are the structurally distinct extremes — "deaths follow cases" vs "deaths follow their own series"; C shares its case input with A and is the noisier alignment):

+1 = (263.09 + 264.08 + 0.5 × 258.06)/2.5 = 656.20/2.5 = **262.48**
+2 = (224.93 + 227.97 + 0.5 × 235.75)/2.5 = 570.775/2.5 = **228.31**
+3 = (221.23 + 225.88 + 0.5 × 231.28)/2.5 = 562.75/2.5 = **225.10**
+4 = (218.56 + 224.33 + 0.5 × 228.40)/2.5 = 557.09/2.5 = **222.84**

**Death medians (new): 262 / 228 / 225 / 223** (total 938). **Cumulative:** 5323 → **5585** → **5813** → **6038** → **6261**.

| horizon | new deaths | days | per day | cum. deaths | implied same-window ratio | implied cum. CFR |
|---|---|---|---|---|---|---|
| +1 | **262** | 8 | 32.8 | 5585 | 262/528 = 0.4962 | 5585/11448 = 0.4879 |
| +2 | **228** | 7 | 32.6 | 5813 | 228/453 = 0.5033 | 5813/11901 = 0.4884 |
| +3 | **225** | 7 | 32.1 | 6038 | 225/448 = 0.5022 | 6038/12349 = 0.4890 |
| +4 | **223** | 7 | 31.9 | 6261 | 223/444 = 0.5023 | 6261/12793 = 0.4894 |

Implied same-window ratios 0.496–0.503 sit between the 7-day aggregate (0.4857) and the 14-/28-day (0.5042, 0.5082), and essentially on the six-week mean (0.4977). Implied cumulative CFR rises very gently, 0.4875 → 0.4894, from the current 0.48746; it stays far below the 0.6442 resolved-outcome ratio.

**Floor sanity:** the +1 median is 32.8/day against 31.43 over the last complete week, 34.43 over 14 days, 36.29 over 21 and 35.25 over 28 — i.e. "the fall is real but partly rebounds". The 7-day-equivalent is 262.48 × 7/8 = **229.7** against 220 realised, a +4.4% shrinkage, down from last round's +19.7% overshoot. **Capacity sanity:** the whole 29-day median death total (938) is well under the ~1712 owed by the unresolved pool alone, so no path here requires newly reported cases to die.

---

## 7. Joint distribution, dependence, and interval construction

### 7.1 The one joint distribution

I model a single predictive distribution over the four increments as **a shared level-and-trend factor plus window-specific noise**, and read off its marginals. Each path draws (i) a level multiplier on λ₀/λ_D, (ii) a weekly-trend multiplier, both applying to *all four* windows, plus (iii) an independent window-specific shock. The dominant uncertainties — where the current rate really is (the weekday-balanced window readings span ln(69.76/64.71) = 0.075 for cases and ln(36.29/31.43) = 0.144 for deaths) and how fast the trend actually runs (clean structural estimates span 0.903–1.022 for cases; the regression CI is [0.9638, 1.0524]) — are by construction common to all four windows. **I assume a correlation of ρ ≈ 0.85 between the log-increments of any two horizons**, unchanged from the last three rounds. High but not 1: the window-specific component remains sizeable (innovation sd 0.126 cases / 0.143 deaths) and is *negatively* autocorrelated at lag 1 (r₁ = −0.12), which argues against ρ = 1.

The practical consequence, stated explicitly because the task requires it: **quantiles do not add.** At +1 the cumulative quantile is exactly anchor + the matching `new` quantile (one increment, monotone mapping). At +2…+4 I take the running sum of each quantile's deviation from the median and shrink it, because a sum of imperfectly-correlated deviations has smaller spread than the arithmetic sum of the individual spreads. With approximately equal per-window spreads and uniform ρ = 0.85, sd(Σ_h)/Σs = √(h + h(h−1)ρ)/h = √1/1 = 1.0000, √3.7/2 = 0.9618, √8.1/3 = 0.9487, √14.2/4 = 0.9421 for h = 1…4. Per-window one-sd spreads are close to equal here (cases 528 × 0.145 = 77, 453 × 0.158 = 72, 448 × 0.176 = 79, 444 × 0.198 = 88; deaths 44, 42, 46, 51), so I use **shrink factors 1.0000 / 0.9618 / 0.9487 / 0.9421**.

Worked example (cases, lo90): per-window deviations from the median are −106, −98, −107, −117; running sums −106, −204, −311, −428; shrunk by 1.0000/0.9618/0.9487/0.9421 → −106, −196, −295, −403; added to the median cumulatives 11448, 11901, 12349, 12793 → **11342, 11705, 12054, 12390**. Every cumulative cell in the CSV is built this way (the +1 cumulative, with shrink 1.0000, is identically anchor + the +1 `new` quantile).

### 7.2 Width calibration

Each `new` increment is distributed about its median as median × exp(±φ(|z|) · σ · |z|), with σ = σ_L below the median and σ_R above. Percentile-to-z: 5th −1.6449, 10th −1.2816, 15th −1.0364, 20th −0.8416, 25th −0.6745, 30th −0.5244, 35th −0.3853, 40th −0.2533, 45th −0.1257, mirrored above.

**The shoulder-fattening factor φ** (retained unchanged — see the diagnostic in §3.4) runs 1.20 at the 45th/55th, 1.19 at 40/60, 1.17 at 35/65, 1.15 at 30/70, 1.13 at 25/75, 1.10 at 20/80, 1.07 at 15/85, 1.04 at 10/90, **1.00 at 5/95**. The effective exponents w = φ·|z| are **0.150840, 0.301427, 0.450801, 0.603060, 0.762185, 0.925760, 1.108948, 1.332864, 1.644900** for the 10%, 20%, …, 90% central intervals.

**Base σ for cases.** Two independent derivations, then a 2:1 blend.

- *Variance decomposition.* Window-specific noise **0.1260** (no length adjustment for the 8-day +1 window: the observed week-to-week variation is a *rate-level* shock, not daily counting noise — daily counts near 65 imply a Poisson relative weekly sd of only 1/√453 = 4.7%, well under the measured 12.6%, so the shock does not average down with window length). λ₀ level uncertainty **0.076**, up from 0.055 because the weekday-balanced window readings now disagree by ln(69.76/64.71) = **0.075** (vs 0.051 last round). Trend uncertainty **0.042/week** (above the regression slope SE 0.0158, just below the 0.0446 spread of the six structural estimates) × weeks from anchor to window mid-point (0.571, 1.643, 2.643, 3.643) = 0.0240, 0.0690, 0.1110, 0.1530. Root-sum-square → **0.1491, 0.1625, 0.1843, 0.2123**.
- *Regression prediction sd*, s × √(1 + 1/n + k²/Σ(t−t̄)²) with s = 0.0663, n = 6, Σ(t−t̄)² = 17.5 and k = weeks from the regression centre (week index 2.5) to each window index (6.071, 7.071, 8.071, 9.071) = 3.571, 4.571, 5.571, 6.571: √-factors 1.37672, 1.53643, 1.71469, 1.90630 → **0.0913, 0.1019, 0.1137, 0.1264**.

2:1 blend (decomposition weighted double, because the regression residual sd rests on six points while the innovation sd rests on twelve): **0.1298, 0.1423, 0.1608, 0.1837**. I publish **cases base σ = 0.145 / 0.158 / 0.176 / 0.198**, i.e. **8–12% above the blend**. Against last round (0.140 / 0.150 / 0.164 / 0.182) that is a **widening of 3.6% / 5.3% / 7.3% / 8.8%** — the first widening in four rounds, justified by four separable facts: the regression residual sd rose 0.0611 → 0.0663; the spread of the six structural estimates rose 0.0329 → 0.0446; the level is less well identified (window spread 0.051 → 0.075); and the trend *sign* is now genuinely contested (CI [0.9638, 1.0524] vs last round's [1.0023, 1.0869]). I keep the published values above the blend for the same three standing reasons: the 8-day +1 window; the parser-only, uncorroborated anchor day; and the shoulder diagnostic (5 of 12 outturns inside the central 50%).

**Base σ for deaths.** Same two derivations with the death numbers. Decomposition: window noise **0.1432**; level uncertainty **0.098** (the 7-, 14-, 21- and 28-day readings now span ln(36.29/31.43) = **0.144** against 0.092 last round; as in previous rounds I take roughly 0.7× the raw spread, since the four windows overlap heavily); trend **0.048/week** (regression SE 0.0269, structural spread 0.0372 — a value above both, because the death regression residual sd nearly doubled) × 0.571/1.643/2.643/3.643 = 0.0274, 0.0789, 0.1269, 0.1749 → **0.1757, 0.1906, 0.2150, 0.2463**. Regression prediction sd with s = 0.1125 and the same √-factors → **0.1549, 0.1728, 0.1929, 0.2145**. 2:1 blend → **0.1687, 0.1847, 0.2076, 0.2357**. I publish **deaths base σ = 0.168 / 0.182 / 0.203 / 0.228**, i.e. **≈1.15× the case values** and 0–4% below the blend. The ≈1.15 ratio is close to the measured innovation-sd ratio (0.1432/0.1260 = **1.137**) and is nudged above it because the death *level* spread (0.144) is nearly twice the case level spread (0.075). The change versus last round is **+10.5% / +11.0% / +12.8% / +14.0%** — a substantial widening, driven by the death regression residual sd rising 0.0600 → 0.1125 and by the 76-percentile swing in the scored death outturns (§3.4).

Right skew is applied as σ_L = 0.945 × base, σ_R = 1.058 × base (σ_R/σ_L = 1.12), unchanged:

| horizon | cases σ_L | cases σ_R | deaths σ_L | deaths σ_R |
|---|---|---|---|---|
| +1 | 0.137025 | 0.153410 | 0.158760 | 0.177744 |
| +2 | 0.149310 | 0.167164 | 0.171990 | 0.192556 |
| +3 | 0.166320 | 0.186208 | 0.191835 | 0.214774 |
| +4 | 0.187110 | 0.209484 | 0.215460 | 0.241224 |

Why these, and why they grow:

1. **The trend direction is now genuinely two-sided, formally as well as substantively.** Both 6-week regression CIs straddle 1.0 (cases [0.9638, 1.0524], deaths [0.9516, 1.1049]), and the structural estimates split cleanly: trough-contaminated blocks above 1.0 (cases 1.018/1.022; deaths 1.035/1.049) against newest-window and long-trend readings below (cases 0.900/0.970; deaths 0.840/0.959). The honest state of knowledge is "mildly declining, but one week of evidence", and the widths encode that.
2. **Both tails are genuinely open.** *Upside:* isolation occupancy did **not** fall with confirmations (1012 → 1015, second-highest in the file); the unresolved pool grew faster than ever (+117), implying outcome and possibly confirmation reporting is lagging and will be made up; the 95-day-stale 13,393-case investigation pool with the 07-22 dump as precedent; INSP demonstrably republishes reports; and the 28-day rate ladder is still rising (+1.0%). *Downside:* the newest matched windows are 0.901 (cases) and 0.840 (deaths); the smoothed matched-weekday traces are 0.903 and 0.883; the 13-week trends are 0.9702 and 0.9587; and the 14-day case ladder has turned. The modest σ_R/σ_L = 1.12 reflects that the batch-confirmation mechanism has no symmetric counterpart, not a directional view.
3. **Growth with horizon is driven by the trend term**, the only component scaling with distance from the anchor. The 90% width of case `new` runs 258 → 242 → 267 → 300 in absolute counts and **0.489 → 0.534 → 0.596 → 0.676** as a fraction of the median — strictly increasing in relative terms; the absolute dip at +2 is purely the 8-day/7-day window-length change at +1.

Worked example (+1 cases, median 528.30, σ_L = 0.137025, σ_R = 0.153410): lo90 = 528.30 × e^(−1.644900 × 0.137025) = 528.30 × e^(−0.2254015) = 528.30 × 0.7981954 = 421.7 → **422**; lo50 = 528.30 × e^(−0.762185 × 0.137025) = 528.30 × e^(−0.1044386) = 528.30 × 0.9008299 = 475.9 → **476**; hi50 = 528.30 × e^(+0.762185 × 0.153410) = 528.30 × e^(0.1169149) = 528.30 × 1.1240265 = 593.8 → **594**; hi90 = 528.30 × e^(1.644900 × 0.153410) = 528.30 × e^(0.2523441) = 528.30 × 1.2870385 = 679.9 → **680**. Every other `new` cell in the CSV is the same operation with that horizon's own median and sds.

### 7.3 Reading the bounds

- **+1 cases lo90 = 422** over 8 days = 52.8/day, 0.82 of the last observed week's rate — below every weekly rate in the file since the 395 dip week. The "the decline is steep and accelerating" corner.
- **+1 cases hi90 = 680** over 8 days = 85.0/day — above every weekly rate in the series except the 08-09 and 09-06 weeks. The backlog-release / report-revision / "the 453 week was a reporting dip" corner, kept live by flat isolation occupancy and the 95-day-stale investigation pool.
- **+4 cases lo90 = 327/week = 46.7/day**, −28% on the anchor rate: a sustained ≈0.92/week decline for four straight weeks — slower than the newest matched window (0.901), so this is not an extreme scenario.
- **+4 cases hi90 = 627/week = 89.6/day**, +34% on the anchor rate: the decline is a one-week artefact and the series resumes the October climb.
- **+1 deaths lo90 = 202** over 8 days = 25.3/day — below every 7-day death rate observed since early July. Kept non-trivially above zero by the ~1712 deaths owed by the unresolved pool.
- **+1 deaths hi90 = 352** over 8 days = 44.0/day, +40% on the current 31.4/day — the "late-October surge resumes" corner, which the death 3-week blocks (1.0491/week) make available.
- **A full continuation of this week's death drop** (220 × 0.84 ≈ 185 for 7 days, ≈ 211 for 8) sits between lo80 (212) and lo90 (202) at +1 — i.e. the forecast assigns roughly a **1-in-11** chance to the sharp decline simply continuing at its observed rate for another week. That is deliberately low; it is the anti-whipsaw judgement and the single most contestable number in this round (§8.5).
- **CFR coherence at +4:** hi90 deaths 6617 / hi90 cases 13395 = 0.4940; median 6261/12793 = 0.4894; lo90 6031/12390 = 0.4868. All near the ~0.50 incremental ratio applied to a lower cumulative base, and far below the 0.6442 resolved ceiling. Upper-tail capacity: the +4 hi90 death increment is 6617 − 5323 = **1294**, against ~1712 owed by the unresolved pool alone — feasible.

### 7.4 Published widths (for audit)

- cases new — 90%: 258, 242, 267, 300 · 50%: 118, 110, 122, 136
- cases cumulative — 90%: 258, 481, 728, 1005 · 50%: 118, 219, 332, 458
- deaths new — 90%: 150, 141, 156, 175 · 50%: 68, 64, 71, 79
- deaths cumulative — 90%: 150, 280, 424, 586 · 50%: 68, 127, 192, 266

Cumulative widths are strictly increasing with horizon for both metrics. The `new` widths dip at +2 in absolute terms only because +1 covers 8 days and +2 covers 7; as a fraction of the median they increase monotonically (cases 0.489, 0.534, 0.596, 0.676; deaths 0.573, 0.618, 0.693, 0.785).

Comparison with last round, like for like at +4: the cases `new` 90% width moves 319 → **300** in absolute counts but, as a fraction of the median, **0.619 → 0.676** — i.e. the interval is relatively *wider* even though the median fell. Deaths: 180 → **175** absolute, **0.684 → 0.785** relative. Both widen in the only terms that matter for calibration.

---

## 8. Key assumptions and limitations

1. **The central case path is a mild decline that eases: weekly ratios 0.980 / 0.985 / 0.990 / 0.994, geometric mean 0.9872/week** — down from last round's 1.0052. The evidence: Sun–Sat weekly case totals 651, 569, 527, 563, 596, 472, 395, 477, 434, 477, 509, 503, **453**; a 13-week endpoint trend of 0.9702/week; a 6-week log-linear fit of **1.0072** with 95% CI [0.9638, 1.0524]; a 4-week fit of 0.9835; 3-week blocks 1.0182; 4-week blocks 1.0223; a smoothed matched-weekday move of 0.9030; a six-estimate structural mean of **0.9841**; and a newest matched-window ratio of **0.9006**. The published path sits just above the structural mean and takes roughly a quarter of the observed −10% move into the forward path.
2. **λ₀ = 66.8 cases/day and λ_D = 33.3 deaths/day at 2026-11-07**, each constructed as 0.5 × (last complete Sun–Sat week) + 0.3 × (14-day) + 0.2 × (21-day): cases 0.5 × 64.7143 + 0.3 × 68.2857 + 0.2 × 69.7619 = 66.7952; deaths 0.5 × 31.4286 + 0.3 × 34.4286 + 0.2 × 36.2857 = 33.3000. Both taken as-is. Internal check: λ_D/λ₀ = 0.4985, between the 7-day aggregate ratio (0.4857) and the 14-day (0.5042).
3. **Scoring and what changed.** The 2026-10-27 round's +1 target is now final at **48.8th** (cases) and **45.0th** (deaths); the 2026-10-20 round's +2 at **49.6th** and **62.9th**; the 2026-11-03 round is provisionally at **≈22.5th** and **≈11.8th** on 7 of its 8 days. **What changed:** λ₀ −7.0%; λ_D −11.4%; the case ratio path cut from 1.0052 to 0.9872; the same-window death:case ratio cut ~2pp to 0.498→0.492; widths widened 4–9% (cases) and 10–14% (deaths). A method change: **the Sunday-imputation scoring technique is retired** — it imputed +93 cases / +44 deaths for 2026-11-01 when the actual was +65/+23, and inflated last round's provisional score by ~8 and ~12 percentile points respectively.
4. **The anti-whipsaw rule is retained, and this round it bites in the downward direction.** The weekly log-innovations have lag-1 autocorrelation **r₁ = −0.121** for cases (twelve observations). I therefore do not extrapolate the newest week in either direction: the central case ratio sits well *above* the newest matched window (0.9006) and the smoothed momentum (0.9030), and only just below the structural mean (0.9841). The rule rests on twelve data points and could itself be noise; it is used only to shrink, never to impose oscillation. **Three rounds running it told me not to chase an up-move and was right; its credibility on a down-move is untested, which is itself a reason for the widened intervals.**
5. **The most contestable judgement in this round is how much of the −10%/−16% week to carry forward.** Take it all and the +1 case median would be ~415 (7-day equivalent) and the +4 ~340, against the published 462 and 444; take none and the +1 would be ~478. I resolve it at roughly one-quarter carry-forward. If the decline is real and continues at the observed pace, the +4 median is ~30% high, which sits around lo80–lo90; if the 453 week was a reporting dip that reverses, the +4 median is ~12% low, around hi30–hi40. **The asymmetry of those two misses is why the lower tail is set wide**: the published +4 case lo90 (327) corresponds to a sustained 0.92/week decline, which is slower than what was actually observed this week.
6. **The death level is cut hard but not to the newest week.** The last complete week ran 31.43/day, the 14-day 34.43, the 21-day 36.29; the median path runs 32.8 → 31.9/day. Three things keep it above 31.43: the unresolved pool grew **+117** this week (its fastest recent rate), the signature of outcome-reporting lag; the 21-day aggregate sits 15% above the newest week; and the pool owes ≈1712 deaths at the observed resolved-outcome ratio. Set against that, the 3-week death regression reads 0.8864/week and the smoothed matched-weekday trace 0.8826, so the lower tail stays wide open.
7. **Deaths use a blend of three methods, not a single CFR:** (A) same-window ratio 0.498 → 0.492 on the case medians → 927.8; (B) direct death-series extrapolation at 0.985/0.990/0.992/0.994 from 33.3/day → 942.3; (C) the 1-week-lagged ratio 0.510 on the case path shifted back one window → 953.5. Weighted 1/1/0.5 → **262 / 228 / 225 / 223**. The three-method bracket (928–953) remains tight, as last round.
8. **Weekly deaths are not capped by weekly new cases:** **2657 confirmed cases were unresolved at 11-07, owing ≈ 1712 further deaths** at the observed 0.64420 resolved-outcome ratio — well above the 938 the whole 29-day median path requires, and above even the +4 hi90 increment of 1294.
9. **No backlog dump explains anything in the window.** The largest single observed day in the last 14 is +81 cases (10-28) and +45 deaths (10-31); the 11-03 figures (+136 / +72) are unsplit **two-day** blocks spanning the missing 11-02 row, not single-day spikes. The 07-22 event remains the only dump in the file.
10. **Data-quality status, re-read this round rather than carried forward.** (a) The **2026-10-30 deaths value is now populated at 5058**; the metadata records the conflict github 5058 vs parser 5372 with `github_retained`, so the impossible 5372 is excluded upstream and last round's hedge is retired. (b) A **new interior gap**: no 2026-11-02 row at all; the 11-03 increments are two-day blocks and are never split, and because the week's endpoints (10-31, 11-07) are both observed the weekly totals are unaffected. (c) A new minor 2026-11-06 conflict (cases 10878 vs 10879; recovered 2919 vs 2935), github retained. (d) The anchor day 11-07 is again **parser-only** (SitRep N°177), with curated corroboration ending 11-06 — which is one reason the published widths stay above the variance blend.
11. **Intervention effects can be neither credited nor excluded from this repository.** There is no vaccination-coverage series, no deployment record of any medical countermeasure, no response-capacity indicator and no narrative source. The forecast encodes the observed trajectory empirically and attributes it to nothing. In particular **I do not claim that this week's fall reflects any intervention taking effect**, nor that it does not. Where the data were too thin for a defensible statement I have said so rather than filled the gap: (a) the cause of the drop, the October rise, or the late-September dip; (b) **whether the drop is a genuine fall in transmission or a confirmation/reporting slowdown — the flat isolation occupancy (1012 → 1015) and the accelerating unresolved pool (+87 → +117) actively favour the second reading, and one week cannot separate them**; (c) anything about suspected cases or the investigation pool after 2026-08-04; (d) whether the low Saturday increments (+40, +88, +53, +42) are a stable weekday reporting pattern or chance — I treat them as a weekday pattern for the purpose of *not* reading the anchor day as truncation, and use only weekday-balanced windows so that nothing downstream depends on it.
12. **Dependence between horizons is assumed high (ρ ≈ 0.85), not perfect.** Cumulative quantiles are built as anchor + shrunk running sums of the per-window deviations (§7.1), which is why the +4 cumulative 90% interval for cases (1005 wide) is narrower than the arithmetic sum of the four `new` 90% intervals (1067) but far wider than a single window's.
13. **The +1 window is 8 days (2026-11-08 … 2026-11-15)**, because the anchor is a Saturday and the horizons are Sundays; +2/+3/+4 are clean 7-day weeks. The 8 days are handled inside the piecewise-exponential integration (§5.5), not by pro-rating a weekly figure, and the `new` width at +1 is correspondingly larger in absolute terms than at +2 while being smaller as a fraction of the median.
14. **This forecasts reported *counts* only** — not curve-shape change, not spillover to other countries, not under-ascertainment. Reported confirmed cases are a lower bound on true infections, and nothing here should be read as an estimate of incidence or as a statement that the outbreak has peaked.

---

## 9. Self-check

- Ordering `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` holds in all 16 rows; all values are non-negative integers. ✔
- `new` covers the **8-day** bridging interval at +1 (2026-11-08 … 2026-11-15, `days_from_anchor` = 8) and clean **7-day** weeks at +2/+3/+4; `days_from_anchor` = 8 / 15 / 22 / 29 by day-of-year subtraction from doy 311. ✔
- **+1 cumulative = anchor + +1 new at every one of the 19 quantiles.** Cases: 10920 + (422, 440, 454, 465, 476, 486, 497, 507, 517, 528, 541, 553, 566, 580, 594, 609, 626, 648, 680) = (11342, 11360, 11374, 11385, 11396, 11406, 11417, 11427, 11437, 11448, 11461, 11473, 11486, 11500, 11514, 11529, 11546, 11568, 11600) ✔. Deaths: 5323 + (202, 212, 220, 227, 233, 239, 244, 250, 256, 262, 270, 277, 284, 292, 301, 309, 320, 333, 352) = (5525, 5535, 5543, 5550, 5556, 5562, 5567, 5573, 5579, 5585, 5593, 5600, 5607, 5615, 5624, 5632, 5643, 5656, 5675) ✔
- Cumulative quantiles ≥ anchor everywhere: the minimum case cumulative is 11342 > 10920; the minimum death cumulative is 5525 > 5323. ✔
- Cumulative quantiles non-decreasing across horizons at every one of the 19 levels — verified column by column, e.g. cases lo90 11342 → 11705 → 12054 → 12390; cases median 11448 → 11901 → 12349 → 12793; cases hi90 11600 → 12186 → 12782 → 13395; deaths lo90 5525 → 5701 → 5870 → 6031; deaths median 5585 → 5813 → 6038 → 6261; deaths hi90 5675 → 5981 → 6294 → 6617. ✔
- Cumulative medians = anchor + running sum of `new` medians: cases 10920 + 528 + 453 + 448 + 444 = **12793** ✔; deaths 5323 + 262 + 228 + 225 + 223 = **6261** ✔
- 16 data rows (1 country × 2 metrics × 2 types × 4 horizons) + header; header matches the specified 19-quantile schema exactly. ✔
- Horizon dates are the four Sundays 2026-11-15 / 11-22 / 11-29 / 12-06, all strictly after forecast_date 2026-11-10, weekday verified by day-of-year arithmetic anchored on doy 209 = Tuesday. ✔
- Every current-outbreak figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/outdated_INSP_reports.csv`, or the prior forecast files `forecasts/numbers/2026-11-03.csv`, `forecasts/numbers/2026-10-27.csv`, `forecasts/numbers/2026-10-20.csv`, `reasoning/2026-11-03_numbers-forecast.md`. No figure comes from memory, analogy or any out-of-repo source. ✔
- All arithmetic above was done by hand; no script was written or executed. ✔
