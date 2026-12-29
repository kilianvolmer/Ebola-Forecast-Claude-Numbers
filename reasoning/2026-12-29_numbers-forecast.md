# Numbers forecast — 2026 Bundibugyo Ebola outbreak, DR Congo (reported confirmed counts)

**forecast_date:** 2026-12-29 (Tuesday; from the pipeline runtime contract)
**Information cutoff / shared issue time:** 2026-12-29T06:15Z
**Output CSV:** `forecasts/numbers/2026-12-29.csv` (16 data rows + header, DRC only, 19-quantile schema). No prior `2026-12-29*.csv` existed in `forecasts/numbers/`, so no `_v2` suffix.
**Priors (in-repo; no `prior_forecasts/` mount this run):** `forecasts/numbers/2026-12-22.csv`, `2026-12-15.csv`, `2026-12-08.csv`, `2026-12-01.csv`, `2026-11-24.csv` and `reasoning/2026-12-22_numbers-forecast.md`.

**Headline: the December dip was reporting throughput, and it has now partly unwound — exactly as last round read it.** The confirmed series runs to **2026-12-25 (Friday)**; the 12-26 and 12-27 rows exist but carry **no confirmed case or death value**, so the anchor is **14001 confirmed cases / 7066 confirmed deaths at 2026-12-25**. The newest anchor-aligned week (Sat–Fri, 12-19 → 12-25) reads **435 cases / 266 deaths**, against the previous week's **408 / 225**. In the same week recoveries rose (100 → 130) and the suspected-in-isolation pool **fell 18.5%** (weekly mean 1105.3 → 900.4). All four counters moved exactly as a cleared confirmation backlog would move them, and in the opposite direction to last week. That is strong in-repo confirmation that the 12-12 → 12-18 week was a throughput dip rather than an epidemiological turn, and it is why no turning point is imposed this round either.

**The frame.** The anchor is again a **Friday**, so the measurement grid stays **Sat–Fri** and the +1 bridging interval is again **9 days** (2026-12-26 … 2027-01-03). Christmas now falls *behind* the anchor; the +1 window carries the Christmas tail **and New Year**, and +2 (01-04 … 01-10) is the post-holiday catch-up period.

**The changes this round:** λ₀ 60.9 → **61.8** cases/day (+1.5%); λ_D 34.4 → **36.9** deaths/day (+7.3%); the case weekly-ratio path moves from a 0.99325 geometric mean to **0.99725** (the measured trend converged hard: the spread of the six structural estimates fell 0.0340 → **0.0115**); the death ratio path stays **flat**; the same-window death:case ratio flips direction again, **0.587 → 0.581** (drifting *down*, because the newest week's 0.6115 now sits *above* the multi-week attractor); widths **narrow 4–8%** on genuinely better-identified levels (case window spread 0.1002 → **0.0527**, death 0.1382 → **0.0802**); ρ falls **0.72 → 0.70**; the holiday variance term is re-timed to **+1/+2** and zero at +4.

---

## 0. Data-quality status (re-read this round, not carried forward)

- **The confirmed series ends 2026-12-25.** `DRC_numerical_data_daily.csv` line 218 is `DRC,2026-12-25,14001,7066,3945,,,846,`; line 219 is `DRC,2026-12-26,,,,,,229,` (only isolation present) and line 220 is `DRC,2026-12-27,,,3963,,,900,` (recovered and isolation present). **Both confirmed columns are blank on 12-26 and 12-27.** Verified directly.
- **The anchor is curated-corroborated.** `DRC_numerical_data_daily_metadata.json` shows the live GitHub series at `latest_date: 2026-12-25` with `latest_value` **14001** (confirmed cases), **7066** (confirmed deaths), **3945** (recovered), **846** (suspected in isolation) — all four identical to CSV line 218.
- **Why 12-26/12-27 are blank, and what they nevertheless indicate.** The `insp_fallback` / `insp_gap_fallbacks` blocks carry, for 2026-12-27 (SitRep **N°227**), cases **"59"**, deaths **"26"**, recovered **"3963"**, isolation **"900"**; and for 2026-12-26 (SitRep **N°226**), cases **"47"**, deaths **"34"**, isolation **"229"**. 59/47 and 26/34 cannot be cumulative confirmed counts against a series at 14001/7066, so the pipeline rejected them and kept those columns blank. The same parser behaviour is documented all week in `github_parser_conflicts`: for **12-19 … 12-25** the `parser_value` for each confirmed column equals that day's **daily increment** of the curated cumulative series — cases 71, 72, 50, 69, 47, 71, 55 against curated increments 71, 72, 50, 69, 47, 71, 55 (**all seven exact**); deaths 43, 36, 38, 38, 19, 43, 45 against curated 43, 36, 38, 38, 19, **47**, 45 (**six of seven exact**).
- **The one disagreement this round.** On **2026-12-24** the parser reports **43** new deaths where the curated series increments by **47** (6974 → 7021). Resolved `github_retained`; I take the curated value. This is the only place in this round where any in-repo source disagrees with the reference series. Nothing in the CSV depends on it: the weekly total 266 is a cumulative difference at observed Friday endpoints and is unaffected.
- **How I use the 12-26/12-27 pairs.** The reference series is `DRC_numerical_data_daily.csv`; it reports nothing confirmed for 12-26 or 12-27, so **no forecast quantity is computed from 47/34 or 59/26 as data**. They enter only as a corroborating indicator (§5.1, §5.4, §7.3) — and, as it happens, one that mildly *contradicts* the level blend this round rather than endorsing it, which is noted explicitly and acted on only through a small, named shade (§5.2 judgement 1). I also flag that the **12-26 report is demonstrably partial**: it carries no recovered value, and its isolation figure of **229** is a four-fold outlier against the surrounding 846–946, so that day's parse should carry less weight than 12-27's.
- **The 2026-11-02 gap persists** (the series jumps 11-01 → 11-03). It falls strictly inside the Sat–Fri week 10-31 → 11-06, whose endpoints (10-30, 11-06) are observed, so every cumulative difference used below is exact; nothing is interpolated.
- **The blank confirmed columns at 10-07 and 10-08** sit strictly inside the Sat–Fri week 10-03 → 10-09 (endpoints 10-02 and 10-09 observed), so that total is exact.
- **`outdated_INSP_reports.csv` unchanged for an eleventh week** — 5 rows, latest `moved_at` 2026-10-05. No number taken from it.
- **Reporting lag at the anchor is 4 days** (12-25 data, 2026-12-29T06:15Z cutoff) — unchanged from last round.
- **Suspected-case columns remain dead:** `national_cumulative_suspected_cases` last at 2026-08-04 (270), `national_cumulative_suspected_deaths` 2026-07-11 (91), `national_suspected_cases_under_investigation` 2026-08-04 (13393) — **147 days stale** at the cutoff. Nothing here uses them except as a stated upper-tail hazard.

---

## 1. Sources actually read (this run)

| File | What I used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative **confirmed** cases & deaths, daily, through **2026-12-25** (line 218); the blank-confirmed 12-26 and 12-27 rows (lines 219–220); also `national_cumulative_recovered_cases` and `national_suspected_cases_in_isolation`. Rows read: header, lines 100–220 |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance and anchor corroboration (`latest_date 2026-12-25`, values 14001 / 7066 / 3945 / 846); the `insp_fallback` block for 2026-12-27 (SitRep N°227) and the `insp_gap_fallbacks` entry for 2026-12-26 (N°226); the seven `github_parser_conflicts` entries for 12-19 … 12-25; the stale suspected-case columns |
| `data/processed/outdated_INSP_reports.csv` | Provenance only — 5 rows, latest `moved_at` 2026-10-05. No number taken from it |
| `forecasts/numbers/2026-12-22.csv` + `reasoning/2026-12-22_numbers-forecast.md` | Prior forecast + full method. Its +1 target (2026-12-27) is **not yet observed**; scored provisionally in §3.2 |
| `forecasts/numbers/2026-12-15.csv` | +1 target 2026-12-20 — **fully matured**, scored in §3.1 |
| `forecasts/numbers/2026-12-08.csv` | +2 target 2026-12-20 — fully matured |
| `forecasts/numbers/2026-12-01.csv` | +3 target 2026-12-20 — fully matured |
| `forecasts/numbers/2026-11-24.csv` | +4 target 2026-12-20 — fully matured |

I did **not** read any file dated 2026-12-29 other than the two I wrote (per the runtime contract, the other 2026-12-29 outputs are independent targets by other agents). I did **not** take any figure from `data/processed/README_bdbv2026_mobility_data.md` (established in prior rounds to contain no case, death or intervention figures; its coverage ends 2025-12-22, before this outbreak) or from the Uganda files (DRC-only task).

There are still **no qualitative/narrative sources in this repository** — no WHO bulletins, no situation-report text, no vaccination-coverage or response-capacity series. Every current-outbreak number below is arithmetic on `DRC_numerical_data_daily.csv` (plus the metadata corroborations named above).

**Basis:** reported **confirmed** cases and **confirmed** deaths (`national_cumulative_confirmed_cases` / `national_cumulative_confirmed_deaths`). Suspected cases and suspected deaths are **not** included in any forecast figure.

**Safety boundary.** Nothing in this round required, retrieved or restated any laboratory, diagnostic, sample-handling, clinical-treatment, dosing or experimental-design material; the repository contains none and I supplied none from memory or analogy. This is a population-level count forecast only.

---

## 2. Frame

**Country.** DRC only (`country = DRC`).

**Weekday verification.** 2026 is not a leap year; cumulative day-of-year offsets Jan 31, Feb 59, Mar 90, Apr 120, May 151, Jun 181, Jul 212, Aug 243, Sep 273, Oct 304, Nov 334, so Dec *d* → doy 334 + *d*. The independent fix carried in the Uganda metadata string "Tuesday, 28 July 2026" gives **doy 209 = Tuesday**. By doy subtraction mod 7:

- 2026-12-25 → doy 359; 359 − 209 = 150; 150 mod 7 = 3 → Tue + 3 = **Friday** (anchor)
- 2026-12-29 → doy 363; 154 mod 7 = 0 → **Tuesday** (matches the contract)
- 2026-12-27 → doy 361; 152 mod 7 = 5 → **Sunday** (so it is a Sunday *before* forecast_date — not a horizon)
- 2027-01-03 → 6 days past 12-28 (Mon); 2026-12-31 is doy 365, 156 mod 7 = 2 → Thursday, so 2027-01-01 = Friday, 01-02 = Saturday, **01-03 = Sunday**
- 2027-01-10, 01-17, 01-24 → each +7 → **Sundays**

The four Sundays strictly after forecast_date are therefore **2027-01-03, 01-10, 01-17, 01-24**, matching the runtime contract.

**Anchor (+0).**

| anchor_date | cum. confirmed cases | cum. confirmed deaths | source |
|---|---|---|---|
| **2026-12-25** (Fri) | **14001** | **7066** | `DRC_numerical_data_daily.csv` line 218; corroborated by metadata GitHub `latest_date 2026-12-25`, `latest_value` 14001 / 7066 |

Both metrics are reported on the same latest date, so one `anchor_date` serves both. 2026-12-25 is the latest date on or before the 2026-12-29T06:15Z cutoff on which **either** confirmed metric is reported (12-26 and 12-27 report neither).

**`days_from_anchor`** (doy subtraction from 359): to 2026-12-31 is 365 − 359 = 6 days, so 2027-01-03 = 6 + 3 = **9**; 01-10 = 6 + 10 = **16**; 01-17 = **23**; 01-24 = **30**.

So the **+1 `new` figure covers a 9-day bridging interval (2026-12-26 … 2027-01-03)** and +2/+3/+4 are clean 7-day Mon–Sun weeks (01-04 … 01-10, 01-11 … 01-17, 01-18 … 01-24). The 9-day +1 is handled explicitly in the integration (§5.3), in the width (§7.2) and in death Method C (§6).

**The weekly grid.** The anchor is a Friday again, so the anchor-aligned measurement grid stays **Sat–Fri** (every weekly total is then an exact, weekday-balanced cumulative difference ending at the anchor). The Mon–Sun grid is also measured fresh, because the +2/+3/+4 forecast windows are Mon–Sun.

---

## 3. Scoring the prior forecasts

### 3.1 The 2026-12-20 target — fully matured, four rounds scored

V(12-12) = 13210 / 6598; V(12-13) = 13278 / 6635; V(12-20) = 13709 / 6879. So the 7-day window 12-14 → 12-20 delivered **431 confirmed cases** (13709 − 13278) and **244 confirmed deaths** (6879 − 6635). The 12-15 round's +1 was an 8-day window 12-13 → 12-20: 13709 − 13210 = **499 cases**, 6879 − 6598 = **281 deaths**.

| round | hor. | days | metric | published median | observed | percentile |
|---|---|---|---|---|---|---|
| 12-15 | +1 | 8 | cases | 517 | **499** | **40.6** |
| 12-15 | +1 | 8 | deaths | 304 | **281** | **32.1** |
| 12-08 | +2 | 15 | cases | 450 | **431** | **39.4** |
| 12-08 | +2 | 15 | deaths | 258 | **244** | **39.2** |
| 12-01 | +3 | 21 | cases | 468 | **431** | **31.0** |
| 12-01 | +3 | 21 | deaths | 245 | **244** | **49.2** |
| 11-24 | +4 | 30 | cases | 430 | **431** | **50.4** |
| 11-24 | +4 | 30 | deaths | 228 | **244** | **60.0** |

Percentiles by linear interpolation between published `loX`/`hiX` columns (which sit at the 5th, 10th, …, 95th percentiles). Worked examples:
- **12-15 +1 cases.** lo20 498 (40th), lo10 507 (45th). 499 → 40 + 5 × (499 − 498)/(507 − 498) = 40 + 5/9 = **40.6**.
- **12-15 +1 deaths.** lo40 278 (30th), lo30 285 (35th). 281 → 30 + 5 × 3/7 = **32.1**.
- **12-08 +2 cases.** lo30 423 (35th), lo20 432 (40th). 431 → 35 + 5 × 8/9 = **39.4**.
- **12-08 +2 deaths.** lo30 239 (35th), lo20 245 (40th). 244 → 35 + 5 × 5/6 = **39.2**.
- **12-01 +3 cases.** lo40 429 (30th), lo30 439 (35th). 431 → 30 + 5 × 2/10 = **31.0**.
- **12-01 +3 deaths.** lo10 239 (45th), median 245 (50th). 244 → 45 + 5 × 5/6 = **49.2**.
- **11-24 +4 cases.** median 430 (50th), hi10 443 (55th). 431 → 50 + 5/13 = **50.4**.
- **11-24 +4 deaths.** hi20 = 244 exactly = **60.0**.

**No tail breach** — nothing outside any published 90% band. That is now the **twenty-third consecutive round** with the record intact.

Means: cases **(40.6 + 39.4 + 31.0 + 50.4)/4 = 40.4**; deaths **(32.1 + 39.2 + 49.2 + 60.0)/4 = 45.1**.

### 3.2 Provisional check on the 2026-12-22 round (7 of 9 days curated)

Last round's +1 window is 2026-12-19 … 12-27 (9 days), published medians **545 cases / 308 deaths**.
- **7 curated days (12-19 … 12-25), plain pro-rata 7/9 = 0.77778.** Observed 14001 − 13566 = **435 cases**, 7066 − 6800 = **266 deaths**. Scaled cases: hi10 559 × 0.77778 = 434.8 (55th), hi20 574 × 0.77778 = 446.4 (60th) → 435 → 55 + 5 × (435 − 434.8)/(446.4 − 434.8) = **55.1**. Scaled deaths: hi30 336 × 0.77778 = 261.3 (65th), hi40 346 × 0.77778 = 269.1 (70th) → 266 → 65 + 5 × (266 − 261.3)/(269.1 − 261.3) = **68.0**.
- **All 9 days including the two parser days** (+47/+34 on 12-26, +59/+26 on 12-27): 435 + 106 = **541 cases**, 266 + 60 = **326 deaths**. Cases: lo10 532 (45th), median 545 (50th) → 541 → 45 + 5 × 9/13 = **48.5**. Deaths: hi20 = 326 exactly → **60.0**.

As in prior rounds the pro-rata is **plain** (no weekday correction) — §3.2 of the 12-15 file documents why that correction is unsafe in this series.

### 3.3 Diagnosis

**Deaths are now well centred and should be left alone.** Four matured death percentiles average **45.1** (89.0 two rounds ago, 59.1 last round). The 12-22 round's open window reads 60.0–68.0, i.e. if anything slightly *low* at the moment. The two readings bracket 50 across horizons, so **no location correction to deaths in either direction**; the death machinery is retained unchanged in structure and the level response is left entirely to the standing blend, which has already lifted λ_D 34.4 → 36.9.

**Cases are running slightly high — mildly, and for an identifiable reason.** Four matured case percentiles average **40.4**, after 45.8 last round and 59.9 the round before. Eight matured case percentiles across the last two rounds average **43.1**. For n = 4 the sampling sd of a mean of uniforms is ≈ 14, so 40.4 alone is not a signal; two consecutive sub-50 rounds is a weak one. The identifiable reason is that all four of those rounds were issued *before* the mid-December throughput dip, so all four medians were set on a pre-dip level. That is a level error that the blend has now absorbed, not a structural bias. The 12-22 round's open window reads **55.1 (7-day) / 48.5 (9-day)**, i.e. centred. **Response: a small, explicitly named downward shade on the ratio path (§5.2 judgement 1), nothing more.**

**Five readings, each acted on:**

1. **The week rebounded and the blend follows it, but only partly.** λ₀ 60.9 → **61.8**/day (+1.5%); λ_D 34.4 → **36.9**/day (+7.3%). The 435/266 week enters at weight 0.5; the 14-/21-day windows, which still contain the 408/225 dip, hold the blend well below the newest week (λ₀ × 7 = 432.8 vs 435; λ_D × 7 = 258.5 vs 266).
2. **The measured case trend converged sharply.** The spread of the six window-diverse case estimates collapsed from **0.0340** to **0.0115**, and their mean moved 0.96724 → **0.99273**. The 6-week regression CI tightened from [0.9363, 1.0532] to **[0.9314, 1.0423]** and still straddles flat. The death structural mean is **1.00068** (was 1.00098) with a CI of **[0.9466, 1.0695]**, also straddling flat. Both trends read "essentially flat, mildly declining for cases".
3. **Mean reversion is measured stronger than ever and in both metrics.** Lag-1 autocorrelation of weekly case log-innovations on the anchor grid is **−0.394** (was −0.354); for deaths **−0.199** (was −0.085). The Sat–Fri case weeks read 492, 414, 490, 408, **435** — the alternation continues. The anti-whipsaw rule is retained and applied symmetrically: the high week is **not** extrapolated, which is why the published +1 median (431.2/week-equivalent) sits just *below* the newest observed week (435).
4. **Widths narrow 4–8%, for measured reasons, and both cushions stay removed.** Twenty-three rounds with zero 90%-band breaches across roughly forty-four quasi-independent target-metric pairs continues to suggest over-wide tails. But the narrowing this round is not a cushion cut — it is driven by inputs: the case level spread fell **0.1002 → 0.0527**, the death level spread **0.1382 → 0.0802**, the case regression residual sd **0.0886 → 0.0848**, the death residual sd **0.0963 → 0.0920**, the case innovation sd **0.1394 → 0.1357**, the death innovation sd **0.1553 → 0.1549**, and the structural-estimate spreads roughly a third of last round's.
5. **The holiday term is re-timed.** Christmas is now **behind** the anchor; +1 (12-26 … 01-03) carries the Christmas tail and New Year, +2 (01-04 … 01-10) is the catch-up period, +3 is near-routine and +4 fully routine. h moves from 0.040/0.050/0.040/0.015 to **0.045/0.035/0.012/0.000**.

**What I changed as a result.** (1) λ₀ 60.9 → **61.8**; (2) λ_D 34.4 → **36.9**; (3) case ratio path 0.991/0.993/0.994/0.995 → **0.995/0.997/0.998/0.999** (geo. mean 0.99325 → **0.99725**); (4) death ratio path stays **flat** 1.000 ×4; (5) same-window death:case ratio 0.572→0.578 becomes **0.587→0.581** (now drifting *down*, because the newest week's 0.6115 sits *above* the multi-week aggregates); (6) lagged ratio 0.536 → **0.564**; (7) σ_level cases 0.050 → **0.040**, deaths 0.065 → **0.050**; (8) σ_trend cases 0.038 → **0.033**, deaths 0.040 → **0.036**; (9) ρ 0.72 → **0.70**; (10) holiday term re-timed; (11) **retained judgements:** the 07-22 dump stays in the anchor and out of every forward rate; all rate statistics are gap-immune cumulative differences; the three-method death blend at weights 1/1/0.25; the 0.945/1.058 right skew; φ unchanged; the death-σ floor at 1.10 × case σ; both width cushions remain at 1.00; **no turning point is imposed**.

---

## 4. The data window used

**Daily flow, 12-18 → 12-27** (12-19 … 12-25 each carry a `github_parser_conflicts` entry; 12-26 and 12-27 are fallback rows with blank confirmed columns):

| date | wkday | cases | Δ | deaths | Δ | recovered | Δ | isolation |
|---|---|---|---|---|---|---|---|---|
| 12-18 | Fri | 13566 | — | 6800 | — | 3815 | — | 1036 |
| 12-19 | Sat | 13637 | +71 | 6843 | +43 | 3849 | +34 | 909 |
| 12-20 | Sun | 13709 | +72 | 6879 | +36 | 3858 | +9 | 946 |
| 12-21 | Mon | 13759 | +50 | 6917 | +38 | 3885 | +27 | 890 |
| 12-22 | Tue | 13828 | +69 | 6955 | +38 | 3908 | +23 | 929 |
| 12-23 | Wed | 13875 | +47 | 6974 | +19 | 3921 | +13 | 909 |
| 12-24 | Thu | 13946 | +71 | 7021 | **+47** | 3937 | +16 | 874 |
| **12-25** | **Fri** | **14001** | **+55** | **7066** | **+45** | **3945** | **+8** | **846** |
| *12-26* | *Sat* | *(blank)* | *(+47)* | *(blank)* | *(+34)* | (blank) | — | *229* |
| *12-27* | *Sun* | *(blank)* | *(+59)* | *(blank)* | *(+26)* | 3963 | +18 | 900 |

Increment check (cases, 12-19 … 12-25): 71 + 72 + 50 + 69 + 47 + 71 + 55 = **435** = 14001 − 13566 ✔. Deaths: 43 + 36 + 38 + 38 + 19 + 47 + 45 = **266** = 7066 − 6800 ✔. Recovered: 34 + 9 + 27 + 23 + 13 + 16 + 8 = **130** = 3945 − 3815 ✔. The 12-26/12-27 figures in italics are the parser pairs of §0 and enter no total. The bolded **+47** on 12-24 is the one day where the parser disagrees with the curated series (it reports 43); the curated value is used.

**Complete Sat–Fri weekly totals** (cumulative differences at Friday endpoints; every blank or missing day falls strictly inside a week, never on an endpoint, so every total is exact):

| week (Sat–Fri) | cases | ratio | deaths | ratio | deaths/cases |
|---|---|---|---|---|---|
| 09-05 → 09-11 | 591 | — | 303 | — | 0.5127 |
| 09-12 → 09-18 | 501 | 0.848 | 239 | 0.789 | 0.4770 |
| 09-19 → 09-25 | 375 | 0.749 | 176 | 0.736 | 0.4693 |
| 09-26 → 10-02 | 453 | 1.208 | 228 | 1.295 | 0.5033 |
| 10-03 → 10-09 | 472 | 1.042 | 235 | 1.031 | 0.4979 |
| 10-10 → 10-16 | 501 | 1.061 | 221 | 0.940 | 0.4411 |
| 10-17 → 10-23 | 461 | 0.920 | 267 | 1.208 | 0.5792 |
| 10-24 → 10-30 | 538 | 1.167 | 255 | 0.955 | 0.4740 |
| 10-31 → 11-06 | 464 | 0.862 | 244 | 0.957 | 0.5259 |
| 11-07 → 11-13 | 438 | 0.944 | 230 | 0.943 | 0.5251 |
| 11-14 → 11-20 | 446 | 1.018 | 243 | 1.057 | 0.5448 |
| 11-21 → 11-27 | 492 | 1.103 | 250 | 1.029 | 0.5081 |
| 11-28 → 12-04 | 414 | 0.841 | 264 | 1.056 | 0.6377 |
| 12-05 → 12-11 | 490 | 1.184 | 286 | 1.083 | 0.5837 |
| 12-12 → 12-18 | 408 | 0.833 | 225 | 0.787 | 0.5515 |
| **12-19 → 12-25** | **435** | **1.066** | **266** | **1.182** | **0.6115** |

Friday endpoint values, all read directly from the CSV: V(09-04) = 6522/3134, V(09-11) = 7113/3437, V(09-18) = 7614/3676, V(09-25) = 7989/3852, V(10-02) = 8442/4080, V(10-09) = 8914/4315, V(10-16) = 9415/4536, V(10-23) = 9876/4803, V(10-30) = 10414/5058, V(11-06) = 10878/5302, V(11-13) = 11316/5532, V(11-20) = 11762/5775, V(11-27) = 12254/6025, V(12-04) = 12668/6289, V(12-11) = 13158/6575, V(12-18) = 13566/6800, **V(12-25) = 14001/7066**.

**Mon–Sun weekly totals** (Sunday endpoints; used only for the innovation sd, §5.2): cases 586, 572, 475, 383, 487, 463, 486, 508, 472, 458, 442, 454, 480, 474, 438, **431**; deaths 276, 284, 222, 192, 224, 233, 221, 285, 239, 228, 239, 239, 250, 302, 251, **244**. The newest complete Mon–Sun week is 12-14 → 12-20 = 13709 − 13278 = 431 and 6879 − 6635 = 244.

**Trailing-7-day totals**, V(d) − V(d−7), over the anchor week:

| ending | 12-19 | 12-20 | 12-21 | 12-22 | 12-23 | 12-24 | 12-25 |
|---|---|---|---|---|---|---|---|
| cases | 427 | 431 | 413 | 436 | 430 | 453 | **435** |
| deaths | 245 | 244 | 239 | 245 | 233 | 254 | **266** |

Arithmetic (cases): 13637−13210 = 427; 13709−13278 = 431; 13759−13346 = 413; 13828−13392 = 436; 13875−13445 = 430; 13946−13493 = 453; 14001−13566 = 435. (Deaths): 6843−6598 = 245; 6879−6635 = 244; 6917−6678 = 239; 6955−6710 = 245; 6974−6741 = 233; 7021−6767 = 254; 7066−6800 = 266.

**Matched-weekday comparison (all seven days on each side):**
- Cases: anchor week 427 + 431 + 413 + 436 + 430 + 453 + 435 = **3025**, mean **432.143**. Prior week (ending 12-12 … 12-18) 452 + 438 + 458 + 436 + 408 + 388 + 408 = **2988**, mean **426.857**. Smoothed ratio **1.01238**.
- Deaths: anchor week 245 + 244 + 239 + 245 + 233 + 254 + 266 = **1726**, mean **246.571**. Prior week 266 + 251 + 262 + 265 + 246 + 222 + 225 = **1737**, mean **248.143**. Smoothed ratio **0.99367**.

**Rate ladders ending at the anchor** (exact cumulative differences; only multiples of 7 days are weekday-balanced, so only those are used):

| window | cases | per day | deaths | per day | deaths/cases |
|---|---|---|---|---|---|
| 7 d (12-19 → 12-25) | **435** | **62.143** | **266** | **38.000** | 0.6115 |
| 14 d (12-12 → 12-25) | 843 | 60.214 | 491 | 35.071 | 0.5824 |
| 21 d (12-05 → 12-25) | 1333 | 63.476 | 777 | 37.000 | 0.5829 |
| 28 d (11-28 → 12-25) | 1747 | 62.393 | 1041 | 37.179 | 0.5959 |

Cross-checks: 843 = 408 + 435 ✔; 1333 = 490 + 408 + 435 ✔; 1747 = 414 + 490 + 408 + 435 ✔; deaths 491 = 225 + 266 ✔; 777 = 286 + 225 + 266 ✔; 1041 = 264 + 286 + 225 + 266 ✔.

**My reading of the week.** Four counters moved together and in the opposite direction to last week: cases +6.6% (408 → 435), deaths +18.2% (225 → 266), recoveries +30% (100 → 130), while the suspected-in-isolation weekly mean **fell 18.5%** (1105.3 → 900.4). A backlog clearing produces exactly this pattern — outcomes up, holding pool down. **Weekly resolved outcomes** (deaths + recoveries) move 325 → **396**, the highest since 12-04. This retrospectively vindicates last round's reading of the 408/225 week as part level, part artifact, and it is why the blend's output (432.8 cases/week) sits between the dip week and the rebound week rather than chasing either. The 28-day rate (436.8/week) is almost exactly the same place, so the four-week level has been genuinely stable at **~430–440 cases/week** throughout the wobble.

---

## 5. Cases — level and growth, with arithmetic

### 5.1 Level at the anchor (2026-12-25)

λ₀ by the standing blend, 0.5 × (7-day) + 0.3 × (14-day) + 0.2 × (21-day) rates:

0.5 × 62.142857 + 0.3 × 60.214286 + 0.2 × 63.476190 = 31.0714285 + 18.0642858 + 12.6952380 = **61.8309523** → **λ₀ = 61.8 cases/day** (= 432.8/week).

**The corroboration disagrees mildly this round, and I say so.** λ₀ × 7 = 432.8. The parser-implied Sun–Sat week 12-20 … 12-26 is (14001 + 47) − 13637 = **411**; the parser-implied Mon–Sun week 12-21 … 12-27 is (14048 + 59) − 13709 = **398**. Both are **5–8% below** the blend, and the two days themselves (47 + 59 = 106 over 2 days = 53/day) run 14% below λ₀. Last round the same corroboration landed within 0.2% of the blend; this round it points down. Three reasons I do not simply override the blend with it: (a) the reference series reports nothing confirmed on those days, and the standing rule is corroboration-only; (b) the **12-26 report is demonstrably partial** (no recovered value, isolation 229 against a surrounding 846–946), so its 47 may itself be an under-read; (c) a single week-window is noisy at ±15% (one-sd), so −8% is about −0.5 sd. What I *do* instead is take the shade into the ratio path (§5.2 judgement 1) and into the +1 holiday variance term (§7.2), and price the parser-implied week explicitly at the **32nd percentile** of my +1 distribution (§7.3) rather than at the median.

An alternative level blend weighting the 7/14/21/28-day rates 0.35/0.30/0.15/0.20 gives 0.35 × 62.143 + 0.30 × 60.214 + 0.15 × 63.476 + 0.20 × 62.393 = 21.750 + 18.064 + 9.521 + 12.479 = **61.81**/day — within 0.03% of the standing blend. The two blends agree almost exactly this round, which is another way of saying the level is unusually well identified: the four window rates span only ln(63.476/60.214) = **0.0527** (3.8 percentage points of range), against 0.1002 last round.

### 5.2 Trend estimates and the noise structure

All blocks are gap-immune cumulative differences ending at the anchor.

- **2-week blocks:** 12-12 → 12-25 = 843; 11-28 → 12-11 = 13158 − 12254 = 904 (= 414 + 490 ✔). Ratio 843/904 = 0.932522; ln = −0.0698623; /2 = −0.0349312 → **0.96567**/week.
- **3-week blocks:** 12-05 → 12-25 = 1333; 11-14 → 12-04 = 12668 − 11316 = 1352 (= 446 + 492 + 414 ✔). Ratio 1333/1352 = 0.985947; ln = −0.0141527; /3 = −0.0047176 → **0.99529**/week.
- **4-week blocks:** 11-28 → 12-25 = 1747; 10-31 → 11-27 = 12254 − 10414 = 1840 (= 464 + 438 + 446 + 492 ✔). Ratio 1747/1840 = 0.949457; ln = −0.0518649; /4 = −0.0129662 → **0.98712**/week.
- **Full-window (15-step) endpoint trend:** (435/591)^(1/15); ln(0.735999) = −0.3065; /15 = −0.020441 → **0.97977**/week. (The analogous 14-step from 501 gives 0.98996; I use the full window, as prior rounds did, and note the 14-step as a reference.)
- **6-week log-linear regression** on Sat–Fri totals (446, 492, 414, 490, 408, 435), t = 0…5. ln = 6.1003158, 6.1984788, 6.0258660, 6.1944054, 6.0112672, 6.0753461; Σ = 36.6056793, mean = **6.1009466**; Σ(t−2.5)² = 17.5. Deviations −0.0006308, +0.0975322, −0.0750806, +0.0934588, −0.0896794, −0.0256005 (Σ ≈ 0 ✔). Σ(t−2.5)·dev = +0.0015770 − 0.1462983 + 0.0375403 + 0.0467294 − 0.1345191 − 0.0640013 = **−0.2589720**; slope = −0.2589720/17.5 = **−0.01479840** → **0.98531**/week.
- **Regression residual sd.** Residuals −0.0376268, +0.0753346, −0.0824798, +0.1008580, −0.0674818, +0.0113955 (Σ ≈ 0 ✔); Σr² = **0.02874999**; /4 = 0.00718750 → **sd = 0.0848/week** (was 0.0886). Slope SE = 0.0848/√17.5 = 0.0848/4.183300 = 0.020271; t₄ = 2.776 → ±0.056272 → slope CI [−0.071070, +0.041474] → **weekly-ratio 95% CI [0.9314, 1.0423]**, straddling 1.0 and a little tighter than last round's [0.9363, 1.0532].
- **4-week regression** (414, 490, 408, 435), t = 0…3: ln mean 6.0767212; deviations −0.0508552, +0.1176842, −0.0654540, −0.0013751; Σ(t−1.5)² = 5; Σ(t−1.5)·dev = +0.0762828 − 0.0588421 − 0.0327270 − 0.0020627 = **−0.0173490**; /5 → slope **−0.00346980** → **0.99654**/week.
- **3-week regression** (490, 408, 435): slope = (ln 435 − ln 490)/2 = (6.0753461 − 6.1944054)/2 = **−0.05952965** → **0.94221**/week.
- **Smoothed matched-weekday trailing-7 week-on-week** (§4): 426.857 → 432.143 = **1.01238**/week.
- **Newest matched window:** 435/408 = **1.06618**.

**Noise structure — both grids measured fresh.** The fifteen week-to-week log changes of the **Sat–Fri** case series are −0.165210, −0.289680, +0.188966, +0.041087, +0.059627, −0.083208, +0.154461, −0.147974, −0.057665, +0.018100, +0.098160, −0.172613, +0.168540, −0.183138, **+0.064078**. Sum = −0.306469 (= ln(435/591) ✔); mean = **−0.0204313** (= the 0.97977/week trend ✔). Σd² = 0.31397300; n·mean² = 15 × 0.00041744 = 0.00626156; Σ(d − mean)² = **0.30771144**, /14 → **innovation sd = 0.1483 per week**. Lag-1: the fourteen consecutive deviation products sum to **−0.1213151** → autocovariance −0.00808767; r₁ = −0.00808767/0.02051410 = **−0.394**.

The **Mon–Sun** grid, extended by d₁₅ = ln(431/438) = −0.016111: Σd = −0.307205, mean −0.0204803; Σd² = 0.16408408; n·mean² = 0.00629160; Σ(d − mean)² = **0.15779248**, /14 → **sd = 0.1062**.

*Grid choice.* As in every prior round I variance-average **2 : 1 in favour of the anchor-aligned grid** (here Sat–Fri), because it is anchor-aligned: (2 × 0.02197939 + 0.01127089)/3 = 0.05522967/3 = 0.01840989 → **σ_noise = 0.1357** (was 0.1394). The standing tension is unchanged and flagged: Sat–Fri is **40% noisier** than Mon–Sun because the alternation (492, 414, 490, 408, 435) lands squarely on its cut points, while the +2/+3/+4 windows are Mon–Sun. Equal weighting would give 0.1289. I keep the standing rule rather than re-tune it opportunistically toward narrower bands; the choice widens the published case σ by about 4%.

**Synthesis — the same six structurally distinct, window-diverse estimates as prior rounds:** full-window endpoint trend **0.97977**, 4-week blocks **0.98712**, 3-week blocks **0.99529**, 6-week fit **0.98531**, 4-week fit **0.99654**, smoothed matched-weekday momentum **1.01238**. Sum = 5.95641; simple mean = **0.99274**; sd of the six = √(0.00066169/5) = **0.0115**. **This is by far the tightest agreement in this file** — last round the six spread 0.0340 and the smoothed estimate was a −1.9 sd outlier; this round the widest deviation is the smoothed estimate at **+1.7 sd**, which is much less extreme, and five of the six sit inside [0.980, 0.997]. **The median of the six is 0.991205** and the mean of the five excluding the smoothed estimate is **0.98881**. The 2-week blocks (0.96567), the 3-week fit (0.94221) and the newest matched window (1.06618) are used as references; the first two are both pulled down by the large 12-05 → 12-11 week (490) sitting at a block boundary.

**Central call: weekly ratios 0.995 / 0.997 / 0.998 / 0.999**, geometric mean = e^((−0.0050125 − 0.0030045 − 0.0020020 − 0.0010005)/4) = e^(−0.00275488) = **0.99725/week**. Four judgement calls, each named:

1. **The standing three-quarters-to-flat rule, then a small named downward shade.** From the mean (0.99274): ln = −0.0072914, × 0.25 = −0.00182285 → **0.998179**. From the median (0.991205): ln = −0.0088339, × 0.25 = −0.00220848 → **0.997794**. Log-average = (−0.00182285 − 0.00220848)/2 = **−0.00201567** → **0.997986**/week. The published path's geometric mean is **0.99725**, i.e. **0.07%/week below** the rule's output (0.3% cumulatively over four weeks). That shade is the whole of my response to two things: (a) the parser-implied near-term level of 398–411/week, 5–8% below λ₀ × 7 (§5.1), and (b) the matured-case-percentile means of 45.8 and 40.4 over the last two rounds (§3.3). I deliberately keep it small, because both signals are weak and neither is a trend statement.
2. **The newest week is not extrapolated.** r₁ = **−0.394** (Sat–Fri) is the most negative lag-1 autocorrelation measured in this file. A path that extrapolated the +6.6% rebound would put +4 near 530/week; the published +4 is **427**. Symmetry note: last round the same rule refused to extrapolate a *low* week downward, and this round it refuses to extrapolate a *high* week upward — which is why the +1 median (431.2/week-equivalent) sits just **below** the observed 435.
3. **The path decelerates in decline rather than running at a constant ratio.** 0.995 → 0.999 encodes increasing shrinkage toward flat with horizon, which is the right shape when the trend estimate itself is uncertain (regression CI [0.9314, 1.0423] spans about ±5%/week) and when the near-term windows are the ones contaminated by a holiday period whose reporting behaviour is unknown.
4. **I do not impose a turning point.** No peak, floor, plateau or end date is decreed. The path declines very mildly because five of six structural estimates are below 1.0; equally I do not declare a sustained decline — the published 90% band at +4 runs **323–586** new cases/week, spanning "the plateau finally breaks downward toward 320/week" and "the level returns to the late-October 540–590/week".

**Intervention effects.** The repository contains no vaccination-coverage series, no deployment record of any medical countermeasure, no response-capacity indicator and no narrative source. I therefore cannot attribute the autumn plateau, the December dip, or the December rebound to any specific pharmaceutical or non-pharmaceutical intervention, and I neither add a step-change for one nor exclude one within the forecast window. The forecast encodes the observed trajectory empirically through the ratio sequence and attributes it to nothing. This is a limitation of the evidence, stated rather than filled. (Two *reporting* mechanisms are visible in the data and are used below — outcome-reporting throughput against a large unresolved pool, §5.4/§6, and the dip-then-clear of 12-12 … 12-25, §4 — but neither is an intervention.)

### 5.3 Central path for cases — piecewise-exponential integration

λ₀ = **61.8 cases/day** at 12-25. Weekly ratios **0.995 / 0.997 / 0.998 / 0.999** applied to days 0–9, 9–16, 16–23, 23–30; per-day exponent a = ln(r)/7. **The first segment is 9 days long**, so its integral uses length 9.

g₁ = ln 0.995 = **−0.00501254**; g₂ = ln 0.997 = **−0.00300451**; g₃ = ln 0.998 = **−0.00200200**; g₄ = ln 0.999 = **−0.00100050**.
a₁ = **−0.000716077**; a₂ = **−0.000429216**; a₃ = **−0.000286000**; a₄ = **−0.000142929**.
Segment integral from boundary rate R over length L: R × (e^(La) − 1)/a.

| window | days | length | boundary R | factor | new cases |
|---|---|---|---|---|---|
| +1 (12-26 → 01-03) | 0–9 | **9** | 61.80000 | 8.97110 | **554.41** |
| +2 (01-04 → 01-10) | 9–16 | 7 | 61.40300 | 6.98949 | **429.17** |
| +3 (01-11 → 01-17) | 16–23 | 7 | 61.21879 | 6.99301 | **428.10** |
| +4 (01-18 → 01-24) | 23–30 | 7 | 61.09635 | 6.99653 | **427.46** |

Worked checks. 9a₁ = −0.00644469; e^(9a₁) = 0.9935760; (e^(9a₁) − 1)/a₁ = (−0.0064240)/(−0.000716077) = **8.97110**; × 61.8 = **554.414** ✔ (= 61.60/day, 0.3% below λ₀). R(9) = 61.8 × 0.9935760 = **61.40300**; factor₂ = (0.997 − 1)/a₂ = (−0.003)/(−0.000429216) = **6.98949**; × 61.40300 = **429.175**. R(16) = 61.40300 × 0.997 = **61.21879**; factor₃ = (−0.002)/(−0.000286000) = **6.99301**; → **428.104**. R(23) = 61.21879 × 0.998 = **61.09635**; factor₄ = (−0.001)/(−0.000142929) = **6.99653**; → **427.462**.

**Case medians (new): 554 / 429 / 428 / 427.** Total over 30 days = 554.41 + 429.17 + 428.10 + 427.46 = **1839.14** (mean 61.30/day, just below λ₀ ✔).
**Case medians (cumulative):** 14001 + 554 = **14555** → 14984 → 15412 → **15839** (= 14001 + 1838 ✔, where 1838 = 554 + 429 + 428 + 427).

**Sanity benchmark.** The +1 median in weekly-equivalent terms is 554.41 × 7/9 = **431.2/week** — 0.9% below the newest observed Sat–Fri week (435), 2.3% above the 14-day rate (421.5/wk), 3.0% below the 21-day rate (444.3/wk), 1.3% below the 28-day rate (436.8/wk), and 5–8% above the parser-implied 398–411. That placement — just below the newest week, inside the multi-week band, above the (contested, partial) parser reading — is the arithmetic consequence of the standing blend plus a mild declining ratio path, and it is the honest centre of a level that has now been stable at 430–440/week for four weeks despite a one-week wobble in both directions.

**Scenario bracket over the 30-day horizon** (integrals from λ₀ = 61.8/day, +1 window 9 days):

| scenario | new cases | cumulative at 2027-01-24 |
|---|---|---|
| level returns to the newest matched growth (1.06618/week) | ≈ 2134 | ≈ 16135 |
| 28-day mean flat (62.39/day) | ≈ 1872 | ≈ 15873 |
| newest week repeated flat (62.14/day) | ≈ 1864 | ≈ 15865 |
| flat at λ₀ = 61.8/day | 1854 | 15855 |
| **published median path (geo. mean 0.99725/week)** | **1839** | **15839** |
| decline at the 4-week blocks 0.98712/week | ≈ 1803 | ≈ 15804 |
| decline at the 6-week fit 0.98531/week | ≈ 1796 | ≈ 15797 |
| decline at the full-window trend 0.97977/week | ≈ 1775 | ≈ 15776 |
| decline at the 3-week fit 0.94221/week | ≈ 1636 | ≈ 15637 |
| last round's path (0.99325/week from 60.9/day) | ≈ 1797 | ≈ 15798 |

The bracket before uncertainty spans roughly 1636–2134; the published 90% cumulative band at +4 (15480–16369, i.e. 30-day new totals of 1479–2368) comfortably contains it on both sides.

### 5.4 Corroborating indicators

**`national_suspected_cases_in_isolation` — fell hard while confirmations rose.** Sat–Fri weekly means: 11-28 … 12-04 = 1170.6; 12-05 … 12-11 = **1041.9**; 12-12 … 12-18 = 7737/7 = **1105.3**; 12-19 … 12-25 = (909 + 946 + 890 + 929 + 909 + 874 + 846)/7 = 6303/7 = **900.4**. An 18.5% fall in the holding pool in the same week confirmations rose 6.6% is the single most informative corroboration of the "the dip was throughput and it cleared" reading, and it closes the loop on last round's diagnosis. (The 12-26 isolation value of 229 is a clear outlier and is not used.)

**`national_cumulative_recovered_cases` — throughput recovered.** Sat–Fri weekly recoveries: 11-21 … 11-27 **132**; 11-28 … 12-04 **178**; 12-05 … 12-11 **150**; 12-12 … 12-18 **100**; 12-19 … 12-25 **130** (3945 − 3815). **Weekly resolved outcomes** (deaths + recoveries): 382, 442, 436, **325**, **396**. The V-shape across 12-11 → 12-25 in resolution throughput is unmistakable.

**Unresolved confirmed pool** (cases − deaths − recovered): 12668 − 6289 − 3565 = **2814** (12-04); 13158 − 6575 − 3715 = **2868** (12-11); 13566 − 6800 − 3815 = **2951** (12-18); **14001 − 7066 − 3945 = 2990** (12-25). Weekly changes **+54, +83, +39**. New confirmations (435) still exceed resolved outcomes (396), so the pool keeps growing, but more slowly than in the dip week.

**What this means for the death reasoning.** The **resolved-outcome CFR at the anchor is 7066/(7066 + 3945) = 7066/11011 = 0.64172**, and the **unresolved pool of 2990 cases owes ≈ 1919 further deaths** at that ratio (2990 × 0.64172 = 1918.7). Reported weekly deaths at ~245–266 are running at an incremental ratio (0.6115 newest week; 0.5824 over 14 days) still below the resolved-outcome ratio. That is both why a collapse in reported deaths is implausible — the arithmetic floor is far from zero — and why the incremental ratio has headroom without anything new happening epidemiologically.

**Report revision and parser risk.** `outdated_INSP_reports.csv` records five republications, the latest moved 2026-10-05 — an **eleventh clean week**. The `github_parser_conflicts` register has seven new entries (12-19 … 12-25), all of the benign daily-vs-cumulative type described in §0, all resolved `github_retained`, and all of which **corroborate** the curated series to the unit except 12-24 deaths (parser 43, curated 47).

---

## 6. Deaths — level, growth and CFR reasoning (arithmetic)

**Level at the anchor.** Windows ending 12-25 (all endpoints observed):

| k | new deaths | per day |
|---|---|---|
| 28 | 7066 − 6025 = 1041 | 37.179 |
| 21 | 7066 − 6289 = 777 | 37.000 |
| 14 | 7066 − 6575 = **491** | **35.071** |
| 7 | 7066 − 6800 = **266** | **38.000** |

Cross-checks: 491 = 225 + 266 ✔; 777 = 286 + 225 + 266 ✔; 1041 = 264 + 286 + 225 + 266 ✔.

**λ_D = 36.9 deaths/day = 258.5/week**, by the same blend as cases: 0.5 × 38.00000 + 0.3 × 35.07143 + 0.2 × 37.00000 = 19.00000 + 10.52143 + 7.40000 = **36.92143** → **36.9**. Internal check: λ_D/λ₀ = 36.9/61.8 = **0.5971**, inside the band of same-window aggregates (7-day 266/435 = 0.6115; 14-day 491/843 = 0.5824; 21-day 777/1333 = 0.5829; 28-day 1041/1747 = 0.5959). **Corroboration:** λ_D × 7 = 258.5 against the parser-implied Mon–Sun week 12-21 … 12-27 of (7066 + 34 + 26) − 6879 = **247** — 4.4% below, in the same direction as the case corroboration and handled the same way.

**Level spread:** ln(38.000/35.071) = ln(1.083518) = **0.080207**, against the case spread of 0.052748 — a ratio of 1.52. Note the ordering is *non-monotone* in window length this round (38.0, 35.1, 37.0, 37.2), which is the signature of a single noisy week rather than a level step.

**Death growth.**
- **2-week blocks:** 491 vs 550 (= 264 + 286; V(12-11) − V(11-27) = 6575 − 6025 = 550 ✔). Ratio 0.892727; ln = −0.1134742; /2 → **0.94484**/week.
- **3-week blocks:** 777 vs 757 (= 243 + 250 + 264; V(12-04) − V(11-13) = 6289 − 5532 = 757 ✔). Ratio 1.026420; ln = 0.0260771; /3 → **1.00873**/week.
- **4-week blocks:** 1041 vs 967 (= 244 + 230 + 243 + 250; V(11-27) − V(10-30) = 6025 − 5058 = 967 ✔). Ratio 1.076525; ln = 0.0737378; /4 → **1.01861**/week.
- **Full-window (15-step) endpoint trend:** (266/303)^(1/15); ln(0.877888) = −0.1302356; /15 = −0.0086824 → **0.99136**/week.
- **6-week log-linear regression** on Sat–Fri totals (243, 250, 264, 286, 225, 266): ln = 5.4930614, 5.5214609, 5.5759490, 5.6559915, 5.4161004, 5.5834970; Σ = 33.2460602, mean **5.5410100**. Deviations −0.0479486, −0.0195491, +0.0349390, +0.1149815, −0.1249096, +0.0424870 (Σ ≈ 0 ✔). Σ(t−2.5)·dev = +0.1198715 + 0.0293237 − 0.0174695 + 0.0574908 − 0.1873644 + 0.1062175 = **+0.1080696**; slope = 0.1080696/17.5 = **+0.00617541** → **1.00620**/week. Residuals −0.0325101, −0.0102860, +0.0380267, +0.1118938, −0.1341727, +0.0270485 (Σ ≈ 0 ✔); Σr² = **0.03386289**; /4 → **sd = 0.0920/week** (was 0.0963). Slope SE = 0.0920/4.18330 = 0.021993; t₄ = 2.776 → ±0.061053 → slope CI [−0.054878, +0.067228] → ratio CI **[0.9466, 1.0695]** — still straddling flat.
- **4-week regression** (264, 286, 225, 266), t = 0…3: ln mean 5.5578845; deviations +0.0180645, +0.0981070, −0.1417841, +0.0256125; Σ(t−1.5)·dev = −0.0270968 − 0.0490535 − 0.0708921 + 0.0384188 = **−0.1086236**; /5 → slope **−0.02172472** → **0.97851**/week.
- **3-week regression** (286, 225, 266): slope = (5.5834970 − 5.6559915)/2 = **−0.03624725** → **0.96440**/week.
- **Matched newest window:** 266/225 = **1.18222**. **Smoothed matched-weekday trace:** 246.571/248.143 = **0.99367**.
- **Innovation sd.** The fifteen Sat–Fri weekly log changes are −0.237269, −0.305979, +0.258862, +0.030241, −0.061422, +0.189086, −0.045985, −0.044095, −0.059089, +0.054983, +0.028400, +0.054488, +0.080043, −0.239892, **+0.167397**; sum **−0.130233** (= ln(266/303) ✔); mean −0.0086822; Σd² = 0.36369600; Σ(d − mean)² = **0.36256530**, /14 → **sd = 0.1609**. Lag-1 product sum **−0.0720493** → autocovariance −0.00480329; r₁ = −0.00480329/0.02417102 = **−0.199**. The **Mon–Sun** grid extended by d₁₅ = ln(244/251) = −0.028285 gives Σ(d − mean)² = **0.28249358**, /14 → **sd = 0.1421**. Variance-average 2 : 1 in favour of Sat–Fri → (2 × 0.02589752 + 0.02017811)/3 = **0.02399105** → **σ_noise,D = 0.1549**; ratio to the case value 0.1549/0.1357 = **1.141**.

Structural mean of the five window-diverse estimates (full-window 0.99136, 4-week blocks 1.01861, 3-week blocks 1.00873, 6-week fit 1.00620, 4-week fit 0.97851) = 5.00341/5 = **1.00068**; sd of the five = √(0.00099513/4) = **0.0158**. Essentially unchanged from last round's 1.00098, and still straddling flat.

**Crude cumulative CFR:** 6575/13158 = 0.49970 (12-11) · 6800/13566 = 0.50125 (12-18) · **7066/14001 = 0.50468 (12-25)** — the weekly step has widened back to ~0.34pp from 0.16pp, consistent with the death rebound.

**Same-window death:case ratio (Sat–Fri weeks):** 0.5259, 0.5251, 0.5448, 0.5081, 0.6377, 0.5837, 0.5515, **0.6115**. Six-week mean (11-14 … 12-25) = 3.437292/6 = **0.57288**; last three = **0.58221**. Aggregates ending at the anchor: 7-day **0.6115**, 14-day **0.5824**, 21-day **0.5829**, 28-day **0.5959** — simple mean **0.59318**.

**Point estimate 0.587**, built as the mean of three summary measures using different information: the four anchor-ending aggregates' mean (**0.59318**), the λ ratio λ_D/λ₀ (**0.59714**), and the smoothed matched ratio 246.571/432.143 (**0.57058**). (0.59318 + 0.59714 + 0.57058)/3 = 1.76090/3 = **0.58697** → **0.587**. Working band [0.44, 0.64] (lower limb the 10-10 week, upper limb the resolved-outcome CFR). The drifting path is **0.587 / 0.585 / 0.583 / 0.581** — a **−0.002/week** partial reversion. Note the sign flip against last round: last round the newest week's ratio (0.5515) sat *below* the 21-/28-day aggregates so the path drifted up; this round the newest week (0.6115) sits *above* them (0.5829, 0.5959) so it drifts down, toward the same ~0.58 attractor. Same rule, opposite direction — this is the second consecutive round in which the rule reverses, which is itself evidence the ~0.58 attractor is real.

**Lagged (1-week) death:case ratio** — deaths in week *t* against cases in week *t*−1 (Sat–Fri): 0.4044, 0.3513, 0.6080, 0.5188, 0.4682, 0.5329, 0.5531, 0.4535, 0.4957, 0.5548, 0.5605, 0.5366, 0.6908, 0.4592, **0.6520**. Mean of the last seven = 3.94957/7 = **0.56422** → use **0.564**. As in every prior round the lagged ratio is noisier than the same-window ratio, confirming that reported deaths in this series behave close to contemporaneously with confirmations. **Weight 0.25**, as set two rounds ago.

**Resolved-outcome CFR at the anchor:** 7066/(7066 + 3945) = **0.64172**. **Unresolved confirmed pool at 12-25 = 2990 cases**, owing **≈ 1919 further deaths** at that ratio. This is the floor argument that keeps the lower death tail far from zero, and the ceiling argument that keeps the ratio path short of 0.64.

**Central path — three methods, then a blend.**

- *(A) Same-window ratio 0.587 → 0.585 → 0.583 → 0.581 on the unrounded case medians* (windows match exactly, including the 9-day +1): 554.41 × 0.587 = **325.44**; 429.17 × 0.585 = **251.07**; 428.10 × 0.583 = **249.58**; 427.46 × 0.581 = **248.35**. Total **1074.44**.
- *(B) Direct death-series extrapolation* from λ_D = 36.9/day at a **flat** ratio path 1.000/1.000/1.000/1.000. Justification: the structural mean is 1.00068 and the standing two-thirds-to-flat shrink gives e^((1/3) × ln 1.00068) = **1.00023**/week, which is immaterial; the regression CI [0.9466, 1.0695] supports no signal. +1 = 36.9 × 9 = **332.10**; +2 = +3 = +4 = 36.9 × 7 = **258.30**. Total **1107.00**.
- *(C) Lagged ratio 0.564 on the case series shifted back one window.* +1 ← observed cases in the **9** days before the 9-day window (12-17 … 12-25): 14001 − 13445 = **556** → 556 × 0.564 = **313.58**. +2 ← the 7-day-equivalent of the forecast +1 cases (554.41 × 7/9 = 431.21) → **243.20**. +3 ← +2 cases (429.17) → **242.05**. +4 ← +3 cases (428.10) → **241.45**. Total **1040.28**.

The three bracket **1040–1107** over 30 days (a 6.4% span, the tightest in this file; last round 7.6%). Blend with weights **1 / 1 / 0.25**:

+1 = (325.44 + 332.10 + 0.25 × 313.58)/2.25 = 735.935/2.25 = **327.08**
+2 = (251.07 + 258.30 + 0.25 × 243.20)/2.25 = 570.170/2.25 = **253.41**
+3 = (249.58 + 258.30 + 0.25 × 242.05)/2.25 = 568.393/2.25 = **252.62**
+4 = (248.35 + 258.30 + 0.25 × 241.45)/2.25 = 567.013/2.25 = **252.01**

**Death medians (new): 327 / 253 / 253 / 252** (total 1085). **Cumulative:** 7066 → **7393** → **7646** → **7899** → **8151**.

| horizon | days | new deaths | per day | cum. deaths | implied same-window ratio | implied cum. CFR |
|---|---|---|---|---|---|---|
| +1 | 9 | **327** | 36.33 | 7393 | 327/554 = 0.5903 | 7393/14555 = 0.5079 |
| +2 | 7 | **253** | 36.14 | 7646 | 253/429 = 0.5898 | 7646/14984 = 0.5103 |
| +3 | 7 | **253** | 36.14 | 7899 | 253/428 = 0.5911 | 7899/15412 = 0.5125 |
| +4 | 7 | **252** | 36.00 | 8151 | 252/427 = 0.5902 | 8151/15839 = 0.5146 |

Implied same-window ratios 0.590–0.591 sit just above the 0.587–0.581 point path (Method B pulls up) ✔ and inside the 0.5824–0.6115 aggregate band ✔. Implied cumulative CFR rises ~0.22pp/week from 0.50468 and stays far below the 0.64172 resolved-outcome ratio ✔.

**Floor/ceiling sanity.** The +1 median is 36.33/day — 4.4% **below** the last complete week's 38.000/day (the anti-whipsaw rule acting on r₁ = −0.199) and 3.6% above the 14-day 35.071/day. In weekly-equivalent terms it is 327 × 7/9 = **254.3/week**, against the observed 266 and the parser-implied 247 for the overlapping Mon–Sun week — i.e. it sits between them. **Capacity sanity:** the whole 30-day median death total (1085) is well under the ~1919 owed by the unresolved pool alone, so no path here requires newly confirmed cases to die.

---

## 7. Joint distribution, dependence, and interval construction

### 7.1 The one joint distribution, and why ρ comes down to 0.70

I model a single predictive distribution over the four increments as **a shared level-and-trend factor plus window-specific noise**, and read off its marginals. Each path draws (i) a level multiplier on λ₀/λ_D, (ii) a weekly-trend multiplier — both applying to *all four* windows — plus (iii) an independent window-specific shock, which this round carries the holiday-reporting component at +1/+2. The dominant uncertainties are common to all four windows by construction: where the current rate really is (weekday-balanced window readings span ln(63.476/60.214) = **0.0527** for cases and ln(38.000/35.071) = **0.0802** for deaths) and how fast the trend runs (clean structural estimates 0.980–1.012 for cases and 0.979–1.019 for deaths; regression CIs [0.9314, 1.0423] and [0.9466, 1.0695]).

**ρ moves from 0.72 to 0.70**, on three grounds. First, the measured lag-1 autocorrelation on the anchor grid is more negative than ever in **both** metrics: **−0.394** (cases) and **−0.199** (deaths), averaging about −0.30 against last round's ≈ −0.22 — a strong statement that weekly moves are transient rather than persistent level shifts, and the last two weeks (−16.7% then +6.6%) are a live demonstration. Second, the level is much better identified than last round (the four-window spread roughly halved in both metrics), so the *shared* level component is a smaller share of total variance, which mechanically lowers ρ. Third, the holiday component remains anti-correlated across adjacent windows (a New Year dip followed by catch-up), spanning +1 and +2.

A variance decomposition with σ_noise = 0.1357, σ_level = 0.040, σ_trend = 0.033 and window mid-points at 0.643 / 1.786 / 2.786 / 3.786 weeks gives shared covariance σ_level² + σ_trend² m_h m_h′: for (+1, +2) 0.0016 + 0.001089 × 1.148 = 0.002850 against √(0.0224897 × 0.0247132) = 0.023581 → **ρ₁₂ ≈ 0.121**; for (+3, +4) 0.0016 + 0.001089 × 10.549 = 0.013088 against √(0.0286111 × 0.0356240) = 0.031927 → **ρ₃₄ ≈ 0.410**. As in prior rounds I do **not** adopt the decomposition's values, for the standing reasons: it treats the whole measured weekly innovation as transient (part of each shock is a persistent level shift — the October step up, the November wobble and the December down-then-up all demonstrate that), and some of the published σ is level/trend-like in character and therefore shared. **ρ = 0.70 remains the most contestable technical choice after the median path**; relative to ρ = 0.62 it widens the +4 cumulative 90% interval by about 4%.

**Quantiles do not add.** At +1 the cumulative quantile is exactly anchor + the matching `new` quantile (one increment, monotone mapping). At +2…+4 I take the running sum of each quantile's deviation from its median and shrink it, because a sum of imperfectly-correlated deviations has smaller spread than the arithmetic sum of individual spreads. With uniform ρ the factor is √(h + h(h−1)ρ)/h:

- h = 2: √(2 + 2 × 0.70)/2 = √3.40/2 = 1.843909/2 = **0.9220**
- h = 3: √(3 + 6 × 0.70)/3 = √7.20/3 = 2.683282/3 = **0.8944**
- h = 4: √(4 + 12 × 0.70)/4 = √12.40/4 = 3.521363/4 = **0.8803**

Shrink at h = 1 is **1.0000** by construction. (As in prior rounds, the exact unequal-spread computation agrees with the uniform formula to a few parts in 10,000 for both metrics, because the per-window one-sd spreads are nearly proportional: cases ≈ (87.5, 64.1, 69.5, 77.3), deaths ≈ (54.7, 42.4, 43.3, 47.9). The same three factors are therefore used for both metrics.)

Worked example (cases, lo90): per-window deviations from the published medians are 434 − 554 = −120, 340 − 429 = −89, 333 − 428 = −95, 323 − 427 = −104; running sums −120, −209, −304, −408; shrunk by 1.0000 / 0.9220 / 0.8944 / 0.8803 → −120, −192.69 → −193, −271.91 → −272, −359.18 → −359; added to the median cumulatives 14555, 14984, 15412, 15839 → **14435, 14791, 15140, 15480**. Every cumulative cell in the CSV is built this way; the +1 cumulative, with shrink 1.0000, is identically anchor + the +1 `new` quantile.

### 7.2 Width calibration

Each `new` increment is distributed about its median as median × exp(±φ(|z|) · σ · |z|), with σ = σ_L below the median and σ_R above. Percentile-to-z: 5th −1.6449, 10th −1.2816, 15th −1.0364, 20th −0.8416, 25th −0.6745, 30th −0.5244, 35th −0.3853, 40th −0.2533, 45th −0.1257, mirrored above.

**The shoulder-fattening factor φ** (retained unchanged) runs 1.20 at the 45th/55th, 1.19 at 40/60, 1.17 at 35/65, 1.15 at 30/70, 1.13 at 25/75, 1.10 at 20/80, 1.07 at 15/85, 1.04 at 10/90, **1.00 at 5/95**. The effective exponents w = φ·|z| are **0.150840, 0.301427, 0.450801, 0.603060, 0.762185, 0.925760, 1.108948, 1.332864, 1.644900** for the 10%, 20%, …, 90% central intervals.

**Window mid-points** (weeks from the anchor): +1 covers days 0–9, mid-point day 4.5 → **0.643** weeks; +2 days 9–16, mid 12.5 → **1.786**; +3 days 16–23, mid 19.5 → **2.786**; +4 days 23–30, mid 26.5 → **3.786**.

**The holiday-reporting term h, re-timed.** +1 is **2026-12-26 … 2027-01-03** (the Christmas tail plus New Year's Eve and New Year's Day), +2 is **01-04 … 01-10** (the post-holiday catch-up period), +3 is **01-11 … 01-17** (near-routine) and +4 is **01-18 … 01-24** (routine). Routine national surveillance reporting is more variable across such periods — slowdowns followed by catch-up batches — and the resulting dip-then-rebound shows up in these counts as window-specific noise, not as a change in the epidemic. **This repository contains no within-outbreak precedent** (the series begins in 2026), so this is a judgement from general surveillance knowledge, applied **only as extra variance** and never as a shift in any median. I add h = **0.045 / 0.035 / 0.012 / 0.000** in quadrature. +1 carries the largest term this round because it holds *both* the two sub-λ₀ parser days already indicated (§5.1) and the New Year weekend, and because the 12-26 report is demonstrably partial — a reporting system under holiday strain is precisely what both facts describe.

**Base σ for cases.** Two independent derivations, then a 2:1 blend.
- *Variance decomposition.* Window-specific noise **0.1357** (grid-weighted, §5.2). λ₀ level uncertainty **0.040** (was 0.050): the measured weekday-balanced spread is **0.0527**, and that is the full range of four heavily-overlapping window means (≈ 1.5–2 sd), implying an sd of ~0.026–0.035; I publish 0.040, above the implied band, because the parser-implied week sits 5–8% below the blend and that discrepancy is *extra* level uncertainty the window spread does not see. Trend uncertainty **0.033/week** (was 0.038) — still 1.6× the regression slope SE (0.0203) and nearly 3× the 0.0115 spread of the six structural estimates — × weeks to mid-point = 0.021219, 0.058938, 0.091938, 0.124938. Holiday term as above. Root-sum-square (nominal 7-day) → **0.149966, 0.157204, 0.169148, 0.188743**.
- *Regression prediction sd*, s × √(1 + 1/n + k²/Σ(t−t̄)²) with s = 0.0848, n = 6, Σ(t−t̄)² = 17.5 and k = weeks from the regression centre (index 2.5) to each window mid-point (anchor at index 5.5) = 3.643, 4.786, 5.786, 6.786: √-factors 1.387457, 1.573395, 1.754903, 1.948867 → **0.117656, 0.133424, 0.148816, 0.165264**.
- *Window-length adjustment.* The +1 window is **9 days**, so its nominal-7-day σ from both derivations is inflated by √(9/7) = **1.133893**: decomposition 0.149966 → **0.170057**; regression 0.117656 → **0.133412**.

2:1 blend (decomposition weighted double, because the innovation sd rests on 15 points per grid while the regression residual sd rests on six): **0.157842, 0.149277, 0.162371, 0.180917**. Both width cushions remain **removed** (1.00). Published **cases base σ = 0.1578 / 0.1493 / 0.1624 / 0.1809**. Against last round (0.1639/0.1601/0.1761/0.1956) that is a **narrowing of 3.7% / 6.7% / 7.8% / 7.5%** — driven entirely by measured inputs (level spread halved, trend spread cut to a third, residual sd and innovation sd both down), not by any cushion change.

**Base σ for deaths.** Same two derivations with the death numbers.
- *Decomposition:* window noise **0.1549**; level uncertainty **0.050** (was 0.065; measured spread 0.0802, scaled on the same logic as cases and kept at 1.25× the case figure); trend **0.036/week** (was 0.040; still 1.6× the regression SE of 0.0220 and 2.3× the 0.0158 structural spread) × 0.643/1.786/2.786/3.786 = 0.023148, 0.064296, 0.100296, 0.136296; plus the holiday term → nominal **0.170455, 0.178474, 0.191565, 0.212301**; +1 inflated by √(9/7) → **0.193257**.
- *Regression prediction sd* with s_D = 0.0920 and the same √-factors → **0.127646, 0.144752, 0.161451, 0.179296**; +1 inflated → **0.144736**.
- 2:1 blend → **0.177083, 0.167233, 0.181527, 0.201299**. **Standing floor check** (death σ ≥ 1.10 × published case σ = 0.173626, 0.164205, 0.178608, 0.199009): the floor is **clear at all four horizons** (it bound at +3/+4 last round). Published **deaths base σ = 0.1771 / 0.1672 / 0.1815 / 0.2013**, i.e. **−3.1% / −5.5% / −6.3% / −6.5%** on last round.

Right skew is applied as σ_L = 0.945 × base, σ_R = 1.058 × base (σ_R/σ_L = 1.12), unchanged:

| horizon | cases σ_L | cases σ_R | deaths σ_L | deaths σ_R |
|---|---|---|---|---|
| +1 | 0.149161 | 0.166997 | 0.167343 | 0.187354 |
| +2 | 0.141067 | 0.157935 | 0.158035 | 0.176932 |
| +3 | 0.153441 | 0.171789 | 0.171543 | 0.192056 |
| +4 | 0.170967 | 0.191410 | 0.190228 | 0.212974 |

Why these, and why they grow:

1. **Both trends are genuinely two-sided, but less contested than a week ago.** The case regression CI straddles 1.0 ([0.9314, 1.0423]) and so does the death CI ([0.9466, 1.0695]). What changed is the *dispersion of the point estimates*: the six case estimates now agree to within 0.0115 (was 0.0340) and the five death estimates to 0.0158 (was 0.0216). The widths encode "mildly declining cases and flat deaths, now measured off two weeks that moved in opposite directions and cancelled".
2. **Both tails are open, with the right tail slightly fatter.** *Upside:* r₁ = −0.394 and −0.199 say a rebound week is followed by neither persistence nor collapse but by noise; the investigation pool, 147 days stale at the cutoff (13,393 cases, last reported 2026-08-04), with the 2026-07-22 dump (+369 cases / +236 deaths) remains the only precedent for a batch release; INSP demonstrably republishes reports; and a post-New-Year catch-up batch at +2 is a live possibility. *Downside:* five of six case structural estimates are below 1.0; the 3-week case fit is 0.942/week and the 2-week blocks 0.966; the two parser days already indicate 53 cases/day against λ₀ of 61.8; and a deeper New Year slowdown could depress +1 outright. The modest σ_R/σ_L = 1.12 reflects that the batch-confirmation mechanism has no symmetric counterpart, not a directional view.
3. **Growth with horizon is driven by the trend and holiday terms** — the only components scaling with distance from the anchor — plus, at +1 only, the 9-day window length. The 90% width of case `new` runs 296 → 216 → 235 → 263 in absolute counts (non-monotone at +1 purely because the +1 median is 9/7 as large) and **0.534 → 0.503 → 0.549 → 0.616** as a fraction of the median: increasing from +2 onward, with +1 above +2 on the relative measure too because of the New Year term and the long window.

Worked example (+1 cases, median 554.41, σ_L = 0.149161, σ_R = 0.166997): lo90 = 554.41 × e^(−1.644900 × 0.149161) = 554.41 × e^(−0.245361) = 554.41 × 0.782422 = 433.78 → **434**; lo50 = 554.41 × e^(−0.762185 × 0.149161) = 554.41 × e^(−0.113689) = 554.41 × 0.892536 = 494.83 → **495**; hi50 = 554.41 × e^(+0.762185 × 0.166997) = 554.41 × e^(0.127283) = 554.41 × 1.135737 = 629.66 → **630**; hi90 = 554.41 × e^(1.644900 × 0.166997) = 554.41 × e^(0.274691) = 554.41 × 1.316124 = 729.69 → **730**. Every other `new` cell in the CSV is the same operation with that horizon's own median and sds.

### 7.3 Reading the bounds

- **+1 cases lo90 = 434 over 9 days = 48.2/day = 337/week-equivalent**, 0.78 of the newest observed week: below every weekly total in the file except the 375 of late September. The "the New Year period depresses reporting hard and nothing catches up inside the window" corner.
- **+1 cases hi90 = 730 over 9 days = 81.1/day = 568/week-equivalent** — above every weekly total since early September. The "backlog clears again, as it did on 12-19 … 12-25, and keeps going" corner, kept live by the stale investigation pool.
- **+4 cases lo90 = 323/week = 46.1/day**, −25.4% on the anchor-blend rate: a sustained ≈0.927/week decline for four straight weeks — faster than any clean multi-week measurement in the file, though slower than the single 3-week-fit reading of 0.942.
- **+4 cases hi90 = 586/week = 83.7/day**, +35.4% on the anchor rate: roughly a return to the early-September level.
- **+1 deaths lo90 = 248 over 9 days = 27.6/day = 193/week-equivalent** — below every 7-day death rate observed since mid-August. Kept far above zero by the ~1919 deaths owed by the unresolved pool.
- **+1 deaths hi90 = 445 over 9 days = 49.4/day = 346/week-equivalent**, +30% on the current 38.0/day — above any weekly total in the Sat–Fri table (max 303). The corner a post-holiday outcome-reporting catch-up would occupy.
- **A full continuation of the newest week** (435 cases over 7 days → 559.3 over 9) sits between the median (554) and hi10 (569) at +1 — around the **51.8th percentile**, which is the right pricing when r₁ = −0.394 says most of a weekly move is transient and the trend is near flat.
- **A full return to the 28-day mean** (436.8/week → 561.5 over 9 days) sits around the **52.5th percentile**.
- **The parser-implied Mon–Sun week 12-21 … 12-27** (398/week → 511.7 over 9 days) sits between lo40 (507) and lo30 (518) at +1 — around the **32nd percentile**. This is the explicit price I put on the one piece of evidence that disagrees with the level blend: not ignored, not adopted as the median, but located inside the central 40% band.
- **A New Year reporting slowdown of 15%** at +1 (554 × 0.85 = 471) sits between lo70 (470) and lo60 (483) — around the **15.4th percentile**; a 15% catch-up overshoot (637) sits between hi50 (630) and hi60 (647) — around the **77.1st**. Both inside the 80% band, which is the intended effect of the holiday term.
- **Deaths, newest week repeated** (266/week → 342 over 9 days) sits between hi10 (336) and hi20 (346) at +1 — around the **58th percentile**; **λ_D × 9 = 332.1** sits around the **52.8th**.
- **CFR coherence at +4:** hi90 deaths 8506 / hi90 cases 16369 = 0.5196; median 8151/15839 = 0.5146; lo90 7916/15480 = 0.5114. All consistent with a ~0.59 incremental ratio applied to a 0.50468 base, and far below the 0.64172 resolved ceiling. Upper-tail capacity: the +4 hi90 death increment is 8506 − 7066 = **1440**, against ~1919 owed by the unresolved pool alone — feasible.

### 7.4 Published widths (for audit)

- cases new — 90%: 296, 216, 235, 263 · 50%: 135, 99, 107, 120
- cases cumulative — 90%: 296, 472, 668, 889 · 50%: 135, 216, 305, 406
- deaths new — 90%: 197, 144, 155, 174 · 50%: 89, 65, 70, 78
- deaths cumulative — 90%: 197, 314, 444, 590 · 50%: 89, 142, 201, 266

Cumulative widths are strictly increasing with horizon for both metrics. `new` widths dip from +1 to +2 in absolute terms because the +1 window is 9 days rather than 7; relative 90% widths are cases **0.534, 0.503, 0.549, 0.616** and deaths **0.603, 0.569, 0.613, 0.690**.

Comparison with last round, like for like at +4: the cases `new` 90% width moves 277 → **263** absolute and 0.667 → **0.616** relative. Deaths: 176 → **174** absolute, 0.739 → **0.690** relative. The cumulative +4 90% widths move 941 → **889** (cases) and 595 → **590** (deaths).

---

## 8. Key assumptions and limitations

1. **The central case path is near-flat with a mild decline: weekly ratios 0.995 / 0.997 / 0.998 / 0.999, geometric mean 0.99725/week.** The evidence: Sat–Fri weekly case totals 591, 501, 375, 453, 472, 501, 461, 538, 464, 438, 446, 492, 414, 490, 408, **435**; a full-window (15-step) endpoint trend of 0.97977/week; a 6-week log-linear fit of **0.98531** with 95% CI [0.9314, 1.0423]; a 4-week fit of 0.99654 and a 3-week fit of 0.94221; 2-/3-/4-week blocks of 0.96567 / 0.99529 / 0.98712; a smoothed matched-weekday move of 1.01238; a six-estimate structural mean of **0.99274** (median **0.991205**, sd **0.0115**); and a newest matched-window ratio of 1.06618. Applying the standing three-quarters-to-flat rule to both the mean and the median of the six and averaging their logs gives **0.997986**; I publish 0.99725, a deliberate 0.07%/week shade documented in §5.2 judgement 1.
2. **λ₀ = 61.8 cases/day and λ_D = 36.9 deaths/day at 2026-12-25**, each 0.5 × (7-day) + 0.3 × (14-day) + 0.2 × (21-day) rate, all windows ending at the anchor: cases 0.5 × 62.142857 + 0.3 × 60.214286 + 0.2 × 63.476190 = 61.83095; deaths 0.5 × 38.00000 + 0.3 × 35.07143 + 0.2 × 37.00000 = 36.92143. Internal check λ_D/λ₀ = 0.5971, inside the band of same-window aggregates (0.5824–0.6115). **The parser corroboration disagrees mildly this round** (implied 398–411 cases/week against λ₀ × 7 = 432.8; 247 deaths/week against λ_D × 7 = 258.5) and is handled as a shade plus an explicit percentile placement rather than an override — see §5.1 and §7.3.
3. **The weekly grid stays Sat–Fri**, because the anchor is a Friday again. The anchor grid is one day offset from the +2/+3/+4 Mon–Sun forecast windows; both grids are measured fresh and variance-averaged 2 : 1 in favour of Sat–Fri (cases 0.1483 and 0.1062 → **0.1357**; deaths 0.1609 and 0.1421 → **0.1549**). I flag that the Sat–Fri grid is the noisier of the two by 40% (cases) because the recent alternation lands on its cut points, and that keeping the standing 2:1 rule therefore widens the bands relative to an equal-weight choice.
4. **Scoring.** The 2026-12-20 target delivered **431 cases / 244 deaths** (7-day) and **499 / 281** (the 12-15 round's 8-day window); four rounds scored exactly: cases **40.6 / 39.4 / 31.0 / 50.4** (mean **40.4**), deaths **32.1 / 39.2 / 49.2 / 60.0** (mean **45.1**). No 90%-band breach — the twenty-third consecutive clean round. The 12-22 round's +1 is 7/9 observed (55.1 cases / 68.0 deaths on a plain pro-rata) or 9/9 including the parser days (48.5 / 60.0). **What changed as a result:** no death location correction in either direction (45.1 matured, 60–68 open — the location problem of two rounds ago is fully resolved); a small named downward shade on the case ratio path, because two consecutive matured rounds averaged 45.8 and 40.4 and both were issued on a pre-dip level; and the level response otherwise left entirely to the standing blend.
5. **The anti-whipsaw rule is retained and applied symmetrically.** Lag-1 autocorrelation of the weekly log-innovations is **−0.394** (cases, Sat–Fri) and **−0.199** (deaths, Sat–Fri), the most negative readings in this file for both metrics. I therefore do not extrapolate the newest *high* week: the +1 case median (431.2/week-equivalent) sits **below** the observed 435, and the +1 death median (254.3/week-equivalent) sits **below** the observed 266. Last round the same rule refused to extrapolate a low week downward. The rule rests on 15 points per metric per grid and could itself be noise; it is used only to shrink, never to impose oscillation.
6. **The most contestable judgement this round is how much weight to give the two parser days (12-26, 12-27) that the curated series does not carry.** They imply a near-term level 5–8% below the blend. Against them: the reference series reports nothing confirmed on those days; the 12-26 report is demonstrably partial (no recovered value; isolation 229 against a surrounding 846–946); a single week-window is ±15% at one sd; and the standing rule across every prior round is corroboration-only. For them: they are the only information in the repository about the +1 window, and two of its nine days. My resolution — a 0.07%/week ratio shade, a larger +1 holiday variance term, and an explicit 32nd-percentile placement — is a compromise, and a reader who weighted them fully would publish a +1 median nearer 515 than 554, which is my lo30–lo40. The secondary contestable call is **σ_level = 0.040** against a measured range of 0.0527 — raised above the implied band precisely because of this discrepancy.
7. **Both levels are much better identified than a week ago.** Case window readings: 62.14 (7d), 60.21 (14d), 63.48 (21d), 62.39 (28d) — a 5.4% spread, against 10.0% last round. Death readings: 38.00, 35.07, 37.00, 37.18 — an 8.4% spread against 13.8%. That improvement is carried into the width as σ_level (0.040 and 0.050, down from 0.050 and 0.065) and is the main reason the published bands narrow 3–8%.
8. **Deaths use the same three-method blend at the same weights:** (A) same-window ratio 0.587 → 0.581 on the case medians → 1074.4; (B) direct death-series extrapolation at a flat 1.000/week from 36.9/day → 1107.0; (C) the 1-week-lagged ratio 0.564 on the case series shifted back one window → 1040.3. Weighted **1 / 1 / 0.25** → **327 / 253 / 253 / 252**. The three-method span is **6.4%**, the tightest in this file.
9. **Weekly deaths are not capped by weekly new cases:** **2990 confirmed cases were unresolved at 12-25**, owing **≈ 1919 further deaths** at the observed 0.64172 resolved-outcome ratio — well above the 1085 the whole 30-day median path requires and above the +4 hi90 increment of 1440. Conversely this is the ceiling argument: reported weekly deaths cannot run far above the resolved-outcome CFR times reported weekly resolutions for long, which is why the ratio path drifts *down* to ~0.581 rather than chasing the newest week's 0.6115.
10. **No backlog dump explains anything in the window.** The largest single day in the anchor week is **+72 cases (12-20)** and **+47 deaths (12-24)**, unremarkable against the +109 of 11-17 and far from the 2026-07-22 dump (+369 cases / +236 deaths), which remains the only such episode in the file. The anchor week's increments are spread across all seven days (71, 72, 50, 69, 47, 71, 55 cases) rather than concentrated. What the week does show is a **holding-pool drawdown** (isolation weekly mean 1105.3 → 900.4) alongside raised outcome counts — the signature of a cleared confirmation queue, not of a single batch release.
11. **The holiday-reporting term is applied at +1/+2 and is zero at +4.** +1 spans the Christmas tail and New Year, +2 the catch-up period. This repository contains no within-outbreak precedent for how INSP reporting behaves across such a period — the series starts in 2026 — so the term (h = 0.045 / 0.035 / 0.012 / 0.000, in quadrature) is a judgement from general surveillance knowledge, applied **only as extra variance**, never as a shift in any median, and never as a claim about transmission. Two in-repo observations point the same way without quantifying it: the 12-26 report is partial, and both 12-26 and 12-27 reached the pipeline only through the fallback scraper with confirmed columns rejected.
12. **Data-quality status, re-read this round rather than carried forward.** (a) The **anchor day 12-25 is curated-corroborated** (GitHub `latest_date 2026-12-25`, values 14001 / 7066 / 3945 / 846 matching the CSV exactly). (b) The **12-26 and 12-27 rows carry no confirmed values**; the fallback blocks supply 47/34 and 59/26, which the daily-increment convention of the parser identifies as *new-today* figures, used here as corroboration only. (c) **Seven `github_parser_conflicts` entries (12-19 … 12-25)** corroborate the curated increments to the unit on all seven days for cases and six of seven for deaths; **12-24 deaths differ (parser 43, curated 47)**, the only disagreement in the round, resolved in favour of the curated series. (d) The **2026-11-02 gap** and the **blank confirmed columns at 10-07/10-08** fall strictly inside weeks whose endpoints are observed, so every total used is exact. (e) `outdated_INSP_reports.csv` unchanged for an **eleventh** week. (f) The **reporting lag at the anchor is 4 days**, unchanged.
13. **Intervention effects can be neither credited nor excluded from this repository.** There is no vaccination-coverage series, no deployment record of any medical countermeasure, no response-capacity indicator and no narrative source. The forecast encodes the observed trajectory empirically and attributes it to nothing. In particular **I do not claim that the four-week plateau at ~430–440 cases/week reflects any intervention taking effect**, nor that it does not. Where the data were too thin for a defensible statement I say so rather than fill the gap: (a) the cause of the autumn plateau and of the current one; (b) whether the mid-December dip-and-rebound was purely reporting throughput or also carried a real epidemiological signal — the co-movement of four counters and the 18.5% holding-pool drawdown make throughput the better explanation, but I cannot separate the components from this repository; (c) anything about suspected cases or the investigation pool after 2026-08-04 (147 days stale at the cutoff); (d) how INSP reporting behaves over New Year, for which this repository has no precedent at all (handled as variance only, point 11); (e) what the series did on 12-26 … 12-28, which fall inside or before the +1 window, have already happened, and are not in the reference series at the cutoff; (f) whether the 12-26/12-27 pairs are exactly right — the 12-24 four-unit death discrepancy and the partial 12-26 report both show the parser is not infallible.
14. **Dependence between horizons is assumed high and lowered again this round (ρ = 0.70, from 0.72).** Cumulative quantiles are built as anchor + shrunk running sums of the per-window deviations (§7.1), which is why the +4 cumulative 90% interval for cases (889 wide) is narrower than the arithmetic sum of the four `new` 90% intervals (1010) but far wider than a single window's. The decrease rests on the measured r₁ of −0.394 (cases) / −0.199 (deaths), on the shared level component being a smaller share of total variance now that the window spread has halved, and on the holiday term spanning two windows anti-correlatedly. The variance decomposition still implies ρ ≈ 0.12–0.41, and I did not go there for the two reasons stated in §7.1.
15. **The +1 window is 9 days (2026-12-26 … 2027-01-03)**, because the anchor is a Friday and the horizons are Sundays; +2/+3/+4 are clean 7-day Mon–Sun weeks. The extra two days are handled in three places and nowhere else: the integration uses length 9 for the first segment (§5.3); the +1 base σ is inflated by √(9/7) = 1.133893 (§7.2); and Method C uses the **9-day** pre-window case count (556) for the +1 lagged estimate (§6). This is why the +1 `new` median (554) exceeds the +2 median (429) by far more than the trend alone would give.
16. **This forecasts reported *counts* only** — not curve-shape change, not spillover to other countries, not under-ascertainment. Reported confirmed cases are a lower bound on true infections, and nothing here should be read as an estimate of incidence, of true case fatality, or as a statement that the outbreak has peaked, plateaued or resumed growth in transmission terms.

---

## 9. Self-check

- Ordering `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` holds in all 16 rows; all values are non-negative integers. ✔
- `new` covers the **9-day** bridging interval at +1 (2026-12-26 … 2027-01-03, `days_from_anchor` = 9) and clean **7-day** weeks at +2/+3/+4 (01-04 … 01-10, 01-11 … 01-17, 01-18 … 01-24); `days_from_anchor` = 9 / 16 / 23 / 30 by day-of-year subtraction from doy 359 (6 days to 2026-12-31, then +3, +10, +17, +24). ✔
- **+1 cumulative = anchor + +1 new at every one of the 19 quantiles.** Cases: 14001 + (434, 454, 470, 483, 495, 507, 518, 530, 542, 554, 569, 583, 598, 613, 630, 647, 667, 693, 730) = (14435, 14455, 14471, 14484, 14496, 14508, 14519, 14531, 14543, 14555, 14570, 14584, 14599, 14614, 14631, 14648, 14668, 14694, 14731) ✔. Deaths: 7066 + (248, 262, 272, 280, 288, 296, 303, 311, 319, 327, 336, 346, 356, 366, 377, 389, 403, 420, 445) = (7314, 7328, 7338, 7346, 7354, 7362, 7369, 7377, 7385, 7393, 7402, 7412, 7422, 7432, 7443, 7455, 7469, 7486, 7511) ✔
- Cumulative quantiles ≥ anchor everywhere: the minimum case cumulative is 14435 > 14001; the minimum death cumulative is 7314 > 7066. ✔
- Cumulative quantiles non-decreasing across horizons at every one of the 19 levels — verified column by column, e.g. cases lo90 14435 → 14791 → 15140 → 15480; cases median 14555 → 14984 → 15412 → 15839; cases hi90 14731 → 15263 → 15808 → 16369; deaths lo90 7314 → 7520 → 7721 → 7916; deaths median 7393 → 7646 → 7899 → 8151; deaths hi90 7511 → 7834 → 8165 → 8506. ✔
- Cumulative medians = anchor + running sum of `new` medians: cases 14001 + 554 + 429 + 428 + 427 = **15839** ✔; deaths 7066 + 327 + 253 + 253 + 252 = **8151** ✔
- 16 data rows (1 country × 2 metrics × 2 types × 4 horizons) + header; header matches the specified 19-quantile schema exactly. ✔
- Horizon dates are the four Sundays 2027-01-03 / 01-10 / 01-17 / 01-24, all strictly after forecast_date 2026-12-29, weekday verified by day-of-year arithmetic anchored on doy 209 = Tuesday. ✔
- Every current-outbreak figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/outdated_INSP_reports.csv`, or the prior forecast files `forecasts/numbers/2026-12-22.csv`, `2026-12-15.csv`, `2026-12-08.csv`, `2026-12-01.csv`, `2026-11-24.csv` and `reasoning/2026-12-22_numbers-forecast.md`. No figure comes from memory, analogy or any out-of-repo source; the single non-repo input is the holiday-reporting variance term of §7.2/§8.11, flagged as general surveillance knowledge and affecting widths only. No file dated 2026-12-29 was read. ✔
- All arithmetic above was done by hand; no script was written or run to compute any forecast value or intermediate quantity. ✔
