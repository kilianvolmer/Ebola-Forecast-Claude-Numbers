# Numbers forecast — 2026 Bundibugyo Ebola outbreak, DR Congo (reported confirmed counts)

**forecast_date:** 2026-12-15 (Tuesday; from the pipeline runtime contract)
**Information cutoff / shared issue time:** 2026-12-15T06:08Z
**Output CSV:** `forecasts/numbers/2026-12-15.csv` (16 rows, DRC only, 19-quantile schema). No prior `2026-12-15*.csv` existed, so no `_v2` suffix.
**Priors (in-repo; no `prior_forecasts/` mount this run):** `forecasts/numbers/2026-12-08.csv`, `2026-12-01.csv`, `2026-11-24.csv`, `2026-11-17.csv`, `2026-11-10.csv` and `reasoning/2026-12-08_numbers-forecast.md`.

**Headline: the divergence closed, and a target finally matured.** The series now runs to **2026-12-12 (Saturday)** with a 3-day reporting lag; anchor **13210 confirmed cases / 6598 confirmed deaths**. The newest Sun–Sat week reads **452 cases / 266 deaths** against the previous week's **440 / 276**. Both of last round's one-week moves partly reverted, exactly as the measured mean reversion said they would: the −11.5% case week bounced back +2.7%, and the +12.2% death week gave back −3.6%. **Cases are on a genuinely flat plateau (453, 456, 445, 497, 440, 452 over six weeks); deaths are on a slow but statistically clear upward drift (220, 245, 242, 246, 276, 266).**

**The first fully matured scoring round since 2026-11-24.** The 2026-12-06 Sunday target is now observed (474 cases, 302 deaths over 11-30→12-06) and four prior rounds (+1 from 12-01, +2 from 11-24, +3 from 11-17, +4 from 11-10) can be scored exactly. Cases averaged the **59.9th** percentile; deaths averaged the **89.0th**. No 90%-band breach. Full detail and the consequences in §3.

**The changes this round:** λ₀ 64.7 → **64.6** cases/day (−0.2%); λ_D 38.2 → **38.1** deaths/day (−0.3%); the case weekly-ratio path moves from a 0.9980 geometric mean to **0.99975** (essentially flat); the death ratio path from 1.0040 to **1.0080**; the same-window death:case ratio from ~0.570 to **~0.590**; the shrink-toward-flat rule for **deaths only** is relaxed from three-quarters to **two-thirds**, and Method C's blend weight is cut **0.5 → 0.25**, both forced by the death scoring; a new **holiday-reporting variance term** is added at +2/+3/+4 (the windows span Christmas and New Year); case widths narrow **5–11%**, death widths narrow **8–14%** (with the death cushion raised 1.15 → 1.22 to limit that narrowing); ρ falls **0.76 → 0.75**.

**Data-quality status re-read from the metadata this round (not carried forward):**
- **The anchor day 2026-12-12 is curated-corroborated.** `DRC_numerical_data_daily_metadata.json` shows the four live GitHub series at `latest_date: 2026-12-12` with `latest_value` **13210** (confirmed cases), **6598** (confirmed deaths), **3721** (recovered), **1082** (suspected in isolation) — all four identical to the combined CSV's last row (line 205). The `insp_fallback` entry for 2026-12-12 (SitRep **N°212**) has an **empty `values` object** `{}` and its `missing_columns` are the three long-dead suspected-case columns, so it contributed nothing to the confirmed series. Fifth consecutive round with a curated anchor.
- **A new and unusually strong corroboration.** `github_parser_conflicts` now carries one entry per day for **2026-12-06 … 2026-12-12**, each with `preferred_source: github` and a small `parser_value`: cases 82, 48, 68, 81, 68, 53, 52 and deaths 52, 32, 29, 50, 50, 30, 23. Those are **exactly** the daily increments of the curated cumulative series (12840−12758 = 82, 12888−12840 = 48, …, 13210−13158 = 52; 6384−6332 = 52, …, 6598−6575 = 23). The parser is reading the sitreps' "new today" cell while GitHub supplies the cumulative; the two agree to the unit on every one of the seven days of the anchor week. This is the cleanest independent check on a week of data this file has produced, and it is why the level uncertainty is set low this round (§7.2).
- **The 2026-11-02 gap persists** (the series jumps 11-01 → 11-03). It falls only in the interior of the blocks used below, never at an endpoint, so every cumulative difference is exact; nothing is interpolated.
- **The blank confirmed columns at 10-07 and 10-08** sit strictly inside the week 10-04 → 10-10, whose endpoints are observed, so that total (434) is exact.
- **`outdated_INSP_reports.csv` unchanged for a ninth week** — 5 rows, latest moved 2026-10-05. No numbers taken from it.
- **`national_suspected_cases_in_isolation` keeps drifting gently down.** 970, 1013, 1073, 1082, 1053, 1083, 1082 over 12-06 … 12-12 — a Sun–Sat mean of **1050.9** (7356/7), against **1148.4** the week before and **1312.9** the week before that. The late-November surge episode remains closed.
- **Reporting lag at the anchor is 3 days** (12-12 data, 2026-12-15T06:08Z cutoff), unchanged.

---

## 1. Sources actually read (this run)

| File | What I used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative **confirmed** cases & deaths, daily, through **2026-12-12** (last row, line 205); also `national_cumulative_recovered_cases` and `national_suspected_cases_in_isolation`. Rows read: header (line 1) and lines 100–205 |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance; anchor corroboration (`latest_date 2026-12-12`, values 13210 / 6598 / 3721 / 1082); the empty-`values` `insp_fallback` for 12-12 (SitRep N°212); the seven new daily `github_parser_conflicts` entries for 12-06 … 12-12; the stale suspected-case columns (270 @ 2026-08-04, 91 @ 2026-07-11, 13393 @ 2026-08-04) |
| `data/processed/outdated_INSP_reports.csv` | Provenance only — 5 rows, latest `moved_at` 2026-10-05. No number taken from it |
| `forecasts/numbers/2026-12-08.csv` + `reasoning/2026-12-08_numbers-forecast.md` | Prior forecast + method; its +1 target (2026-12-13) is **not yet observed** — scored provisionally in §3.2 |
| `forecasts/numbers/2026-12-01.csv` | +1 target 2026-12-06 — **fully matured**, scored in §3.1 |
| `forecasts/numbers/2026-11-24.csv` | +2 target 2026-12-06 — fully matured |
| `forecasts/numbers/2026-11-17.csv` | +3 target 2026-12-06 — fully matured |
| `forecasts/numbers/2026-11-10.csv` | +4 target 2026-12-06 — fully matured |

I did **not** take any figure from `data/processed/README_bdbv2026_mobility_data.md` (established in prior rounds to contain no case, death or intervention figures; its coverage ends 2025-12-22, before this outbreak). The task forecasts DRC only; other countries enter only through the separate spillover forecast.

There are still **no qualitative/narrative sources in this repository** — no WHO bulletins, no situation-report text, no vaccination-coverage or response-capacity series. Every current-outbreak number below is arithmetic on `DRC_numerical_data_daily.csv`. The sole authority is INSP (the DRC national public-health institute), so there is no inter-organisation disagreement to reconcile; the within-INSP curated-vs-parser conflicts recorded in the metadata are already applied in the combined CSV and, this round, **corroborate** it (see above). **No disagreement with the reference series arises anywhere in this round.**

**Basis:** reported **confirmed** cases and **confirmed** deaths (`national_cumulative_confirmed_cases` / `national_cumulative_confirmed_deaths`). Suspected cases and suspected deaths are **not** included in any forecast figure.

**Safety boundary.** Nothing in this round required, retrieved or restated any laboratory, diagnostic, sample-handling, clinical-treatment, dosing or experimental-design material; the repository contains none and I did not supply any from memory or analogy. This is a population-level count forecast only.

---

## 2. Frame

**Country.** DRC only (`country = DRC`).

**Weekday verification.** 2026 is not a leap year. Cumulative day-of-year offsets: Jan 31, Feb 59, Mar 90, Apr 120, May 151, Jun 181, Jul 212, Aug 243, Sep 273, Oct 304, Nov 334. So Dec d → doy 334 + d. The independent weekday fix carried forward from the Uganda metadata string "Tuesday, 28 July 2026" → **doy 209 is a Tuesday**. By doy subtraction mod 7:

- 2026-12-12 → doy 346; 346 − 209 = 137; 137 mod 7 = 4 → Tue + 4 = **Saturday** (anchor) ✔
- 2026-12-15 → doy 349; 140 mod 7 = 0 → **Tuesday** ✔ (matches the runtime contract)
- 2026-12-20 → doy 354; 145 mod 7 = 5 → **Sunday** ✔
- 2026-12-27 → doy 361; 152 mod 7 = 5 → **Sunday** ✔
- 2027-01-03 → 2026-12-27 + 7 → **Sunday** ✔
- 2027-01-10 → 2027-01-03 + 7 → **Sunday** ✔

The four Sundays strictly after forecast_date are therefore **2026-12-20, 12-27, 2027-01-03 and 2027-01-10**, matching the runtime contract. (2026-12-13 is a Sunday strictly after the anchor but **before** forecast_date, so it is not a horizon; it sits inside the +1 window.)

**Anchor (+0).**

| anchor_date | cum. confirmed cases | cum. confirmed deaths | source |
|---|---|---|---|
| **2026-12-12** (Sat) | **13210** | **6598** | `DRC_numerical_data_daily.csv` last row (line 205); corroborated by `DRC_numerical_data_daily_metadata.json` → GitHub `latest_date 2026-12-12`, `latest_value` 13210 (cases) and 6598 (deaths) |

Both metrics are reported on the same latest date, so one `anchor_date` serves both; 2026-12-12 is the latest date on or before the 2026-12-15T06:08Z cutoff on which either metric is reported.

**`days_from_anchor`** (doy subtraction from 346): 354 − 346 = **8**; 361 − 346 = **15**; 2027-01-03 is 19 days from 12-12 to 12-31 plus 3 = **22**; 2027-01-10 is 19 + 10 = **29**.

So the **+1 `new` figure covers an 8-day bridging interval (2026-12-13 … 2026-12-20)**, and +2/+3/+4 are clean 7-day Mon–Sun weeks (12-21…12-27, 12-28…2027-01-03, 2027-01-04…01-10). Same geometry as last round; handled explicitly in the integration (§5.3) and in the width (§7.2).

**The weekly grid.** The anchor is a Saturday again, so last round's **Sun–Sat** grid is retained unchanged (no re-cut). The measurement grid is one day offset from the +2/+3/+4 Mon–Sun forecast windows; that matters only for the innovation sd, where both grids are measured fresh this round (§5.2).

---

## 3. Scoring the prior forecasts

### 3.1 The 2026-12-06 target — fully matured, four rounds scored

V(11-29) = 12366 / 6082; V(12-06) = 12840 / 6384 → the 7-day window 11-30 → 12-06 delivered **474 confirmed cases** and **302 confirmed deaths** (exact cumulative differences; the endpoints are both observed).

| round | hor. | days_from_anchor | metric | published median | observed | percentile |
|---|---|---|---|---|---|---|
| 12-01 | +1 | 7 | cases | 471 | **474** | **51.5** |
| 12-01 | +1 | 7 | deaths | 247 | **302** | **86.4** |
| 11-24 | +2 | 16 | cases | 436 | **474** | **67.1** |
| 11-24 | +2 | 16 | deaths | 232 | **302** | **92.4** |
| 11-17 | +3 | 22 | cases | 448 | **474** | **60.8** |
| 11-17 | +3 | 22 | deaths | 232 | **302** | **88.9** |
| 11-10 | +4 | 29 | cases | 444 | **474** | **60.3** |
| 11-10 | +4 | 29 | deaths | 223 | **302** | **88.4** |

Percentiles by linear interpolation between the published `loX`/`hiX` columns (which sit at the 5th, 10th, …, 95th percentiles). Worked examples:
- **12-01 +1 cases.** 471 is the median (50th), 481 is hi10 (55th). 474 → 50 + 5 × (474 − 471)/(481 − 471) = 50 + 5 × 0.300 = **51.5**.
- **12-01 +1 deaths.** hi70 = 299 (85th), hi80 = 310 (90th). 302 → 85 + 5 × (302 − 299)/(310 − 299) = 85 + 5 × 3/11 = **86.4**.
- **11-24 +2 deaths.** hi80 = 294 (90th), hi90 = 311 (95th). 302 → 90 + 5 × (302 − 294)/(311 − 294) = 90 + 5 × 8/17 = **92.4**.
- **11-10 +4 cases.** hi20 = 473 (60th), hi30 = 488 (65th). 474 → 60 + 5 × 1/15 = **60.3**.

**No tail breach.** Nothing fell outside any published 90% band (nothing below a 5th or above a 95th percentile) — the twentieth consecutive round with that record intact, and the first in three rounds in which it is confirmed on a *matured* observation.

### 3.2 Provisional check on the 2026-12-08 round (7 of 8 days observed)

Last round's +1 window is 2026-12-06 … 2026-12-13 (8 days). Seven are observed: V(12-12) − V(12-05) = 13210 − 12758 = **452 cases** and 6598 − 6332 = **266 deaths**. Scaling the published quantiles by 7/8 = 0.875:
- **Cases.** Scaled median = 516 × 0.875 = 451.5; scaled hi10 = 529 × 0.875 = 462.9. Observed 452 → 50 + 5 × (452 − 451.5)/(462.9 − 451.5) = **50.2** — essentially perfect.
- **Deaths.** Scaled hi10 = 303 × 0.875 = 265.1 (55th); scaled hi20 = 311 × 0.875 = 272.1 (60th). Observed 266 → 55 + 5 × (266 − 265.1)/(272.1 − 265.1) = **55.6** — much improved.

**A methodological lesson, and the main thing I changed about scoring.** Last round I scored three open windows with a *weekday-corrected* 6-of-7 pro-rata, on the argument that the missing day (Sunday 12-06) is systematically the lowest reporting day. Sunday 12-06 then delivered **+82 cases and +52 deaths** — the largest Sunday in the file, well above the +48…+70 range of the five preceding Sundays. The weekday correction therefore pushed all six provisional percentiles down by roughly 10 points (provisional 39.9/57.8/52.0 cases and 72.7/82.4/79.0 deaths; actual 51.5/67.1/60.8 and 86.4/92.4/88.9). **The weekday share in this series is not stable enough to correct for.** This round I use a plain un-weighted pro-rata for the provisional check above and say so.

### 3.3 Diagnosis

**Cases are in good shape; deaths are the standing problem.** The four matured case percentiles average (51.5 + 67.1 + 60.8 + 60.3)/4 = **59.9** — modestly high but within normal sampling noise for four correlated draws on a single target day, and the independent provisional reading on the 12-08 round is **50.2**. No change to the case machinery is warranted beyond refreshing its inputs.

The four matured death percentiles average (86.4 + 92.4 + 88.9 + 88.4)/4 = **89.0**, and the longer the horizon the worse: +1 at 86.4 rising to +2 at 92.4. Together with last round's three provisional readings (mean 78.0), that is **four consecutive rounds in which reported deaths came in above my median at multi-week horizons**. Crucially, though, the 12-08 round — the first made *after* the late-November death step-up was visible — scores 55.6 provisionally. So the bias is mostly **a level that I was slow to raise**, now largely fixed, plus **a residual tendency to shrink the death trend too hard toward flat**.

**Five readings, each acted on:**

1. **The case level barely moves.** λ₀ was 64.7/day; the realised 7-day rate at the new anchor is 452/7 = **64.571/day**. Rebuilt from the data by the standing blend: **64.6/day** (−0.2%). This is the smallest level revision in any round of this file.
2. **The death level barely moves either.** λ_D was 38.2/day; the realised 7-day rate at the new anchor is 266/7 = **38.000/day**. Rebuilt by the same blend: **38.1/day** (−0.3%). Last round's large raise (35.3 → 38.2) is validated by the data rather than reversed.
3. **Mean reversion worked, in both directions.** The −11.5% case week and the +12.2% death week both partly reverted, which is what the measured lag-1 autocorrelations predicted. r₁ is re-measured this round at **−0.277** (cases) and **−0.144** (deaths) on the Sun–Sat grid, and **−0.149** / (deaths not re-measured on Mon–Sun) — the rule is retained and applied symmetrically.
4. **The death *trend* shrink is relaxed from three-quarters to two-thirds of the way toward flat.** This is the direct response to the 89.0 average. The death structural mean is **1.02444**/week and all five window-diverse estimates are above 1.0; the 6-week regression 95% CI is now **entirely above 1.0** at [1.0111, 1.0667]. Three-quarters-to-flat would publish 1.0061/week; two-thirds publishes **1.0080**/week. I did not go further (to half, 1.0121) because the newest death week *fell* and r₁ is negative.
5. **Method C's weight is cut from 0.5 to 0.25.** The 1-week-lagged-ratio method has been the lowest of the three death methods in every recent round and is the main thing dragging the blended death median below a flat continuation of λ_D. Cutting it to 0.25 raises the published death medians by about 0.7% (302 → 304 at +1; 263 → 265 at +2/+3/+4).

**What I changed as a result.** (1) λ₀ 64.7 → **64.6**; (2) λ_D 38.2 → **38.1**; (3) case ratio path 0.996/0.997/0.999/1.000 → **0.999/1.000/1.000/1.000** (geo. mean 0.9980 → **0.99975**); (4) death ratio path 1.007/1.005/1.003/1.001 → **1.011/1.009/1.007/1.005** (geo. mean 1.0040 → **1.0080**), via the relaxed shrink; (5) same-window death:case ratio 0.570→0.558 raised to **0.590→0.578**; (6) death-blend weights 1/1/0.5 → **1/1/0.25**; (7) a **holiday-reporting variance term** added at +2/+3/+4 (§7.2); (8) case base σ **narrowed 5.4–10.7%**, death base σ **narrowed 8.4–14.1%** after raising the death cushion 1.15 → **1.22**; (9) ρ 0.76 → **0.75**; (10) the provisional scorer reverts to a **plain** pro-rata (no weekday correction) for the reason in §3.2; (11) **retained judgements:** the 07-22 dump stays in the anchor and out of every forward rate; all rate statistics are gap-immune cumulative differences; the anti-whipsaw rule is retained and applied symmetrically; φ is retained unchanged; the 0.945/1.058 skew is retained; the three-method death blend is retained (with reweighting); the 15% case width cushion is retained; **no turning point is imposed**.

---

## 4. The data window used

**Daily flow, 12-05 → 12-12** (12-06 … 12-12 each carry a `github_parser_conflicts` entry whose parser value equals the daily increment shown here — see §0):

| date | wkday | cases | Δ | deaths | Δ | recovered | Δ | isolation |
|---|---|---|---|---|---|---|---|---|
| 12-05 | Sat | 12758 | — | 6332 | — | 3596 | — | 1019 |
| 12-06 | Sun | 12840 | +82 | 6384 | +52 | 3612 | +16 | 970 |
| 12-07 | Mon | 12888 | +48 | 6416 | +32 | 3637 | +25 | 1013 |
| 12-08 | Tue | 12956 | +68 | 6445 | +29 | 3658 | +21 | 1073 |
| 12-09 | Wed | 13037 | +81 | 6495 | +50 | 3671 | +13 | 1082 |
| 12-10 | Thu | 13105 | +68 | 6545 | +50 | 3683 | +12 | 1053 |
| 12-11 | Fri | 13158 | +53 | 6575 | +30 | 3715 | +32 | 1083 |
| **12-12** | **Sat** | **13210** | **+52** | **6598** | **+23** | **3721** | **+6** | **1082** |

Increment check (cases): 82 + 48 + 68 + 81 + 68 + 53 + 52 = **452** = 13210 − 12758 ✔. Deaths: 52 + 32 + 29 + 50 + 50 + 30 + 23 = **266** = 6598 − 6332 ✔. Recovered: 16 + 25 + 21 + 13 + 12 + 32 + 6 = **125** = 3721 − 3596 ✔.

**Complete Sun–Sat weekly totals** (cumulative differences at Saturday endpoints; every blank or missing day falls strictly inside a week, never on an endpoint, so every total is exact):

| week (Sun–Sat) | cases | ratio | deaths | ratio | deaths/cases |
|---|---|---|---|---|---|
| 08-30 → 09-05 | 563 | — | 264 | — | 0.4689 |
| 09-06 → 09-12 | 596 | 1.059 | 300 | 1.136 | 0.5034 |
| 09-13 → 09-19 | 472 | 0.792 | 224 | 0.747 | 0.4746 |
| 09-20 → 09-26 | 395 | 0.837 | 202 | 0.902 | 0.5114 |
| 09-27 → 10-03 | 477 | 1.208 | 213 | 1.054 | 0.4465 |
| 10-04 → 10-10 | 434 | 0.910 | 222 | 1.042 | 0.5115 |
| 10-11 → 10-17 | 477 | 1.099 | 225 | 1.014 | 0.4717 |
| 10-18 → 10-24 | 509 | 1.067 | 280 | 1.244 | 0.5501 |
| 10-25 → 10-31 | 503 | 0.988 | 262 | 0.936 | 0.5209 |
| 11-01 → 11-07 | 453 | 0.901 | 220 | 0.840 | 0.4856 |
| 11-08 → 11-14 | 456 | 1.007 | 245 | 1.114 | 0.5373 |
| 11-15 → 11-21 | 445 | 0.976 | 242 | 0.988 | 0.5438 |
| 11-22 → 11-28 | 497 | 1.117 | 246 | 1.017 | 0.4950 |
| 11-29 → 12-05 | 440 | 0.885 | 276 | 1.122 | 0.6273 |
| **12-06 → 12-12** | **452** | **1.027** | **266** | **0.964** | **0.5885** |

Saturday endpoint values, all read directly from the CSV: V(08-29) = 6041/2911, V(09-05) = 6604/3175, V(09-12) = 7200/3475, V(09-19) = 7672/3699, V(09-26) = 8067/3901, V(10-03) = 8544/4114, V(10-10) = 8978/4336, V(10-17) = 9455/4561, V(10-24) = 9964/4841, V(10-31) = 10467/5103, V(11-07) = 10920/5323, V(11-14) = 11376/5568, V(11-21) = 11821/5810, V(11-28) = 12318/6056, V(12-05) = 12758/6332, **V(12-12) = 13210/6598**.

**Mon–Sun weekly totals** (Sunday endpoints; used only for the innovation sd, §5.2): cases 586, 572, 475, 383, 487, 463, 486, 508, 472, 458, 442, 454, 480, **474**; deaths 276, 284, 222, 192, 224, 233, 221, 285, 239, 228, 239, 239, 250, **302**. Endpoint values V(08-30) = 6100/2950, V(09-06) = 6686/3226, V(09-13) = 7258/3510, V(09-20) = 7733/3732, V(09-27) = 8116/3924, V(10-04) = 8603/4148, V(10-11) = 9066/4381, V(10-18) = 9552/4602, V(10-25) = 10060/4887, V(11-01) = 10532/5126, V(11-08) = 10990/5354, V(11-15) = 11432/5593, V(11-22) = 11886/5832, V(11-29) = 12366/6082, V(12-06) = 12840/6384.

**Trailing-7-day totals**, V(d) − V(d−7), over the anchor week:

| ending | 12-06 | 12-07 | 12-08 | 12-09 | 12-10 | 12-11 | 12-12 |
|---|---|---|---|---|---|---|---|
| cases | 474 | 462 | 472 | 487 | 488 | 490 | **452** |
| deaths | 302 | 294 | 283 | 286 | 287 | 286 | **266** |

Arithmetic: cases 12840−12366 = 474; 12888−12426 = 462; 12956−12484 = 472; 13037−12550 = 487; 13105−12617 = 488; 13158−12668 = 490; 13210−12758 = 452. Deaths 6384−6082 = 302; 6416−6122 = 294; 6445−6162 = 283; 6495−6209 = 286; 6545−6258 = 287; 6575−6289 = 286; 6598−6332 = 266.

**Matched-weekday comparison (all seven days on each side):**
- Cases: anchor week 474 + 462 + 472 + 487 + 488 + 490 + 452 = **3325**, mean **475.000**. Prior week (ending 11-29…12-05) 480 + 471 + 463 + 461 + 441 + 414 + 440 = **3170**, mean **452.857**. Smoothed ratio **1.0489**.
- Deaths: anchor week 302 + 294 + 283 + 286 + 287 + 286 + 266 = **2004**, mean **286.286**. Prior week 250 + 255 + 258 + 266 + 280 + 264 + 276 = **1849**, mean **264.143**. Smoothed ratio **1.0838**.

**Reading the smoothed traces with care — this is the nuance of the round.** Both smoothed ratios are up (+4.9% cases, +8.4% deaths) while both endpoint weeks are much flatter (+2.7% cases, −3.6% deaths). The reason is mechanical: the mean of trailing-7 totals over the anchor week is a triangular-weighted average of daily increments peaking on **12-06**, and 12-06…12-10 (82, 48, 68, 81, 68 = 347 cases) was strong while 12-11…12-12 (53, 52 = 105) was weak, against a prior week whose strength sat on its **last** day (12-05, +90). In other words the within-week weekday pattern *shifted* — exactly the instability that broke my provisional scorer in §3.2. I therefore **down-weight the smoothed estimates this round** rather than treat them as the best "where is the level now" reading, and I say so explicitly in §5.2. The rate ladders are the sounder guide:

- **14-day case rate** (Saturday-ending): 11-07 **68.286**, 11-14 **65.071**, 11-21 **64.357**, 11-28 **67.286**, 12-05 **66.929**, **12-12 63.714** (892/14).
- **28-day case rate:** 11-07 **68.286**, 11-14 **67.143**, 11-21 **66.107**, 11-28 **66.464**, 12-05 **65.643**, **12-12 65.500** (1834/28) — drifting down ~0.2%/step.
- **14-day death rate:** 11-28 **35.143**, 12-05 **37.286**, **12-12 38.714** (542/14) — still climbing.
- **28-day death rate:** 11-28 **34.500**, 12-05 **36.036**, **12-12 36.786** (1030/28).

**My reading: cases are flat at roughly 450–460/week with a very slight downward drift; deaths have settled at a new, higher level of roughly 265–270/week and may still be edging up.** That is what puts the +1 case median at 517 over 8 days (= 452/week-equivalent, identical to the newest week) and the +1 death median at 304 over 8 days (= 266/week-equivalent, identical to the newest week).

---

## 5. Cases — level and growth, with arithmetic

### 5.1 Level at the anchor (2026-12-12)

Weekday-balanced windows ending at the anchor, V(12-12) − V(12-12 − k):

| k (days) | window | new cases | per day |
|---|---|---|---|
| 28 | 11-15 → 12-12 | 1834 | 65.500 |
| 21 | 11-22 → 12-12 | 1389 | 66.143 |
| 14 | 11-29 → 12-12 | **892** | **63.714** |
| 7 | 12-06 → 12-12 | **452** | **64.571** |

Cross-check against the weekly table: 892 = 440 + 452 ✔; 1389 = 497 + 440 + 452 ✔; 1834 = 445 + 497 + 440 + 452 ✔.

**λ₀ = 64.6 cases/day = 452.2/week at 2026-12-12.** Same blend as the last nine rounds: 0.5 × 64.5714 + 0.3 × 63.7143 + 0.2 × 66.1429 = 32.28570 + 19.11429 + 13.22858 = **64.62857** → **64.6**. Taken as-is, no discretionary rounding.

**Level spread:** the four readings run 63.714 … 66.143. ln(66.143/63.714) = ln(1.038123) = 0.038123 − 0.000727 + 0.0000185 = **0.0374**, down sharply from last round's 0.0628. The case level is the best-identified it has been in this file — consistent with the day-by-day parser corroboration noted in §0.

### 5.2 Trend estimates and the noise structure

All blocks are gap-immune cumulative differences ending at the anchor; only multiples of 7 days are weekday-balanced, so those are the ones used.

- **2-week blocks:** 11-29 → 12-12 = 892; 11-15 → 11-28 = 12318 − 11376 = 942 (= 445 + 497 ✔). Ratio 892/942 = 0.946921; ln = −0.053079 − 0.001409 − 0.0000499 = −0.0545379; /2 = −0.0272690 → **0.9731**/week.
- **3-week blocks:** 11-22 → 12-12 = 1389; 11-01 → 11-21 = 11821 − 10467 = 1354 (= 453 + 456 + 445 ✔). Ratio 1389/1354 = 1.025849; ln = 0.025849 − 0.000334 + 0.0000058 = 0.0255208; /3 = 0.0085069 → **1.0085**/week.
- **4-week blocks:** 11-15 → 12-12 = 1834; 10-18 → 11-14 = 11376 − 9455 = 1921 (= 509 + 503 + 453 + 456 ✔). Ratio 1834/1921 = 0.954711; ln = −0.045289 − 0.0010255 − 0.0000310 = −0.0463455; /4 = −0.0115864 → **0.9885**/week.
- **14-step endpoint trend:** (452/563)^(1/14); ln(0.802842) = −0.2231436 + 0.0035462 = −0.2195974; /14 = −0.0156855 → **0.9844**/week.
- **6-week log-linear regression** on Sun–Sat totals (453, 456, 445, 497, 440, 452), t = 0…5. ln = 6.1158921, 6.1224928, 6.0980745, 6.2085900, 6.0867747, 6.1136822; Σ = 36.7455063, mean = **6.1242511**; Σ(t−2.5)² = 17.5. Deviations −0.0083590, −0.0017583, −0.0261766, +0.0843389, −0.0374764, −0.0105689 (Σ ≈ 0 ✔). Σ(t−2.5)·dev = +0.0208975 + 0.0026375 + 0.0130883 + 0.0421695 − 0.0562146 − 0.0264223 = **−0.0038441**; slope = −0.0038441/17.5 = **−0.00021966** → **0.99978**/week.
- **Regression residual sd.** Residuals −0.0089082, −0.0020878, −0.0262864, +0.0844487, −0.0371469, −0.0100198 (Σ ≈ 0 ✔); Σr² = **0.00938657**; /4 = 0.00234664 → **sd = 0.0484/week** (was 0.0596 — much improved). Slope SE = 0.0484/√17.5 = 0.0484/4.183300 = 0.011570; t₄ = 2.776 → ±0.032119 → slope CI [−0.032339, +0.031899] → **weekly-ratio 95% CI [0.9682, 1.0324]**, straddling 1.0 and narrower than last round's [0.9499, 1.0281].
- **4-week regression** (445, 497, 440, 452), t = 0…3: ln mean 6.1267804; deviations −0.0287059, +0.0818096, −0.0400057, −0.0130982; Σ(t−1.5)² = 5; Σ(t−1.5)·dev = 0.0430589 − 0.0409048 − 0.0200029 − 0.0196473 = **−0.0374961**; /5 → slope **−0.00749922** → **0.9925**/week.
- **3-week regression** (497, 440, 452): slope = (ln 452 − ln 497)/2 = (6.1136822 − 6.2085900)/2 = **−0.0474539** → **0.9537**/week.
- **Smoothed matched-weekday trailing-7 week-on-week** (§4): 452.857 → 475.000 = **1.0489**/week.
- **Newest matched window:** 452/440 = **1.0273**.

**Noise structure — both grids measured fresh.** The fourteen week-to-week log changes of the **Sun–Sat** case series are +0.056961, −0.233262, −0.178094, +0.188631, −0.094472, +0.094472, +0.064931, −0.011858, −0.104699, +0.006601, −0.024419, +0.110516, −0.121815, **+0.026908**. Sum = −0.219597 (= ln(452/563) = −0.2195974 ✔); mean = **−0.0156855** (= the 0.9844/week trend ✔). Σd² = 0.18653987; n·mean² = 14 × 0.00024604 = 0.00344456; Σ(d − mean)² = **0.18309531**, /13 → **innovation sd = 0.1187 per week**. Lag-1: Σ of the thirteen consecutive deviation products = **−0.0507746** → autocovariance −0.00362676; r₁ = −0.00362676/0.01307824 = **−0.277**.

The thirteen **Mon–Sun** log changes are −0.024181, −0.185824, −0.215280, +0.240229, −0.050535, +0.048483, +0.044273, −0.073502, −0.030110, −0.035558, +0.026787, +0.055689, −0.012579. Sum = −0.212106 (= ln(474/586) ✔); mean = −0.0163159; Σd² = 0.15758542; n·mean² = 0.00346070; Σ(d − mean)² = **0.15412472**, /12 → **sd = 0.1133**. Lag-1 product sum = **−0.0229217** → autocovariance −0.00176321; r₁ = −0.00176321/0.01185575 = **−0.149**.

*Grid choice.* The +1 window is Sun–Sun (8 days); +2/+3/+4 are Mon–Sun. Neither grid matches everything, so as last round I variance-average 2 : 1 in favour of the anchor-aligned, one-week-fresher Sun–Sat measurement: (2 × 0.01408969 + 0.01283689)/3 = 0.04101627/3 = 0.01367209 → **σ_noise = 0.1169** (was 0.1214).

**Synthesis — the same six structurally distinct, window-diverse estimates as last round:** 14-step endpoint trend **0.9844**, 4-week blocks **0.9885**, 3-week blocks **1.0085**, 6-week fit **0.99978**, 4-week fit **0.9925**, smoothed matched-weekday momentum **1.0489**. Sum = 6.02268; simple mean = **1.00378**; sd of the six = √(0.00281024/5) = **0.0237**. The smoothed estimate is a **+1.9 sd outlier** within the six for the mechanical reason set out in §4, and it alone is what lifts the mean above 1.0: the **median of the six is 0.99615** and the mean of the five excluding it is **0.99474**. The 2-week blocks (0.9731), the 3-week fit (0.9537) and the newest matched window (1.0273) are used as references.

**Central call: weekly ratios 0.999 / 1.000 / 1.000 / 1.000**, geometric mean = e^(−0.0010005/4) = e^(−0.00025013) = **0.99975/week**. Four judgement calls, each named:

1. **The standing three-quarters-to-flat rule is applied to *both* summaries of the six and their results averaged.** Geometric three-quarters from the mean (1.00378): e^(0.25 × 0.0037729) = e^(0.00094323) = **1.00094**. From the median (0.99615): e^(0.25 × (−0.0038574)) = e^(−0.00096435) = **0.99904**. Their log-average is (−0.00096435 + 0.00094323)/2 = −0.00001056 → **0.99999**. The published path's geometric mean is **0.99975**, a hair below that, because 5 of the 6 estimators and both of the shortest clean block comparisons (2-week 0.9731, 4-week 0.9885) sit below 1.0. This is the one place I shade, and it shades down by 0.024% per week — immaterial over four weeks (−0.1% cumulative) but it keeps the sign of the drift aligned with the weight of evidence.
2. **The newest week is not extrapolated, and neither is the smoothed trace.** r₁ = **−0.277** (Sun–Sat) and **−0.149** (Mon–Sun) say weekly case moves are substantially transient; the +2.7% newest week and the +4.9% smoothed move are both read as noise around a flat level. Symmetry note: the same rule is applied to deaths in §6, where it shrinks a measured 1.0244/week structural trend down to 1.0080.
3. **The path is flat, not flattening or steepening.** Unlike the last several rounds there is no systematic split by window length to reconcile: the short-window evidence (2-week 0.9731) is now *below* flat and the medium-window evidence (3-week blocks 1.0085, 6-week fit 0.99978) is at or above it — the opposite of last round's pattern, which is itself a sign that the pattern was noise. A flat path is the honest summary.
4. **I do not impose a turning point.** There is no decreed peak, floor, plateau or end date. The path is flat because the fitted trend is flat. Equally I do not declare decline: the published 90% band at +4 runs **349–603** new cases/week, spanning "the autumn softening resumes to ~350/week" and "growth restarts toward 600/week".

**Intervention effects.** The repository contains no vaccination-coverage series, no deployment record of any medical countermeasure, no response-capacity indicator and no narrative source. I therefore cannot attribute the case plateau, the late-September dip, the October uptick, the November wobble or the December death step-up to any specific pharmaceutical or non-pharmaceutical intervention, and I neither add a step-change for one nor exclude one within the forecast window. The forecast encodes the observed trajectory empirically through the ratio sequence and attributes it to nothing. This is a limitation of the evidence, stated rather than filled. (One mechanism *is* visible in the data and is used in §6 — outcome-reporting throughput against a large unresolved pool — but that is a reporting phenomenon, not an intervention.)

### 5.3 Central path for cases — piecewise-exponential integration

λ₀ = **64.6 cases/day** at 12-12. Weekly ratios **0.999 / 1.000 / 1.000 / 1.000** applied to days 0–8, 8–15, 15–22, 22–29; per-day exponent a = ln(r)/7. **The first segment is 8 days long**, so its integral uses length 8, not 7.

g₁ = ln 0.999 = **−0.00100050**; g₂ = g₃ = g₄ = **0**.
a₁ = g₁/7 = **−0.000142929**; a₂ = a₃ = a₄ = **0**.
Segment integral from boundary rate R over length L: R × (e^(La) − 1)/a (and R × L when a = 0).

| window | days | length | boundary R | factor | new cases |
|---|---|---|---|---|---|
| +1 (12-13 → 12-20) | 0–8 | **8** | 64.60000 | 7.99543 | **516.50** |
| +2 (12-21 → 12-27) | 8–15 | 7 | 64.52618 | 7.00000 | **451.68** |
| +3 (12-28 → 01-03) | 15–22 | 7 | 64.52618 | 7.00000 | **451.68** |
| +4 (01-04 → 01-10) | 22–29 | 7 | 64.52618 | 7.00000 | **451.68** |

Worked check of the +1 factor: 8a₁ = −0.00114343; e^(−0.00114343) = 0.99885722; (e^(8a₁) − 1)/a₁ = (−0.00114278)/(−0.000142929) = **7.99543**; × 64.6 = **516.503** ✔ (= 64.56/day, 0.06% below λ₀). R(8) = 64.6 × 0.99885722 = **64.52618**; thereafter the ratio is 1.000 so R is constant and each 7-day integral is 64.52618 × 7 = **451.683**.

**Case medians (new): 517 / 452 / 452 / 452.** Total over 29 days = 516.50 + 3 × 451.68 = **1871.55** (mean 64.54/day, just below λ₀ ✔).
**Case medians (cumulative):** 13210 + 517 = **13727** → 14179 → 14631 → **15083** (= 13210 + 1873 ✔, where 1873 = 517 + 452 + 452 + 452).

**Sanity benchmark.** The +1 median in weekly-equivalent terms is 516.50 × 7/8 = **451.9/week** — within 0.03% of the newest observed week (452) and of 8 days at the newest week's rate (452 × 8/7 = 516.6). Against the six-week mean of Sun–Sat totals (2743/6 = **457.2**), the 4-week mean (1834/4 = **458.5**), the 3-week mean (1389/3 = **463.0**) and the 2-week mean (892/2 = **446.0**), the path sits just below all the multi-week means except the 2-week. That placement is the arithmetic consequence of the 0.5 weight the standing blend puts on the newest week.

**Scenario bracket over the 29-day horizon** (integrals from λ₀ = 64.6/day, +1 window 8 days):

| scenario | new cases | cumulative at 2027-01-10 |
|---|---|---|
| growth at the smoothed trace 1.0489/week | ≈ 2071 | ≈ 15281 |
| growth at the 3-week blocks 1.0085/week | ≈ 1907 | ≈ 15117 |
| flat at λ₀ = 64.6/day | 1873 | 15083 |
| **published median path (geo. mean 0.99975/week)** | **1872** | **15083** |
| decline at the 4-week blocks 0.9885/week | ≈ 1832 | ≈ 15042 |
| decline at the 14-step trend 0.9844/week | ≈ 1814 | ≈ 15024 |
| decline at the 2-week blocks 0.9731/week | ≈ 1772 | ≈ 14982 |
| last round's path (0.9980/week from 64.7/day) | ≈ 1865 | ≈ 15075 |

The bracket before uncertainty spans roughly 1772–2071; the published 90% cumulative band at +4 (14740–15571, i.e. 29-day new totals of 1530–2361) comfortably contains it.

### 5.4 Corroborating indicators

**`national_suspected_cases_in_isolation` — stable, gently falling, not a width driver.** Sun–Sat weekly means: 11-15…11-21 = 13212/7 = **1887.4**; 11-22…11-28 = 9190/7 = **1312.9**; 11-29…12-05 = 8039/7 = **1148.4**; 12-06…12-12 = (970 + 1013 + 1073 + 1082 + 1053 + 1083 + 1082) = 7356/7 = **1050.9**. The late-November surge is fully unwound and the pool continues to drift down ~8.5% week-on-week. **No width adjustment either way.**

**`national_cumulative_recovered_cases` — throughput fell back.** Sun–Sat weekly recoveries: 11-01…11-07 **116**; 11-08…11-14 **143**; 11-15…11-21 **182**; 11-22…11-28 **141**; 11-29…12-05 **190**; 12-06…12-12 **125** (3721 − 3596). **Weekly resolved outcomes** (deaths + recoveries): 336, 388, 424, 387, **466**, **391**. So last round's "resolution throughput at its highest in the file" was a one-week spike, not a new plateau.

**Unresolved confirmed pool** (cases − deaths − recovered): 10467 − 5103 − 2824 = **2540** (10-31); **2657** (11-07); **2725** (11-14); **2746** (11-21); **2856** (11-28); 12758 − 6332 − 3596 = **2830** (12-05); 13210 − 6598 − 3721 = **2891** (12-12). Weekly changes **+117, +68, +21, +110, −26, +61**. Last round's single week of pool shrinkage has reversed; the pool is back to slow growth. New confirmations (452) again exceed resolved outcomes (391).

**What this means for the death reasoning, and how it differs from last round.** Last round I read the death step-up as outcome-reporting throughput catching up with the backlog, and inferred from a shrinking pool that the elevated rate could persist. The pool is growing again, so that specific inference is withdrawn. What survives is the arithmetic ceiling and floor: the **resolved-outcome CFR at the anchor is 6598/(6598 + 3721) = 6598/10319 = 0.63940**, and the **unresolved pool of 2891 cases owes ≈ 1848 further deaths** at that ratio (2891 × 0.63940 = 1848.5). Reported weekly deaths at ~266 are running at an incremental ratio (0.5885) comfortably below the resolved-outcome ratio, which is both why a collapse in reported deaths is implausible and why the incremental ratio has room to keep edging up without anything new happening epidemiologically.

**Report revision and parser risk.** `outdated_INSP_reports.csv` records five republications, the latest moved 2026-10-05 — a **ninth clean week**. The `github_parser_conflicts` register has seven new entries (12-06 … 12-12), all of the benign daily-vs-cumulative type described in §0, all resolved `github_retained`, and all of which **corroborate** the curated series to the unit.

---

## 6. Deaths — level, growth and CFR reasoning (arithmetic)

**Level at the anchor.** Windows ending 12-12 (all endpoints observed):

| k | new deaths | per day |
|---|---|---|
| 28 | 6598 − 5568 = 1030 | 36.786 |
| 21 | 6598 − 5810 = 788 | 37.524 |
| 14 | 6598 − 6056 = **542** | **38.714** |
| 7 | 6598 − 6332 = **266** | **38.000** |

Cross-check: 542 = 276 + 266 ✔; 788 = 246 + 276 + 266 ✔; 1030 = 242 + 246 + 276 + 266 ✔.

**λ_D = 38.1 deaths/day = 266.7/week**, by the same blend as cases: 0.5 × 38.0000 + 0.3 × 38.7143 + 0.2 × 37.5238 = 19.00000 + 11.61429 + 7.50476 = **38.11905** → **38.1**. Internal check: λ_D/λ₀ = 38.1/64.6 = **0.5898**, inside the band of same-window aggregates (7-day 266/452 = 0.5885; 14-day 542/892 = 0.6076; 21-day 788/1389 = 0.5673; 28-day 1030/1834 = 0.5616). **Level spread:** ln(38.714/36.786) = ln(1.052409) = 0.052409 − 0.001373 + 0.0000480 = **0.0511**, down from 0.0900 — but still 1.37× the case spread, and still monotone in window length (the signature of a level that has stepped up).

**Death growth.**
- **2-week blocks:** 542 vs 488 (= 242 + 246; V(11-28) − V(11-14) = 6056 − 5568 = 488 ✔). Ratio 1.110656; ln = 0.110656 − 0.0061224 + 0.0004516 − 0.0000375 = 0.1049477; /2 → **1.0539**/week.
- **3-week blocks:** 788 vs 707 (= 220 + 245 + 242; V(11-21) − V(10-31) = 5810 − 5103 = 707 ✔). Ratio 1.114569; ln = 0.1084642; /3 → **1.0368**/week.
- **4-week blocks:** 1030 vs 1007 (= 280 + 262 + 220 + 245; V(11-14) − V(10-17) = 5568 − 4561 = 1007 ✔). Ratio 1.022840; ln = 0.0225832; /4 → **1.0057**/week.
- **14-step endpoint trend:** (266/264)^(1/14); ln(1.0075758) = 0.0075472; /14 = 0.00053909 → **1.0005**/week.
- **6-week log-linear regression** on Sun–Sat totals (220, 245, 242, 246, 276, 266): ln = 5.3936276, 5.5012582, 5.4889377, 5.5053315, 5.6204009, 5.5834967; Σ = 33.0930526, mean **5.5155088**. Deviations −0.1218812, −0.0142506, −0.0265711, −0.0101773, +0.1048921, +0.0679879 (Σ ≈ 0 ✔). Σ(t−2.5)·dev = +0.3047030 + 0.0213759 + 0.0132856 − 0.0050887 + 0.1573382 + 0.1699698 = **+0.6615838**; slope = 0.6615838/17.5 = **+0.03780479** → **1.0385**/week. Residuals −0.0273692, +0.0424566, −0.0076687, −0.0290797, +0.0481849, −0.0265241 (Σ ≈ 0 ✔); Σr² = **0.00648138**; /4 → **sd = 0.0403/week** (was 0.0787 — halved). Slope SE = 0.0403/4.18330 = 0.0096336; t₄ = 2.776 → ±0.0267429 → slope CI [0.0110619, 0.0645477] → ratio CI **[1.0111, 1.0667]** — **entirely above 1.0**, the first time either metric has produced a regression CI excluding flat.
- **4-week regression** (242, 246, 276, 266): ln mean 5.5495417; deviations −0.0606040, −0.0442102, +0.0708592, +0.0339550; Σ(t−1.5)·dev = 0.0909060 + 0.0221051 + 0.0354296 + 0.0509325 = **0.1993732**; /5 → slope **+0.03987464** → **1.0407**/week.
- **3-week regression** (246, 276, 266): slope = (5.5834967 − 5.5053315)/2 = **+0.0390826** → **1.0399**/week.
- **Matched newest window:** 266/276 = **0.9638**. **Smoothed matched-weekday trace:** 286.286/264.143 = **1.0838**.
- **Innovation sd.** The fourteen Sun–Sat weekly log changes are +0.127834, −0.292136, −0.103378, +0.053024, +0.041386, +0.013424, +0.218689, −0.066445, −0.174717, +0.107630, −0.012321, +0.016394, +0.115069, **−0.036902**; sum **+0.0075509** (= ln(266/264) ✔); mean +0.00053935; Σd² = 0.22644981; Σ(d − mean)² = **0.22644574**, /13 → **sd = 0.1320**. Lag-1 product sum **−0.0325082** → autocovariance −0.00232202; r₁ = −0.00232202/0.01617470 = **−0.144**. The thirteen **Mon–Sun** log changes give Σ(d − mean)² = **0.24788320**, /12 → **sd = 0.1437**. Variance-average 2 : 1 in favour of Sun–Sat → (2 × 0.0174240 + 0.0206497)/3 = 0.01849923 → **σ_noise,D = 0.1360**; ratio to the case value 0.1360/0.1169 = **1.163**.

Structural mean of the five window-diverse estimates (14-step 1.0005, 4-week blocks 1.0057, 3-week blocks 1.0368, 6-week fit 1.0385, 4-week fit 1.0407) = 5.1222/5 = **1.02444**; sd of the five = √(0.00153915/4) = **0.0196**. **All five are above 1.0 for the second round running.**

**Crude cumulative CFR:** 6056/12318 = 0.49163 (11-28) · 6332/12758 = 0.49632 (12-05) · **6598/13210 = 0.49947 (12-12)** — the step has eased to ~0.32pp/week from last week's ~0.47pp.

**Same-window death:case ratio (Sun–Sat weeks):** 0.5209, 0.4856, 0.5373, 0.5438, 0.4950, 0.6273, **0.5885**. Six-week mean (11-01 … 12-06) = 3.2775/6 = **0.54625**; last three = **0.57027**. Aggregates ending at the anchor: 7-day **0.5885**, 14-day **0.6076**, 21-day **0.5673**, 28-day **0.5616** — simple mean **0.58125**.

**Point estimate 0.590**, built as the mean of three summary measures that use different information: the four anchor-ending aggregates' mean (**0.58125**), the λ ratio λ_D/λ₀ (**0.5898**), and the smoothed matched ratio 286.286/475.000 (**0.60271**). (0.58125 + 0.5898 + 0.60271)/3 = 1.77376/3 = **0.59125** → **0.590**. Working band [0.49, 0.64] (lower limb the 11-07 week, upper limb the resolved-outcome CFR). The drifting path is set at **0.590 / 0.586 / 0.582 / 0.578** — the same −0.004/week partial reversion toward the 21–28-day aggregates (~0.565) that last round used. (Last round it was 0.570 → 0.558; the realised newest week was 0.5885, so a ~2pp raise is warranted — a much smaller correction than last round's 4.5pp, which is itself evidence the ratio is settling.)

**Lagged (1-week) death:case ratio** — deaths in week t against cases in week t−1 (Sun–Sat): 0.4654, 0.5184, 0.5870, 0.5147, 0.4374, 0.5408, 0.5307, 0.5528, 0.5553, **0.6045** (266/440). Mean of the last seven = 3.7362/7 = **0.53374** → use **0.534**. As in every prior round the lagged ratio is noisier than the same-window ratio, confirming that reported deaths in this series behave close to contemporaneously with confirmations. **Down-weighted harder than before (0.25, not 0.5) — see §3.3 reading 5.**

**Resolved-outcome CFR (at the anchor):** 6598/(6598 + 3721) = **0.63940**. **Unresolved confirmed pool at 12-12 = 2891 cases**, which at that eventual ratio alone owes **≈ 1848 further deaths**. This is why a collapse in reported deaths is implausible and why the lower death tail, though wide, stays far from zero.

**Central path — three methods, then a blend.**

- *(A) Same-window ratio 0.590 → 0.586 → 0.582 → 0.578 on the unrounded case medians* (windows match exactly, including the 8-day +1): 516.503 × 0.590 = **304.74**; 451.683 × 0.586 = **264.69**; 451.683 × 0.582 = **262.88**; 451.683 × 0.578 = **261.07**. Total **1093.38**.
- *(B) Direct death-series extrapolation* from λ_D = 38.1/day at the death ratio path **1.011 / 1.009 / 1.007 / 1.005** (geometric mean e^(0.0318627/4) = **1.0080**/week). This is the standing rule **relaxed from three-quarters to two-thirds of the way from the structural mean to flat**, per §3.3: e^((1/3) × ln 1.02444) = e^(0.3333 × 0.0241462) = **1.00808** ✔. g: +0.01093994, +0.00895967, +0.00697561, +0.00498754; a: +0.001562849, +0.001279953, +0.000996516, +0.000712506. Factors 8.05020 (8 days), 7.03150, 7.02447, 7.01749; boundary rates 38.1000, 38.5794, 38.9266, 39.1991 → **306.71**, **271.27**, **273.44**, **275.08**. Total **1126.50**.
- *(C) Lagged ratio 0.534 on the case series shifted back one window.* +1 ← observed cases in the **8** days before the 8-day window (12-05 … 12-12): 13210 − 12668 = **542** → 542 × 0.534 = **289.43**. +2 ← the 7-day-equivalent of the forecast +1 cases (516.503 × 7/8 = 451.94) → **241.34**. +3 ← +2 cases (451.683) → **241.20**. +4 ← +3 cases (451.683) → **241.20**. Total **1013.17**.

The three bracket **1013–1127** over 29 days (an 11.2% span, down from last round's 13.7%): "deaths follow cases" (A) and "deaths follow their own series" (B) have converged to within 3%, because the two series moved together this week. Blend with weights **1 / 1 / 0.25** (A and B are the structurally distinct extremes; C shares its case input with A, is the noisier alignment, and is the method the §3.1 scoring indicts):

+1 = (304.74 + 306.71 + 0.25 × 289.43)/2.25 = 683.81/2.25 = **303.91**
+2 = (264.69 + 271.27 + 0.25 × 241.34)/2.25 = 596.29/2.25 = **265.02**
+3 = (262.88 + 273.44 + 0.25 × 241.20)/2.25 = 596.62/2.25 = **265.16**
+4 = (261.07 + 275.08 + 0.25 × 241.20)/2.25 = 596.45/2.25 = **265.09**

**Death medians (new): 304 / 265 / 265 / 265** (total 1099). **Cumulative:** 6598 → **6902** → **7167** → **7432** → **7697**.

| horizon | days | new deaths | per day | cum. deaths | implied same-window ratio | implied cum. CFR |
|---|---|---|---|---|---|---|
| +1 | 8 | **304** | 38.00 | 6902 | 304/517 = 0.5880 | 6902/13727 = 0.5028 |
| +2 | 7 | **265** | 37.86 | 7167 | 265/452 = 0.5863 | 7167/14179 = 0.5055 |
| +3 | 7 | **265** | 37.86 | 7432 | 265/452 = 0.5863 | 7432/14631 = 0.5080 |
| +4 | 7 | **265** | 37.86 | 7697 | 265/452 = 0.5863 | 7697/15083 = 0.5103 |

Implied same-window ratios 0.586–0.588 sit just below the 0.590 point estimate ✔, inside the 0.5616–0.6076 aggregate band ✔. Implied cumulative CFR rises ~0.25pp/week from 0.49947 and stays far below the 0.63940 resolved-outcome ratio ✔.

**Floor/ceiling sanity:** the +1 median is 38.00/day — **exactly** the last complete week's rate — against 38.71 over 14 days, 37.52 over 21 and 36.79 over 28. In weekly-equivalent terms the +1 median is 266.0/week, i.e. **identical to the observed 266** and 7.1% below the smoothed level of 286.3. That placement is deliberately central rather than conservative, which is the change the §3.1 scoring demands. **Capacity sanity:** the whole 29-day median death total (1099) is well under the ~1848 owed by the unresolved pool alone, so no path here requires newly reported cases to die.

---

## 7. Joint distribution, dependence, and interval construction

### 7.1 The one joint distribution, and why ρ comes down to 0.75

I model a single predictive distribution over the four increments as **a shared level-and-trend factor plus window-specific noise**, and read off its marginals. Each path draws (i) a level multiplier on λ₀/λ_D, (ii) a weekly-trend multiplier, both applying to *all four* windows, plus (iii) an independent window-specific shock (which this round also carries the holiday-reporting component at +2/+3/+4). The dominant uncertainties — where the current rate really is (the weekday-balanced window readings span ln(66.143/63.714) = 0.0374 for cases and ln(38.714/36.786) = 0.0511 for deaths) and how fast the trend actually runs (clean structural estimates span 0.984–1.049 for cases and 1.001–1.041 for deaths; regression CIs [0.9682, 1.0324] and [1.0111, 1.0667]) — are by construction common to all four windows.

**ρ moves from 0.76 down to 0.75**, on two grounds. First, the measured lag-1 autocorrelations are a touch more negative than last round: −0.277 (Sun–Sat) and −0.149 (Mon–Sun) average to **−0.213**, against last round's ≈ −0.20. Second, the new holiday-reporting component is, if anything, **anti-correlated** across adjacent windows (a Christmas reporting dip is typically followed by a catch-up), so the extra variance it adds at +2/+3/+4 should not be treated as shared. Neither consideration is large; both point the same way.

A variance decomposition with σ_noise = 0.1169, σ_level = 0.045, σ_trend = 0.030 and window mid-points at 0.571 / 1.643 / 2.643 / 3.643 weeks gives shared covariance σ_level² + σ_trend² m_h m_h′: for (+1, +2) 0.002025 + 0.0009 × 0.938 = 0.002869 against √(0.01598405 × 0.02014511) = 0.017944 → **ρ₁₂ ≈ 0.160**; for (+3, +4) 0.002025 + 0.0009 × 9.628 = 0.010690 against √(0.02447751 × 0.02885991) = 0.026578 → **ρ₃₄ ≈ 0.402**. As in prior rounds I do **not** go to the decomposition's values, for the same two stated reasons: the decomposition treats the whole measured weekly innovation as transient (part of each shock is a persistent level shift — the October step up, the November step down and the December death step up all demonstrate that), and the published σ carries a 15%/22% cushion above the decomposition (§7.2) which is level/trend-like in character and therefore shared. **ρ = 0.75 remains the most contestable technical choice after the median trend**; relative to ρ = 0.70 it widens the +4 cumulative 90% interval by about 3%.

**Quantiles do not add.** At +1 the cumulative quantile is exactly anchor + the matching `new` quantile (one increment, monotone mapping). At +2…+4 I take the running sum of each quantile's deviation from the median and shrink it, because a sum of imperfectly-correlated deviations has smaller spread than the arithmetic sum of individual spreads. Per-window one-sd spreads (median × base σ) are **not** equal — for cases s = (67.62, 62.13, 68.66, 74.92) — so I computed the shrink factors from the actual spreads:

- h = 2: Σs = 129.75; Σs² = 8432.8; 2ρ·s₁s₂ = 1.5 × 4201.2 = 6301.8; sd = √14734.5 = 121.39 → shrink **0.9355**
- h = 3: Σs = 198.41; Σs² = 13147.0; 1.5 × (4201.2 + 4643.0 + 4265.7) = 19664.8; sd = √32811.8 = 181.14 → shrink **0.9130**
- h = 4: Σs = 273.33; Σs² = 18760.4; 1.5 × 27975.5 = 41963.3; sd = √60723.7 = 246.42 → shrink **0.9015**

(The uniform-ρ formula √(h + h(h−1)ρ)/h gives 0.93541, 0.91287, 0.90139 — agreement to 2 parts in 10,000, so the same three factors are used for deaths, whose relative spread profile is nearly identical: s = (47.03, 42.81, 47.68, 52.78).) Shrink at h = 1 is **1.0000** by construction.

Worked example (cases, lo90): per-window deviations from the published medians are 421 − 517 = −96, 365 − 452 = −87, 357 − 452 = −95, 349 − 452 = −103; running sums −96, −183, −278, −381; shrunk by 1.0000 / 0.9355 / 0.9130 / 0.9015 → −96, −171.20 → −171, −253.81 → −254, −343.47 → −343; added to the median cumulatives 13727, 14179, 14631, 15083 → **13631, 14008, 14377, 14740**. Every cumulative cell in the CSV is built this way (the +1 cumulative, with shrink 1.0000, is identically anchor + the +1 `new` quantile).

### 7.2 Width calibration

Each `new` increment is distributed about its median as median × exp(±φ(|z|) · σ · |z|), with σ = σ_L below the median and σ_R above. Percentile-to-z: 5th −1.6449, 10th −1.2816, 15th −1.0364, 20th −0.8416, 25th −0.6745, 30th −0.5244, 35th −0.3853, 40th −0.2533, 45th −0.1257, mirrored above.

**The shoulder-fattening factor φ** (retained unchanged) runs 1.20 at the 45th/55th, 1.19 at 40/60, 1.17 at 35/65, 1.15 at 30/70, 1.13 at 25/75, 1.10 at 20/80, 1.07 at 15/85, 1.04 at 10/90, **1.00 at 5/95**. The effective exponents w = φ·|z| are **0.150840, 0.301427, 0.450801, 0.603060, 0.762185, 0.925760, 1.108948, 1.332864, 1.644900** for the 10%, 20%, …, 90% central intervals.

**Window mid-points** (weeks from the anchor): +1 covers days 0–8, mid-point day 4 → **0.571** weeks; +2 days 8–15, mid-point 11.5 → **1.643**; +3 days 15–22, mid-point 18.5 → **2.643**; +4 days 22–29, mid-point 25.5 → **3.643**.

**New this round: a holiday-reporting term h.** The +2 window is **2026-12-21 … 12-27** (contains Christmas), +3 is **12-28 … 2027-01-03** (contains New Year) and +4 is **2027-01-04 … 01-10** (the post-holiday catch-up period). Routine national surveillance reporting is more variable across such periods — slowdowns followed by catch-up batches — and the resulting dip-then-rebound would show up in these counts as window-specific noise, not as a change in the epidemic. **This repository contains no within-outbreak precedent** (the series begins in 2026, so there is no previous Christmas in it), so this is a judgement from general surveillance knowledge, applied only as extra *variance* and never as a shift in any median. I add h = **0 / 0.045 / 0.050 / 0.035** in quadrature at +1/+2/+3/+4 — modest against σ_noise ≈ 0.117–0.136. Without it the case σ would have narrowed by 10–12% at every horizon rather than 5–11%.

**Base σ for cases.** Two independent derivations, then a 2:1 blend.
- *Variance decomposition.* Window-specific noise **0.1169** (grid-weighted, §5.2). λ₀ level uncertainty **0.045** — the measured weekday-balanced spread is 0.0374, and I publish a little above it because that spread is a 4-point range statistic that halved in one week and because of the 3-day reporting lag. Trend uncertainty **0.030/week** — above the regression slope SE (0.0116) and above the 0.0237 spread of the six structural estimates. × weeks to window mid-point = 0.01713, 0.04929, 0.07929, 0.10929. Holiday term as above. Root-sum-square (nominal 7-day) → **0.126428, 0.141934, 0.156453, 0.169882**.
- *Regression prediction sd*, s × √(1 + 1/n + k²/Σ(t−t̄)²) with s = 0.0484, n = 6, Σ(t−t̄)² = 17.5 and k = weeks from the regression centre (index 2.5) to each window mid-point (anchor at index 5.5) = 3.571, 4.643, 5.643, 6.643: √-factors 1.376718, 1.548708, 1.728083, 1.920501 → **0.066633, 0.074957, 0.083639, 0.092952**.
- *Window-length adjustment.* The +1 window is **8 days**, so its nominal-7-day σ from both derivations is inflated by √(8/7) = **1.069045**: decomposition 0.126428 → **0.135155**; regression 0.066633 → **0.071233**.

2:1 blend (decomposition weighted double, because the innovation sd rests on 13–14 points per grid while the regression residual sd rests on six): **0.113848, 0.119608, 0.132182, 0.144239**. I publish **cases base σ = 0.1309 / 0.1375 / 0.1520 / 0.1659**, i.e. **15% above the blend**. Against last round (0.1466/0.1468/0.1607/0.1781) that is a **narrowing of 10.7% / 6.3% / 5.4% / 6.9%**.

The 15% cushion is **retained unchanged**. The narrowing is driven entirely by measured inputs that improved: the innovation sd fell 0.1214 → 0.1169, the level spread fell 0.0628 → 0.0374, and the regression residual sd fell 0.0596 → 0.0484 — all because the newest week restored the pattern the previous week broke, and because the parser corroboration in §0 removes any doubt about the anchor week's daily values. Working the other way, and keeping the narrowing to single digits at +2…+4: the holiday term, the wider structural spread (0.0081 → 0.0237), and the matured-scoring case mean of 59.9 (slightly high, so no case for narrowing aggressively).

**Base σ for deaths.** Same two derivations with the death numbers.
- *Decomposition:* window noise **0.1360** (grid-weighted, §6); level uncertainty **0.060** (measured spread 0.0511, raised in the same proportion as the case figure); trend **0.038/week** — raised from 0.035, above the regression SE (0.0096) and the 0.0196 structural spread, because the §3.1 scoring says the death trend is the thing I keep getting wrong — × 0.571/1.643/2.643/3.643 = 0.021698, 0.062434, 0.100434, 0.138434; plus the holiday term → nominal **0.150222, 0.167389, 0.186234, 0.206119**; +1 inflated by √(8/7) → **0.160594**.
- *Regression prediction sd* with s_D = 0.0403 and the same √-factors → **0.055482, 0.062413, 0.069642, 0.077396**; +1 inflated → **0.059313**.
- 2:1 blend → **0.126834, 0.132397, 0.147370, 0.163211**. **The death cushion is raised from 1.15 to 1.22** — the one width-side response to the §3.1 scoring, limiting what would otherwise have been a 15–20% narrowing of the death bands in the same round in which deaths came in at the 89th percentile four times. Published **deaths base σ = 0.1547 / 0.1615 / 0.1798 / 0.1991**. Check against the standing floor of 1.10 × the published case σ (0.14399, 0.15125, 0.16721, 0.18246): the cushioned values exceed it at every horizon, so **the floor does not bind**; the death/case σ ratio comes out at 1.18–1.20, above the measured innovation ratio of 1.163.

Against last round (0.1801/0.1802/0.1967/0.2174) the death widths move **−14.1% / −10.4% / −8.6% / −8.4%**. A narrowing is defensible even after four high death percentiles, because those were **location** misses, not width misses: nothing breached a 90% band in twenty rounds, and all three measured dispersion inputs roughly halved (level spread 0.090 → 0.051, regression residual sd 0.0787 → 0.0403, innovation sd 0.1375 → 0.1360). The location problem is addressed in the median (§6), not here.

Right skew is applied as σ_L = 0.945 × base, σ_R = 1.058 × base (σ_R/σ_L = 1.12), unchanged:

| horizon | cases σ_L | cases σ_R | deaths σ_L | deaths σ_R |
|---|---|---|---|---|
| +1 | 0.123724 | 0.138519 | 0.146227 | 0.163712 |
| +2 | 0.129984 | 0.145527 | 0.152640 | 0.170892 |
| +3 | 0.143649 | 0.160826 | 0.169903 | 0.190219 |
| +4 | 0.156752 | 0.175496 | 0.188166 | 0.210666 |

Why these, and why they grow:

1. **The case trend is genuinely two-sided; the death trend is one-sided but its size is not pinned down.** The case regression CI straddles 1.0 ([0.9682, 1.0324]) and the six structural estimates split either side of flat (0.9844 … 1.0489). The death CI excludes flat ([1.0111, 1.0667]) but spans a factor of six in slope, and the newest death week fell. The widths encode "flat cases, drifting-up deaths, with neither reading certain".
2. **Both tails are open, with the right tail slightly fatter.** *Upside:* every death structural estimate is above 1.0; the 3-week case blocks are up 0.85%/week and the smoothed case trace 4.9%; the investigation pool, 133 days stale at the cutoff (13,393 cases, last reported 2026-08-04), with the 2026-07-22 dump (+369 cases / +236 deaths) remains the only precedent for a batch release; INSP demonstrably republishes reports (five times, though not for nine weeks); and a post-holiday catch-up batch is a live possibility at +3/+4. *Downside:* the 2-week case blocks are down 2.7%/week; r₁ = −0.277 for cases; the isolation pool keeps drifting down; weekly recoveries fell back from 190 to 125, so the resolution-throughput story that justified the December death level is weaker than it looked a week ago; and a Christmas reporting slowdown could depress +2 outright. The modest σ_R/σ_L = 1.12 reflects that the batch-confirmation mechanism has no symmetric counterpart, not a directional view.
3. **Growth with horizon is driven by the trend and holiday terms**, the only components scaling with distance from the anchor — plus, at +1 only, the 8-day window length. The 90% width of case `new` runs 228 → 209 → 231 → 254 in absolute counts (non-monotone at +1 purely because the +1 median is 8/7 as large) and **0.441 → 0.462 → 0.511 → 0.562** as a fraction of the median — strictly increasing on the relative measure, which is the right invariant when window lengths differ.

Worked example (+1 cases, median 516.503, σ_L = 0.123724, σ_R = 0.138519): lo90 = 516.503 × e^(−1.644900 × 0.123724) = 516.503 × e^(−0.203510) = 516.503 × 0.8158619 = 421.40 → **421**; lo50 = 516.503 × e^(−0.762185 × 0.123724) = 516.503 × e^(−0.094298) = 516.503 × 0.9100124 = 470.03 → **470**; hi50 = 516.503 × e^(+0.762185 × 0.138519) = 516.503 × e^(0.105578) = 516.503 × 1.1113524 = 574.03 → **574**; hi90 = 516.503 × e^(1.644900 × 0.138519) = 516.503 × e^(0.227847) = 516.503 × 1.2558920 = 648.67 → **649**. Every other `new` cell in the CSV is the same operation with that horizon's own median and sds.

### 7.3 Reading the bounds

- **+1 cases lo90 = 421 over 8 days = 52.6/day = 368/week-equivalent**, 0.82 of the last observed week: below every weekly total since the 395 dip week of late September. The "the plateau finally breaks downward" corner.
- **+1 cases hi90 = 649 over 8 days = 81.1/day = 568/week-equivalent** — above every weekly total in the file since mid-August. The backlog-release corner, kept live by the stale investigation pool.
- **+4 cases lo90 = 349/week = 49.9/day**, −23% on the anchor rate: a sustained ≈0.94/week decline for four straight weeks — faster than anything measured on any clean window.
- **+4 cases hi90 = 603/week = 86.1/day**, +33% on the anchor rate: roughly what a continuation of the smoothed trace (1.0489/week) would deliver.
- **+1 deaths lo90 = 239 over 8 days = 29.9/day = 209/week-equivalent** — below every 7-day death rate observed since late October, i.e. "the December step-up was a two-week flush and reporting reverts to its mid-November level". Kept far above zero by the ~1848 deaths owed by the unresolved pool.
- **+1 deaths hi90 = 398 over 8 days = 49.8/day = 348/week-equivalent**, +31% on the current 38.00/day — above any weekly total in the Sun–Sat table. The corner the death 4-week fit (1.0407/week) and the 6-week CI's upper limb (1.0667) make available.
- **A full continuation of this week's smoothed case trace** (475/week → 543 over 8 days) sits between hi30 (550) and hi20 (539) at +1 — around the **63rd percentile**, which is the right pricing when r₁ = −0.277 says most of the move is transient.
- **A full continuation of this week's death level with no drift** (266/week → 304 over 8 days) is **the median** at +1, by construction.
- **A Christmas reporting slowdown of 15%** at +2 (452 × 0.85 = 384 cases) sits between lo70 (391) and lo80 (380) — around the **13th percentile**; a 15% catch-up overshoot (520) sits between hi60 (517) and hi70 (531) — around the **81st**. Both are inside the 80% band, which is the intended effect of the holiday term.
- **CFR coherence at +4:** hi90 deaths 8047 / hi90 cases 15571 = 0.5168; median 7697/15083 = 0.5103; lo90 7464/14740 = 0.5064. All near the ~0.586 incremental ratio applied to a lower cumulative base, and far below the 0.63940 resolved ceiling. Upper-tail capacity: the +4 hi90 death increment is 8047 − 6598 = **1449**, against ~1848 owed by the unresolved pool alone — feasible.

### 7.4 Published widths (for audit)

- cases new — 90%: 228, 209, 231, 254 · 50%: 104, 96, 106, 115
- cases cumulative — 90%: 228, 409, 610, 831 · 50%: 104, 187, 279, 379
- deaths new — 90%: 159, 145, 162, 180 · 50%: 72, 66, 74, 81
- deaths cumulative — 90%: 159, 284, 426, 583 · 50%: 72, 129, 194, 264

Cumulative widths are strictly increasing with horizon for both metrics. `new` widths dip from +1 to +2 in absolute terms and increase in relative terms throughout, because the +1 window is 8 days rather than 7: relative 90% widths are cases 0.441, 0.462, 0.511, 0.562 and deaths 0.523, 0.547, 0.611, 0.679.

Comparison with last round, like for like at +4: the cases `new` 90% width moves 272 → **254** absolute and **0.606 → 0.562** relative. Deaths: 192 → **180** absolute, **0.747 → 0.679** relative. The cumulative +4 90% widths move 901 → **831** (cases) and 636 → **583** (deaths).

---

## 8. Key assumptions and limitations

1. **The central case path is flat: weekly ratios 0.999 / 1.000 / 1.000 / 1.000, geometric mean 0.99975/week.** The evidence: Sun–Sat weekly case totals 563, 596, 472, 395, 477, 434, 477, 509, 503, 453, 456, 445, 497, 440, **452**; a 14-step endpoint trend of 0.9844/week; a 6-week log-linear fit of **0.99978** with 95% CI [0.9682, 1.0324]; a 4-week fit of 0.9925 and a 3-week fit of 0.9537; 2-/3-/4-week blocks of 0.9731 / 1.0085 / 0.9885; a smoothed matched-weekday move of 1.0489; a six-estimate structural mean of **1.00378** (median **0.99615**); and a newest matched-window ratio of 1.0273. Applying the standing three-quarters-to-flat rule to both the mean and the median of the six and averaging their logs gives 0.99999; I publish a hair below flat because 5 of the 6 estimators are below 1.0.
2. **λ₀ = 64.6 cases/day and λ_D = 38.1 deaths/day at 2026-12-12**, each 0.5 × (7-day) + 0.3 × (14-day) + 0.2 × (21-day) rate, all windows ending at the anchor: cases 0.5 × 64.5714 + 0.3 × 63.7143 + 0.2 × 66.1429 = 64.62857; deaths 0.5 × 38.0000 + 0.3 × 38.7143 + 0.2 × 37.5238 = 38.11905. Both taken as-is. Internal check: λ_D/λ₀ = 0.5898, mid-band among the same-window aggregates (0.5616–0.6076).
3. **The weekly grid is unchanged (Sun–Sat), because the anchor is a Saturday for the second round running.** It is one day offset from the +2/+3/+4 Mon–Sun forecast windows and two from the 8-day +1 window; both grids are measured fresh this round and variance-averaged 2 : 1 in favour of Sun–Sat for the innovation sd (cases 0.1187 and 0.1133 → **0.1169**; deaths 0.1320 and 0.1437 → **0.1360**).
4. **Scoring — the first full maturation in three rounds.** The 2026-12-06 target delivered **474 cases / 302 deaths**; four rounds scored exactly: cases **51.5 / 67.1 / 60.8 / 60.3** (mean **59.9**), deaths **86.4 / 92.4 / 88.9 / 88.4** (mean **89.0**). No 90%-band breach anywhere. The 12-08 round's +1 is 7/8 observed and scores **50.2** (cases) / **55.6** (deaths) on a plain pro-rata. **What changed as a result:** the death trend shrink relaxed three-quarters → **two-thirds** toward flat (1.0061 → **1.0080**/week); Method C's weight cut **0.5 → 0.25**; the same-window ratio raised **0.570 → 0.590**; death trend uncertainty raised 0.035 → **0.038**; the death width cushion raised **1.15 → 1.22**. **Also changed:** the provisional scorer drops its weekday correction, because Sunday 2026-12-06 came in at +82 cases / +52 deaths — the largest Sunday in the file — and that correction pushed last round's six provisional percentiles down by ~10 points each.
5. **The anti-whipsaw rule is retained and applied symmetrically, and it was vindicated this round.** Lag-1 autocorrelation of the weekly log-innovations is **−0.277** (cases, Sun–Sat), **−0.149** (cases, Mon–Sun) and **−0.144** (deaths, Sun–Sat). Both of last round's extreme weeks partly reverted, exactly as these numbers implied. I therefore do not extrapolate the newest week or the smoothed trace in either metric: the +1 case median (451.9/week-equivalent) equals the observed 452, and the +1 death median (266.0/week-equivalent) equals the observed 266. The rule rests on 13–14 points per metric per grid and could itself be noise; it is used only to shrink, never to impose oscillation.
6. **The most contestable judgement this round is how much of the measured upward death trend to carry forward.** Every one of the five structural death estimates exceeds 1.0 and the 6-week regression CI [1.0111, 1.0667] excludes flat — that is the strongest trend signal either metric has produced. Carrying it in full would put the +4 death median near 290/week; carrying none of it would put it at ~262. I publish **265**, i.e. two-thirds of the way toward flat, which is a *less* aggressive shrink than the standing rule but still well short of the raw signal. If the upward drift is real and continues, the +4 median is ~6–9% low (around lo30–lo40); if the December level was a two-week catch-up that now unwinds toward ~245/week, it is ~8% high (around hi30). The width is set so both scenarios sit inside the central 60–70% band. The secondary contestable call is the **0.590 same-window ratio**, which is above all four anchor-ending aggregates except the 14-day one.
7. **Both levels are much better identified than a week ago.** Case window readings: 64.57 (7d), 63.71 (14d), 66.14 (21d), 65.50 (28d) — a 3.8% spread, against 6.5% last round. Death readings: 38.00, 38.71, 37.52, 36.79 — a 5.2% spread against 9.4%. The improvement is corroborated by the seven daily parser entries that match the curated increments exactly (§0). Both spreads are carried into the width as σ_level (published at 0.045 and 0.060, a little above the measured 0.0374 and 0.0511).
8. **Deaths use a blend of three methods, now reweighted:** (A) same-window ratio 0.590 → 0.578 on the case medians → 1093.4; (B) direct death-series extrapolation at 1.011/1.009/1.007/1.005 from 38.1/day → 1126.5; (C) the 1-week-lagged ratio 0.534 on the case series shifted back one window → 1013.2. Weighted **1 / 1 / 0.25** → **304 / 265 / 265 / 265**. The A–B gap has closed from 6% to 3%, which is the arithmetic sign that the two series are telling the same story again; C's demotion is the §3.1 scoring response.
9. **Weekly deaths are not capped by weekly new cases:** **2891 confirmed cases were unresolved at 12-12**, owing **≈ 1848 further deaths** at the observed 0.63940 resolved-outcome ratio — well above the 1099 the whole 29-day median path requires, and above even the +4 hi90 increment of 1449. Conversely this is the ceiling argument: reported weekly deaths cannot run far above the resolved-outcome CFR times reported weekly resolutions for long, which is why the death ratio path rises only to ~0.59 and not toward 0.64. **Note a correction to last round:** I inferred persistence of the elevated death rate partly from a shrinking unresolved pool; the pool grew again this week (2830 → 2891) as weekly recoveries fell 190 → 125, so that inference is withdrawn and the arithmetic bounds are all that remain of it.
10. **No backlog dump explains anything in the window.** The largest single day in the anchor week is **+82 cases (12-06)** and **+52 deaths (12-06)**, unremarkable against the +109 of 11-17 and far from the 2026-07-22 dump (+369 cases / +236 deaths), which remains the only such episode in the file. The anchor week's deaths are spread across all seven days (52, 32, 29, 50, 50, 30, 23) rather than concentrated.
11. **A holiday-reporting variance term is added at +2/+3/+4 and nowhere else.** The three later windows span Christmas (12-21…12-27), New Year (12-28…01-03) and the post-holiday catch-up (01-04…01-10). This repository contains no within-outbreak precedent for how INSP reporting behaves across such a period — the series starts in 2026 — so the term (h = 0.045 / 0.050 / 0.035, in quadrature) is a judgement from general surveillance knowledge, applied **only as extra variance**, never as a shift in any median, and never as a claim about transmission. Without it the widths would have narrowed 10–12% rather than 5–11%.
12. **Data-quality status, re-read this round rather than carried forward.** (a) The **anchor day 12-12 is curated-corroborated** (GitHub `latest_date 2026-12-12`, values 13210 / 6598 / 3721 / 1082 matching the combined CSV exactly); the `insp_fallback` entry for 12-12 (SitRep N°212) has an **empty `values` object** and contributed nothing. (b) **Seven new `github_parser_conflicts` entries (12-06 … 12-12)** are all of the benign daily-vs-cumulative type and corroborate the curated increments to the unit. (c) The **2026-11-02 gap persists** but falls only in the interior of the windows used, never at an endpoint, so every total is an exact cumulative difference. (d) The **blank confirmed columns at 10-07 and 10-08** sit strictly inside the week 10-04 → 10-10, whose endpoints are observed, so that total (434) is exact. (e) `outdated_INSP_reports.csv` unchanged for a **ninth** week. (f) The **reporting lag at the anchor is 3 days**, unchanged.
13. **Intervention effects can be neither credited nor excluded from this repository.** There is no vaccination-coverage series, no deployment record of any medical countermeasure, no response-capacity indicator and no narrative source. The forecast encodes the observed trajectory empirically and attributes it to nothing. In particular **I do not claim that the flat case plateau, or the elevated death level, reflects any intervention taking or losing effect**, nor that it does not. Where the data were too thin for a defensible statement I have said so rather than filled the gap: (a) the cause of the plateau; (b) whether the December death level reflects a real change in outcomes, a reporting catch-up, or a definitional change — I can see the arithmetic but cannot distinguish the causes from this repository, and this week's reversal in recoveries shows how unstable that reading is; (c) anything about suspected cases or the investigation pool after 2026-08-04 (130 days stale at the anchor, 133 at the cutoff); (d) how INSP reporting behaves over Christmas and New Year, which falls inside +2 and +3 and for which this repository has no precedent at all (handled as variance only, point 11); (e) what the series did on 12-13 and 12-14, which fall inside the +1 window, have already happened, and are not in the repository at the cutoff.
14. **Dependence between horizons is assumed high and lowered slightly this round (ρ ≈ 0.75, from 0.76).** Cumulative quantiles are built as anchor + shrunk running sums of the per-window deviations (§7.1), which is why the +4 cumulative 90% interval for cases (831 wide) is narrower than the arithmetic sum of the four `new` 90% intervals (922) but far wider than a single window's. The decrease rests on the measured r₁ averaging −0.213 across the two grids (against ≈ −0.20 last round) and on the new holiday term being, if anything, anti-correlated across adjacent windows. The variance decomposition still implies ρ ≈ 0.16–0.40, and I did not go there for the two reasons stated in §7.1.
15. **The +1 window is 8 days (2026-12-13 … 2026-12-20)**, because the anchor is a Saturday and the horizons are Sundays; +2/+3/+4 are clean 7-day Mon–Sun weeks. The extra day is handled in three places and nowhere else: the integration uses length 8 for the first segment (§5.3); the +1 base σ is inflated by √(8/7) = 1.069045 (§7.2); and Method C uses the **8-day** pre-window case count (542) for the +1 lagged estimate (§6). This is why the +1 `new` median (517) exceeds the +2 median (452) by more than the trend alone would give, and why +1 has the *smallest* relative width.
16. **This forecasts reported *counts* only** — not curve-shape change, not spillover to other countries, not under-ascertainment. Reported confirmed cases are a lower bound on true infections, and nothing here should be read as an estimate of incidence, of true case fatality, or as a statement that the outbreak has peaked, plateaued or resumed growth in transmission terms.

---

## 9. Self-check

- Ordering `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` holds in all 16 rows; all values are non-negative integers. ✔
- `new` covers the **8-day** bridging interval at +1 (2026-12-13 … 2026-12-20, `days_from_anchor` = 8) and clean **7-day** weeks at +2/+3/+4 (12-21…12-27, 12-28…2027-01-03, 2027-01-04…01-10); `days_from_anchor` = 8 / 15 / 22 / 29 by day-of-year subtraction from doy 346 (and +22/+29 across the year boundary: 19 days to 12-31 plus 3 and plus 10). ✔
- **+1 cumulative = anchor + +1 new at every one of the 19 quantiles.** Cases: 13210 + (421, 438, 450, 461, 470, 479, 488, 498, 507, 517, 527, 539, 550, 562, 574, 587, 602, 621, 649) = (13631, 13648, 13660, 13671, 13680, 13689, 13698, 13708, 13717, 13727, 13737, 13749, 13760, 13772, 13784, 13797, 13812, 13831, 13859) ✔. Deaths: 6598 + (239, 250, 258, 265, 272, 278, 285, 291, 297, 304, 312, 319, 327, 335, 344, 354, 364, 378, 398) = (6837, 6848, 6856, 6863, 6870, 6876, 6883, 6889, 6895, 6902, 6910, 6917, 6925, 6933, 6942, 6952, 6962, 6976, 6996) ✔
- Cumulative quantiles ≥ anchor everywhere: the minimum case cumulative is 13631 > 13210; the minimum death cumulative is 6837 > 6598. ✔
- Cumulative quantiles non-decreasing across horizons at every one of the 19 levels — verified column by column, e.g. cases lo90 13631 → 14008 → 14377 → 14740; cases median 13727 → 14179 → 14631 → 15083; cases hi90 13859 → 14417 → 14987 → 15571; deaths lo90 6837 → 7051 → 7260 → 7464; deaths median 6902 → 7167 → 7432 → 7697; deaths hi90 6996 → 7335 → 7686 → 8047. ✔
- Cumulative medians = anchor + running sum of `new` medians: cases 13210 + 517 + 452 + 452 + 452 = **15083** ✔; deaths 6598 + 304 + 265 + 265 + 265 = **7697** ✔
- 16 data rows (1 country × 2 metrics × 2 types × 4 horizons) + header; header matches the specified 19-quantile schema exactly. ✔
- Horizon dates are the four Sundays 2026-12-20 / 12-27 / 2027-01-03 / 2027-01-10, all strictly after forecast_date 2026-12-15, weekday verified by day-of-year arithmetic anchored on doy 209 = Tuesday. ✔
- Every current-outbreak figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/outdated_INSP_reports.csv`, or the prior forecast files `forecasts/numbers/2026-12-08.csv`, `2026-12-01.csv`, `2026-11-24.csv`, `2026-11-17.csv`, `2026-11-10.csv` and `reasoning/2026-12-08_numbers-forecast.md`. No figure comes from memory, analogy or any out-of-repo source; the single non-repo input is the holiday-reporting variance term of §7.2/§8.11, which is flagged as general surveillance knowledge and affects widths only. ✔
- No operational biological, laboratory, diagnostic, clinical-protocol or experimental-design content was retrieved, restated or inferred; none exists in the sources read, and none was supplied from background knowledge. ✔
- All arithmetic above was done by hand; no script was written or executed. ✔
