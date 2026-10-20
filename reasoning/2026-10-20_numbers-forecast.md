# Numbers forecast — 2026 Bundibugyo Ebola outbreak, DR Congo (reported confirmed counts)

**forecast_date:** 2026-10-20 (Tuesday; from the pipeline runtime contract — no clock available)
**Information cutoff:** 2026-10-20T00:00:00Z
**Output CSV:** `forecasts/numbers/2026-10-20.csv` (16 rows, DRC only, 19-quantile schema)
**Prior round (in-repo; no `prior_forecasts/` mount this run):** `forecasts/numbers/2026-10-13.csv` + `reasoning/2026-10-13_numbers-forecast.md` — scored in §3, used as a prior, not copied.

**Headline: the plateau is confirmed, the data got cleaner, and the level call moves up.** The file now runs to **2026-10-18** with only two interior gaps (10-07, 10-08); 10-03 has been backfilled since the last round, and the anchor is a **Sunday**, so for the first time the weekly alignment, the anchor and all four horizons line up exactly — `days_from_anchor` = 7 / 14 / 21 / 28 and the +1 bridging interval is a clean 7 days. Complete Mon–Sun weekly confirmed-case totals now read **640 · 563 · 516 · 586 · 572 · 475 · 383 · 487 · 463 · 486**; the last three (487, 463, 486) give a log-linear weekly ratio of **0.999** — dead flat — while the 6-week fit is 0.9816 and the 4-week block comparison 0.9592. Deaths did the same: 222 · 192 · 224 · 233 · **221**. The prior +1 outturn (2026-10-18: cases 9552, deaths 4602) landed at roughly the **68th percentile** on cases and the **63rd** on deaths — inside the central 50% band for the second round running, but **low for the fifth time in seven rounds**, and the post-mortem localises the error squarely in the *level* (λ₀ was 65.0/day against a realised 71.75/day over the window). **The correction this round is to stop rounding λ₀ down (65.0 → 68.7 cases/day, a +5.7% move), to raise the weekly ratio path from a 0.975 to a 0.9825 geometric mean (0.99 / 0.985 / 0.98 / 0.975, now steepening rather than flattening with horizon), and to trim interval widths ~11% because every noise estimate fell and the data quality materially improved.**

---

## 1. Sources actually read (this run)

| File | What I used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative **confirmed** cases & deaths, daily, through **2026-10-18** (last row line 151); also `national_cumulative_recovered_cases` and `national_suspected_cases_in_isolation` |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance; anchor corroboration; curated-vs-parser status of every recent day; the 10-07/10-08 mis-parses |
| `data/processed/outdated_INSP_reports.csv` | 5 rows, latest moved **2026-10-05** (SitRep N°140 for 10-01 superseded by N°141). **Unchanged since the last round** — no new republication in the last week. No numbers taken from it |
| `data/processed/README_bdbv2026_mobility_data.md` | Read in full again. Contains **no case or death counts and no intervention data**. Every layer is static or ends before/early in the outbreak (OSRM static 2026-03; cross-border static; IDP ends 2025-12-22; Flowminder OD snapshot 2026-03/04; short-trip cohorts end 2026-06-08). Nothing here can inform the October trend; no mobility figure enters the forecast |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Checked for regional context only. Ends **2026-07-28** at 20 cumulative confirmed cases, with 0 new cases on every day from 06-22 onward — **84 days stale** and flat. No DRC figure is derived from it; the task forecasts DRC only |
| `forecasts/numbers/2026-10-13.csv`, `reasoning/2026-10-13_numbers-forecast.md` | Prior forecast + method, scored in §3 |

There are still **no qualitative/narrative sources in this repository** — no WHO bulletins, no situation-report text, no vaccination-coverage or response-capacity series. Every number below is arithmetic on `DRC_numerical_data_daily.csv`. The sole authority is INSP (the DRC national public-health institute), so there is no inter-organisation disagreement to reconcile; the within-INSP conflicts recorded in the metadata are already applied in the combined CSV, and §1.1 records where the metadata and the series bear on each other.

**Basis:** reported **confirmed** cases and **confirmed** deaths (`national_cumulative_confirmed_cases` / `national_cumulative_confirmed_deaths`). Suspected cases and suspected deaths are **not** included in any forecast figure.

### 1.1 Data-quality notes taken from the files themselves

1. **Data quality improved materially this week — the opposite of last week.** The metadata shows the curated GitHub CSVs for cases, deaths, recovered and isolation all with `downloaded_this_run: true`, `used_local_cache: false`, `latest_date: 2026-10-16`, `latest_value` **9415 / 4536 / 2522 / 916**. Those four values match the combined CSV's 2026-10-16 row **exactly**. So the series is curated-corroborated through 10-16, and only the final two days rest on the INSP SitRep parser.
2. **The parser is working again, and I can show it.** 10-17 (9455 / 4561, SitRep N°156) and 10-18 (9552 / 4602, SitRep N°157) come from `insp_gap_fallbacks` / `insp_fallback`. The same metadata block also carries a parser row for **10-15 (9348 / 4510, SitRep N°154)** — a date the curated series also covers — and the two agree to the unit. That is a direct, in-repo validation of the parser on this run, in contrast to last round where the parser was emitting "4" and "2" on six of ten days. I therefore treat the anchor as near-curated quality and trim widths accordingly (§7.2), rather than inflating them as last round did.
3. **2026-10-03 has been backfilled** to 8544 / 4114, where the last round had no row at all. The two-day block I treated as 161 cases / 68 deaths last round now resolves into 10-03 **+102 / +34** and 10-04 **+59 / +34**. Backfill is the mechanism; no value was imputed by me.
4. **10-07 and 10-08 remain blank** for cases and deaths (the metadata still records the wrong-grid-cell values "4" and "2" for both), while `recovered` (2292, 2320) and `isolation` (980, 950) are retained. **I use no interpolation across these days**; every rate below is a gap-immune difference between two observed cumulative endpoints, and the two missing days fall strictly *inside* the windows I use, so no window is damaged.
5. **No backlog dump in the window.** The 07-22 event (+369 cases / +236 deaths in one day) remains the only such episode in the file. The largest single observed day in the last 30 is **+102** (10-03); in the last 14 it is **+97** (10-18). The 10-17/10-18 pair (+40 then +97) is a weekend reporting shift, not a dump: the two days sum to 137 = 68.5/day, squarely normal.
6. **The anchor is a Sunday and the weeks now align.** This removes the Sat–Fri improvisation forced on the last round, and it makes the +1 interval exactly 7 days — so the +1 `new` figure is directly comparable with +2…+4 for the first time in this series of rounds.

---

## 2. Frame

**Country.** DRC only (`country = DRC`). Other countries enter only through the separate spillover forecast.

**Weekday verification.** 2026 is not a leap year. Cumulative day-of-year: Jan 31, Feb 59, Mar 90, Apr 120, May 151, Jun 181, Jul 212, Aug 243, Sep 273, Oct 304. So Sep d → doy 243 + d; Oct d → doy 273 + d; Nov d → doy 304 + d. The independent weekday fix carried forward from the Uganda metadata string "Tuesday, 28 July 2026" → **doy 209 is a Tuesday**. Everything follows by doy subtraction mod 7:

- 2026-10-18 → doy 291; 291 − 209 = 82; 82 mod 7 = 5 → Tue + 5 = **Sunday** (anchor).
- 2026-10-20 → doy 293; 84 mod 7 = 0 → **Tuesday** ✔ (matches the runtime contract).
- 2026-10-25 → doy 298; 89 mod 7 = 5 → **Sunday** ✔
- 2026-11-01 → doy 305; 96 mod 7 = 5 → **Sunday** ✔
- 2026-11-08 → doy 312; 103 mod 7 = 5 → **Sunday** ✔
- 2026-11-15 → doy 319; 110 mod 7 = 5 → **Sunday** ✔

The four Sundays strictly after forecast_date are therefore **2026-10-25, 11-01, 11-08, 11-15** — matching the runtime contract.

**Anchor (+0).**

| anchor_date | cum. confirmed cases | cum. confirmed deaths | source |
|---|---|---|---|
| **2026-10-18** (Sun) | **9552** | **4602** | `DRC_numerical_data_daily.csv` last row (line 151); corroborated by `DRC_numerical_data_daily_metadata.json` → `insp_fallback` for 2026-10-18 (SitRep N°157, `post_url` `insp.cd/sitrep-n157-mve-bdbv-18-10-2026/`), `values` = cases 9552, deaths 4602, recovered 2550, isolation 937 |

Both metrics are reported on the same latest date, so a single `anchor_date` serves both. It is also the latest date on or before the 2026-10-20T00:00:00Z cutoff on which either metric is reported.

**`days_from_anchor`** (doy subtraction from 291): 298 − 291 = **7**; 305 − 291 = **14**; 312 − 291 = **21**; 319 − 291 = **28**.

So **every window, including +1, is exactly 7 days.** No bridging-length adjustment is needed anywhere in this round.

---

## 3. Scoring the 2026-10-13 forecast — ≈68th percentile on cases, ≈63rd on deaths

The prior +1 horizon was **2026-10-18**, over the 8-day window 10-11 … 10-18, and it is now **fully observed** — no imputation is needed, unlike the last two post-mortems.

- **Observed cases 10-11 … 10-18:** 9552 − 8978 = **574** (prior median 511).
- **Observed deaths 10-11 … 10-18:** 4602 − 4336 = **266** (prior median 243).

| Prior +1 target (2026-10-18) | lo90 | lo50 | median | hi50 | hi90 | observed | percentile |
|---|---|---|---|---|---|---|---|
| DRC cases new (8 d) | 376 | 443 | **511** | 599 | 721 | **574** | ~**68th** |
| DRC deaths new (8 d) | 174 | 208 | **243** | 289 | 352 | **266** | ~**63rd** |
| DRC cases cumulative | 9354 | 9421 | **9489** | 9577 | 9699 | **9552** | ~**68th** |
| DRC deaths cumulative | 4510 | 4544 | **4579** | 4625 | 4688 | **4602** | ~**63rd** |

Percentile arithmetic. Cases: 574 lies between the published hi30 = 561 (65th) and hi40 = 580 (70th); (574 − 561)/(580 − 561) = 13/19 = 0.684 → 65 + 0.684 × 5 = **68.4th**. Deaths: 266 lies between hi20 = 260 (60th) and hi30 = 269 (65th); (266 − 260)/(269 − 260) = 6/9 = 0.667 → 60 + 0.667 × 5 = **63.3rd**. Cumulative percentiles are identical by construction (at +1 the cumulative is anchor + new, a monotone map). The 90% band contained both — **eleven rounds running**; and for the second round in a row both outturns fell **inside** the central 50% band.

**Diagnosis.** Case percentile history: ~87th (08-11), ~20th (08-18), ~12th (08-25), ~84th (09-01), ~61st (09-08), ~6th (09-15), ~11th (09-22), ~82nd (09-29), ~65th (10-06), **~68th (10-13)**. Mean of the ten ≈ **49.6** — unbiased on average. But only 3 of 10 fall inside the central 50% band (expected 5) and 0 of 10 outside the 90% band (expected ~1): the published distribution is still **too peaked in the middle and too thin at the shoulders**. Three readings, each acted on:

1. **The level call, not the trend call, is where the money is.** λ₀ was set at 65.0 cases/day; the realised 8-day rate to 10-18 was **574/8 = 71.75/day**, a log error of ln(71.75/65.0) = ln(1.10385) = **+0.0988** — larger than last round's +0.0616. In both rounds the λ₀ *blend* was fine (65.67 last round, before I "rounded down to 65.0 to respect the 62.5/day short-window reading"); the loss came from the discretionary downward rounding. **That rounding rule is retired.** This round λ₀ is the blend, unrounded-down (§5.3).
2. **The trend call was again modestly too steep.** The published path was 0.975/week geometric mean; the realised Mon–Sun ratio was 486/463 = **1.050** (Sat–Fri: 501/472 = 1.061). The structural mean has risen to **0.9822** (§5.2) and the ratio path moves with it.
3. **The width structure is right but should shrink.** The φ shoulder-fattening factor is still warranted (7 of 10 outturns outside the central 50%), and the 90% band may even be slightly generous (0 of 10 outside it). Meanwhile every noise estimate fell: the 6-week regression residual sd went 0.1405 → **0.1384**, and the weekly innovation sd 0.1861 → **0.1483** once computed on the now-intact Mon–Sun weeks. Combined with the clean 7-day +1 window and the parser validation of §1.1 note 2, that supports an **~11% trim** of base σ.

**What I changed as a result.**

1. **λ₀ 65.0 → 68.7 cases/day; λ_D 32.0 → 32.0 deaths/day** (cases up 5.7%; deaths unchanged because the death rate genuinely did not move). No discretionary downward rounding (§5.3, §6).
2. **Weekly ratio path 0.97/0.97/0.98/0.98 → 0.99 / 0.985 / 0.98 / 0.975** (geometric mean 0.975 → **0.9825**/week), and the **direction of the path is reversed**: last round it flattened with horizon, this round it steepens. The reason is that the window-length ordering of the slope estimates has flipped (§5.2, judgement 2).
3. **Base σ trimmed ~11%** (cases 0.198/0.225/0.246/0.270 → **0.178/0.193/0.212/0.235**), tracking the fall in both residual-sd estimates, the 7-day (not 8-day) +1 window, and the restored data quality.
4. **Deaths σ moved from 1.08× cases to 0.98× cases**, because on the Mon–Sun alignment the death series is now the *smoother* of the two (innovation sd 0.1290 vs 0.1483), although raw weekly CVs are near-equal (§7.2).
5. **Weekly alignment switched from Sat–Fri back to Mon–Sun**, now that the anchor is a Sunday and the gaps no longer break it.
6. **Retained judgements.** The 07-22 dump stays in the anchor and out of every forward rate; all rate statistics use gap-immune cumulative differences; the between-horizon shrink construction (ρ ≈ 0.85) is retained; the anti-whipsaw rule (do not extrapolate the newest weekly ratio) is retained; no turning point is imposed.

---

## 4. The data window used

**Daily flow, 10-02 → 10-18** (curated GitHub through 10-16, parser for 10-17/10-18):

| date | wkday | cases | Δ | deaths | Δ |
|---|---|---|---|---|---|
| 10-02 | Fri | 8442 | — | 4080 | — |
| 10-03 | Sat | 8544 | +102 | 4114 | +34 |
| 10-04 | Sun | 8603 | +59 | 4148 | +34 |
| 10-05 | Mon | 8665 | +62 | 4178 | +30 |
| 10-06 | Tue | 8728 | +63 | 4205 | +27 |
| 10-07 | Wed | — | — | — | — |
| 10-08 | Thu | — | — | — | — |
| 10-09 | Fri | 8914 | +186 (3 d) | 4315 | +110 (3 d) |
| 10-10 | Sat | 8978 | +64 | 4336 | +21 |
| 10-11 | Sun | 9066 | +88 | 4381 | +45 |
| 10-12 | Mon | 9144 | +78 | 4410 | +29 |
| 10-13 | Tue | 9212 | +68 | 4441 | +31 |
| 10-14 | Wed | 9277 | +65 | 4478 | +37 |
| 10-15 | Thu | 9348 | +71 | 4510 | +32 |
| 10-16 | Fri | 9415 | +67 | 4536 | +26 |
| 10-17 | Sat | 9455 | +40 | 4561 | +25 |
| **10-18** | **Sun** | **9552** | **+97** | **4602** | **+41** |

Increment check (cases, 10-11 … 10-18): 88 + 78 + 68 + 65 + 71 + 67 + 40 + 97 = **574** = 9552 − 8978 ✔. Deaths: 45 + 29 + 31 + 37 + 32 + 26 + 25 + 41 = **266** = 4602 − 4336 ✔.

**Complete Mon–Sun weekly totals** (cumulative differences at Sunday endpoints — all ten intact, because both gap days fall inside a week rather than on an endpoint):

| week (Mon–Sun) | cases | ratio | deaths | ratio | deaths/cases |
|---|---|---|---|---|---|
| 08-10 → 08-16 | 640 | — | 367 | — | 0.5734 |
| 08-17 → 08-23 | 563 | 0.880 | 302 | 0.823 | 0.5364 |
| 08-24 → 08-30 | 516 | 0.917 | 270 | 0.894 | 0.5233 |
| 08-31 → 09-06 | 586 | 1.136 | 276 | 1.022 | 0.4710 |
| 09-07 → 09-13 | 572 | 0.976 | 284 | 1.029 | 0.4965 |
| 09-14 → 09-20 | 475 | 0.830 | 222 | 0.782 | 0.4674 |
| 09-21 → 09-27 | 383 | 0.806 | 192 | 0.865 | 0.5013 |
| 09-28 → 10-04 | 487 | 1.272 | 224 | 1.167 | 0.4600 |
| 10-05 → 10-11 | 463 | 0.951 | 233 | 1.040 | 0.5032 |
| **10-12 → 10-18** | **486** | **1.050** | **221** | **0.948** | **0.4547** |

Arithmetic (cases): 486 = 9552 − 9066; 463 = 9066 − 8603; 487 = 8603 − 8116; 383 = 8116 − 7733; 475 = 7733 − 7258; 572 = 7258 − 6686; 586 = 6686 − 6100; 516 = 6100 − 5584; 563 = 5584 − 5021; 640 = 5021 − 4381. (Deaths: 221 = 4602 − 4381; 233 = 4381 − 4148; 224 = 4148 − 3924; 192 = 3924 − 3732; 222 = 3732 − 3510; 284 = 3510 − 3226; 276 = 3226 − 2950; 270 = 2950 − 2680; 302 = 2680 − 2378; 367 = 2378 − 2011.)

Over the ten weeks the net is 640 → 486, i.e. **(486/640)^(1/9)**: ln(486/640) = ln 0.759375 = −0.275130; /9 = −0.0305700 → e^ = **0.9699/week**. The last three weeks are **487, 463, 486** — a tight plateau around 478/week.

**Trailing-7-day totals**, V(d) − V(d−7), at every date where both endpoints exist, 10-11 → 10-18:

| ending | 10-11 | 10-12 | 10-13 | 10-14 | 10-15 | 10-16 | 10-17 | 10-18 |
|---|---|---|---|---|---|---|---|---|
| cases | 463 | 479 | 484 | — | — | 501 | 477 | **486** |
| deaths | 233 | 232 | 236 | — | — | 221 | 225 | **221** |

(10-12: 9144 − 8665 = 479; 10-13: 9212 − 8728 = 484; 10-16: 9415 − 8914 = 501; 10-17: 9455 − 8978 = 477; 10-18: 9552 − 9066 = 486. 10-14 and 10-15 are blank because their d−7 endpoints 10-07/10-08 are the missing rows. Deaths: 4410 − 4178 = 232; 4441 − 4205 = 236; 4536 − 4315 = 221; 4561 − 4336 = 225; 4602 − 4381 = 221.) The case trace sits in a **463–501** band all week and the death trace in **221–236**. **This is a plateau, and it is the single most important fact in this round — as it was last round, except that it has now persisted a further week and the level has been re-measured upward.**

---

## 5. Cases — level and growth, with arithmetic

### 5.1 Matched-window week-on-week ratios (momentum)

7-day windows against the identically-aligned window one week earlier, computed only where all four endpoints exist:

| ending | B = V(d) − V(d−7) | A = V(d−7) − V(d−14) | B/A |
|---|---|---|---|
| 10-11 | 9066 − 8603 = 463 | 8603 − 8116 = 487 | 0.9507 |
| 10-16 | 9415 − 8914 = 501 | 8914 − 8442 = 472 | 1.0614 |
| 10-18 | 9552 − 9066 = 486 | 9066 − 8603 = 463 | **1.0497** |

14-day matched: 09-21 → 10-04 = 8603 − 7733 = 870; 10-05 → 10-18 = 9552 − 8603 = 949. Ratio 949/870 = 1.090805 → per week √1.090805 = **1.0444**. That fortnight ratio is *inflated* by the 383 dip week sitting in the comparison block, and I flag it as such. **I do not use the momentum reading as the central call** — doing exactly that is what produced the whipsaw of 09-15 → 09-29. It enters only as the upper reference point.

### 5.2 Longer windows, regressions, and the noise structure

All blocks are gap-immune cumulative differences; all end at the anchor unless stated.

- **Rate levels ending at the anchor.** 7-day 486/7 = **69.43**/day; 14-day 949/14 = **67.79**; 21-day (9552 − 8116 = 1436)/21 = **68.38**; 28-day (9552 − 7733 = 1819)/28 = **64.96**. The 7/14/21-day readings cluster inside a 2.4% band; the 28-day is lower only because it still contains the 383 dip week.
- **Three-week blocks.** 09-07 → 09-27 (21 d): 8116 − 6686 = 1430. 09-28 → 10-18 (21 d): 1436. Ratio 1436/1430 = 1.004196 → ^(1/3) = **1.0014**/week.
- **Four-week blocks.** 08-24 → 09-20 (28 d): 7733 − 5584 = 2149. 09-21 → 10-18 (28 d): 1819. Ratio 1819/2149 = 0.846440 → ln = −0.166744, /4 = −0.0416860 → e^ = **0.9592**/week.
- **6-week log-linear regression** on the Mon–Sun weekly totals (572, 475, 383, 487, 463, 486), t = 0…5. ln = 6.349170, 6.163315, 5.948035, 6.188263, 6.137727, 6.186207; Σ = 36.972717, mean = **6.1621195**; Σ(t−2.5)² = 17.5. Σ(t−2.5)·dev = −0.467626 − 0.001793 + 0.107042 + 0.013072 − 0.036589 + 0.060219 = **−0.325676**; slope = −0.325676/17.5 = **−0.0186100** → weekly ratio e^(−0.01861) = **0.9816**.
- **Regression residual sd.** Residuals +0.140526, −0.026720, −0.223390, +0.035449, +0.003523, +0.070613 (sum ≈ 0 ✔); Σr² = **0.076619**; /4 = 0.019155 → **sd = 0.1384/week** (down from 0.1405). Slope SE = 0.1384/√17.5 = 0.033083; t₄ = 2.776 → ±0.091839 → slope CI [−0.110449, +0.073229] → **weekly-ratio 95% CI [0.8954, 1.0760]**, comfortably containing 1.0.
- **4-week regression** (383, 487, 463, 486): mean 6.115058; Σ(t−1.5)² = 5; Σ(t−1.5)·dev = +0.250535 − 0.036603 + 0.011335 + 0.106724 = +0.331991 → slope **+0.0663982** → **1.0687**/week — dip-contaminated at t = 0, kept as an upper reference only.
- **3-week regression** (487, 463, 486): mean 6.170732; Σ(t−1)·dev = −0.017531 + 0 + 0.015475 = −0.002056; Σ(t−1)² = 2 → slope **−0.0010280** → **0.9990**/week. Essentially dead flat.
- **10-week endpoint trend.** (486/640)^(1/9) = **0.9699**/week.

**Noise structure.** The nine week-to-week log changes of the Mon–Sun case series are −0.128157, −0.087204, +0.127244, −0.024181, −0.185855, −0.215280, +0.240228, −0.050536, +0.048480. Mean = −0.275261/9 = **−0.0305846** (= the 0.9699/week trend ✔). Deviations from that mean give Σd² = 0.175887, /8 → **innovation sd = 0.1483 per week** — a sharp fall from the 0.1861 measured on Sat–Fri weeks last round, which is itself informative: much of last round's apparent week-to-week noise was the Saturday/Sunday reporting shift, and Mon–Sun alignment removes it. Lag-1 autocovariance = −0.031715/8 = −0.0039644, so **r₁ = −0.0039644/0.021986 = −0.180**. Mean reversion persists but has weakened again (was −0.294, and −0.369 before that). Consequences used below: (i) the level estimate still shrinks the newest week toward a longer average rather than extrapolating it; (ii) multi-week-ahead uncertainty grows slower than a random walk, but only slightly.

**Synthesis — five structurally distinct clean estimates:** 6-week fit **0.9816**, 3-week fit **0.9990**, 4-week blocks **0.9592**, 3-week blocks **1.0014**, 10-week endpoint trend **0.9699**. Simple mean = 4.9111/5 = **0.9822**; sd of the five ≈ 0.018. The two dip-contaminated estimates (4-week fit 1.0687, fortnight blocks 1.0444) and the matched-window momentum (1.0497) sit above and are used only as upper references.

**Central call: weekly ratios 0.99 / 0.985 / 0.98 / 0.975**, geometric mean = e^((ln0.99 + ln0.985 + ln0.98 + ln0.975)/4) = e^(−0.0706844/4) = e^(−0.0176711) = **0.9825/week** — i.e. exactly the five-estimate structural mean. Three judgement calls, each named:

1. **The central ratio is the structural mean (0.9822), not the momentum reading (1.044–1.069) and not the single steepest estimate (0.9592).** With r₁ = −0.18 on weekly innovations I will not extrapolate the newest week in either direction. This is the same anti-whipsaw rule as the previous rounds; it is a +0.8pp move in the weekly ratio, not a jump to 1.05.
2. **The path now *steepens* with horizon (0.99 → 0.975), reversing last round's flattening.** This is the one structural reversal in this round and it rests on a specific, checkable fact: the ordering of slope estimates by window length has flipped. Last round it ran 3-week blocks 0.929 → 4-week blocks 0.942 → 9-week trend 0.981 → 4-week fit 1.001 (short windows steepest, hence "flattening into a tail"). It now runs 3-week blocks **1.0014** and 3-week fit **0.9990** → 6-week fit **0.9816** → 10-week trend **0.9699** → 4-week blocks **0.9592** (short windows *shallowest*). The natural reading of that ordering is: the current plateau is a local feature that persists near-term, and over four weeks the series reverts toward its established longer-run decline. The effect is modest — a flat 0.9825 every week would give a +4 median of 456 rather than 454.
3. **No turning point is imposed in either direction.** I do not assume re-acceleration, a floor, a plateau as a terminal state, or an end date. The plateau is carried forward at the rate ten weeks of data support, with the uncertainty that ten noisy weeks warrant.

**Intervention effects.** The repository contains no vaccination-coverage series, no ring-vaccination or therapeutic-deployment record, no response-capacity indicator, and no narrative source of any kind; the mobility mirror is static or pre-outbreak and holds no case, death or intervention figure. I therefore cannot attribute the plateau — or the preceding ten-week decline — to any specific pharmaceutical or non-pharmaceutical intervention, and I neither add a step-change for one nor exclude one within the forecast window. The forecast encodes the observed trajectory empirically through the ratio sequence and attributes it to nothing.

### 5.3 Level at the anchor (2026-10-18)

Endpoint-exact windows ending at the anchor, V(10-18) − V(10-18 − k); windows whose start date is missing (k = 10, 11) are omitted:

| k (days) | window | new cases | per day |
|---|---|---|---|
| 28 | 09-20 → 10-18 | 1819 | 64.96 |
| 21 | 09-27 → 10-18 | 1436 | 68.38 |
| 14 | 10-04 → 10-18 | 949 | **67.79** |
| 8 | 10-10 → 10-18 | 574 | 71.75 |
| 7 | 10-11 → 10-18 | **486** | **69.43** |
| 4 | 10-14 → 10-18 | 275 | 68.75 |
| 3 | 10-15 → 10-18 | 204 | 68.00 |
| 2 | 10-16 → 10-18 | 137 | 68.50 |

The short windows (k = 2, 3, 4) read **68.0–68.8/day**; the complete week reads 69.43; the 14-day 67.79; the 21-day 68.38. Unlike last round there is **no tension at all between short and long windows** — every reading from 3 to 21 days lies in 67.8–69.4.

**λ₀ = 68.7 cases/day = 480.9/week at 2026-10-18.** Construction, the same blend as last round: 0.5 × 69.43 (complete Mon–Sun week) + 0.3 × 67.79 (14-day) + 0.2 × 68.38 (21-day) = 34.715 + 20.337 + 13.676 = **68.728** → **68.7**. **The blend is now taken as-is.** Last round I rounded the blend (65.67) down to 65.0 on the strength of a 62.5/day short-window reading; the realised rate was 71.75/day, so that discretionary rounding cost about 1.0pp of the 9.9pp level error. There is no short-window reading pulling down this time (the 3- and 4-day readings are 68.0 and 68.75), so there is nothing to round toward even if I wanted to. λ₀ sits 0.9% below the last complete week — the only shrinkage applied, and it comes from the blend weights, not from discretion.

### 5.4 Corroborating indicators

**`national_suspected_cases_in_isolation` — has eased slightly off its rebound.** Mon–Sun weekly means: 09-28 … 10-04 = (817 + 759 + 851 + 842 + 869 + 846 + 824 + 896 is eight days — using the seven days 09-28…10-04: 759, 851, 842, 869, 846, 824, 896) = 5887/7 = **841.0**; 10-05 … 10-11 = (890 + 1066 + 980 + 950 + 946 + 945 + 895) = 6672/7 = **953.1**; 10-12 … 10-18 = (899 + 903 + 924 + 916 + 916 + 925 + 937) = 6420/7 = **917.1**. So occupancy rose 841 → 953 and has now eased to 917, i.e. **−3.8%** week on week but still 9% above the 09-28 week. Isolation occupancy leads confirmations (suspects enter isolation before being confirmed or discharged), so it supports a plateau that is tipping very gently downward rather than a renewed decline or a re-acceleration — which is exactly where the 0.99 → 0.975 ratio path sits. The 10-06 value of 1066 remains the highest in the file and is treated as noise inside its weekly mean.

**`national_cumulative_recovered_cases`:** 2088 (09-27) → 2235 (10-04) → 2389 (10-11) → 2550 (10-18). Mon–Sun weekly recoveries **147, 154, 161** — rising gently and monotonically. Recoveries lag confirmation by roughly 2–3 weeks, so this reflects late-September / early-October incidence and is consistent with the plateau rather than with a decline. It is corroborative context only; no forecast quantity is derived from it except the resolved-outcome ratio in §6.

**`national_suspected_cases_under_investigation`:** last value **13393 (2026-08-04)** — now **75 days stale**; the metadata confirms `downloaded_this_run: false` and `latest_date: 2026-08-04` for that series. An unresolved investigation pool of that size against 9552 confirmed cases keeps batch confirmation theoretically live; the 07-22 dump (+369 cases / +236 deaths in one day) is the in-repo precedent. Priced into the right tail only, not the median. Daily new suspected cases (270, 08-04) and suspected deaths (91, 07-11) are likewise stale and unused.

**Report revision and parser risk.** `outdated_INSP_reports.csv` records five republications, the latest moved on 2026-10-05 — **no new republication in the last week**, the first clean week in that file since late September. Combined with the parser validation of §1.1 note 2, this is the main reason widths are trimmed this round rather than held.

### 5.5 Central path for cases — piecewise-exponential integration

λ₀ = **68.7 cases/day** at 10-18. Weekly ratios **0.99 / 0.985 / 0.98 / 0.975** applied to days 1–7, 8–14, 15–21, 22–28. g_k = ln r_k: g₁ = **−0.0100503**, g₂ = **−0.0151136**, g₃ = **−0.0202027**, g₄ = **−0.0253178**.

Full-week integral from a boundary rate R: `R × (7/g)(r − 1)`.

| window | 7/g | (r − 1) | factor | boundary R | new cases |
|---|---|---|---|---|---|
| days 1–7 | −696.4968 | −0.010 | 6.964968 | 68.7000 | **478.49** |
| days 8–14 | −463.1515 | −0.015 | 6.947273 | 68.0130 | **472.50** |
| days 15–21 | −346.4891 | −0.020 | 6.929782 | 66.9928 | **464.25** |
| days 22–28 | −276.4855 | −0.025 | 6.912138 | 65.6529 | **453.80** |

Boundary rates: R(0) = 68.7000; R(7) = 68.7000 × 0.99 = 68.0130; R(14) = 68.0130 × 0.985 = 66.9928; R(21) = 66.9928 × 0.98 = 65.6529; R(28) = 65.6529 × 0.975 = 64.0116.

**Case medians (new): 478 / 473 / 464 / 454.** Total over 28 days = **1869** (mean 66.75/day, between λ₀ = 68.7 and the day-28 rate 64.01 — consistent ✔).
**Case medians (cumulative):** 9552 + 478 = **10030** → **10503** → **10967** → **11421**.

Midpoint cross-checks (independent of the integration): +1 → 68.7 × 7 × e^(g₁/2) = 480.9 × 0.994987 = 478.49 ✔; +2 → 480.9 × 0.99 × e^(g₂/2) = 476.091 × 0.992443 = 472.49 ✔; +3 → 480.9 × 0.97515 × e^(g₃/2) = 468.95 × 0.989950 = 464.24 ✔; +4 → 480.9 × 0.955647 × e^(g₄/2) = 459.57 × 0.987421 = 453.79 ✔.

Step ratios against the last observed week (486): 478/486 = 0.9835, then 473/478 = 0.9895, 464/473 = 0.9810, 454/464 = 0.9784. Geometric mean over the four weeks from the last observed week = (454/486)^(1/4) = e^(−0.068118/4) = **0.9831**/week — essentially the stated 0.9825, the small difference being that λ₀ (68.7/day = 480.9/week) sits just below the last observed week (486).

**Scenario bracket over the 28-day horizon** (integrals from λ₀ = 68.7/day unless stated):

| scenario | new cases | cumulative at 11-15 |
|---|---|---|
| re-acceleration at the matched-window 1.050/week from 69.43/day | ≈ 2088 | ≈ 11640 |
| flat at the complete-week rate 69.43/day | 1944 | 11496 |
| flat at λ₀ = 68.7/day | 1924 | 11476 |
| decline at the 3-week fit 0.999/week | ≈ 1921 | ≈ 11473 |
| **decline at 0.9825/week (≈ this forecast)** | **≈ 1871** | **≈ 11423** |
| **published median path** | **1869** | **11421** |
| decline at the 6-week fit 0.9816/week | ≈ 1868 | ≈ 11420 |
| decline at the 10-week trend 0.9699/week | ≈ 1837 | ≈ 11389 |
| decline at the 4-week blocks 0.9592/week | ≈ 1809 | ≈ 11361 |
| last week's published ratio path (0.975/week from 65.0/day) | ≈ 1757 | ≈ 11309 |

The median sits essentially on the 0.9825/week continuous path and comfortably inside the bracket. Note how narrow the bracket is compared with previous rounds: the plateau has compressed the plausible 28-day range to roughly 1810–2090 new cases before uncertainty is added, which is part of why the published widths come down.

---

## 6. Deaths — level, growth and CFR reasoning (arithmetic)

**Level at the anchor.** Windows ending 10-18:

| k | new deaths | per day |
|---|---|---|
| 28 | 4602 − 3732 = 870 | 31.07 |
| 21 | 4602 − 3924 = 678 | 32.29 |
| 14 | 4602 − 4148 = 454 | **32.43** |
| 8 | 4602 − 4336 = 266 | 33.25 |
| 7 | 4602 − 4381 = **221** | **31.57** |
| 4 | 4602 − 4478 = 124 | 31.00 |
| 3 | 4602 − 4510 = 92 | 30.67 |

**λ_D = 32.0 deaths/day = 224/week**, by the same blend as cases: 0.5 × 31.57 + 0.3 × 32.43 + 0.2 × 32.29 = 15.785 + 9.729 + 6.458 = **31.972** → **32.0**. This is unchanged from last round, because the death rate genuinely did not move: the realised 8-day death rate to the anchor was 33.25/day against a λ_D of 32.0, a log error of only ln(33.25/32.0) = **+0.0383** — a quarter of the case level error. Internal check: λ_D/λ₀ = 32.0/68.7 = **0.4658**, just below the recent same-window death:case ratio (§ below), which is the correct direction given that the 7-day case rate exceeded the 7-day death rate's own trend.

**Death growth.**
- **6-week log-linear regression** on the Mon–Sun totals (284, 222, 192, 224, 233, 221): ln = 5.648973, 5.402677, 5.257495, 5.411646, 5.451019, 5.398162; Σ = 32.569972, mean **5.4283287**. Σ(t−2.5)·dev = −0.551610 + 0.038478 + 0.085417 − 0.008342 + 0.034035 − 0.075418 = **−0.477440**; slope = −0.0272823 → **0.9731**/week. Residuals +0.152438, −0.066575, −0.184475, −0.003042, +0.063613, +0.038039; Σr² = **0.067203**; /4 → **sd = 0.1296/week**; slope SE = 0.030980, t₄ = 2.776 → ±0.086001 → ratio CI **[0.8929, 1.0605]**.
- **3-week regression** (224, 233, 221): mean 5.420276; Σ(t−1)·dev = +0.008630 + 0 − 0.022114 = −0.013484; /2 → slope −0.006742 → **0.9933**/week.
- **Three-week blocks.** 09-07 → 09-27: 3924 − 3226 = 698. 09-28 → 10-18: 678. Ratio 678/698 = 0.971347 → ln = −0.029072, /3 → e^(−0.0096907) = **0.9904**/week.
- **Four-week blocks.** 08-24 → 09-20: 3732 − 2680 = 1052. 09-21 → 10-18: 870. Ratio 870/1052 = 0.826996 → ln = −0.190002, /4 → e^(−0.0475005) = **0.9536**/week.
- **10-week endpoint trend.** (221/367)^(1/9): ln 0.602180 = −0.507240, /9 → e^(−0.0563600) = **0.9452**/week.
- **Innovation sd.** The nine weekly log changes are −0.194935, −0.112005, +0.021979, +0.028572, −0.246296, −0.145182, +0.154151, +0.039373, −0.052857; mean −0.0563556; Σd² = 0.133106, /8 → **sd = 0.1290/week** (vs 0.1483 for cases; ratio **0.870** — deaths are now the smoother series).

Structural mean = (0.9731 + 0.9933 + 0.9904 + 0.9536 + 0.9452)/5 = 4.8556/5 = **0.9711** — about 1.1pp steeper than the case structural mean (0.9822), consistent with a mildly falling death:case ratio.

**Crude cumulative CFR:** 3901/8067 = 0.4836 (09-26) · 4336/8978 = 0.4830 (10-10) · **4602/9552 = 0.4818 (10-18)** — drifting down very slowly over the last month.

**Same-window death:case ratio (Mon–Sun weeks):** 0.4965, 0.4674, 0.5013, 0.4600, 0.5032, **0.4547**. Six-week mean = 2.8831/6 = **0.4805**. Aggregates ending at the anchor: 7-day 221/486 = **0.4547**; 14-day 454/949 = **0.4784**; 21-day 678/1436 = **0.4721**; 28-day 870/1819 = **0.4783**. **Point estimate 0.472, working band [0.42, 0.55].** The drifting ratio is set at **0.473 / 0.471 / 0.469 / 0.467** — centred on the 21-day aggregate (0.4721), below the six-week mean (0.4805) because the three freshest aggregates and the last week all read lower, and drifting down very slightly in line with the falling cumulative CFR. (Last round the placement was 0.486 → 0.483; the ~1.3pp downward move is the single largest change in the death method.)

**Lagged (1-week) death:case ratio** — deaths in week t against cases in week t−1: 0.4719, 0.4796, 0.5349, 0.4846, 0.3881, 0.4042, 0.5849, 0.4784, **0.4773**. Mean of nine = 4.3039/9 = **0.4782**. The lagged ratio remains far noisier than the same-window ratio (range 0.39–0.58 vs 0.45–0.50), which says reported deaths in this series behave close to contemporaneously with confirmations rather than with a clean one-week lag. **Use 0.478** for the lagged method and down-weight it.

**Resolved-outcome CFR (at the anchor):** 4602/(4602 + 2550) = 4602/7152 = **0.6434**. **Unresolved confirmed pool at 10-18 = 9552 − 4602 − 2550 = 2400 cases**, which at that eventual ratio alone owes **≈ 1544 further deaths**. This is why the near-term death floor is sticky: weekly reported deaths are not bounded above by weekly new cases, and a collapse in reported deaths is less plausible than a collapse in reported cases.

**Central path — three methods, then a blend.**

- *(A) Same-window ratio, drifting 0.473 → 0.471 → 0.469 → 0.467, applied to the unrounded case medians.* 478.49 × 0.473 = 226.33; 472.50 × 0.471 = 222.55; 464.25 × 0.469 = 217.73; 453.80 × 0.467 = 211.92. Total **878.5**.
- *(B) Direct death-series extrapolation* from λ_D = 32.0/day at the **death** structural ratio path 0.98 / 0.975 / 0.97 / 0.965 (geometric mean e^(−0.1116172/4) = **0.9725**, matching the death structural mean 0.9711). Window factors 6.929782, 6.912138, 6.894474, 6.874767; boundary rates 32.0000, 31.3600, 30.5760, 29.6587 → **221.75**, **216.76**, **210.81**, **203.90**. Total **853.2**.
- *(C) Lagged ratio 0.478 on the case path shifted back one week.* +1 ← observed cases 10-12 … 10-18 (486) → **232.31**. +2 ← forecast case week +1 (478.49) → **228.72**. +3 ← case week +2 (472.50) → **225.86**. +4 ← case week +3 (464.25) → **221.91**. Total **908.8**.

The three bracket 853–909. Blend with weights **1 / 1 / 0.5** (A and B are the structurally distinct extremes — "deaths follow cases" vs "deaths follow their own series"; C shares its case input with A and is the noisier alignment here):

+1 = (226.33 + 221.75 + 116.16)/2.5 = 564.24/2.5 = **225.7**; +2 = (222.55 + 216.76 + 114.36)/2.5 = 553.67/2.5 = **221.5**; +3 = (217.73 + 210.81 + 112.93)/2.5 = 541.47/2.5 = **216.6**; +4 = (211.92 + 203.90 + 110.96)/2.5 = 526.78/2.5 = **210.7**.

**Death medians (new): 226 / 221 / 217 / 211** (total **875**). **Cumulative:** 4602 → **4828** → **5049** → **5266** → **5477**.

| horizon | new deaths | cum. deaths | implied same-window ratio | implied cum. CFR |
|---|---|---|---|---|
| +1 | **226** | 4828 | 226/478 = 0.4728 | 4828/10030 = 0.4813 |
| +2 | **221** | 5049 | 221/473 = 0.4672 | 5049/10503 = 0.4807 |
| +3 | **217** | 5266 | 217/464 = 0.4677 | 5266/10967 = 0.4802 |
| +4 | **211** | 5477 | 211/454 = 0.4648 | 5477/11421 = 0.4796 |

Implied same-window ratios 0.465–0.473 sit between the last observed week (0.4547) and the 14/21/28-day aggregates (0.4721–0.4784), and below the six-week mean (0.4805). Implied cumulative CFR declines gently, 0.4818 → 0.4796 over the month, continuing the observed drift and staying far below the 0.643 resolved-outcome ratio.

**Floor sanity:** the +1 median needs 226 deaths in 7 days = 32.3/day, against 31.57/day over the last complete week, 32.43/day over 14 days and 32.29/day over 21 — i.e. "hold at the two-to-three-week rate", a 2.3% rise on the last week. That is deliberate: the last week (221) is the *lowest* of the three recent weekly totals (224, 233, 221) and the 14/21-day aggregates both sit above it, so the blend pulls back toward the centre of the recent cluster rather than extrapolating the newest week. **Capacity sanity:** the whole 28-day median death total (875) is well under the ~1544 owed by the unresolved pool alone, so no path here requires newly reported cases to die.

---

## 7. Joint distribution, dependence, and interval construction

### 7.1 The one joint distribution

I model a single predictive distribution over the four increments as **a shared level-and-trend factor plus week-specific noise**, and read off its marginals. Each path draws (i) a level multiplier on λ₀/λ_D, (ii) a weekly-decline multiplier, both applying to *all four* windows, plus (iii) an independent week-specific shock. The dominant uncertainties — where the current rate really is (the realised λ₀ error was +0.099 in logs last round, +0.062 the round before) and how fast the trend actually runs (clean structural estimates span 0.959–1.001; regression CI [0.895, 1.076]) — are by construction common to all four windows. **I assume a correlation of ρ ≈ 0.85 between the log-increments of any two horizons.** High but not 1: the week-specific component remains sizeable (innovation sd 0.148) and, per §5.2, is *negatively* autocorrelated at lag 1 (r₁ = −0.18), which argues against ρ = 1.

The practical consequence, stated explicitly because the task requires it: **quantiles do not add.** At +1 the cumulative quantile is exactly anchor + the matching `new` quantile (one increment, monotone mapping). At +2…+4 I take the running sum of each quantile's deviation from the median and shrink it, because a sum of imperfectly-correlated deviations has smaller spread than the arithmetic sum of the individual spreads. With equal per-window spreads and uniform ρ = 0.85, sd(Σ_h)/Σs = √(h + h(h−1)ρ)/h = √1/1 = 1.000, √3.7/2 = 0.9618, √8.1/3 = 0.9487, √14.2/4 = 0.9421 for h = 1…4. Per-window one-sd spreads here are close to equal (cases 478 × 0.178 = 85, 473 × 0.193 = 91, 464 × 0.212 = 98, 454 × 0.235 = 107; deaths 40, 42, 46, 49), so I use **shrink factors 1.00 / 0.96 / 0.95 / 0.94**.

Worked example (cases, lo90): per-window deviations from the median are −116, −123, −130, −139; running sums −116, −239, −369, −508; shrunk by 1.00/0.96/0.95/0.94 → −116, −229, −351, −478; added to the median cumulatives 10030, 10503, 10967, 11421 → **9914, 10274, 10616, 10943**. Every cumulative cell in the CSV is built this way (the +1 cumulative, with shrink 1.00, is identically anchor + the +1 `new` quantile).

### 7.2 Width calibration

Each `new` increment is distributed about its median as median × exp(±φ(|z|) · σ · |z|), with σ = σ_L below the median and σ_R above. Percentile-to-z: 5th −1.6449, 10th −1.2816, 15th −1.0364, 20th −0.8416, 25th −0.6745, 30th −0.5244, 35th −0.3853, 40th −0.2533, 45th −0.1257, mirrored above.

**The shoulder-fattening factor φ** (retained unchanged; justified in §3, diagnosis 3 — 7 of 10 outturns fell outside the published central 50%) runs 1.20 at the 45th/55th, 1.19 at 40/60, 1.17 at 35/65, 1.15 at 30/70, 1.13 at 25/75, 1.10 at 20/80, 1.07 at 15/85, 1.04 at 10/90, **1.00 at 5/95**. So the 90% interval is exactly the lognormal one, while the 50% interval is ~13% wider and the 10% interval ~20% wider. The effective exponents w = φ·|z| are **0.150840, 0.301427, 0.450801, 0.603060, 0.762185, 0.925760, 1.108948, 1.332864, 1.644900** for the 10%, 20%, …, 90% central intervals.

**Base σ for cases.** Two independent derivations:

- *Variance decomposition.* Week-specific noise **0.1483** (no √(7/8) adjustment this round — every window is 7 days); λ₀ level uncertainty **0.065** (common to all horizons; the 7/14/21-day rates span only ln(69.43/67.79) = 0.024, but the realised level errors were +0.099 and +0.062, so I set it well above the window spread while acknowledging that the identified downward-rounding bias has been removed); trend uncertainty **0.035/week** (between the regression slope SE 0.0331 and the 0.018 log-sd of the five clean structural estimates, pushed to the slope SE to allow for regime risk) × weeks from anchor to window mid-point (0.5, 1.5, 2.5, 3.5) = 0.0175, 0.0525, 0.0875, 0.1225. Root-sum-square → **0.1629, 0.1702, 0.1840, 0.2030**.
- *Regression prediction sd*, s × √(1 + 1/n + k²/Σ(t−t̄)²) with s = 0.1384, n = 6, Σ(t−t̄)² = 17.5, and k = weeks from the regression centre (week-index 2.5) to each horizon's window index (6, 7, 8, 9) = 3.5, 4.5, 5.5, 6.5: √-factors 1.36626, 1.52441, 1.70154, 1.89234 → **0.1891, 0.2110, 0.2355, 0.2619**.

Midpoints: 0.1760, 0.1906, 0.2098, 0.2325. I take values at those midpoints: **cases base σ = 0.178 / 0.193 / 0.212 / 0.235** (last round: 0.198 / 0.225 / 0.246 / 0.270 — a 10–13% trim). The trim is justified by four separable facts, each traceable above: the +1 window is 7 days not 8; the regression residual sd fell 0.1405 → 0.1384; the weekly innovation sd fell 0.1861 → 0.1483 on the restored Mon–Sun alignment; and the data-quality argument that *widened* last round's bands has reversed (curated series re-downloaded through 10-16 and matching the combined file; parser independently validated on 10-15; no new report republication).

**Base σ for deaths.** Same two derivations with the death numbers: decomposition (week noise 0.1290; level uncertainty 0.060; trend 0.036/week × 0.5/1.5/2.5/3.5) → **0.1434, 0.1522, 0.1683, 0.1900**; regression prediction sd with s = 0.1296 → **0.1771, 0.1976, 0.2205, 0.2452**. Midpoints 0.1602, 0.1749, 0.1944, 0.2176. I take values just above these: **deaths base σ = 0.175 / 0.192 / 0.211 / 0.234**, i.e. **0.98× the case values** (last round 1.08×). The reversal is a measured fact, not a stylistic choice: on the Mon–Sun alignment the death series' weekly log-innovation sd is 0.1290 against the case series' 0.1483 (ratio 0.870), because the same-window death:case ratio moves *against* weekly case noise (the 383 dip week carried a ratio of 0.5013; the 487 rebound week 0.4600). I do not push deaths all the way down to 0.87× cases, because the raw weekly coefficients of variation over the last six weeks are near-identical (deaths sd 30.16 / mean 229.33 = 0.1315; cases 60.40 / 477.67 = 0.1264) and because the death path inherits ratio uncertainty from methods A and C.

Right skew is applied as σ_L = 0.945 × base, σ_R = 1.058 × base (σ_R/σ_L = 1.12), unchanged:

| horizon | cases σ_L | cases σ_R | deaths σ_L | deaths σ_R |
|---|---|---|---|---|
| +1 | 0.1682 | 0.1883 | 0.1654 | 0.1852 |
| +2 | 0.1824 | 0.2042 | 0.1814 | 0.2031 |
| +3 | 0.2003 | 0.2243 | 0.1994 | 0.2232 |
| +4 | 0.2221 | 0.2486 | 0.2211 | 0.2476 |

Why these, and why they grow:

1. **Trend direction is two-sided at the 95% level.** The case regression CI is [0.8954, 1.0760] and the death CI [0.8929, 1.0605]; both contain 1.0 comfortably. The five clean case structural estimates span 0.959–1.001 and the momentum readings reach 1.069.
2. **Both tails are genuinely open.** Upside: the 75-day-stale 13,393-case investigation pool with the 07-22 dump as precedent; INSP demonstrably republishes reports (five entries in `outdated_INSP_reports.csv`); isolation occupancy still 9% above its early-October level; matched-window momentum 1.050. Downside: four of the ten recent weeks fell 0.78–0.88 on the prior week; the 4-week block comparison is 0.9592 and the 10-week trend 0.9699; isolation occupancy has just turned down 3.8%; and the anchor's final two days are parser output, however well validated. The modest σ_R/σ_L = 1.12 reflects that the batch-confirmation mechanism has no symmetric counterpart, not a directional view.
3. **Growth with horizon is driven by the trend term.** The 90% width of case `new` runs 290 → 312 → 337 → 368 in absolute counts and **0.607 → 0.660 → 0.726 → 0.811** as a fraction of the median — strictly increasing on both measures, which it could not be last round because the +1 window was 8 days long.

Worked example (+1 cases, median 478, σ_L = 0.1682, σ_R = 0.1883): lo90 = 478 × e^(−1.6449 × 0.1682) = 478 × e^(−0.2766722) = 478 × 0.758303 = 362.5 → **362**; lo50 = 478 × e^(−0.762185 × 0.1682) = 478 × e^(−0.1281995) = 478 × 0.879678 = 420.5 → **420**; hi50 = 478 × e^(+0.762185 × 0.1883) = 478 × e^(0.1435194) = 478 × 1.154329 = 551.8 → **552**; hi90 = 478 × e^(1.6449 × 0.1883) = 478 × e^(0.3097347) = 478 × 1.363063 = 651.5 → **652**. Every other `new` cell in the CSV is the same operation with the horizon's own median and sds.

### 7.3 Reading the bounds

- **+1 cases lo90 = 362** over 7 days = 51.7/day, 0.745 of the last observed week — below every weekly total since the 383 dip, and only marginally above that dip itself. The "the dip resumes and deepens" corner.
- **+1 cases hi90 = 652** over 7 days = 93.1/day — above every weekly total in the series except the 08-10 week (640) and just above it. The backlog-release / report-revision / genuine-re-acceleration corner.
- **+4 cases lo90 = 315/week = 45.0/day**, −34% on the anchor rate: a sustained ≈0.90/week decline for four straight weeks, steeper than any four-week stretch observed since mid-August.
- **+4 cases hi90 = 683/week = 97.6/day**, +42% on the anchor rate: the plateau turns into renewed growth and the curve exceeds its August peak (640). Given that the series has just risen 383 → 487 → 463 → 486, this is a live 5%-tail scenario, not a fantasy.
- **+1 deaths lo90 = 172** over 7 days = 24.6/day, below every multi-day death rate observed since early August (the lowest 7-day reading in the last month is 31.57/day) though above the lowest single days (+19 on 09-25, +21 on 10-10). A genuine floor, kept non-trivially above zero by the ~1544 deaths owed by the unresolved pool.
- **+4 deaths hi90 = 317/week = 45.3/day**, 44% above the current rate — the "deaths stall or rebound while cases fall" corner, which the unresolved pool makes physically available.
- **CFR coherence at +4:** hi90 deaths 5825 / hi90 cases 12172 = 0.4785; median 5477/11421 = 0.4796; lo90 5255/10943 = 0.4802. All near the ~0.47 incremental ratio and far below the 0.643 resolved ceiling. Upper-tail capacity: the +4 hi90 death increment is 5825 − 4602 = **1223**, against ~1544 owed by the unresolved pool alone — feasible, not arithmetically impossible.

### 7.4 Published widths (for audit)

- cases new — 90%: 290, 312, 337, 368 · 50%: 132, 141, 153, 166
- cases cumulative — 90%: 290, 577, 893, 1229 · 50%: 132, 262, 405, 552
- deaths new — 90%: 134, 145, 157, 170 · 50%: 61, 66, 71, 77
- deaths cumulative — 90%: 134, 268, 414, 570 · 50%: 61, 122, 188, 259

Cumulative widths are strictly increasing with horizon for both metrics, and so are the `new` widths (absolute, per-day and as a fraction of the median) — the first round in which that holds without the 8-day-+1 caveat.

Comparison with last round, like for like at +4: the cases `new` 90% width moves 391 → **368** and the 50% width 174 → **166**; as a fraction of the median the 90% width narrows from 0.944 to **0.811**, which is the deliberate trim of §7.2 plus the higher median.

---

## 8. Key assumptions and limitations

1. **The central path is a near-flat plateau reverting gently toward the longer-run decline: weekly ratios 0.99 / 0.985 / 0.98 / 0.975, geometric mean 0.9825/week** — up from last week's 0.975. The evidence: Mon–Sun weekly case totals 640, 563, 516, 586, 572, 475, 383, 487, 463, **486**; a 10-week endpoint trend of 0.9699/week; a 3-week log-linear fit of **0.9990** and 3-week blocks of **1.0014**; a 6-week fit of 0.9816 with 95% CI [0.895, 1.076]; 4-week blocks at 0.9592; and the five-estimate clean structural mean of **0.9822**.
2. **λ₀ = 68.7 cases/day and λ_D = 32.0 deaths/day at 2026-10-18**, each constructed as 0.5 × (last complete Mon–Sun week) + 0.3 × (14-day) + 0.2 × (21-day): cases 0.5 × 69.43 + 0.3 × 67.79 + 0.2 × 68.38 = 68.728; deaths 0.5 × 31.57 + 0.3 × 32.43 + 0.2 × 32.29 = 31.972. **The discretionary downward rounding used in the last two rounds has been retired** — it was the largest identified source of the level error (§3, diagnosis 1). Internal check: λ_D/λ₀ = 0.4658, just below the observed death:case ratio.
3. **The prior round scored ≈68th percentile on cases and ≈63rd on deaths** (observed at 10-18: cases `new` 574 vs a median of 511; deaths 266 vs 243) — the second consecutive outturn inside the central 50% band, and the eleventh consecutive one inside the 90% band. This is the first post-mortem in three rounds with **no imputation**: the target date is fully observed. **What changed:** λ₀ up from 65.0 to 68.7 with the rounding rule retired; the ratio path up from 0.975 to 0.9825 and reversed in shape; widths trimmed ~11%; deaths σ moved from 1.08× to 0.98× cases; weekly alignment switched back to Mon–Sun.
4. **The anti-whipsaw rule is retained.** The weekly log-innovations have lag-1 autocorrelation **r₁ = −0.180** (nine observations), so a dip tends to be followed by a rebound and vice versa. I therefore do not extrapolate the newest week in either direction: the central ratio is the structural mean (0.9822), not the momentum reading (1.044–1.069) and not the steepest single estimate (0.9592). This rests on nine data points and could itself be noise; it is applied only to shrink the level estimate and to choose the structural mean over momentum, not to impose any oscillation on the forecast path.
5. **The steepening of the decline (0.99 → 0.975) is a secondary judgement call, and it reverses last round's flattening.** It rests on the flip in the window-length ordering of the slope estimates (now 3-week blocks 1.0014 and 3-week fit 0.9990 shallowest, 4-week blocks 0.9592 and 10-week trend 0.9699 steepest — the opposite of last round) and on isolation occupancy turning down 3.8%. Its effect is small: a flat 0.9825/week would give a +4 median of 456 rather than 454. I flag it as the most contestable structural choice in this round, because two consecutive rounds have now argued opposite shapes from the same kind of evidence.
6. **Data quality improved this run, and this is priced into width, not level.** The curated GitHub CSVs for cases, deaths, recovered and isolation were re-downloaded (`downloaded_this_run: true`) and run to 2026-10-16 (9415 / 4536 / 2522 / 916), matching the combined file exactly; 10-17 (9455 / 4561, N°156) and 10-18 (9552 / 4602, N°157) come from the INSP SitRep parser, which is independently validated on 10-15 where parser and curated values agree to the unit. 10-03 was backfilled (8544 / 4114). 10-07 and 10-08 remain blank and **no value was interpolated across them**; both fall strictly inside, never at the endpoint of, every window used.
7. **Deaths use a blend of three methods, not a single CFR:** (A) same-window ratio 0.473 → 0.467 on the case medians → 878.5; (B) direct death-series extrapolation at 0.98/0.975/0.97/0.965 from 224/week → 853.2; (C) the 1-week-lagged ratio 0.478 on the case path shifted back a week → 908.8. Weighted 1/1/0.5 → **226 / 221 / 217 / 211**.
8. **The same-window death:case ratio has eased to ~0.472 and the forecast sits just below it (0.465–0.473).** Observed over six Mon–Sun weeks: 0.4965, 0.4674, 0.5013, 0.4600, 0.5032, **0.4547**; aggregates 0.4547 (7 d), 0.4784 (14 d), 0.4721 (21 d), 0.4783 (28 d). Weekly deaths are not capped by weekly new cases: **2400 confirmed cases were unresolved at 10-18, owing ≈ 1544 further deaths** at the observed 0.6434 resolved-outcome ratio — well above the 875 the whole 28-day median path requires.
9. **No backlog dump and no weekday artefact explains the plateau.** The largest single observed day in the last 30 is +102 (10-03); the 10-17/10-18 pair (+40, +97) is a weekend reporting shift summing to a wholly ordinary 68.5/day; the 10-06 → 10-09 three-day block (186) is 62.0/day. The rebound off the 383 week is distributed across all days of the week.
10. **Intervention effects can be neither credited nor excluded from this repository.** There is no vaccination-coverage series, no therapeutic-deployment record, no response-capacity indicator and no narrative source of any kind; the mobility mirror is static or ends 2026-06-08 and contains no case, death or intervention figures. The forecast encodes the observed trajectory empirically and attributes it to nothing. Where the data were too thin for a defensible statement I have said so rather than filled the gap: (a) the cause of the plateau, or of the late-September dip and its reversal; (b) whether the dip was a true incidence trough or a reporting lull later made up; (c) anything about suspected cases or the investigation pool after 2026-08-04; (d) whether the 10-06 isolation spike to 1066 is real; (e) whether the easing of the same-window death:case ratio from ~0.485 to ~0.472 is a genuine shift in reported severity or ratio noise — one month of aggregates cannot separate those, so the ratio is drifted only very slightly rather than extrapolated.
11. **Dependence between horizons is assumed high (ρ ≈ 0.85), not perfect.** Cumulative quantiles are built as anchor + shrunk running sums of the per-window deviations (§7.1), which is why the +4 cumulative 90% interval (1229 wide) is narrower than the arithmetic sum of the four `new` 90% intervals (1307) but far wider than a single window's.
12. **Every window is exactly 7 days this round, including +1** (2026-10-19 … 2026-10-25), because the anchor falls on a Sunday and the horizons are Sundays. No bridging-length adjustment enters anywhere, and the +1 `new` figures are directly comparable with +2…+4.
13. **This forecasts reported *counts* only** — not curve-shape change, not spillover to other countries, not under-ascertainment. Reported confirmed cases are a lower bound on true infections, and nothing here should be read as an estimate of incidence.

---

## 9. Self-check

- Ordering `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` holds in all 16 rows; all values are non-negative integers. ✔
- `new` covers a **7-day** interval at every horizon: +1 = 2026-10-19 … 2026-10-25 (the bridging interval from the anchor, `days_from_anchor` = 7), and clean 7-day weeks at +2/+3/+4; `days_from_anchor` = 7 / 14 / 21 / 28 by day-of-year subtraction from doy 291. ✔
- **+1 cumulative = anchor + +1 new at every one of the 19 quantiles.** Cases: 9552 + (362, 381, 397, 409, 420, 432, 443, 454, 466, 478, 492, 506, 520, 535, 552, 569, 589, 614, 652) = (9914, 9933, 9949, 9961, 9972, 9984, 9995, 10006, 10018, 10030, 10044, 10058, 10072, 10087, 10104, 10121, 10141, 10166, 10204) ✔. Deaths: 4602 + (172, 181, 188, 194, 199, 205, 210, 215, 220, 226, 232, 239, 246, 253, 260, 268, 278, 289, 306) = (4774, 4783, 4790, 4796, 4801, 4807, 4812, 4817, 4822, 4828, 4834, 4841, 4848, 4855, 4862, 4870, 4880, 4891, 4908) ✔
- Cumulative quantiles ≥ anchor everywhere: the minimum case cumulative is 9914 > 9552; the minimum death cumulative is 4774 > 4602. ✔
- Cumulative quantiles non-decreasing across horizons at every one of the 19 levels — verified column by column, e.g. cases lo90 9914 → 10274 → 10616 → 10943, cases median 10030 → 10503 → 10967 → 11421, cases hi90 10204 → 10851 → 11509 → 12172; deaths lo90 4774 → 4942 → 5103 → 5255, deaths median 4828 → 5049 → 5266 → 5477, deaths hi90 4908 → 5210 → 5517 → 5825. ✔
- Cumulative medians = anchor + running sum of `new` medians: cases 9552 + 478 + 473 + 464 + 454 = **11421** ✔; deaths 4602 + 226 + 221 + 217 + 211 = **5477** ✔
- 16 data rows (1 country × 2 metrics × 2 types × 4 horizons) + header; header matches the specified 19-quantile schema exactly. ✔
- Horizon dates are the four Sundays 2026-10-25 / 11-01 / 11-08 / 11-15, all strictly after forecast_date 2026-10-20, weekday verified by day-of-year arithmetic anchored on doy 209 = Tuesday. ✔
- Every current-outbreak figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/outdated_INSP_reports.csv`, `data/processed/uganda/numerical_data_uganda_cases.csv`, or the prior forecast files `forecasts/numbers/2026-10-13.csv` / `reasoning/2026-10-13_numbers-forecast.md`. No figure comes from memory, analogy or any out-of-repo source. ✔
- All arithmetic above was done by hand; no script was written or executed. ✔
