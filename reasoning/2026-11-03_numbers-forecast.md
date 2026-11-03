# Numbers forecast — 2026 Bundibugyo Ebola outbreak, DR Congo (reported confirmed counts)

**forecast_date:** 2026-11-03 (Tuesday; from the pipeline runtime contract — no clock available)
**Information cutoff:** 2026-11-03T00:00:00Z
**Output CSV:** `forecasts/numbers/2026-11-03.csv` (16 rows, DRC only, 19-quantile schema). No prior `2026-11-03*.csv` existed, so no `_v2` suffix.
**Prior round (in-repo; no `prior_forecasts/` mount this run):** `forecasts/numbers/2026-10-27.csv` + `reasoning/2026-10-27_numbers-forecast.md`, and `forecasts/numbers/2026-10-20.csv` whose +1 target is now *fully* observed — both scored in §3, used as priors, not copied.

**Headline: the plateau held and both metrics landed near the median — the first round in which neither level call needed a material correction.** The file now runs to **2026-10-31 (a Saturday)**, so the Sun–Sat alignment and the **8-day +1 bridging window** both carry over; `days_from_anchor` = 8 / 15 / 22 / 29. Complete Sun–Sat confirmed-case weeks now read **651 · 569 · 527 · 563 · 596 · 472 · 395 · 477 · 434 · 477 · 509 · 503**; deaths **365 · 317 · 269 · 264 · 300 · 224 · 202 · 213 · 222 · 225 · 280 · 262**. Last round's big death correction (λ_D 32.0 → 37.7) is **vindicated**: the realised 7-day death rate is 37.43/day, a log error of −0.0072. **The changes this round are small and all in the same direction: λ₀ 71.0 → 71.8 cases/day; λ_D 37.7 → 37.6 deaths/day (effectively unchanged); the same-window death:case ratio nudged from ~0.509 to ~0.517; the case weekly-ratio path lifted from a 0.9987 geometric mean to ~1.0052 because every medium-window slope estimate is now ≥ 1.02; and widths trimmed ~7–8% on both metrics (cases 0.150→0.140 base σ at +1, deaths 0.165→0.152), keeping deaths at ≈1.09× cases.** One new data-quality finding forces a hedge: **the 2026-10-30 deaths value was mis-parsed as 5372 and correctly left blank in the combined CSV**, and the anchor day itself rests on a single scraped SitRep PDF — which is why I trimmed widths only modestly rather than to the variance blend.

---

## 1. Sources actually read (this run)

| File | What I used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative **confirmed** cases & deaths, daily, through **2026-10-31** (last row, line 164); also `national_cumulative_recovered_cases` and `national_suspected_cases_in_isolation` |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance; anchor corroboration; curated-vs-parser status of recent days; the **10-30 deaths mis-parse (5372)**; the 10-27 isolation mis-parse (36 vs 936); staleness of the suspected-case columns |
| `data/processed/outdated_INSP_reports.csv` | 5 rows, latest moved **2026-10-05** (SitRep N°140 for 10-01 superseded by N°141). **Unchanged for a third week** — no new republication. No numbers taken from it |
| `forecasts/numbers/2026-10-27.csv`, `reasoning/2026-10-27_numbers-forecast.md` | Prior forecast + method, scored in §3 (its +1 is 7/8 observed) |
| `forecasts/numbers/2026-10-20.csv` | Its +1 target (2026-10-25) is now **fully** observed; scored cleanly in §3 |

I did **not** take any figure this round from `data/processed/README_bdbv2026_mobility_data.md` (established in prior rounds to contain no case, death or intervention figures; its coverage ends 2025-12-22, before this outbreak) or from `data/processed/uganda/*` (the task forecasts DRC only; other countries enter only through the separate spillover forecast).

There are still **no qualitative/narrative sources in this repository** — no WHO bulletins, no situation-report text, no vaccination-coverage or response-capacity series. Every number below is arithmetic on `DRC_numerical_data_daily.csv`. The sole authority is INSP (the DRC national public-health institute), so there is no inter-organisation disagreement to reconcile; the within-INSP curated-vs-parser conflicts recorded in the metadata are already applied in the combined CSV.

**Basis:** reported **confirmed** cases and **confirmed** deaths (`national_cumulative_confirmed_cases` / `national_cumulative_confirmed_deaths`). Suspected cases and suspected deaths are **not** included in any forecast figure.

### 1.1 Data-quality notes taken from the files themselves

1. **Curated-vs-parser split.** The metadata records the curated GitHub CSVs at `latest_date: 2026-10-29` with `latest_value` **10351 / 5026 / 2788 / 1101** (cases / deaths / recovered / isolation); all four match the combined CSV's 2026-10-29 row (line 162) exactly. So the series is curated-corroborated through **10-29**. Only the last two days come from the INSP SitRep parser: 10-30 (SitRep N°169) and 10-31 (SitRep N°170, `post_url` `insp.cd/sitrep-n170-mve-bdbv-31-10-2026/`).
2. **The 10-30 deaths cell is blank because the parser mis-read it, not because INSP did not report.** The `insp_gap_fallbacks` entry for 2026-10-30 carries `national_cumulative_confirmed_deaths: "5372"`. That value is **impossible**: it exceeds the 10-31 value (5103) on a monotone cumulative series, and would imply +346 deaths on 10-30 followed by −269 on 10-31. The pipeline evidently rejected it, leaving the cell blank in the combined CSV. **I use 5372 nowhere.** The 10-30 *cases* value (10414) is retained and is internally consistent (+63 from 10-29, +53 to 10-31), so I use it for case windows only.
3. **Parser fragility is a live, documented risk.** Besides the 10-30 deaths mis-parse, the metadata's conflict register has a 2026-10-27 entry: `national_suspected_cases_in_isolation` github 936 vs parser 36, `resolution: github_retained`. Both are grid-cell mis-reads of the same family. The parser *was* validated on 10-20 (parser row 9704 / 4687 / 2595 / 1041 matches combined CSV line 153 to the unit), and the 10-31 anchor values are internally coherent (cases +53, deaths +77 over two days, recovered +21, isolation 980). I therefore use the anchor as reported but **hedge the width trim** (§7.2) because the anchor day rests on a single scraped PDF with no curated corroboration.
4. **No interpolation anywhere.** Every rate below is a gap-immune difference between two *observed* cumulative endpoints. The two old interior gaps (10-07, 10-08, both metrics) and the new 10-30 deaths gap all fall strictly *inside* the windows I use, never on an endpoint. The 10-30→10-31 death increment is only ever used as a two-day block (+77 = 38.5/day), never split.
5. **No backlog dump in the window.** The 07-22 event (+369 cases / +236 deaths in one day) remains the only such episode in the file. The largest single day in the last 14 is **+96 cases (10-25)**; in the last 30, **+102 (10-03)**. The largest single observed death day in the last 14 is **+46 (10-25)**.
6. **The anchor is again a Saturday**, so the Sun–Sat weekly alignment adopted last round continues to end exactly on the anchor, and the **+1 window is again 8 days**.
7. **Stale columns, recorded not used.** `national_cumulative_suspected_cases` last value 270 at **2026-08-04**; `national_cumulative_suspected_deaths` 91 at **2026-07-11**; `national_suspected_cases_under_investigation` 13393 at **2026-08-04** — now **88 days stale**. These enter the right tail as a qualitative batch-confirmation risk only (§7.3), never the median.

---

## 2. Frame

**Country.** DRC only (`country = DRC`).

**Weekday verification.** 2026 is not a leap year. Cumulative day-of-year offsets: Jan 31, Feb 59, Mar 90, Apr 120, May 151, Jun 181, Jul 212, Aug 243, Sep 273, Oct 304. So Oct d → doy 273 + d; Nov d → doy 304 + d. The independent weekday fix carried forward from the Uganda metadata string "Tuesday, 28 July 2026" → **doy 209 is a Tuesday**. Everything follows by doy subtraction mod 7:

- 2026-10-31 → doy 304; 304 − 209 = 95; 95 mod 7 = 4 → Tue + 4 = **Saturday** (anchor).
- 2026-11-03 → doy 307; 98 mod 7 = 0 → **Tuesday** ✔ (matches the runtime contract).
- 2026-11-08 → doy 312; 103 mod 7 = 5 → **Sunday** ✔
- 2026-11-15 → doy 319; 110 mod 7 = 5 → **Sunday** ✔
- 2026-11-22 → doy 326; 117 mod 7 = 5 → **Sunday** ✔
- 2026-11-29 → doy 333; 124 mod 7 = 5 → **Sunday** ✔

The four Sundays strictly after forecast_date are therefore **2026-11-08, 11-15, 11-22, 11-29** — matching the runtime contract. (2026-11-01 is a Sunday but is *before* forecast_date, so it is not a horizon; it is also not in the data.)

**Anchor (+0).**

| anchor_date | cum. confirmed cases | cum. confirmed deaths | source |
|---|---|---|---|
| **2026-10-31** (Sat) | **10467** | **5103** | `DRC_numerical_data_daily.csv` last row (line 164); corroborated by `DRC_numerical_data_daily_metadata.json` → `insp_fallback` for 2026-10-31 (SitRep N°170), `values` = cases 10467, deaths 5103, recovered 2824, isolation 980 |

Both metrics are reported on the same latest date, so a single `anchor_date` serves both. 2026-10-31 is also the latest date on or before the 2026-11-03T00:00:00Z cutoff on which **either** metric is reported — note that for *deaths* the previous reported date is 10-29 (10-30 is blank, §1.1 note 2), so taking the last *deaths* observation at 10-31 is correct and no interpolation is implied.

**`days_from_anchor`** (doy subtraction from 304): 312 − 304 = **8**; 319 − 304 = **15**; 326 − 304 = **22**; 333 − 304 = **29**.

So the **+1 `new` figure covers an 8-day bridging interval (2026-11-01 … 2026-11-08)**; +2/+3/+4 are clean 7-day weeks. The 8 days are handled inside the piecewise-exponential integration (§5.5), not by pro-rating a weekly figure.

---

## 3. Scoring the prior forecasts — cases ≈61st (final) and ≈51st–59th (provisional); deaths ≈88th (final) and ≈55th–59th (provisional)

### 3.1 The 2026-10-20 forecast's +1 target (2026-10-25) is now fully observed

Window 10-19 … 10-25, 7 days.
- **Observed cases:** 10060 − 9552 = **508**.
- **Observed deaths:** 4887 − 4602 = **285**.

Published 2026-10-20 `+1` rows (`forecasts/numbers/2026-10-20.csv` lines 2 and 10):

| metric | lo90 | lo50 | median | hi10 | hi20 | hi30 | hi50 | hi70 | hi80 | hi90 | observed | percentile |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| cases new | 362 | 420 | **478** | 492 | 506 | 520 | 552 | 589 | 614 | 652 | **508** | **≈60.7th** |
| deaths new | 172 | 199 | **226** | 232 | 239 | 246 | 260 | 278 | 289 | 306 | **285** | **≈88.2nd** |

Arithmetic: 508 lies between hi20 = 506 (60th pct) and hi30 = 520 (65th): 60 + 5 × (508 − 506)/(520 − 506) = 60 + 5 × 0.1429 = **60.7**. 285 lies between hi70 = 278 (85th) and hi80 = 289 (90th): 85 + 5 × (285 − 278)/(289 − 278) = 85 + 5 × 0.6364 = **88.2**.
Cumulative cross-check (same information, different row): cases cum 10060 sits between hi20 = 10058 and hi30 = 10072 → 60.7 ✔; deaths cum 4887 sits between hi70 = 4880 and hi80 = 4891 → 88.2 ✔.

Last round I scored this target *provisionally* at ≈51st–57th (cases) and ≈85th–86th (deaths) on 6 of 7 days. The final readings are **60.7** and **88.2** — both a little hotter than the provisional estimate, i.e. the right-truncated scoring was mildly optimistic, which is worth remembering: **do not treat a partially-observed score as settled.**

### 3.2 The 2026-10-27 forecast's +1 target (2026-11-01) is 7 of 8 days observed

The prior +1 window was 10-25 … 11-01 (8 days). The series stops at 10-31, so **7 of 8 days are observed**. I score it twice, as last round, and report both.

- **Observed cases 10-25 … 10-31 (7 d):** 10467 − 9964 = **503** (71.86/day).
- **Observed deaths 10-25 … 10-31 (7 d):** 5103 − 4841 = **262** (37.43/day).
- Prior +1 medians (8 d): cases **571**, deaths **292**. Pro-rata 7/8: cases **499.63**, deaths **255.50**.

*Method 1 — scale the prior distribution to 7/8.* Case ratio 503/499.63 = 1.006745; ln = 0.006722; divided by the prior's +1 case σ_R (0.158700) gives w = 0.04236, between w = 0 (50th) and w = 0.150840 (55th): 0.04236/0.150840 = 0.281 → **≈51.4th percentile**. Death ratio 262/255.50 = 1.025440; ln = 0.025121; /σ_R (0.174570) = w = 0.14390: 0.14390/0.150840 = 0.954 → **≈54.8th percentile**.

*Method 2 — impute 2026-11-01 (a Sunday).* Recent Sundays, cases: 10-11 +88, 10-18 +97, 10-25 +96 → take ≈ +93 → 8-day total ≈ **596**. Deaths: 10-11 +45, 10-18 +41, 10-25 +46 → take ≈ +44 → 8-day total ≈ **306**. Against the published 2026-10-27 +1 rows: 596 lies between hi10 = 585 (55th) and hi20 = 599 (60th) → 55 + 5 × (11/14) = **≈58.9th**; 306 lies between hi10 = 299 (55th) and hi20 = 307 (60th) → 55 + 5 × (7/8) = **≈59.4th**.

| Prior +1 target (2026-11-01) | lo90 | lo50 | median | hi50 | hi90 | observed (7 d / imputed 8 d) | percentile |
|---|---|---|---|---|---|---|---|
| DRC cases new | 452 | 513 | **571** | 645 | 742 | 503 / ≈596 | ≈**51st–59th** |
| DRC deaths new | 226 | 259 | **292** | 333 | 389 | 262 / ≈306 | ≈**55th–59th** |

**Thirteen rounds running, every scored outturn has fallen inside the 90% band.**

### 3.3 Diagnosis

**Case percentile history** (now with 10-25 final): ~87 (08-11), ~20 (08-18), ~12 (08-25), ~84 (09-01), ~61 (09-08), ~6 (09-15), ~11 (09-22), ~82 (09-29), ~65 (10-06), ~68 (10-13), **~60.7 (10-20, final)**, ~51–59 (10-27, provisional). Mean of the eleven *final* readings = (87+20+12+84+61+6+11+82+65+68+60.7)/11 = 556.7/11 = **50.6** — unbiased.

**Death percentile history:** the 10-20 round's ~88.2 was the last of the pre-correction series; this round's ~55–59 is the first reading after the λ_D correction, and it is close to centred. **The single largest change of the last round — raising λ_D 32.0 → 37.7 and the death:case ratio ~0.47 → ~0.51 — was the right call and is retained essentially unchanged.**

Three readings, each acted on:

1. **The case level method is now reliable two rounds running; let it track.** λ₀ was 71.0/day; the realised 7-day rate was **71.86/day** — a log error of ln(71.86/71.0) = **+0.0120**, against +0.0004 last round. Keep the 0.5/0.3/0.2 blend untouched.
2. **The death level method is now also reliable.** λ_D was 37.7/day; the realised 7-day rate was **37.43/day** — a log error of ln(37.43/37.7) = **−0.0072**. The +0.219 miss of two rounds ago is fully corrected. Keep the blend and the ratio anchoring; raise nothing.
3. **The trend call was again slightly too flat, but only slightly, and in the same direction as last round.** The published path had geometric mean 0.9987/week; the realised Sun–Sat week was 503 against 509, a matched-window ratio of **0.9882** — so on the *headline* reading the path was if anything too steep. But the *smoothed* level moved up: the trailing-7 weekly mean went 485.3 → **512.3** (+5.6%), and the 14-day rate went 70.43 → **72.29**/day. Three rounds in a row the medium-window slope estimates have sat above 1.0 and I have shaded the central path below them; three rounds in a row the realised level has come in at or slightly above the median. I therefore lift the central path a little — from 0.9987 to **1.0052/week** — while still shading well below the structural mean (1.0285).

**Interval-shape diagnostic, recorded and *not* acted on.** Of the eleven final case outturns, **4 fell inside the central 50% band** against an expected 5.5, and **0 fell outside the 90% band** against an expected ≈1.1. That is the classic "too-peaked shoulders, generous tails" pattern that the shoulder-fattening factor φ already exists to correct. Both deviations are within one binomial standard deviation (sd of Binomial(11, 0.5) = 1.66; sd of Binomial(11, 0.1) = 0.99), so **I leave φ unchanged** rather than tune on noise — but this is the reason the width trim below is modest (~7–8%) rather than the ~15% the variance blend alone would support.

**What I changed as a result.**

1. **λ₀ 71.0 → 71.8 cases/day (+1.1%)**, same 0.5/0.3/0.2 blend of the 7-/14-/21-day weekday-balanced rates.
2. **λ_D 37.7 → 37.6 deaths/day (−0.3%)** — effectively unchanged; the correction holds.
3. **Case weekly-ratio path 1.01/1.00/0.995/0.99 → 1.015/1.008/1.002/0.996** (geometric mean 0.9987 → **1.0052**).
4. **Same-window death:case ratio path 0.515→0.506 replaced by 0.520→0.514**, anchored on the 21-day (0.5151) and 28-day (0.5143) aggregates.
5. **Death ratio path for method B 1.00/0.99/0.985/0.98 → 1.005/1.00/0.995/0.99** — the "surge held, now eases" reading rather than "surge decays".
6. **Widths trimmed ~7–8% on both metrics** (cases base σ 0.150/0.160/0.175/0.195 → **0.140/0.150/0.164/0.182**; deaths 0.165/0.178/0.195/0.215 → **0.152/0.164/0.180/0.200**), keeping deaths at **≈1.09×** cases to match the measured innovation-sd ratio 0.1437/0.1302 = 1.104.
7. **Retained judgements.** The 07-22 dump stays in the anchor and out of every forward rate; all rate statistics use gap-immune cumulative differences; the between-horizon shrink construction (ρ ≈ 0.85) is retained; the anti-whipsaw rule is retained and applied symmetrically; φ is retained unchanged; no turning point is imposed.

---

## 4. The data window used

**Daily flow, 10-18 → 10-31** (curated GitHub through 10-29; parser for 10-30/10-31):

| date | wkday | cases | Δ | deaths | Δ | recovered | isolation |
|---|---|---|---|---|---|---|---|
| 10-18 | Sun | 9552 | — | 4602 | — | 2550 | 937 |
| 10-19 | Mon | 9637 | +85 | 4646 | +44 | 2574 | 1029 |
| 10-20 | Tue | 9704 | +67 | 4687 | +41 | 2595 | 1041 |
| 10-21 | Wed | 9765 | +61 | 4727 | +40 | 2618 | 1091 |
| 10-22 | Thu | 9816 | +51 | 4757 | +30 | 2635 | 1130 |
| 10-23 | Fri | 9876 | +60 | 4803 | +46 | 2646 | 1018 |
| 10-24 | Sat | 9964 | +88 | 4841 | +38 | 2670 | 1008 |
| 10-25 | Sun | 10060 | +96 | 4887 | +46 | 2684 | — |
| 10-26 | Mon | 10141 | +81 | 4928 | +41 | 2708 | 999 |
| 10-27 | Tue | 10193 | +52 | 4960 | +32 | 2749 | 936 |
| 10-28 | Wed | 10274 | +81 | 4992 | +32 | 2766 | 1052 |
| 10-29 | Thu | 10351 | +77 | 5026 | +34 | 2788 | 1101 |
| 10-30 | Fri | 10414 | +63 | *(blank)* | — | 2803 | 1002 |
| **10-31** | **Sat** | **10467** | **+53** | **5103** | **+77 (2 d)** | **2824** | **980** |

Increment check (cases, 10-25 … 10-31): 96 + 81 + 52 + 81 + 77 + 63 + 53 = **503** = 10467 − 9964 ✔. Deaths: 46 + 41 + 32 + 32 + 34 + 77 = **262** = 5103 − 4841 ✔ (the +77 is the unsplit 10-30/10-31 two-day block).

**Complete Sun–Sat weekly totals** (cumulative differences at Saturday endpoints; all three gap days fall inside a week, never on an endpoint):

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
| **10-25 → 10-31** | **503** | **0.988** | **262** | **0.936** | **0.5209** |

Arithmetic (cases): 503 = 10467 − 9964; 509 = 9964 − 9455; 477 = 9455 − 8978; 434 = 8978 − 8544; 477 = 8544 − 8067; 395 = 8067 − 7672; 472 = 7672 − 7200; 596 = 7200 − 6604; 563 = 6604 − 6041; 527 = 6041 − 5514; 569 = 5514 − 4945; 651 = 4945 − 4294.
(Deaths): 262 = 5103 − 4841; 280 = 4841 − 4561; 225 = 4561 − 4336; 222 = 4336 − 4114; 213 = 4114 − 3901; 202 = 3901 − 3699; 224 = 3699 − 3475; 300 = 3475 − 3175; 264 = 3175 − 2911; 269 = 2911 − 2642; 317 = 2642 − 2325; 365 = 2325 − 1960.

Over the twelve weeks the net is 651 → 503: ln(503/651) = ln 0.7726575 = −0.257919; /11 = −0.0234472 → e^ = **0.9768/week**. The last four weeks are **477, 434, 477, 509, 503** (five shown), mean of the last four = (434 + 477 + 509 + 503)/4 = 1923/4 = **480.75**; mean of the last two = **506**.

**Trailing-7-day totals**, V(d) − V(d−7), at every date 10-25 → 10-31:

| ending | 10-25 | 10-26 | 10-27 | 10-28 | 10-29 | 10-30 | 10-31 |
|---|---|---|---|---|---|---|---|
| cases | 508 | 504 | 489 | 509 | 535 | 538 | **503** |
| deaths | 285 | 282 | 273 | 265 | 269 | — | **262** |

Cases: 10060 − 9552 = 508; 10141 − 9637 = 504; 10193 − 9704 = 489; 10274 − 9765 = 509; 10351 − 9816 = 535; 10414 − 9876 = 538; 10467 − 9964 = 503.
Deaths: 4887 − 4602 = 285; 4928 − 4646 = 282; 4960 − 4687 = 273; 4992 − 4727 = 265; 5026 − 4757 = 269; (10-30 blank); 5103 − 4841 = 262.

**The two traces again tell different stories, and again that is the crux.** The case trace wanders in a **489–538** band with a mean of (508+504+489+509+535+538+503)/7 = 3586/7 = **512.3**, against **485.3** a week earlier (3397/7) — a smoothed week-on-week move of **+5.6%**. The death trace falls near-monotonically from **285 to 262** (285, 282, 273, 265, 269, —, 262), i.e. the late-October death surge has *peaked and is easing*, but its weekly mean over the six available readings (1636/6 = **272.7**) is still above the comparable six-weekday mean of the prior week (1479/6 = **246.5**). Read together: **cases drifting gently up on a smoothed basis while the headline week is flat; deaths off their peak but still well above the pre-surge level.** That is exactly what the central paths below encode.

---

## 5. Cases — level and growth, with arithmetic

### 5.1 Matched-window week-on-week ratios (momentum)

7-day windows against the identically-aligned window one week earlier, computed only where all four endpoints exist:

| ending | B = V(d) − V(d−7) | A = V(d−7) − V(d−14) | B/A |
|---|---|---|---|
| 10-24 | 9964 − 9455 = 509 | 9455 − 8978 = 477 | 1.0671 |
| 10-28 | 10274 − 9765 = 509 | 9765 − 9277 = 488 | 1.0430 |
| 10-31 | 10467 − 9964 = 503 | 9964 − 9455 = 509 | **0.9882** |

14-day matched: 10-04 → 10-17 = 9455 − 8544 = 911; 10-18 → 10-31 = 10467 − 9455 = 1012. Ratio 1012/911 = 1.110867 → per week √1.110867 = **1.0540**. **As in the last two rounds, momentum is not the central call** — using it is what produced the 09-15 → 09-29 whipsaw. It enters as a reference only, and here it points in two directions at once (0.988 on the newest matched week, 1.054 on the 14-day block), which is itself informative.

### 5.2 Longer windows, regressions, and the noise structure

All blocks are gap-immune cumulative differences ending at the anchor unless stated. Only multiples of 7 days are weekday-balanced, so those are the ones used for level and trend.

- **Rate levels ending at the anchor.** 7-day 503/7 = **71.86**/day; 14-day 1012/14 = **72.29**; 21-day (10467 − 8978 = 1489)/21 = **70.90**; 28-day (10467 − 8544 = 1923)/28 = **68.68**. These cluster much more tightly than last round: the spread is ln(72.29/68.68) = **0.0512** against 0.073 a week ago.
- **The 14-day rate ladder** (the most robust level statistic in the file, since each reading is weekday-balanced and averages two weeks): ending 10-03 **62.29**, 10-10 **65.07**, 10-17 **65.07**, 10-24 **70.43**, 10-31 **72.29**. Arithmetic: (8544−7672)/14 = 872/14; (8978−8067)/14 = 911/14; (9455−8544)/14 = 911/14; (9964−8978)/14 = 986/14; (10467−9455)/14 = 1012/14. Four-step geometric growth (72.29/62.29)^(1/4): ln(1.160539) = 0.148885; /4 = 0.037221 → **1.0379/week**. **This is the single strongest piece of evidence that the October rise is real and not an end-effect** — it is monotone non-decreasing across five consecutive weekly readings.
- **28-day rate ladder:** ending 10-17 (9455 − 7672)/28 = 1783/28 = **63.68**; 10-24 1897/28 = **67.75**; 10-31 1923/28 = **68.68**. Ratios 1.0639, **1.0137** — rising but decelerating sharply.
- **Three-week blocks.** 09-20 → 10-10 (21 d): 8978 − 7672 = 1306. 10-11 → 10-31 (21 d): 1489. Ratio 1489/1306 = 1.140123; ln = 0.131136; /3 → e^(0.043712) = **1.0447**/week. *Dip-contaminated*: the earlier block contains the 395 week.
- **Four-week blocks.** 09-06 → 10-03 (28 d): 8544 − 6604 = 1940. 10-04 → 10-31 (28 d): 1923. Ratio 1923/1940 = 0.991237; ln = −0.008801; /4 → e^(−0.0022003) = **0.9978**/week.
- **6-week log-linear regression** on Sun–Sat weekly totals (395, 477, 434, 477, 509, 503), t = 0…5. ln = 5.9788858, 6.1675165, 6.0730445, 6.1675165, 6.2324479, 6.2205902; Σ = 36.8400014, mean = **6.1400002**; Σ(t−2.5)² = 17.5. Deviations −0.1611144, +0.0275163, −0.0669557, +0.0275163, +0.0924477, +0.0805900 (Σ ≈ 0 ✔). Σ(t−2.5)·dev = 0.402786 − 0.0412745 + 0.0334779 + 0.0137582 + 0.1386716 + 0.2014750 = **+0.7488942**; slope = 0.7488942/17.5 = **+0.0427940** → weekly ratio e^0.042794 = **1.0437**.
- **Regression residual sd.** Residuals −0.0541294, +0.0917073, −0.0455587, +0.0061193, +0.0282567, −0.0263950 (Σ ≈ 0 ✔); Σr² = **0.01494841**; /4 = 0.00373710 → **sd = 0.0611/week** (down from 0.0863). Slope SE = 0.0611/√17.5 = 0.0611/4.1833 = 0.014606; t₄ = 2.776 → ±0.040546 → slope CI [+0.002248, +0.083340] → **weekly-ratio 95% CI [1.0023, 1.0869]**. *This CI excludes 1.0*, but only because the 6-week window begins at the 395 trough; I treat it as a warning not to call a decline, not as proof of growth.
- **4-week regression** (434, 477, 509, 503): ln mean 6.1733998; dev −0.1003553, −0.0058833, +0.0590481, +0.0471904; Σ(t−1.5)·dev = 0.1505330 + 0.0029417 + 0.0295241 + 0.0707856 = 0.2537844; /5 → slope **+0.0507569** → **1.0521**/week. Dip-contaminated at t = 0.
- **3-week regression** (477, 509, 503): mean 6.2068515; Σ(t−1)·dev = 0.0393350 + 0 + 0.0137387 = 0.0530737; /2 → slope **+0.0265369** → **1.0269**/week.
- **2-week blocks** **1.0540** (§5.1) — short, noisy, upper reference only.
- **Smoothed trailing-7 week-on-week** (§4): 485.3 → 512.3 = **1.0556**/week. Noise-resistant (it averages seven overlapping 7-day totals) but it *includes* the 535/538 readings that straddle the low Fri/Sat pair of the prior week, so it overstates somewhat.
- **12-week endpoint trend.** (503/651)^(1/11) = **0.9768**/week.

**Noise structure.** The eleven week-to-week log changes of the Sun–Sat case series are −0.134629, −0.076680, +0.066079, +0.056960, −0.233262, −0.178093, +0.188631, −0.094472, +0.094472, +0.064932, **−0.011858**. Mean = −0.257920/11 = **−0.0234473** (= the 0.9768/week trend ✔). Deviations give Σd² = **0.169484**, /10 → **innovation sd = 0.1302 per week** (was 0.1372). Lag-1 autocovariance = −0.020860/10 = −0.0020860, so **r₁ = −0.0020860/0.0169484 = −0.123** (was −0.129). Mean reversion persists, essentially unchanged. Consequences used below: (i) the level estimate shrinks the newest week toward a longer average rather than extrapolating it; (ii) multi-week-ahead uncertainty grows slightly slower than a random walk.

**Synthesis — six structurally distinct, window-diverse estimates:** 12-week endpoint trend **0.9768**, 4-week blocks **0.9978**, 3-week blocks **1.0447**, 6-week fit **1.0437**, 4-week fit **1.0521**, smoothed trailing-7 momentum **1.0556**. Simple mean = 6.1707/6 = **1.0285**; sd of the six = **0.0329**. The 3-week fit (1.0269), the 2-week blocks (1.0540) and the newest matched window (0.9882) sit inside or below and are used as references.

**Central call: weekly ratios 1.015 / 1.008 / 1.002 / 0.996**, geometric mean = e^((0.0148886 + 0.0079681 + 0.0019980 − 0.0040080)/4) = e^(0.0208467/4) = e^(0.0052117) = **1.0052/week**. Four judgement calls, each named:

1. **The central ratio is set far below the structural mean (1.0285), at roughly one-fifth of its distance above 1.0.** Two reasons. (a) *Dip-recovery contamination*: four of the six structural estimates (3-week blocks, 6-week fit, 4-week fit, and partly the smoothed momentum) have the 395 and/or 434 trough weeks in their base period, so they measure a **level restoration**, not an ongoing growth process; the two estimates with no trough in the base (4-week blocks 0.9978, 12-week trend 0.9768) are both ≤ 1.0. (b) *Anti-whipsaw*: with r₁ = −0.12 I do not extrapolate the newest week in **either** direction — not the 509 last round, and not the 0.988 this round.
2. **But the ratio is lifted from last round's 0.9987 to 1.0052.** The evidence that forced this is the 14-day rate ladder (62.29 → 65.07 → 65.07 → 70.43 → 72.29/day): five consecutive weekday-balanced readings, monotone non-decreasing, which no end-effect argument can explain away. Three rounds running I have shaded below the medium-window estimates and three rounds running the outturn has landed at or above the median (61st, 51–59th, and on the smoothed level clearly above). A +0.65pp/week lift is the minimum honest response.
3. **The path still decelerates with horizon (1.015 → 0.996).** The window-length ordering of the slope estimates is unchanged in sign: short/medium windows highest (4-week fit 1.0521, 3-week blocks 1.0447, 6-week fit 1.0437), longest windows lowest (4-week blocks 0.9978, 12-week trend 0.9768); and the 28-day rate ladder is itself decelerating (+6.4% then +1.4%). The natural reading is that the October uptick persists near-term and reverts toward the longer-run near-flat path over four weeks.
4. **I do not impose a turning point in either direction.** No re-acceleration, no floor, no end date, no terminal plateau. The series is carried forward at the rate twelve weeks of data support, with the uncertainty twelve noisy weeks warrant. In particular I explicitly decline to read the 503-after-509 as the start of a decline: one week-on-week ratio of 0.988 is well inside the innovation sd of 0.130.

**Intervention effects.** The repository contains no vaccination-coverage series, no deployment record of any medical countermeasure, no response-capacity indicator and no narrative source. I therefore cannot attribute the plateau, the late-September dip, the October uptick, the late-October death surge or its easing to any specific pharmaceutical or non-pharmaceutical intervention, and I neither add a step-change for one nor exclude one within the forecast window. The forecast encodes the observed trajectory empirically through the ratio sequence and attributes it to nothing. This is a limitation of the evidence, stated rather than filled.

### 5.3 Level at the anchor (2026-10-31)

Weekday-balanced windows ending at the anchor, V(10-31) − V(10-31 − k):

| k (days) | window | new cases | per day |
|---|---|---|---|
| 28 | 10-03 → 10-31 | 1923 | 68.68 |
| 21 | 10-10 → 10-31 | 1489 | 70.90 |
| 14 | 10-17 → 10-31 | 1012 | **72.29** |
| 7 | 10-24 → 10-31 | **503** | **71.86** |

**λ₀ = 71.8 cases/day = 502.6/week at 2026-10-31.** Construction, the same blend as the last three rounds: 0.5 × 71.8571 + 0.3 × 72.2857 + 0.2 × 70.9048 = 35.9286 + 21.6857 + 14.1810 = **71.7953** → **71.8**. Taken as-is; no discretionary rounding in either direction. Two sanity checks: (i) λ₀ sits essentially *on* the last complete week (71.86) and just below the 14-day rate (72.29), which is right when those two agree and the longer windows sit lower; (ii) unlike last round there is no 7-day/8-day end-effect ambiguity to resolve — the unbalanced windows ending at the anchor read 10-day (10467 − 9765)/10 = 70.20, 11-day (10467 − 9704)/11 = 69.36, 13-day (10467 − 9552)/13 = 70.38 — all within 3% of λ₀, against 3–6% below last round.

### 5.4 Corroborating indicators

**`national_suspected_cases_in_isolation` — off its peak, no longer a strong upward signal.** Sun–Sat weekly means: 10-11 … 10-17 = 6378/7 = **911.1**; 10-18 … 10-24 = (937+1029+1041+1091+1130+1018+1008) = 7254/7 = **1036.3**; 10-25 … 10-31 = (999+936+1052+1101+1002+980) = 6070/**6** = **1011.7** (10-25 is blank; the mean is over the six observed days, and the 10-27 value is the curated 936, not the parser's mis-read 36 — §1.1 note 3). So occupancy went 911 → 1036 → 1012: still the second-highest weekly mean in the file, but no longer climbing. Last round record occupancy was the main reason I kept the case path flat rather than declining; this round it supports "elevated plateau" rather than "about to accelerate", which is consistent with a central ratio of 1.005 rather than 1.03.

**`national_cumulative_recovered_cases`:** 2356 (10-10) → 2530 (10-17) → 2670 (10-24) → 2824 (10-31). Sun–Sat weekly recoveries **174, 140, 154**. Weekly resolved-outcome CFR: 225/399 = 0.564, 280/420 = 0.667, **262/416 = 0.630** — the newest week down from the surge peak, corroborating the death-trace easing in §4.

**Unresolved confirmed pool.** cases − deaths − recovered: 8978 − 4336 − 2356 = **2286** (10-10); 9455 − 4561 − 2530 = **2364** (10-17); 9964 − 4841 − 2670 = **2453** (10-24); 10467 − 5103 − 2824 = **2540** (10-31). Weekly increments +78, +89, +87 — the pool is still growing at a steady ~85/week. It rules out the benign "one-off reconciliation cleared a backlog of old cases" reading of the death surge (that would shrink the pool), and it means weekly reported deaths are not bounded above by weekly new confirmations.

**Report revision and parser risk.** `outdated_INSP_reports.csv` records five republications, the latest moved 2026-10-05 — **a third clean week with no new republication**, which supports a width trim. Against that, the 10-30 deaths mis-parse (5372) and the 10-27 isolation mis-parse (36 vs 936) show the parser *does* fail on grid cells, and the anchor day has no curated corroboration (§1.1 notes 2–3) — which is why the trim is ~7% and not the ~15% the variance blend alone would support.

### 5.5 Central path for cases — piecewise-exponential integration over an 8-day +1 window

λ₀ = **71.8 cases/day** at 10-31. Weekly ratios **1.015 / 1.008 / 1.002 / 0.996** applied to days 0–8, 8–15, 15–22, 22–29 (the first segment is 8 days long; the *rate* still changes at the weekly pace, so the per-day exponent is a = ln(r)/7 throughout).

g_k = ln r_k: g₁ = **+0.0148886**, g₂ = **+0.0079681**, g₃ = **+0.0019980**, g₄ = **−0.0040080**.
a_k = g_k/7: a₁ = **+0.00212694**, a₂ = **+0.00113830**, a₃ = **+0.00028543**, a₄ = **−0.00057257**.

Segment integral from boundary rate R over length L: `R × (e^(aL) − 1)/a`.

| window | days | length | boundary R | factor (e^(aL) − 1)/a | new cases |
|---|---|---|---|---|---|
| +1 (11-01 → 11-08) | 0–8 | 8 | 71.8000 | 8.068450 | **579.31** |
| +2 (11-09 → 11-15) | 8–15 | 7 | 73.0322 | 7.027960 | **513.27** |
| +3 (11-16 → 11-22) | 15–22 | 7 | 73.6164 | 7.006970 | **515.83** |
| +4 (11-23 → 11-29) | 22–29 | 7 | 73.7637 | 6.986000 | **515.31** |

Boundary rates: R(0) = 71.8000; R(8) = 71.8000 × e^(8a₁) = 71.8000 × 1.0171611 = 73.0322; R(15) = 73.0322 × 1.008 = 73.6164; R(22) = 73.6164 × 1.002 = 73.7637; R(29) = 73.7637 × 0.996 = 73.4686.

Worked check of the +1 factor: 8a₁ = 0.01701552; e^0.01701552 = 1.01716110; (1.01716110 − 1)/0.00212694 = 0.01716110/0.00212694 = **8.068450**. × 71.8 = **579.31** ✔ (= 72.41/day, i.e. 0.8% above λ₀ and 0.8% above the last complete week's 71.86/day, and 0.2% above the 14-day rate).

**Case medians (new): 579 / 513 / 516 / 515.** Total over 29 days = 579.31 + 513.27 + 515.83 + 515.31 = **2123.72** (mean 73.23/day, between λ₀ = 71.8 and the day-22 peak 73.76 — consistent ✔).
**Case medians (cumulative):** 10467 + 579 = **11046** → 11559 → 12075 → **12590** (= 10467 + 2123 ✔).

Implied weekly rates: +1 is 579.31 × 7/8 = 506.9/week-equivalent; then 513.3, 515.8, 515.3. Against the last observed week 503, the 14-day mean 506, the 21-day mean 496.3 and the 28-day mean 480.8 — the path starts essentially on the 14-day mean and rises only 2.4% over four weeks. (The small hump at +3/+4 rather than a strictly rising sequence is the arithmetic of a decelerating-growth path integrated over fixed 7-day windows; the *daily* rate rises monotonically to day 22 and then eases, which is the intended shape.)

**Scenario bracket over the 29-day horizon** (integrals from λ₀ = 71.8/day unless stated):

| scenario | new cases | cumulative at 11-29 |
|---|---|---|
| growth at the 4-week fit 1.0521/week | ≈ 2300 | ≈ 12767 |
| growth at the 6-week fit 1.0437/week | ≈ 2278 | ≈ 12745 |
| growth at the structural mean 1.0285/week | ≈ 2208 | ≈ 12675 |
| **published median path (geo. mean 1.0052/week)** | **2124** | **12590** |
| flat at the last complete week 71.86/day | 2084 | 12551 |
| flat at λ₀ = 71.8/day | 2082 | 12549 |
| decline at the 4-week blocks 0.9978/week | ≈ 2074 | ≈ 12541 |
| last round's path (0.9987/week from 71.0/day) | ≈ 2059 | ≈ 12526 |
| decline at the 12-week trend 0.9768/week | ≈ 1985 | ≈ 12452 |

The median sits just 2% above a flat continuous path at λ₀, comfortably inside a bracket spanning roughly 1985–2300 new cases before uncertainty is added.

---

## 6. Deaths — level, growth and CFR reasoning (arithmetic)

**Level at the anchor.** Windows ending 10-31 (all endpoints observed; the blank 10-30 deaths cell is never an endpoint):

| k | new deaths | per day |
|---|---|---|
| 28 | 5103 − 4114 = 989 | 35.32 |
| 21 | 5103 − 4336 = 767 | 36.52 |
| 14 | 5103 − 4561 = **542** | **38.71** |
| 7 | 5103 − 4841 = **262** | **37.43** |
| 6 | 5103 − 4887 = 216 | 36.00 |
| 4 | 5103 − 4960 = 143 | 35.75 |
| 2 | 5103 − 5026 = 77 | 38.50 |

**λ_D = 37.6 deaths/day = 263.2/week**, by the same blend as cases: 0.5 × 37.4286 + 0.3 × 38.7143 + 0.2 × 36.5238 = 18.7143 + 11.6143 + 7.3048 = **37.6334** → **37.6**. This is a **−0.3%** move on last round's 37.7 — i.e. the big correction of last round is confirmed, not extended. Internal check: λ_D/λ₀ = 37.6/71.8 = **0.5237**, between the 21-day aggregate ratio (0.5151) and the 14-day (0.5356) — the right ordering given that the death surge is easing while cases drift up.

**Death growth.**
- **6-week log-linear regression** on Sun–Sat totals (202, 213, 222, 225, 280, 262): ln = 5.3082677, 5.3612921, 5.4026774, 5.4161004, 5.6347896, 5.5683445; Σ = 32.6914717, mean **5.4485786**. Deviations −0.1403109, −0.0872865, −0.0459012, −0.0324782, +0.1862110, +0.1197659 (Σ ≈ 0 ✔). Σ(t−2.5)·dev = 0.3507773 + 0.1309298 + 0.0229506 − 0.0162391 + 0.2793165 + 0.2994148 = **+1.0671499**; slope = **+0.0609800** → **1.0629**/week. Residuals +0.0121391, +0.0041835, −0.0154112, −0.0629682, +0.0947410, −0.0326841; Σr² = **0.01441147**; /4 → **sd = 0.0600/week**; slope SE = 0.014343, t₄ = 2.776 → ±0.039816 → ratio CI **[1.0214, 1.1061]**. Trough-contaminated at t = 0 (the 202 week).
- **4-week regression** (222, 225, 280, 262): mean 5.5054780; Σ(t−1.5)·dev = 0.1542009 + 0.0446888 + 0.0646558 + 0.0942998 = 0.3578453; /5 → slope **+0.0715691** → **1.0742**/week.
- **3-week regression** (225, 280, 262): mean 5.5397448; Σ(t−1)·dev = 0.1236444 + 0 + 0.0285997 = 0.1522441; /2 → slope **+0.0761221** → **1.0791**/week — driven by the 280 surge week in the middle; upper reference.
- **Three-week blocks.** 09-20 → 10-10: 4336 − 3699 = 637. 10-11 → 10-31: 767. Ratio 767/637 = 1.204082; ln = 0.1857176; /3 → e^(0.0619059) = **1.0639**/week. Trough-contaminated.
- **Four-week blocks.** 09-06 → 10-03: 4114 − 3175 = 939. 10-04 → 10-31: 989. Ratio 989/939 = 1.053248; ln = 0.0518782; /4 → e^(0.0129696) = **1.0131**/week.
- **2-week blocks.** 10-04 → 10-17: 4561 − 4114 = 447. 10-18 → 10-31: 542. Ratio 1.212528; ln = 0.1927074; /2 → **1.1011**/week. Upper reference only.
- **Matched newest window.** 262/280 = **0.9357**.
- **12-week endpoint trend.** (262/365)^(1/11): ln 0.717808 = −0.331553; /11 → e^(−0.0301410) = **0.9703**/week.
- **Innovation sd.** The eleven weekly log changes are −0.140996, −0.164191, −0.018762, +0.127834, −0.292136, −0.103379, +0.053024, +0.041387, +0.013423, +0.218689, **−0.066444**; mean −0.0301410; Σd² = 0.206513, /10 → **sd = 0.1437/week** (vs 0.1302 for cases; ratio **1.104** — deaths remain the noisier series).

Structural mean of the five window-diverse estimates (12-week 0.9703, 4-week blocks 1.0131, 6-week fit 1.0629, 3-week blocks 1.0639, 4-week fit 1.0742) = 5.1844/5 = **1.0369** — about 0.8pp steeper than the case structural mean (1.0285), and, like it, inflated by a trough in the base period.

**Crude cumulative CFR:** 4561/9455 = 0.48239 (10-17) · 4841/9964 = 0.48585 (10-24) · **5103/10467 = 0.48753 (10-31)** — three consecutive small upticks.

**Same-window death:case ratio (Sun–Sat weeks):** 0.5114, 0.4465, 0.5115, 0.4717, 0.5501, **0.5209**. Six-week mean = 3.0121/6 = **0.50202**. Aggregates ending at the anchor: 7-day 262/503 = **0.52087**; 14-day 542/1012 = **0.53557**; 21-day 767/1489 = **0.51511**; 28-day 989/1923 = **0.51430**. These are far tighter than last round's (0.5501/0.5122/0.5120/0.4955). **Point estimate 0.517, working band [0.46, 0.57].** The drifting ratio is set at **0.520 / 0.518 / 0.516 / 0.514** — anchored between the 7-day (0.521) and the two long aggregates (0.515, 0.514), with a very slight downward drift as the surge week's influence decays. (Last round the placement was 0.515 → 0.506; the realised newest week was 0.5209, so a +1pp lift is warranted.)

**Lagged (1-week) death:case ratio** — deaths in week t against cases in week t−1: 0.4280, 0.5392, 0.4654, 0.5184, 0.5870, **0.5147**. Mean of six = 3.0527/6 = **0.50878** → use **0.509**. As before the lagged ratio is noisier than the same-window ratio (range 0.43–0.59 vs 0.45–0.55), confirming that reported deaths in this series behave close to contemporaneously with confirmations. Down-weighted accordingly.

**Resolved-outcome CFR (at the anchor):** 5103/(5103 + 2824) = 5103/7927 = **0.64375**. **Unresolved confirmed pool at 10-31 = 2540 cases**, which at that eventual ratio alone owes **≈ 1635 further deaths** (2540 × 0.64375 = 1635.1). This is why the near-term death floor is sticky and why a collapse in reported deaths is less plausible than a collapse in reported cases.

**Central path — three methods, then a blend.**

- *(A) Same-window ratio, 0.520 → 0.518 → 0.516 → 0.514, applied to the unrounded case medians* (the +1 ratio applies to the 8-day case window, so the windows match): 579.31 × 0.520 = **301.24**; 513.27 × 0.518 = **265.87**; 515.83 × 0.516 = **266.17**; 515.31 × 0.514 = **264.87**. Total **1098.15**.
- *(B) Direct death-series extrapolation* from λ_D = 37.6/day at the death ratio path **1.005 / 1.000 / 0.995 / 0.990** (geometric mean e^(−0.0100753/4) = **0.9975**/week). g: +0.0049875, 0, −0.0050125, −0.0100503; a: +0.00071250, 0, −0.00071607, −0.00143576. Segment factors 8.022810, 7.000000, 6.982460, 6.964960; boundary rates 37.6000, 37.8149, 37.8149, 37.6258 → **301.66**, **264.70**, **264.04**, **262.06**. Total **1092.46**. (This path is near-flat while the death structural mean is 1.0369: that is the anti-whipsaw rule applied to deaths — the newest week fell 6.4% and I will not extrapolate that either, so method B assumes the elevated level roughly holds and then eases very gently.)
- *(C) Lagged ratio 0.509 on the case path shifted back one window.* +1 ← observed cases in the 8 days *before* the window (10-24 … 10-31 = 10467 − 9876 = 591) → 591 × 0.509 = **300.82**. +2 ← forecast +1 cases scaled to 7 days (579.31 × 7/8 = 506.90) → **258.01**. +3 ← case window +2 (513.27) → **261.25**. +4 ← case window +3 (515.83) → **262.56**. Total **1082.64**.

The three bracket 1083–1098 — much tighter than last round's 998–1078, because the three methods now agree about the level. Blend with weights **1 / 1 / 0.5** (A and B are the structurally distinct extremes — "deaths follow cases" vs "deaths follow their own series"; C shares its case input with A and is the noisier alignment):

+1 = (301.24 + 301.66 + 0.5 × 300.82)/2.5 = 753.31/2.5 = **301.32**
+2 = (265.87 + 264.70 + 0.5 × 258.01)/2.5 = 659.575/2.5 = **263.83**
+3 = (266.17 + 264.04 + 0.5 × 261.25)/2.5 = 660.835/2.5 = **264.33**
+4 = (264.87 + 262.06 + 0.5 × 262.56)/2.5 = 658.21/2.5 = **263.28**

**Death medians (new): 301 / 264 / 264 / 263** (total 1092). **Cumulative:** 5103 → **5404** → **5668** → **5932** → **6195**.

| horizon | new deaths | days | per day | cum. deaths | implied same-window ratio | implied cum. CFR |
|---|---|---|---|---|---|---|
| +1 | **301** | 8 | 37.6 | 5404 | 301/579 = 0.5199 | 5404/11046 = 0.4892 |
| +2 | **264** | 7 | 37.7 | 5668 | 264/513 = 0.5146 | 5668/11559 = 0.4903 |
| +3 | **264** | 7 | 37.7 | 5932 | 264/516 = 0.5116 | 5932/12075 = 0.4913 |
| +4 | **263** | 7 | 37.6 | 6195 | 263/515 = 0.5107 | 6195/12590 = 0.4920 |

Implied same-window ratios 0.511–0.520 sit at the 21-/28-day aggregates (0.5151, 0.5143), above the six-week mean (0.502) and below the 14-day (0.5356). Implied cumulative CFR rises gently, 0.4875 → 0.4920, because the incremental ratio exceeds the cumulative one; it stays far below the 0.6437 resolved-outcome ratio.

**Floor sanity:** the +1 median is 37.6/day against 37.43 over the last complete week, 38.71 over 14 days, 36.52 over 21 and 35.32 over 28 — i.e. "the elevated level holds". That is the deliberate middle course between "the surge resumes" (~41/day, which the 2-week blocks at 1.1011/week would imply) and "it fully reverts to the pre-surge 32/day" (~256 over 8 days, which sits between lo60 and lo50 — about a 1-in-4 chance under this forecast). **Capacity sanity:** the whole 29-day median death total (1092) is well under the ~1635 owed by the unresolved pool alone, so no path here requires newly reported cases to die.

---

## 7. Joint distribution, dependence, and interval construction

### 7.1 The one joint distribution

I model a single predictive distribution over the four increments as **a shared level-and-trend factor plus window-specific noise**, and read off its marginals. Each path draws (i) a level multiplier on λ₀/λ_D, (ii) a weekly-trend multiplier, both applying to *all four* windows, plus (iii) an independent window-specific shock. The dominant uncertainties — where the current rate really is (the weekday-balanced window readings span ln(72.29/68.68) = 0.051 for cases and ln(38.71/35.32) = 0.092 for deaths) and how fast the trend actually runs (clean structural estimates span 0.977–1.056 for cases; the regression CI is [1.002, 1.087]) — are by construction common to all four windows. **I assume a correlation of ρ ≈ 0.85 between the log-increments of any two horizons**, unchanged from the last two rounds. High but not 1: the window-specific component remains sizeable (innovation sd 0.130 cases / 0.144 deaths) and is *negatively* autocorrelated at lag 1 (r₁ = −0.12), which argues against ρ = 1.

The practical consequence, stated explicitly because the task requires it: **quantiles do not add.** At +1 the cumulative quantile is exactly anchor + the matching `new` quantile (one increment, monotone mapping). At +2…+4 I take the running sum of each quantile's deviation from the median and shrink it, because a sum of imperfectly-correlated deviations has smaller spread than the arithmetic sum of the individual spreads. With approximately equal per-window spreads and uniform ρ = 0.85, sd(Σ_h)/Σs = √(h + h(h−1)ρ)/h = √1/1 = 1.000, √3.7/2 = 0.9618, √8.1/3 = 0.9487, √14.2/4 = 0.9421 for h = 1…4. Per-window one-sd spreads are close to equal here (cases 579 × 0.140 = 81, 513 × 0.150 = 77, 516 × 0.164 = 85, 515 × 0.182 = 94; deaths 46, 43, 48, 53), so I use **shrink factors 1.000 / 0.962 / 0.949 / 0.942**.

Worked example (cases, lo90): per-window deviations from the median are −113, −106, −116, −127; running sums −113, −219, −335, −462; shrunk by 1.000/0.962/0.949/0.942 → −113, −211, −318, −435; added to the median cumulatives 11046, 11559, 12075, 12590 → **10933, 11348, 11757, 12155**. Every cumulative cell in the CSV is built this way (the +1 cumulative, with shrink 1.000, is identically anchor + the +1 `new` quantile).

### 7.2 Width calibration

Each `new` increment is distributed about its median as median × exp(±φ(|z|) · σ · |z|), with σ = σ_L below the median and σ_R above. Percentile-to-z: 5th −1.6449, 10th −1.2816, 15th −1.0364, 20th −0.8416, 25th −0.6745, 30th −0.5244, 35th −0.3853, 40th −0.2533, 45th −0.1257, mirrored above.

**The shoulder-fattening factor φ** (retained unchanged — see the diagnostic in §3.3) runs 1.20 at the 45th/55th, 1.19 at 40/60, 1.17 at 35/65, 1.15 at 30/70, 1.13 at 25/75, 1.10 at 20/80, 1.07 at 15/85, 1.04 at 10/90, **1.00 at 5/95**. The effective exponents w = φ·|z| are **0.150840, 0.301427, 0.450801, 0.603060, 0.762185, 0.925760, 1.108948, 1.332864, 1.644900** for the 10%, 20%, …, 90% central intervals.

**Base σ for cases.** Two independent derivations, then a 2:1 blend.

- *Variance decomposition.* Window-specific noise **0.1302** (no length adjustment for the 8-day +1 window: the observed week-to-week variation is a *rate-level* shock, not daily counting noise — daily counts near 72 imply a Poisson relative weekly sd of only 1/√503 = 4.5%, a third of the measured 13.0%, so the shock does not average down with window length). λ₀ level uncertainty **0.055**, down from 0.075 because the weekday-balanced window readings now disagree by only ln(72.29/68.68) = 0.051 (vs 0.073) and because there is no 485-vs-509 end-effect ambiguity this round. Trend uncertainty **0.032/week** (above the regression slope SE 0.0146, just below the 0.0329 spread of the six structural estimates) × weeks from anchor to window mid-point (0.571, 1.643, 2.643, 3.643) = 0.0183, 0.0526, 0.0846, 0.1166. Root-sum-square → **0.1425, 0.1508, 0.1647, 0.1832**.
- *Regression prediction sd*, s × √(1 + 1/n + k²/Σ(t−t̄)²) with s = 0.0611, n = 6, Σ(t−t̄)² = 17.5 and k = weeks from the regression centre (week index 2.5) to each window index (6.071, 7.071, 8.071, 9.071) = 3.571, 4.571, 5.571, 6.571: √-factors 1.37672, 1.53643, 1.71469, 1.90630 → **0.0841, 0.0939, 0.1048, 0.1165**.

2:1 blend (decomposition weighted double, because the regression residual sd 0.0611 rests on six points that happen to lie close to a line, while the innovation sd rests on eleven): **0.1231, 0.1318, 0.1447, 0.1610**. I publish **cases base σ = 0.140 / 0.150 / 0.164 / 0.182**, i.e. **11–14% above the blend**. Against last round (0.150 / 0.160 / 0.175 / 0.195) that is a **6.7% trim**, justified by three separable facts: the regression residual sd fell 0.0863 → 0.0611; the weekly innovation sd fell 0.1372 → 0.1302; and the level is far better identified (window spread 0.073 → 0.051). I do *not* trim to the blend itself, for three stated reasons: the 8-day +1 window; the parser-only, uncorroborated anchor day plus the two documented mis-parses (§1.1 notes 2–3); and the shoulder diagnostic (only 4 of 11 outturns inside the central 50%, §3.3), which argues the mid-range bands are if anything already a touch narrow.

**Base σ for deaths.** Same two derivations with the death numbers. Decomposition: window noise **0.1437**; level uncertainty **0.065** (down from 0.090 — the 7-, 14-, 21- and 28-day readings now span ln(38.71/35.32) = 0.092 against 0.175 last round, and the realised level error was −0.0072 in logs); trend **0.042/week** (regression SE 0.0143, structural spread 0.0442 — a value near the latter) × 0.571/1.643/2.643/3.643 = 0.0240, 0.0690, 0.1110, 0.1530 → **0.1595, 0.1722, 0.1929, 0.2197**. Regression prediction sd with s = 0.0600 and the same √-factors → **0.0826, 0.0922, 0.1029, 0.1144**. 2:1 blend → **0.1339, 0.1455, 0.1629, 0.1846**. I publish **deaths base σ = 0.152 / 0.164 / 0.180 / 0.200**, i.e. **≈1.09× the case values** and 8–14% above the blend. The 1.09 ratio is a measured fact, not a stylistic choice: the death series' weekly log-innovation sd is 0.1437 against the case series' 0.1302 (ratio 1.104). The trim versus last round is **7.0–7.9%**, essentially the same as for cases — unlike last round, where cases were trimmed 17% and deaths 7%.

Right skew is applied as σ_L = 0.945 × base, σ_R = 1.058 × base (σ_R/σ_L = 1.12), unchanged:

| horizon | cases σ_L | cases σ_R | deaths σ_L | deaths σ_R |
|---|---|---|---|---|
| +1 | 0.132300 | 0.148120 | 0.143640 | 0.160816 |
| +2 | 0.141750 | 0.158700 | 0.154980 | 0.173512 |
| +3 | 0.154980 | 0.173512 | 0.170100 | 0.190440 |
| +4 | 0.171990 | 0.192556 | 0.189000 | 0.211600 |

Why these, and why they grow:

1. **Trend direction is two-sided in substance even where the formal CI is not.** The case 6-week regression CI is [1.0023, 1.0869] and the death CI [1.0214, 1.1061] — both technically exclude 1.0 — but both regressions start at a trough week, and the two trough-free estimates (4-week blocks 0.9978 / 1.0131; 12-week trend 0.9768 / 0.9703) straddle or sit below 1.0. The honest state of knowledge is "flat to modestly rising", and the widths encode that.
2. **Both tails are genuinely open.** Upside: isolation occupancy still at the second-highest weekly mean in the file (1012); the 88-day-stale 13,393-case investigation pool with the 07-22 dump as precedent; INSP demonstrably republishes reports; the 14-day rate ladder rising for five straight readings; and for deaths, a pool of 2540 unresolved cases owing ≈1635 deaths. Downside: four of the twelve recent weeks fell 0.79–0.91 on the prior week; the 12-week trends are 0.9768 / 0.9703; the newest matched windows are 0.988 (cases) and 0.936 (deaths); and the death trailing-7 trace is falling (285 → 262). The modest σ_R/σ_L = 1.12 reflects that the batch-confirmation mechanism has no symmetric counterpart, not a directional view.
3. **Growth with horizon is driven by the trend term**, the only component scaling with distance from the anchor. The 90% width of case `new` runs 273 → 259 → 286 → 319 in absolute counts and **0.471 → 0.505 → 0.554 → 0.619** as a fraction of the median — strictly increasing in relative terms; the absolute dip at +2 is purely the 8-day/7-day window-length change at +1.

Worked example (+1 cases, median 579.31, σ_L = 0.132300, σ_R = 0.148120): lo90 = 579.31 × e^(−1.6449 × 0.1323) = 579.31 × e^(−0.217620) = 579.31 × 0.804430 = 466.0 → **466**; lo50 = 579.31 × e^(−0.762185 × 0.1323) = 579.31 × e^(−0.100837) = 579.31 × 0.904080 = 523.7 → **524**; hi50 = 579.31 × e^(+0.762185 × 0.14812) = 579.31 × e^(0.112895) = 579.31 × 1.119515 = 648.5 → **649**; hi90 = 579.31 × e^(1.644900 × 0.14812) = 579.31 × e^(0.243640) = 579.31 × 1.275884 = 739.1 → **739**. Every other `new` cell in the CSV is the same operation with that horizon's own median and sds.

### 7.3 Reading the bounds

- **+1 cases lo90 = 466** over 8 days = 58.3/day, 0.81 of the last observed week's rate — below every weekly rate since the 395 dip week. The "the October rise was a reporting artefact and the decline resumes" corner.
- **+1 cases hi90 = 739** over 8 days = 92.4/day — above every weekly rate in the series except the 08-09 week (93.0/day). The backlog-release / report-revision / genuine-re-acceleration corner, kept live by the 88-day-stale investigation pool and the still-elevated isolation occupancy.
- **+4 cases lo90 = 388/week = 55.4/day**, −23% on the anchor rate: a sustained ≈0.935/week decline for four straight weeks.
- **+4 cases hi90 = 707/week = 101.0/day**, +41% on the anchor rate: the plateau becomes renewed growth exceeding the August peak (651/week). Given the 14-day rate ladder has risen five readings running, this is a live 5%-tail scenario.
- **+1 deaths lo90 = 238** over 8 days = 29.8/day — below every 7-day death rate observed since July, and a full reversal of the late-October surge plus some. Kept non-trivially above zero by the ~1635 deaths owed by the unresolved pool. A complete reversion to the pre-surge 32/day would give 256 over 8 days, which sits between lo60 (264) and lo50 (270) — i.e. the forecast assigns roughly a 1-in-4 chance to full reversion.
- **+4 deaths hi90 = 373/week = 53.3/day**, +42% on the current 37.4/day — the "the surge resumes and compounds" corner, which the death 2-week blocks (1.1011/week) and 4-week fit (1.0742) make available.
- **CFR coherence at +4:** hi90 deaths 6560 / hi90 cases 13226 = 0.4960; median 6195/12590 = 0.4920; lo90 5953/12155 = 0.4897. All near the ~0.51 incremental ratio applied to a lower cumulative base, and far below the 0.6437 resolved ceiling. Upper-tail capacity: the +4 hi90 death increment is 6560 − 5103 = **1457**, against ~1635 owed by the unresolved pool alone — feasible, not arithmetically impossible.

### 7.4 Published widths (for audit)

- cases new — 90%: 273, 259, 286, 319 · 50%: 125, 118, 131, 145
- cases cumulative — 90%: 273, 512, 776, 1071 · 50%: 125, 234, 355, 489
- deaths new — 90%: 155, 147, 162, 180 · 50%: 71, 67, 74, 81
- deaths cumulative — 90%: 155, 290, 440, 607 · 50%: 71, 133, 201, 276

Cumulative widths are strictly increasing with horizon for both metrics. The `new` widths dip at +2 in absolute terms only because +1 covers 8 days and +2 covers 7; as a fraction of the median they increase monotonically (cases 0.471, 0.505, 0.554, 0.619; deaths 0.515, 0.557, 0.614, 0.684).

Comparison with last round, like for like at +4: the cases `new` 90% width moves 331 → **319** and, as a fraction of the median, 0.665 → **0.619**; the deaths `new` 90% width moves 185 → **180** and as a fraction of the median 0.737 → **0.684**. Both narrow modestly and by similar proportions — the intended consequence of §3.3.

---

## 8. Key assumptions and limitations

1. **The central case path is near-flat with a modest upward tilt that decays: weekly ratios 1.015 / 1.008 / 1.002 / 0.996, geometric mean 1.0052/week** — up from last round's 0.9987. The evidence: Sun–Sat weekly case totals 651, 569, 527, 563, 596, 472, 395, 477, 434, 477, 509, **503**; a 12-week endpoint trend of 0.9768/week; a 6-week log-linear fit of **1.0437** with 95% CI [1.0023, 1.0869]; a 4-week fit of 1.0521; 3-week blocks 1.0447; 4-week blocks 0.9978; a smoothed trailing-7 week-on-week move of 1.0556; a six-estimate structural mean of **1.0285**; and against all of those, a newest matched-window ratio of **0.9882**. The published path sits about one-fifth of the way from 1.0 to the structural mean, which is the price of the anti-whipsaw and dip-contamination discounts.
2. **λ₀ = 71.8 cases/day and λ_D = 37.6 deaths/day at 2026-10-31**, each constructed as 0.5 × (last complete Sun–Sat week) + 0.3 × (14-day) + 0.2 × (21-day): cases 0.5 × 71.8571 + 0.3 × 72.2857 + 0.2 × 70.9048 = 71.7953; deaths 0.5 × 37.4286 + 0.3 × 38.7143 + 0.2 × 36.5238 = 37.6334. Both taken as-is. Internal check: λ_D/λ₀ = 0.5237, between the 21-day aggregate ratio (0.5151) and the 14-day (0.5356).
3. **The prior round scored ≈51st–59th on cases and ≈55th–59th on deaths** (target 2026-11-01, right-truncated at 7 of 8 days, computed two ways in §3.2); the round before that, now **fully** observed, scored **60.7th** on cases and **88.2nd** on deaths (§3.1). **What changed:** λ₀ +1.1%; λ_D −0.3% (the big correction of last round is confirmed, not extended); the case ratio path lifted from 0.9987 to 1.0052; the same-window death:case ratio lifted ~1pp to 0.520→0.514; widths trimmed ~7–8% on both metrics. A lesson recorded from §3.1: **a partially-observed score is not settled** — last round's provisional 51st–57th / 85th–86th became 60.7 / 88.2 once the final day landed, so this round's provisional readings should be treated as lower bounds on the final percentile.
4. **The anti-whipsaw rule is retained, and applied symmetrically.** The weekly log-innovations have lag-1 autocorrelation **r₁ = −0.123** for cases (eleven observations). I therefore do not extrapolate the newest week in either direction: the central case ratio sits well below the structural mean (1.0285) *and* well above the newest matched window (0.9882); the death path (method B) is near-flat even though the death structural mean is 1.0369 and the newest matched window is 0.9357. The rule rests on eleven data points and could itself be noise; it is used only to shrink, never to impose oscillation.
5. **The most contestable judgement in this round is how much of the medium-window slope to believe.** Four of six structural case estimates have the 395 and/or 434 trough weeks in their base period; strip those out and the trend estimates fall to ~0.98–1.00. Keep them and the central ratio would be ~1.03, giving a +4 weekly total near 560 rather than 515. I resolve it at 1.0052 — much closer to the trough-free reading — because a level restoration after a dip is not evidence of a growth rate. If the trough-contaminated estimates are in fact right, the +4 median is ~8% low, which sits between hi20 and hi30; if the 12-week trend is right, it is ~7% high, between lo30 and lo20. Both are well inside the published 60% interval.
6. **The death level is held, not raised further.** The last complete week ran 37.43/day, the 14-day 38.71, the 21-day 36.52; the median path runs 37.6 → 37.6/day. The trailing-7 death trace is *falling* within the week (285 → 262), which argues the late-October surge has peaked; but the unresolved pool is still growing +87/week and the 21-/28-day aggregates are below the current level, which argues against a sharp fall. "Hold and ease very gently" is the midpoint, and the lower tail stays open (a full reversion to 32/day sits around the 22nd–28th percentile at +1).
7. **Deaths use a blend of three methods, not a single CFR:** (A) same-window ratio 0.520 → 0.514 on the case medians → 1098.2; (B) direct death-series extrapolation at 1.005/1.000/0.995/0.990 from 37.6/day → 1092.5; (C) the 1-week-lagged ratio 0.509 on the case path shifted back one window → 1082.6. Weighted 1/1/0.5 → **301 / 264 / 264 / 263**. The three-method bracket (1083–1098) is far tighter than last round's (998–1078), which is itself a sign the death dynamics are better identified now.
8. **Weekly deaths are not capped by weekly new cases:** **2540 confirmed cases were unresolved at 10-31, owing ≈ 1635 further deaths** at the observed 0.64375 resolved-outcome ratio — above the 1092 the whole 29-day median path requires, and above even the +4 hi90 increment of 1457.
9. **No backlog dump explains anything in the window.** The largest single day in the last 14 is +96 cases (10-25); the largest in the last 30 is +102 (10-03). The 10-30/10-31 death block (+77 over two days = 38.5/day) is wholly ordinary. The 07-22 event remains the only dump in the file.
10. **One new data-quality hazard, handled explicitly.** The 2026-10-30 deaths value was parsed as **5372** — impossible against the 10-31 value of 5103 — and is correctly blank in the combined CSV. I use it nowhere and interpolate nothing; the 10-30/10-31 death increment is only ever used as an unsplit two-day block. The 10-27 isolation mis-parse (36 vs 936, github retained) is the same failure mode. Because the anchor day (10-31) is itself parser-only with no curated corroboration, I hedged the width trim rather than taking the full variance-blend reduction.
11. **Intervention effects can be neither credited nor excluded from this repository.** There is no vaccination-coverage series, no deployment record of any medical countermeasure, no response-capacity indicator and no narrative source. The forecast encodes the observed trajectory empirically and attributes it to nothing. Where the data were too thin for a defensible statement I have said so rather than filled the gap: (a) the cause of the October case rise or of the late-September dip; (b) whether the late-October death surge was a genuine rise in reported fatality or a change in recording practice, and whether its easing is real — two weeks cannot separate those, which is why the median holds the level and both tails stay open; (c) anything about suspected cases or the investigation pool after 2026-08-04; (d) whether the fall in isolation occupancy from 1036 to 1012 is a real decline in admissions or reporting noise over six observed days; (e) whether the low Tuesday pair (+52 on 10-27, +67 on 10-20) is a weekday reporting pattern or chance.
12. **Dependence between horizons is assumed high (ρ ≈ 0.85), not perfect.** Cumulative quantiles are built as anchor + shrunk running sums of the per-window deviations (§7.1), which is why the +4 cumulative 90% interval for cases (1071 wide) is narrower than the arithmetic sum of the four `new` 90% intervals (1137) but far wider than a single window's.
13. **The +1 window is 8 days (2026-11-01 … 2026-11-08)**, because the anchor is a Saturday and the horizons are Sundays; +2/+3/+4 are clean 7-day weeks. The 8 days are handled inside the piecewise-exponential integration (§5.5), not by pro-rating a weekly figure, and the `new` width at +1 is correspondingly larger in absolute terms than at +2 while being smaller as a fraction of the median.
14. **This forecasts reported *counts* only** — not curve-shape change, not spillover to other countries, not under-ascertainment. Reported confirmed cases are a lower bound on true infections, and nothing here should be read as an estimate of incidence.

---

## 9. Self-check

- Ordering `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` holds in all 16 rows; all values are non-negative integers. ✔
- `new` covers the **8-day** bridging interval at +1 (2026-11-01 … 2026-11-08, `days_from_anchor` = 8) and clean **7-day** weeks at +2/+3/+4; `days_from_anchor` = 8 / 15 / 22 / 29 by day-of-year subtraction from doy 304. ✔
- **+1 cumulative = anchor + +1 new at every one of the 19 quantiles.** Cases: 10467 + (466, 486, 500, 513, 524, 535, 546, 557, 568, 579, 592, 606, 619, 633, 649, 664, 683, 706, 739) = (10933, 10953, 10967, 10980, 10991, 11002, 11013, 11024, 11035, 11046, 11059, 11073, 11086, 11100, 11116, 11131, 11150, 11173, 11206) ✔. Deaths: 5103 + (238, 249, 257, 264, 270, 276, 282, 289, 295, 301, 309, 316, 324, 332, 341, 350, 360, 373, 393) = (5341, 5352, 5360, 5367, 5373, 5379, 5385, 5392, 5398, 5404, 5412, 5419, 5427, 5435, 5444, 5453, 5463, 5476, 5496) ✔
- Cumulative quantiles ≥ anchor everywhere: the minimum case cumulative is 10933 > 10467; the minimum death cumulative is 5341 > 5103. ✔
- Cumulative quantiles non-decreasing across horizons at every one of the 19 levels — verified column by column, e.g. cases lo90 10933 → 11348 → 11757 → 12155; cases median 11046 → 11559 → 12075 → 12590; cases hi90 11206 → 11860 → 12533 → 13226; deaths lo90 5341 → 5550 → 5755 → 5953; deaths median 5404 → 5668 → 5932 → 6195; deaths hi90 5496 → 5840 → 6195 → 6560. ✔
- Cumulative medians = anchor + running sum of `new` medians: cases 10467 + 579 + 513 + 516 + 515 = **12590** ✔; deaths 5103 + 301 + 264 + 264 + 263 = **6195** ✔
- 16 data rows (1 country × 2 metrics × 2 types × 4 horizons) + header; header matches the specified 19-quantile schema exactly. ✔
- Horizon dates are the four Sundays 2026-11-08 / 11-15 / 11-22 / 11-29, all strictly after forecast_date 2026-11-03, weekday verified by day-of-year arithmetic anchored on doy 209 = Tuesday. ✔
- Every current-outbreak figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/outdated_INSP_reports.csv`, or the prior forecast files `forecasts/numbers/2026-10-27.csv`, `forecasts/numbers/2026-10-20.csv`, `reasoning/2026-10-27_numbers-forecast.md`. No figure comes from memory, analogy or any out-of-repo source. ✔
- All arithmetic above was done by hand; no script was written or executed. ✔
