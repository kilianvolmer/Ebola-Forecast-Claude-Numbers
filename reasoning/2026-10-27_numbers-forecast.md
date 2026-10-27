# Numbers forecast — 2026 Bundibugyo Ebola outbreak, DR Congo (reported confirmed counts)

**forecast_date:** 2026-10-27 (Tuesday; from the pipeline runtime contract — no clock available)
**Information cutoff:** 2026-10-27T00:00:00Z
**Output CSV:** `forecasts/numbers/2026-10-27.csv` (16 rows, DRC only, 19-quantile schema)
**Prior round (in-repo; no `prior_forecasts/` mount this run):** `forecasts/numbers/2026-10-20.csv` + `reasoning/2026-10-20_numbers-forecast.md` — scored in §3, used as a prior, not copied.

**Headline: cases held the plateau almost exactly as forecast; deaths broke out of it upward, and that is the single biggest change this round.** The file now runs to **2026-10-24 (a Saturday)** with the two interior gaps (10-07, 10-08) still blank and no new backfill. Because the anchor is a Saturday, the weekly alignment moves to **Sun–Sat** and the **+1 window is 8 days** (2026-10-25 … 2026-11-01), so `days_from_anchor` = 8 / 15 / 22 / 29. Complete Sun–Sat confirmed-case weeks now read **651 · 569 · 527 · 563 · 596 · 472 · 395 · 477 · 434 · 477 · 509**; deaths **365 · 317 · 269 · 264 · 300 · 224 · 202 · 213 · 222 · 225 · 280**. The prior +1 target (2026-10-25) is only **six-sevenths observed**, and on the observed part the prior case median was almost perfect (412 realised against 409.7 pro-rata, ≈51st–57th percentile) while deaths ran **23% hot** (239 against 193.7 pro-rata, ≈85th–86th percentile). **The corrections this round are: raise λ_D hard (32.0 → 37.7 deaths/day) and lift the same-window death:case ratio from ~0.472 to ~0.51; raise λ₀ modestly (68.7 → 71.0 cases/day); flatten the case weekly-ratio path from a 0.9825 geometric mean to ~0.999 because every short- and medium-window slope estimate flipped above 1.0; trim case widths ~17% and death widths only ~7%, so that deaths are now the wider of the two (reversing last round).**

---

## 1. Sources actually read (this run)

| File | What I used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative **confirmed** cases & deaths, daily, through **2026-10-24** (last row, line 157); also `national_cumulative_recovered_cases` and `national_suspected_cases_in_isolation` |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance; anchor corroboration; curated-vs-parser status of every recent day; the 10-07/10-08 mis-parses; the GitHub/parser conflict register |
| `data/processed/outdated_INSP_reports.csv` | 5 rows, latest moved **2026-10-05** (SitRep N°140 for 10-01 superseded by N°141). **Unchanged for a second week** — no new republication. No numbers taken from it |
| `data/processed/README_bdbv2026_mobility_data.md` | Searched for case/death/vaccination/treatment/outbreak content. The nine hits are all narrative caveats (coverage "ends 2025-12-22, before the 2026 BDBV outbreak"; "these layers to case data" in a QA note). It contains **no case or death counts and no intervention data**. No mobility figure enters the forecast |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Checked for regional context only; still flat at 0 new cases per day from late June, cumulative 20. **No DRC figure is derived from it**; the task forecasts DRC only |
| `forecasts/numbers/2026-10-20.csv`, `reasoning/2026-10-20_numbers-forecast.md` | Prior forecast + method, scored in §3 |

There are still **no qualitative/narrative sources in this repository** — no WHO bulletins, no situation-report text, no vaccination-coverage or response-capacity series. Every number below is arithmetic on `DRC_numerical_data_daily.csv`. The sole authority is INSP (the DRC national public-health institute), so there is no inter-organisation disagreement to reconcile; the within-INSP conflicts recorded in the metadata are already applied in the combined CSV.

**Basis:** reported **confirmed** cases and **confirmed** deaths (`national_cumulative_confirmed_cases` / `national_cumulative_confirmed_deaths`). Suspected cases and suspected deaths are **not** included in any forecast figure.

### 1.1 Data-quality notes taken from the files themselves

1. **Curated-vs-parser split.** The metadata records the curated GitHub CSVs at `latest_date: 2026-10-21` with `latest_value` **9765 / 4727 / 2618 / 1091** (cases / deaths / recovered / isolation); those four match the combined CSV's 2026-10-21 row exactly. So the series is curated-corroborated through **10-21**. The final three days come from the INSP SitRep parser: 10-22 (9816 / 4757, SitRep N°161), 10-23 (9876 / 4803, N°162), 10-24 (9964 / 4841, N°163). Both `insp_fallback` and `insp_gap_fallbacks` carry the 10-24 block identically.
2. **Parser independently validated again.** `insp_gap_fallbacks` also carries a parser row for **10-20 (9704 / 4687, N°159)** — a date the curated series covers too — and the two agree to the unit (combined CSV line 153 reads 9704 / 4687 / 2595 / 1041). Same check as last round, same result: the parser is reliable on this run. Widths are therefore not inflated for parser risk.
3. **Note a metadata inconsistency, recorded not used.** The `insp_gap_fallbacks` entry for 10-23 has `report_number: 162` but a `pdf_url` filename reading `SITREP_MVEBDB_163_23_10_2026.pdf`. The numeric values (9876 / 4803) are internally consistent with the neighbouring days (+60 cases from 10-22, +88 to 10-24), so I use them, but I flag it as a reminder that the last three days rest on scraped PDFs.
4. **10-07 and 10-08 remain blank** for cases and deaths (metadata still shows the wrong-grid-cell values "4" and "2"). **No interpolation is used anywhere.** Every rate below is a gap-immune difference between two observed cumulative endpoints, and both missing days fall strictly *inside* the windows I use, never on an endpoint.
5. **No backlog dump in the window.** The 07-22 event (+369 cases / +236 deaths in one day) remains the only such episode in the file. The largest single day in the last 30 is **+102** (10-03); in the last 14, **+97** (10-18). The death surge of the last week is *not* a single-day event: daily deaths ran 41, 44, 41, 40, 30, 46, 38 across 10-18…10-24 — a level shift, not a dump.
6. **The anchor is a Saturday**, so the +1 window is 8 days and the Mon–Sun alignment used last round can no longer be completed (it would need 10-25). I switch to **Sun–Sat** weeks, which end exactly on the anchor.

---

## 2. Frame

**Country.** DRC only (`country = DRC`). Other countries enter only through the separate spillover forecast.

**Weekday verification.** 2026 is not a leap year. Cumulative day-of-year offsets: Jan 31, Feb 59, Mar 90, Apr 120, May 151, Jun 181, Jul 212, Aug 243, Sep 273, Oct 304. So Oct d → doy 273 + d; Nov d → doy 304 + d. The independent weekday fix carried forward from the Uganda metadata string "Tuesday, 28 July 2026" → **doy 209 is a Tuesday**. Everything follows by doy subtraction mod 7:

- 2026-10-24 → doy 297; 297 − 209 = 88; 88 mod 7 = 4 → Tue + 4 = **Saturday** (anchor).
- 2026-10-27 → doy 300; 91 mod 7 = 0 → **Tuesday** ✔ (matches the runtime contract).
- 2026-11-01 → doy 305; 96 mod 7 = 5 → **Sunday** ✔
- 2026-11-08 → doy 312; 103 mod 7 = 5 → **Sunday** ✔
- 2026-11-15 → doy 319; 110 mod 7 = 5 → **Sunday** ✔
- 2026-11-22 → doy 326; 117 mod 7 = 5 → **Sunday** ✔

The four Sundays strictly after forecast_date are therefore **2026-11-01, 11-08, 11-15, 11-22** — matching the runtime contract. (2026-10-25 is a Sunday but is *before* forecast_date, so it is not a horizon.)

**Anchor (+0).**

| anchor_date | cum. confirmed cases | cum. confirmed deaths | source |
|---|---|---|---|
| **2026-10-24** (Sat) | **9964** | **4841** | `DRC_numerical_data_daily.csv` last row (line 157); corroborated by `DRC_numerical_data_daily_metadata.json` → `insp_fallback` for 2026-10-24 (SitRep N°163, `post_url` `insp.cd/sitrep-n163-mve-bdbv-24-10-2026/`), `values` = cases 9964, deaths 4841, recovered 2670, isolation 1008 |

Both metrics are reported on the same latest date, so a single `anchor_date` serves both. It is also the latest date on or before the 2026-10-27T00:00:00Z cutoff on which either metric is reported.

**`days_from_anchor`** (doy subtraction from 297): 305 − 297 = **8**; 312 − 297 = **15**; 319 − 297 = **22**; 326 − 297 = **29**.

So the **+1 `new` figure covers an 8-day bridging interval (2026-10-25 … 2026-11-01)**; +2/+3/+4 are clean 7-day weeks. This is a change from last round, where every window was 7 days, and it is handled explicitly in the integration (§5.5) rather than by pro-rating.

---

## 3. Scoring the 2026-10-20 forecast — cases ≈51st–57th percentile, deaths ≈85th

The prior +1 horizon was **2026-10-25**, over the 7-day window 10-19 … 10-25. The series stops at **10-24**, so the target is **right-truncated: 6 of 7 days observed.** I score it twice — once on the observed 6 days against a pro-rated prior, once with the 7th day imputed — and report both, because neither alone is clean.

- **Observed cases 10-19 … 10-24 (6 d):** 9964 − 9552 = **412** (68.67/day).
- **Observed deaths 10-19 … 10-24 (6 d):** 4841 − 4602 = **239** (39.83/day).
- Prior +1 medians (7 d): cases **478**, deaths **226**. Pro-rata 6/7: cases **409.71**, deaths **193.71**.

*Method 1 — scale the prior distribution to 6/7.* Case ratio 412/409.71 = **1.00559**; ln = 0.005574; divided by the prior's +1 case σ_R (0.1883) gives w = 0.0296, which sits between w = 0 (50th pct) and w = 0.150840 (55th): 0.0296/0.150840 = 0.196 → **≈51st percentile**. Death ratio 239/193.71 = **1.23380**; ln = 0.210036; /σ_R (0.1852) = w = 1.13411, between w = 1.108948 (85th) and w = 1.332864 (90th): (1.13411 − 1.108948)/0.223916 = 0.1124 → **≈85.6th percentile**.

*Method 2 — impute 2026-10-25.* Recent Sundays: 10-11 +88, 10-18 +97 (cases); 10-11 +45, 10-18 +41 (deaths). Taking ≈ +85 cases and ≈ +40 deaths gives 7-day totals of **497** and **279**. Against the published prior row: 497 lies between hi10 = 492 (55th) and hi20 = 506 (60th) → 55 + 5 × (5/14) = **56.8th**; 279 lies between hi70 = 278 (85th) and hi80 = 289 (90th) → 85 + 5 × (1/11) = **85.5th**.

| Prior +1 target | lo90 | lo50 | median | hi50 | hi90 | observed (6 d / imputed 7 d) | percentile |
|---|---|---|---|---|---|---|---|
| DRC cases new | 362 | 420 | **478** | 552 | 652 | 412 / ≈497 | ≈**51st–57th** |
| DRC deaths new | 172 | 199 | **226** | 260 | 306 | 239 / ≈279 | ≈**85th–86th** |

Both readings fall inside the 90% band — **twelve rounds running** — and the case reading is the best-centred in the whole series.

**Diagnosis.** Case percentile history: ~87th (08-11), ~20th (08-18), ~12th (08-25), ~84th (09-01), ~61st (09-08), ~6th (09-15), ~11th (09-22), ~82nd (09-29), ~65th (10-06), ~68th (10-13), **~54th (10-20, provisional)**. Mean of eleven ≈ **50.0** — unbiased. Three readings, each acted on:

1. **The case method is working; leave it alone and let it track.** λ₀ was 68.7/day; the realised 6-day rate was **68.67/day** — a log error of 0.0004, against +0.099 and +0.062 in the two rounds before. Retiring the discretionary downward rounding (last round's correction) was the right call and is retained. λ₀ this round is again the un-rounded blend.
2. **The death method mis-called the level, badly.** λ_D was 32.0/day; the realised 6-day rate was **39.83/day**, a log error of ln(39.83/32.0) = ln(1.24469) = **+0.21880** — five times the case error and the largest single-metric level miss in several rounds. It is not a one-day artifact: daily deaths over 10-18…10-24 were 41, 44, 41, 40, 30, 46, 38; the 3-, 4-, 6- and 7-day rates ending at the anchor all read 38.0–40.0/day (§6). Nor was it the direction of the case path (cases were right); it was the **death:case ratio**, which last round I drifted *down* to 0.473 → 0.467 on the strength of one low week (0.4547). That drift is reversed.
3. **The trend call for cases was too steep, again, but in a new way.** Last round's path was 0.99 → 0.975 (geometric mean 0.9825); the realised Sun–Sat week was 509 against 477 the week before, a ratio of **1.067**. More importantly the *whole slope landscape* flipped: the 6-week log-linear fit went from 0.9816 to **1.0245** (§5.2). I do not extrapolate the newest week, but I can no longer carry a declining central path when five of six window-diverse estimates read ≥ 1.0.

**What I changed as a result.**

1. **λ_D 32.0 → 37.7 deaths/day (+17.8%)** — the dominant change, and it is still a *shaded* number: the last complete week ran at 40.0/day (§6).
2. **Same-window death:case ratio 0.473→0.467 replaced by 0.515→0.506.** Last round's downward drift is reversed and the level raised ~8%, anchored on the 14- and 21-day aggregates (both 0.512) rather than on the single newest week (0.5501).
3. **λ₀ 68.7 → 71.0 cases/day (+3.3%)**, same 0.5/0.3/0.2 blend of the 7-/14-/21-day weekday-balanced rates.
4. **Case weekly-ratio path 0.99/0.985/0.98/0.975 → 1.01/1.00/0.995/0.99** (geometric mean 0.9825 → **0.9987**, essentially flat). The shape still reverts gently downward because the two longest windows are the only estimates below 1.0.
5. **Width structure reversed between metrics.** Case base σ trimmed ~17% (0.178/0.193/0.212/0.235 → **0.150/0.160/0.175/0.195**); death base σ trimmed only ~7% (0.175/0.192/0.211/0.234 → **0.165/0.178/0.195/0.215**). Deaths are now **1.10×** cases, matching the measured innovation-sd ratio 0.1509/0.1372 (§7.2) — last round deaths were 0.98× cases.
6. **Weekly alignment switched Mon–Sun → Sun–Sat**, forced by the Saturday anchor; and the **+1 window is 8 days**, handled in the integration.
7. **Retained judgements.** The 07-22 dump stays in the anchor and out of every forward rate; all rate statistics use gap-immune cumulative differences; the between-horizon shrink construction (ρ ≈ 0.85) is retained; the anti-whipsaw rule (do not extrapolate the newest weekly ratio) is retained; the shoulder-fattening factor φ is retained unchanged; no turning point is imposed.

---

## 4. The data window used

**Daily flow, 10-11 → 10-24** (curated GitHub through 10-21, parser for 10-22/23/24):

| date | wkday | cases | Δ | deaths | Δ | isolation |
|---|---|---|---|---|---|---|
| 10-11 | Sun | 9066 | — | 4381 | — | 895 |
| 10-12 | Mon | 9144 | +78 | 4410 | +29 | 899 |
| 10-13 | Tue | 9212 | +68 | 4441 | +31 | 903 |
| 10-14 | Wed | 9277 | +65 | 4478 | +37 | 924 |
| 10-15 | Thu | 9348 | +71 | 4510 | +32 | 916 |
| 10-16 | Fri | 9415 | +67 | 4536 | +26 | 916 |
| 10-17 | Sat | 9455 | +40 | 4561 | +25 | 925 |
| 10-18 | Sun | 9552 | +97 | 4602 | +41 | 937 |
| 10-19 | Mon | 9637 | +85 | 4646 | +44 | 1029 |
| 10-20 | Tue | 9704 | +67 | 4687 | +41 | 1041 |
| 10-21 | Wed | 9765 | +61 | 4727 | +40 | 1091 |
| 10-22 | Thu | 9816 | +51 | 4757 | +30 | 1130 |
| 10-23 | Fri | 9876 | +60 | 4803 | +46 | 1018 |
| **10-24** | **Sat** | **9964** | **+88** | **4841** | **+38** | **1008** |

Increment check (cases, 10-18 … 10-24): 97 + 85 + 67 + 61 + 51 + 60 + 88 = **509** = 9964 − 9455 ✔. Deaths: 41 + 44 + 41 + 40 + 30 + 46 + 38 = **280** = 4841 − 4561 ✔.

**Complete Sun–Sat weekly totals** (cumulative differences at Saturday endpoints; both gap days fall inside a week, never on an endpoint):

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
| **10-18 → 10-24** | **509** | **1.067** | **280** | **1.244** | **0.5501** |

Arithmetic (cases): 509 = 9964 − 9455; 477 = 9455 − 8978; 434 = 8978 − 8544; 477 = 8544 − 8067; 395 = 8067 − 7672; 472 = 7672 − 7200; 596 = 7200 − 6604; 563 = 6604 − 6041; 527 = 6041 − 5514; 569 = 5514 − 4945; 651 = 4945 − 4294. (Deaths: 280 = 4841 − 4561; 225 = 4561 − 4336; 222 = 4336 − 4114; 213 = 4114 − 3901; 202 = 3901 − 3699; 224 = 3699 − 3475; 300 = 3475 − 3175; 264 = 3175 − 2911; 269 = 2911 − 2642; 317 = 2642 − 2325; 365 = 2325 − 1960.)

Over the eleven weeks the net is 651 → 509: ln(509/651) = ln 0.781874 = −0.246061; /10 = −0.0246061 → e^ = **0.9757/week**. The last four weeks are **477, 434, 477, 509** — mean 474.25, and the last reading the highest since 09-12.

**Trailing-7-day totals**, V(d) − V(d−7), at every date 10-18 → 10-24 where both endpoints exist:

| ending | 10-18 | 10-19 | 10-20 | 10-21 | 10-22 | 10-23 | 10-24 |
|---|---|---|---|---|---|---|---|
| cases | 486 | 493 | 492 | 488 | 468 | 461 | **509** |
| deaths | 221 | 236 | 246 | 249 | 247 | 267 | **280** |

Cases: 9552 − 9066 = 486; 9637 − 9144 = 493; 9704 − 9212 = 492; 9765 − 9277 = 488; 9816 − 9348 = 468; 9876 − 9415 = 461; 9964 − 9455 = 509.
Deaths: 4602 − 4381 = 221; 4646 − 4410 = 236; 4687 − 4441 = 246; 4727 − 4478 = 249; 4757 − 4510 = 247; 4803 − 4536 = 267; 4841 − 4561 = 280.

**The two traces tell different stories, and that is the crux of this round.** The case trace wanders in a **461–509** band with a mean of (486+493+492+488+468+461+509)/7 = 3397/7 = **485.3**, against **480.8** for the equivalent mean a week earlier ((463+479+484+501+477)/5, the only five readings available then) — i.e. the *smoothed* week-on-week case move is **+0.9%**, essentially flat, and the headline 509 is partly an end-effect (it drops the anomalously low Sat 10-17 of +40 and adds a high Sat 10-24 of +88). The death trace, by contrast, **rises near-monotonically from 221 to 280** — 221, 236, 246, 249, 247, 267, 280, with only one small step down (249 → 247). There is no end-effect reading of that: the death rate genuinely stepped up through the week.

---

## 5. Cases — level and growth, with arithmetic

### 5.1 Matched-window week-on-week ratios (momentum)

7-day windows against the identically-aligned window one week earlier, computed only where all four endpoints exist:

| ending | B = V(d) − V(d−7) | A = V(d−7) − V(d−14) | B/A |
|---|---|---|---|
| 10-17 | 9455 − 8978 = 477 | 8978 − 8544 = 434 | 1.0991 |
| 10-21 | 9765 − 9277 = 488 | 9277 − 8728 = 549 | 0.8889 |
| 10-24 | 9964 − 9455 = 509 | 9455 − 8978 = 477 | **1.0671** |

14-day matched: 09-27 → 10-10 = 8978 − 8067 = 911; 10-11 → 10-24 = 9964 − 8978 = 986. Ratio 986/911 = 1.082328 → per week √1.082328 = **1.0404**. **As last round, I do not use momentum as the central call** — doing so is what produced the 09-15 → 09-29 whipsaw. It enters only as an upper reference.

### 5.2 Longer windows, regressions, and the noise structure

All blocks are gap-immune cumulative differences ending at the anchor unless stated. Only multiples of 7 days are weekday-balanced, so those are the ones used for level and trend.

- **Rate levels ending at the anchor.** 7-day 509/7 = **72.71**/day; 14-day 986/14 = **70.43**; 21-day (9964 − 8544 = 1420)/21 = **67.62**; 28-day (9964 − 8067 = 1897)/28 = **67.75**. Unlike last round these do *not* cluster: the ordering 72.71 > 70.43 > 67.62 is a monotone recent rise.
- **Three-week blocks.** 09-13 → 10-03 (21 d): 8544 − 7200 = 1344. 10-04 → 10-24 (21 d): 1420. Ratio 1420/1344 = 1.056548; ln = 0.055018; /3 → e^(0.018339) = **1.0185**/week.
- **Four-week blocks.** 08-30 → 09-26 (28 d): 8067 − 6041 = 2026. 09-27 → 10-24 (28 d): 1897. Ratio 1897/2026 = 0.936328; ln = −0.065787; /4 → e^(−0.016447) = **0.9837**/week.
- **6-week log-linear regression** on Sun–Sat weekly totals (472, 395, 477, 434, 477, 509), t = 0…5. ln = 6.156979, 5.978885, 6.167517, 6.073044, 6.167517, 6.232447; Σ = 36.776389, mean = **6.1293982**; Σ(t−2.5)² = 17.5. Σ(t−2.5)·dev = −0.068953 + 0.225770 − 0.019060 − 0.028177 + 0.057179 + 0.257623 = **+0.424382**; slope = 0.424382/17.5 = **+0.0242504** → weekly ratio e^(0.02425) = **1.0245**.
- **Regression residual sd.** Residuals +0.088207, −0.114137, +0.050244, −0.068479, +0.001743, +0.042423 (sum ≈ 0 ✔); Σr² = **0.0298244**; /4 = 0.0074561 → **sd = 0.0863/week** (down sharply from 0.1384). Slope SE = 0.0863/√17.5 = 0.020630; t₄ = 2.776 → ±0.057269 → slope CI [−0.033019, +0.081520] → **weekly-ratio 95% CI [0.9675, 1.0849]**, containing 1.0.
- **4-week regression** (477, 434, 477, 509): mean 6.160131; Σ(t−1.5)·dev = −0.011079 + 0.043544 + 0.003693 + 0.108474 = +0.144632; /5 → slope **+0.0289264** → **1.0293**/week.
- **3-week regression** (434, 477, 509): mean 6.157669; Σ(t−1)·dev = +0.084625 + 0 + 0.074778 = +0.159403; /2 → slope **+0.0797015** → **1.0830**/week. **Dip-contaminated at t = 0** (the 434 week), upper reference only.
- **2-week blocks** 1.0404 (§5.1) — short, noisy, upper reference only.
- **Smoothed trailing-7 week-on-week** (§4): 480.8 → 485.3 = **1.0094**/week. This is the most noise-resistant momentum reading available, because it averages seven overlapping 7-day totals rather than relying on two week endpoints.
- **11-week endpoint trend.** (509/651)^(1/10) = **0.9757**/week.

**Noise structure.** The ten week-to-week log changes of the Sun–Sat case series are −0.134629, −0.076680, +0.066079, +0.056960, −0.233262, −0.178093, +0.188631, −0.094472, +0.094472, +0.064932. Mean = −0.246062/10 = **−0.0246062** (= the 0.9757/week trend ✔). Deviations give Σd² = 0.169337, /9 → **innovation sd = 0.1372 per week** (was 0.1483 on Mon–Sun weeks). Lag-1 autocovariance = −0.021874/9 = −0.0024304, so **r₁ = −0.0024304/0.018815 = −0.129**. Mean reversion persists but has weakened for a third round (−0.369 → −0.294 → −0.180 → −0.129). Consequences used below: (i) the level estimate still shrinks the newest week toward a longer average rather than extrapolating it; (ii) multi-week-ahead uncertainty grows slightly slower than a random walk.

**Synthesis — six structurally distinct, window-diverse estimates:** 11-week endpoint trend **0.9757**, 4-week blocks **0.9837**, smoothed trailing-7 momentum **1.0094**, 3-week blocks **1.0185**, 6-week fit **1.0245**, 4-week fit **1.0293**. Simple mean = 6.0407/6 = **1.0068**; sd of the six = **0.0222**. The dip-contaminated 3-week fit (1.0830), the 2-week blocks (1.0404) and the matched-window momentum (1.0671) sit above and are used only as upper references.

**Central call: weekly ratios 1.01 / 1.00 / 0.995 / 0.99**, geometric mean = e^((0.0099503 + 0 − 0.0050125 − 0.0100503)/4) = e^(−0.0051125/4) = e^(−0.0012781) = **0.9987/week** — i.e. flat. Four judgement calls, each named:

1. **The central ratio is set just below the structural mean (1.0068), not at the momentum reading (1.040–1.083) and not at the steepest single estimate (0.9757).** With r₁ = −0.13 on weekly innovations I will not extrapolate the newest week, which is the series' highest in six weeks; and §4 shows part of the 509 is a Saturday end-effect. Shading 1.0068 down to 0.9987 is the price of that caution — about −0.8pp/week, the same size of adjustment the anti-whipsaw rule made last round in the opposite direction.
2. **The path still declines gently with horizon (1.01 → 0.99).** The window-length ordering of the slope estimates is: shortest windows highest (3-week fit 1.0830, 2-week blocks 1.0404, 4-week fit 1.0293, 6-week fit 1.0245, 3-week blocks 1.0185), longest windows lowest (4-week blocks 0.9837, 11-week trend 0.9757). The natural reading — the same one applied last round, with the same sign of implication — is that the current uptick is a local feature that persists near-term and reverts toward the longer-run near-flat/declining path over four weeks.
3. **I do not impose a turning point in either direction.** No re-acceleration, no floor, no end date, no terminal plateau. The series is carried forward at the rate eleven weeks of data support, with the uncertainty eleven noisy weeks warrant.
4. **I explicitly reject reading the 509 week as the start of renewed exponential growth.** Three facts argue against it: the smoothed trailing-7 move is only +0.9%; the 509 drops an anomalously low Saturday (+40 on 10-17) and adds a high one (+88 on 10-24); and the 28-day mean is still 474/week. Those facts are also why the +1 median (571 over 8 days = 71.4/day) sits *below* the last observed week's 72.71/day.

**Intervention effects.** The repository contains no vaccination-coverage series, no deployment record of any medical countermeasure, no response-capacity indicator and no narrative source; the mobility mirror is static or pre-outbreak and holds no case, death or intervention figure (§1). I therefore cannot attribute the plateau, the late-September dip, the October uptick or the death-rate step to any specific pharmaceutical or non-pharmaceutical intervention, and I neither add a step-change for one nor exclude one within the forecast window. The forecast encodes the observed trajectory empirically through the ratio sequence and attributes it to nothing. This is a limitation of the evidence, stated rather than filled.

### 5.3 Level at the anchor (2026-10-24)

Weekday-balanced windows ending at the anchor, V(10-24) − V(10-24 − k):

| k (days) | window | new cases | per day |
|---|---|---|---|
| 28 | 09-26 → 10-24 | 1897 | 67.75 |
| 21 | 10-03 → 10-24 | 1420 | 67.62 |
| 14 | 10-10 → 10-24 | 986 | **70.43** |
| 7 | 10-17 → 10-24 | **509** | **72.71** |

Unbalanced windows, shown only as a cross-check on the end-effect: 6-day (10-18 → 10-24) 412/6 = 68.67; 8-day 549/8 = 68.63; 9-day 616/9 = 68.44; 10-day 687/10 = 68.70; 13-day 898/13 = 69.08. These sit 3–6% below the 7-day reading, which is the arithmetic signature of the low Sat 10-17 / high Sun 10-18 pair plus the high Sat 10-24.

**λ₀ = 71.0 cases/day = 497.0/week at 2026-10-24.** Construction, the same blend as the last two rounds: 0.5 × 72.71 (last complete Sun–Sat week) + 0.3 × 70.43 (14-day) + 0.2 × 67.62 (21-day) = 36.355 + 21.129 + 13.524 = **71.008** → **71.0**. Taken as-is; no discretionary rounding in either direction (the rule retired last round stays retired). Two sanity checks: (i) λ₀ sits **2.4% below** the last complete week, which is the shrinkage the blend weights impose and which is in the direction the end-effect argument requires; (ii) adding an expected Sunday (recent Sundays +88, +97) to the observed Mon–Sat 412 gives ≈ 497–509/week — λ₀ sits at the bottom of that.

### 5.4 Corroborating indicators

**`national_suspected_cases_in_isolation` — a clear upward move, the strongest leading signal in the file.** Sun–Sat weekly means: 10-04 … 10-10 = (896 + 890 + 1066 + 980 + 950 + 946 + 945) = 6673/7 = **953.3**; 10-11 … 10-17 = (895 + 899 + 903 + 924 + 916 + 916 + 925) = 6378/7 = **911.1**; 10-18 … 10-24 = (937 + 1029 + 1041 + 1091 + 1130 + 1018 + 1008) = 7254/7 = **1036.3**. That is **+13.7% week on week** and the highest weekly mean in the file; the single value 1130 (10-22) is the highest in the file, exceeding the 1066 of 10-06. Isolation occupancy leads confirmations, so this is the main reason the central case path is flat rather than declining — and it is also a reason the upper tail is kept open.

**`national_cumulative_recovered_cases`:** 2229 (10-03) → 2356 (10-10) → 2530 (10-17) → 2670 (10-24). Sun–Sat weekly recoveries **127, 174, 140** — the last week down 19.5% while deaths rose 24.4%. Weekly resolved-outcome CFR: 222/349 = 0.636, 225/399 = 0.564, **280/420 = 0.667**. Noisy, but the direction corroborates the death signal rather than contradicting it.

**Unresolved confirmed pool.** cases − deaths − recovered: 8978 − 4336 − 2356 = **2286** (10-10); 9455 − 4561 − 2530 = **2364** (10-17); 9964 − 4841 − 2670 = **2453** (10-24). The pool is *growing*, which rules out the most benign explanation of the death surge (a one-off reconciliation that cleared a backlog of old cases would shrink it). It also means weekly reported deaths are not bounded above by weekly new confirmations.

**`national_suspected_cases_under_investigation`:** last value **13393 (2026-08-04)** — now **81 days stale**; the metadata confirms `latest_date: 2026-08-04`. An unresolved investigation pool of that size against 9964 confirmed cases keeps batch confirmation theoretically live; the 07-22 dump is the in-repo precedent. Priced into the right tail only, not the median. Suspected cases (270, 08-04) and suspected deaths (91, 07-11) are likewise stale and unused.

**Report revision and parser risk.** `outdated_INSP_reports.csv` records five republications, the latest moved 2026-10-05 — **a second clean week with no new republication**. With the 10-20 parser/curated agreement (§1.1 note 2), this supports the width trim on cases; the metadata filename inconsistency on 10-23 (§1.1 note 3) is why the trim is 17% and not larger.

### 5.5 Central path for cases — piecewise-exponential integration over an 8-day +1 window

λ₀ = **71.0 cases/day** at 10-24. Weekly ratios **1.01 / 1.00 / 0.995 / 0.99** applied to days 0–8, 8–15, 15–22, 22–29 (note the first segment is 8 days long; the *rate* still changes at the weekly pace, so the per-day exponent is a = ln(r)/7 throughout).

g_k = ln r_k: g₁ = **+0.00995033**, g₂ = **0**, g₃ = **−0.00501254**, g₄ = **−0.01005034**.
a_k = g_k/7: a₁ = **+0.001421476**, a₂ = **0**, a₃ = **−0.000716077**, a₄ = **−0.001435763**.

Segment integral from boundary rate R over length L: `R × (e^(aL) − 1)/a` (= R × L when a = 0).

| window | days | length | boundary R | factor (e^(aL) − 1)/a | new cases |
|---|---|---|---|---|---|
| +1 (10-25 → 11-01) | 0–8 | 8 | 71.0000 | 8.045657 | **571.24** |
| +2 (11-02 → 11-08) | 8–15 | 7 | 71.8120 | 7.000000 | **502.68** |
| +3 (11-09 → 11-15) | 15–22 | 7 | 71.8120 | 6.982484 | **501.42** |
| +4 (11-16 → 11-22) | 22–29 | 7 | 71.4529 | 6.964949 | **497.67** |

Boundary rates: R(0) = 71.0000; R(8) = 71.0000 × e^(8a₁) = 71.0000 × 1.0114367 = 71.8120; R(15) = 71.8120 × 1.000 = 71.8120; R(22) = 71.8120 × 0.995 = 71.4529; R(29) = 71.4529 × 0.99 = 70.7384.

Worked check of the +1 factor: 8a₁ = 0.011371808; e^0.011371808 = 1.01143671; (1.01143671 − 1)/0.001421476 = 0.01143671/0.001421476 = **8.045657**. × 71.0 = **571.24** ✔ (= 71.4/day, i.e. 1.8% below the last observed week's 72.71/day and 0.6% above λ₀).

**Case medians (new): 571 / 503 / 501 / 498.** Total over 29 days = 571.24 + 502.68 + 501.42 + 497.67 = **2073.01** (mean 71.48/day, between λ₀ = 71.0 and the day-8 peak 71.81 — consistent ✔).
**Case medians (cumulative):** 9964 + 571 = **10535** → 11038 → 11539 → **12037** (= 9964 + 2073 ✔).

Implied weekly rates: +1 is 571.24 × 7/8 = 499.8/week-equivalent; then 502.7, 501.4, 497.7. Against the last observed week 509, the 14-day mean 493, and the 28-day mean 474.25 — the path sits between the two-week and the one-week readings and flattens, as intended.

**Scenario bracket over the 29-day horizon** (integrals from λ₀ = 71.0/day unless stated):

| scenario | new cases | cumulative at 11-22 |
|---|---|---|
| re-acceleration at the matched-window 1.067/week from 72.71/day | ≈ 2334 | ≈ 12298 |
| growth at the 3-week fit 1.083/week from λ₀ | ≈ 2291 | ≈ 12255 |
| growth at the 4-week fit 1.0293/week | ≈ 2112 | ≈ 12076 |
| flat at the last complete week 72.71/day | 2108 | 12072 |
| growth at the 6-week fit 1.0245/week | ≈ 2104 | ≈ 12068 |
| **published median path (geo. mean 0.9987/week)** | **2073** | **12037** |
| flat at λ₀ = 71.0/day | 2059 | 12023 |
| decline at the 4-week blocks 0.9837/week | ≈ 2028 | ≈ 11992 |
| decline at the 11-week trend 0.9757/week | ≈ 2008 | ≈ 11972 |
| last round's path (0.9825/week from 68.7/day) | ≈ 1950 | ≈ 11914 |

The median sits essentially on a flat continuous path at λ₀ and comfortably inside the bracket, which spans roughly 2010–2335 new cases before uncertainty is added.

---

## 6. Deaths — level, growth and CFR reasoning (arithmetic)

**Level at the anchor.** Windows ending 10-24:

| k | new deaths | per day |
|---|---|---|
| 28 | 4841 − 3901 = 940 | 33.57 |
| 21 | 4841 − 4114 = 727 | 34.62 |
| 14 | 4841 − 4336 = 505 | **36.07** |
| 7 | 4841 − 4561 = **280** | **40.00** |
| 6 | 4841 − 4602 = 239 | 39.83 |
| 4 | 4841 − 4687 = 154 | 38.50 |
| 3 | 4841 − 4727 = 114 | 38.00 |

**This is the key finding of the round.** Every short window (3, 4, 6, 7 days) reads **38.0–40.0/day**, against 31.6/day for the Mon–Sun week ending 10-18 and 32.0/day for last round's λ_D. The rise is distributed across the week (daily 41, 44, 41, 40, 30, 46, 38), so it is neither a single-day dump nor a weekend shift. The 14-, 21- and 28-day windows read lower (36.07, 34.62, 33.57) only because they still contain the pre-surge weeks.

**λ_D = 37.7 deaths/day = 263.9/week**, by the same blend as cases: 0.5 × 40.00 + 0.3 × 36.07 + 0.2 × 34.62 = 20.000 + 10.821 + 6.924 = **37.745** → **37.7**. This is a **+17.8%** move on last round's 32.0 and is still **5.8% below** the last complete week — the blend does the shading, not discretion. Internal check: λ_D/λ₀ = 37.7/71.0 = **0.5310**, below the last week's same-window ratio 0.5501 and above the 14-day aggregate 0.5122 — the correct ordering given that cases are flat while deaths are rising.

**Death growth.**
- **6-week log-linear regression** on Sun–Sat totals (224, 202, 213, 222, 225, 280): ln = 5.411646, 5.308268, 5.361292, 5.402677, 5.416100, 5.634789; Σ = 32.534772, mean **5.422462**. Σ(t−2.5)·dev = 0.027040 + 0.171291 + 0.030585 − 0.009893 − 0.009543 + 0.530818 = **+0.740298**; slope = +0.0423027 → **1.0432**/week. Residuals +0.094941, −0.050740, −0.040019, −0.040936, −0.069816, +0.106570; Σr² = **0.031098**; /4 → **sd = 0.0882/week**; slope SE = 0.021084, t₄ = 2.776 → ±0.058529 → ratio CI **[0.9839, 1.1061]**.
- **4-week regression** (213, 222, 225, 280): Σ(t−1.5)·dev = 0.138635 + 0.025519 − 0.018808 + 0.271613 = +0.416959; /5 → slope +0.0833918 → **1.0870**/week — heavily driven by the final point, upper reference.
- **3-week regression** (222, 225, 280): slope +0.116056 → **1.1231**/week — same caveat, upper reference.
- **Three-week blocks.** 09-13 → 10-03: 4114 − 3475 = 639. 10-04 → 10-24: 727. Ratio 727/639 = 1.137715; ln = 0.129012; /3 → e^(0.043004) = **1.0439**/week.
- **Four-week blocks.** 08-30 → 09-26: 3901 − 2911 = 990. 09-27 → 10-24: 940. Ratio 940/990 = 0.949495; ln = −0.051826; /4 → e^(−0.012957) = **0.9871**/week.
- **2-week blocks.** 09-27 → 10-10: 435. 10-11 → 10-24: 505. Ratio 1.160920; /2 in logs → **1.0775**/week.
- **11-week endpoint trend.** (280/365)^(1/10): ln 0.767123 = −0.265108, /10 → e^(−0.0265108) = **0.9738**/week.
- **Innovation sd.** The ten weekly log changes are −0.140996, −0.164191, −0.018762, +0.127834, −0.292136, −0.103379, +0.053024, +0.041387, +0.013423, +0.218689; mean −0.0265107; Σd² = 0.205065, /9 → **sd = 0.1509/week** (vs 0.1372 for cases; ratio **1.100** — deaths are now the noisier series, reversing last round's finding).

Structural mean of the five window-diverse estimates (11-week 0.9738, 4-week blocks 0.9871, 6-week fit 1.0432, 3-week blocks 1.0439, 4-week fit 1.0870) = 5.1350/5 = **1.0270** — about 2pp steeper upward than the case structural mean (1.0068), consistent with a rising death:case ratio.

**Crude cumulative CFR:** 4336/8978 = 0.48296 (10-10) · 4561/9455 = 0.48239 (10-17) · **4841/9964 = 0.48585 (10-24)** — it had been drifting down and has now ticked up.

**Same-window death:case ratio (Sun–Sat weeks):** 0.4746, 0.5114, 0.4465, 0.5115, 0.4717, **0.5501**. Six-week mean = 2.9658/6 = **0.4943**. Aggregates ending at the anchor: 7-day 280/509 = **0.5501**; 14-day 505/986 = **0.5122**; 21-day 727/1420 = **0.5120**; 28-day 940/1897 = **0.4955**. **Point estimate 0.512, working band [0.44, 0.58].** The drifting ratio is set at **0.515 / 0.512 / 0.509 / 0.506** — anchored on the two middle aggregates (both 0.512), a touch above at +1 because the newest week is far higher, and drifting down very slightly toward the 28-day aggregate as the newest week's influence decays. (Last round the placement was 0.473 → 0.467; the ~+4pp move is the single largest change in the death method and is what §3 diagnosis 2 demands.)

**Lagged (1-week) death:case ratio** — deaths in week t against cases in week t−1: 0.3758, 0.4280, 0.5392, 0.4654, 0.5184, **0.5870**. Mean of six = 2.9138/6 = **0.4856**. As before the lagged ratio is noisier than the same-window ratio (range 0.38–0.59 vs 0.45–0.55), confirming that reported deaths in this series behave close to contemporaneously with confirmations. **Use 0.486** for the lagged method and down-weight it.

**Resolved-outcome CFR (at the anchor):** 4841/(4841 + 2670) = 4841/7511 = **0.64452**. **Unresolved confirmed pool at 10-24 = 2453 cases**, which at that eventual ratio alone owes **≈ 1581 further deaths** (2453 × 0.64452 = 1581.1). This is why the near-term death floor is sticky and why a collapse in reported deaths is less plausible than a collapse in reported cases.

**Central path — three methods, then a blend.**

- *(A) Same-window ratio, 0.515 → 0.512 → 0.509 → 0.506, applied to the unrounded case medians* (the +1 ratio applies to the 8-day case window, so the windows match): 571.24 × 0.515 = **294.19**; 502.68 × 0.512 = **257.37**; 501.42 × 0.509 = **255.22**; 497.67 × 0.506 = **251.82**. Total **1058.60**.
- *(B) Direct death-series extrapolation* from λ_D = 37.7/day at the death ratio path **1.00 / 0.99 / 0.985 / 0.98** (geometric mean e^(−0.045367/4) = **0.9887**/week). Segment factors 8.000000, 6.964949, 6.947410, 6.929840; boundary rates 37.7000, 37.7000, 37.3230, 36.7632 → **301.60**, **262.58**, **259.29**, **254.76**. Total **1078.23**. (Note this path *declines* while the death structural mean is 1.0270: that is the anti-whipsaw rule applied to deaths — I will not extrapolate a 24% one-week jump, so method B assumes the surge holds its level and then eases, rather than compounding.)
- *(C) Lagged ratio 0.486 on the case path shifted back one window.* +1 ← observed cases in the 8 days before the window (10-17 → 10-24 = 9964 − 9415 = 549) → 549 × 0.486 = **266.81**. +2 ← forecast +1 cases scaled to 7 days (571.24 × 7/8 = 499.84) → **242.92**. +3 ← case window +2 (502.68) → **244.30**. +4 ← case window +3 (501.42) → **243.69**. Total **997.72**.

The three bracket 998–1078. Blend with weights **1 / 1 / 0.5** (A and B are the structurally distinct extremes — "deaths follow cases" vs "deaths follow their own series"; C shares its case input with A and is the noisier alignment):

+1 = (294.19 + 301.60 + 0.5 × 266.81)/2.5 = 729.195/2.5 = **291.68**
+2 = (257.37 + 262.58 + 0.5 × 242.92)/2.5 = 641.41/2.5 = **256.56**
+3 = (255.22 + 259.29 + 0.5 × 244.30)/2.5 = 636.66/2.5 = **254.66**
+4 = (251.82 + 254.76 + 0.5 × 243.69)/2.5 = 628.425/2.5 = **251.37**

**Death medians (new): 292 / 257 / 255 / 251** (total 1055). **Cumulative:** 4841 → **5133** → **5390** → **5645** → **5896**.

| horizon | new deaths | days | per day | cum. deaths | implied same-window ratio | implied cum. CFR |
|---|---|---|---|---|---|---|
| +1 | **292** | 8 | 36.5 | 5133 | 292/571 = 0.5114 | 5133/10535 = 0.4872 |
| +2 | **257** | 7 | 36.7 | 5390 | 257/503 = 0.5109 | 5390/11038 = 0.4883 |
| +3 | **255** | 7 | 36.4 | 5645 | 255/501 = 0.5090 | 5645/11539 = 0.4892 |
| +4 | **251** | 7 | 35.9 | 5896 | 251/498 = 0.5040 | 5896/12037 = 0.4898 |

Implied same-window ratios 0.504–0.511 sit at the 14-/21-day aggregates (0.512), above the six-week mean (0.4943) and the 28-day (0.4955), and well below the newest week (0.5501). Implied cumulative CFR rises gently, 0.4859 → 0.4898, because the incremental ratio now exceeds the cumulative one; it stays far below the 0.6445 resolved-outcome ratio.

**Floor sanity:** the +1 median is 36.5/day against 40.0 over the last complete week, 36.07 over 14 days, 34.62 over 21 and 33.57 over 28 — i.e. "the surge persists at about the two-week average, not at its peak". That is the deliberate middle course between "the step-up is real and permanent" (would give ~320 over 8 days) and "it fully reverts" (~265–270). **Capacity sanity:** the whole 29-day median death total (1055) is well under the ~1581 owed by the unresolved pool alone, so no path here requires newly reported cases to die.

---

## 7. Joint distribution, dependence, and interval construction

### 7.1 The one joint distribution

I model a single predictive distribution over the four increments as **a shared level-and-trend factor plus window-specific noise**, and read off its marginals. Each path draws (i) a level multiplier on λ₀/λ_D, (ii) a weekly-trend multiplier, both applying to *all four* windows, plus (iii) an independent window-specific shock. The dominant uncertainties — where the current rate really is (this round the weekday-balanced window readings span ln(72.71/67.62) = 0.073 for cases and ln(40.00/33.57) = 0.175 for deaths) and how fast the trend actually runs (clean structural estimates span 0.976–1.029 for cases; the regression CI is [0.968, 1.085]) — are by construction common to all four windows. **I assume a correlation of ρ ≈ 0.85 between the log-increments of any two horizons**, unchanged from last round. High but not 1: the window-specific component remains sizeable (innovation sd 0.137 cases / 0.151 deaths) and is *negatively* autocorrelated at lag 1 (r₁ = −0.13), which argues against ρ = 1.

The practical consequence, stated explicitly because the task requires it: **quantiles do not add.** At +1 the cumulative quantile is exactly anchor + the matching `new` quantile (one increment, monotone mapping). At +2…+4 I take the running sum of each quantile's deviation from the median and shrink it, because a sum of imperfectly-correlated deviations has smaller spread than the arithmetic sum of the individual spreads. With approximately equal per-window spreads and uniform ρ = 0.85, sd(Σ_h)/Σs = √(h + h(h−1)ρ)/h = √1/1 = 1.000, √3.7/2 = 0.9618, √8.1/3 = 0.9487, √14.2/4 = 0.9421 for h = 1…4. Per-window one-sd spreads are close to equal here (cases 571 × 0.150 = 86, 503 × 0.160 = 80, 501 × 0.175 = 88, 498 × 0.195 = 97; deaths 48, 46, 50, 54), so I use **shrink factors 1.00 / 0.962 / 0.949 / 0.942**.

Worked example (cases, lo90): per-window deviations from the median are −119, −111, −119, −130; running sums −119, −230, −349, −479; shrunk by 1.000/0.962/0.949/0.942 → −119, −221, −331, −451; added to the median cumulatives 10535, 11038, 11539, 12037 → **10416, 10817, 11208, 11586**. Every cumulative cell in the CSV is built this way (the +1 cumulative, with shrink 1.000, is identically anchor + the +1 `new` quantile).

### 7.2 Width calibration

Each `new` increment is distributed about its median as median × exp(±φ(|z|) · σ · |z|), with σ = σ_L below the median and σ_R above. Percentile-to-z: 5th −1.6449, 10th −1.2816, 15th −1.0364, 20th −0.8416, 25th −0.6745, 30th −0.5244, 35th −0.3853, 40th −0.2533, 45th −0.1257, mirrored above.

**The shoulder-fattening factor φ** (retained unchanged; still justified — of the eleven scored outturns only 4 fell inside the central 50% against an expected 5.5, and 0 fell outside the 90% band against an expected ~1.1) runs 1.20 at the 45th/55th, 1.19 at 40/60, 1.17 at 35/65, 1.15 at 30/70, 1.13 at 25/75, 1.10 at 20/80, 1.07 at 15/85, 1.04 at 10/90, **1.00 at 5/95**. The effective exponents w = φ·|z| are **0.150840, 0.301427, 0.450801, 0.603060, 0.762185, 0.925760, 1.108948, 1.332864, 1.644900** for the 10%, 20%, …, 90% central intervals.

**Base σ for cases.** Two independent derivations, then a 2:1 blend.

- *Variance decomposition.* Window-specific noise **0.1372** (no length adjustment for the 8-day +1 window: the observed week-to-week variation is a *rate-level* shock, not daily counting noise — daily counts near 70 imply a Poisson relative weekly sd of only 1/√490 = 4.5%, a third of the measured 13.7%, so the shock does not average down with window length). λ₀ level uncertainty **0.075**, raised from 0.065 because the weekday-balanced window readings now disagree by ln(509/473.3) = 0.073 and because §4 shows a genuine end-effect ambiguity about whether the current level is ~485 or ~509/week. Trend uncertainty **0.030/week** (above both the regression slope SE 0.0206 and the 0.0222 spread of the six structural estimates, to allow for regime risk) × weeks from anchor to window mid-point (0.571, 1.643, 2.643, 3.643) = 0.0171, 0.0493, 0.0793, 0.1093. Root-sum-square → **0.1573, 0.1640, 0.1753, 0.1908**.
- *Regression prediction sd*, s × √(1 + 1/n + k²/Σ(t−t̄)²) with s = 0.0863, n = 6, Σ(t−t̄)² = 17.5 and k = weeks from the regression centre (week index 2.5) to each window index (6.07, 7, 8, 9) = 3.57, 4.5, 5.5, 6.5: √-factors 1.37651, 1.52438, 1.70155, 1.89234 → **0.1188, 0.1316, 0.1468, 0.1633**.

2:1 blend (decomposition weighted double, because the regression residual sd 0.0863 rests on six points that happen to lie close to a line, while the innovation sd rests on ten): **0.1445, 0.1532, 0.1658, 0.1816**. I publish **cases base σ = 0.150 / 0.160 / 0.175 / 0.195**, just above the blend. Against last round (0.178 / 0.193 / 0.212 / 0.235) that is a **16–17% trim**, justified by four separable facts: the regression residual sd fell 0.1384 → 0.0863; the weekly innovation sd fell 0.1483 → 0.1372; the +1 case level call last round was essentially exact (log error 0.0004); and data quality held (curated through 10-21, parser validated on 10-20, no new republication). I do *not* trim to the blend itself, because the 8-day +1 window, the 10-23 metadata inconsistency (§1.1 note 3) and the unresolved 485-vs-509 level question all argue for a hedge.

**Base σ for deaths.** Same two derivations with the death numbers. Decomposition: window noise **0.1509**; level uncertainty **0.090** (raised from 0.060 — the 7-, 14-, 21- and 28-day readings span ln(40.00/33.57) = 0.175, far wider than the case spread, and the realised level error last round was +0.219 in logs); trend **0.040/week** (regression SE 0.0211, structural spread 0.0463 — I use a value near the latter) × 0.571/1.643/2.643/3.643 = 0.0228, 0.0657, 0.1057, 0.1457 → **0.1772, 0.1876, 0.2051, 0.2283**. Regression prediction sd with s = 0.0882 → **0.1214, 0.1345, 0.1501, 0.1669**. 2:1 blend → **0.1586, 0.1699, 0.1867, 0.2078**. I publish **deaths base σ = 0.165 / 0.178 / 0.195 / 0.215**, i.e. **1.10× the case values** (last round 0.98×). The reversal is a measured fact, not a stylistic choice: on the Sun–Sat alignment the death series' weekly log-innovation sd is 0.1509 against the case series' 0.1372 (ratio 1.100), and the death level is the contested quantity this round. The trim versus last round is only ~7–8%, against ~17% for cases.

Right skew is applied as σ_L = 0.945 × base, σ_R = 1.058 × base (σ_R/σ_L = 1.12), unchanged:

| horizon | cases σ_L | cases σ_R | deaths σ_L | deaths σ_R |
|---|---|---|---|---|
| +1 | 0.141750 | 0.158700 | 0.155925 | 0.174570 |
| +2 | 0.151200 | 0.169280 | 0.168210 | 0.188324 |
| +3 | 0.165375 | 0.185150 | 0.184275 | 0.206310 |
| +4 | 0.184275 | 0.206310 | 0.203175 | 0.227470 |

Why these, and why they grow:

1. **Trend direction is two-sided at the 95% level.** The case regression CI is [0.9675, 1.0849] and the death CI [0.9839, 1.1061]; both contain or sit on 1.0. The six clean case structural estimates span 0.976–1.029 and the momentum readings reach 1.083.
2. **Both tails are genuinely open.** Upside: isolation occupancy at a record weekly mean (1036, +13.7%); the 81-day-stale 13,393-case investigation pool with the 07-22 dump as precedent; INSP demonstrably republishes reports; matched-window momentum 1.067; and for deaths, a pool of 2453 unresolved cases owing ≈1581 deaths. Downside: four of the eleven recent weeks fell 0.79–0.91 on the prior week; the 11-week trend is 0.9757 and the 4-week blocks 0.9837; the smoothed trailing-7 move is only +0.9%; and the headline 509 is partly a Saturday end-effect. The modest σ_R/σ_L = 1.12 reflects that the batch-confirmation mechanism has no symmetric counterpart, not a directional view.
3. **Growth with horizon is driven by the trend term**, which is the only component scaling with distance from the anchor. The 90% width of case `new` runs 290 → 272 → 298 → 331 in absolute counts and **0.508 → 0.541 → 0.595 → 0.665** as a fraction of the median — strictly increasing in relative terms; the absolute dip at +2 is purely the 8-day/7-day window-length change at +1.

Worked example (+1 cases, median 571.24, σ_L = 0.141750, σ_R = 0.158700): lo90 = 571.24 × e^(−1.6449 × 0.141750) = 571.24 × e^(−0.233164) = 571.24 × 0.792023 = 452.4 → **452**; lo50 = 571.24 × e^(−0.762185 × 0.141750) = 571.24 × e^(−0.108040) = 571.24 × 0.897592 = 512.7 → **513**; hi50 = 571.24 × e^(+0.762185 × 0.158700) = 571.24 × e^(0.120959) = 571.24 × 1.128579 = 644.7 → **645**; hi90 = 571.24 × e^(1.644900 × 0.158700) = 571.24 × e^(0.261046) = 571.24 × 1.298287 = 741.6 → **742**. Every other `new` cell in the CSV is the same operation with that horizon's own median and sds.

### 7.3 Reading the bounds

- **+1 cases lo90 = 452** over 8 days = 56.5/day, 0.78 of the last observed week's rate — below every weekly rate since the 395 dip week. The "the uptick was an artefact and the decline resumes" corner.
- **+1 cases hi90 = 742** over 8 days = 92.8/day — above every weekly rate in the series except the 08-09 week (93.0/day). The backlog-release / report-revision / genuine-re-acceleration corner, made live by the record isolation occupancy.
- **+4 cases lo90 = 368/week = 52.6/day**, −28% on the anchor rate: a sustained ≈0.92/week decline for four straight weeks.
- **+4 cases hi90 = 699/week = 99.9/day**, +37% on the anchor rate: the plateau becomes renewed growth exceeding the August peak (651/week). Given the series has just run 434 → 477 → 509, this is a live 5%-tail scenario.
- **+1 deaths lo90 = 226** over 8 days = 28.3/day — below every 7-day death rate observed since July, and a full reversal of the current surge plus some. Kept non-trivially above zero by the ~1581 deaths owed by the unresolved pool. A complete reversion to the pre-surge 32/day would give 256 over 8 days, which sits just below lo50 (259) — i.e. the forecast assigns roughly a 1-in-4 chance to full reversion, which is the deliberate hedge against §3 diagnosis 2 being an over-correction.
- **+4 deaths hi90 = 365/week = 52.1/day**, +30% on the current 40/day — the "the step-up compounds" corner, which the death 4-week fit (1.0870/week) and 3-week fit (1.1231) make available.
- **CFR coherence at +4:** hi90 deaths 6279 / hi90 cases 12708 = 0.4941; median 5896/12037 = 0.4898; lo90 5645/11586 = 0.4872. All near the ~0.51 incremental ratio applied to a lower cumulative base, and far below the 0.6445 resolved ceiling. Upper-tail capacity: the +4 hi90 death increment is 6279 − 4841 = **1438**, against ~1581 owed by the unresolved pool alone — feasible, not arithmetically impossible.

### 7.4 Published widths (for audit)

- cases new — 90%: 290, 272, 298, 331 · 50%: 132, 124, 135, 150
- cases cumulative — 90%: 290, 540, 816, 1122 · 50%: 131, 247, 371, 509
- deaths new — 90%: 163, 155, 170, 185 · 50%: 74, 70, 77, 84
- deaths cumulative — 90%: 163, 306, 463, 634 · 50%: 74, 139, 210, 287

Cumulative widths are strictly increasing with horizon for both metrics. The `new` widths dip at +2 in absolute terms only because +1 covers 8 days and +2 covers 7; as a fraction of the median they increase monotonically (cases 0.508, 0.541, 0.595, 0.665; deaths 0.558, 0.603, 0.667, 0.737).

Comparison with last round, like for like at +4: the cases `new` 90% width moves 368 → **331** and, as a fraction of the median, 0.811 → **0.665**; the deaths `new` 90% width moves 170 → **185** and as a fraction of the median 0.806 → **0.737**. Cases narrow, deaths widen in absolute terms — the intended consequence of §3.

---

## 8. Key assumptions and limitations

1. **The central case path is flat with a gentle downward tilt: weekly ratios 1.01 / 1.00 / 0.995 / 0.99, geometric mean 0.9987/week** — up from last week's 0.9825. The evidence: Sun–Sat weekly case totals 651, 569, 527, 563, 596, 472, 395, 477, 434, 477, **509**; an 11-week endpoint trend of 0.9757/week; a 6-week log-linear fit of **1.0245** with 95% CI [0.9675, 1.0849]; a 4-week fit of 1.0293; 3-week blocks 1.0185; 4-week blocks 0.9837; a smoothed trailing-7 week-on-week move of 1.0094; and a six-estimate structural mean of **1.0068**, shaded down ~0.8pp by the anti-whipsaw rule.
2. **λ₀ = 71.0 cases/day and λ_D = 37.7 deaths/day at 2026-10-24**, each constructed as 0.5 × (last complete Sun–Sat week) + 0.3 × (14-day) + 0.2 × (21-day): cases 0.5 × 72.71 + 0.3 × 70.43 + 0.2 × 67.62 = 71.008; deaths 0.5 × 40.00 + 0.3 × 36.07 + 0.2 × 34.62 = 37.745. Both taken as-is. Internal check: λ_D/λ₀ = 0.5310, between the 14-day aggregate ratio (0.5122) and the last week's (0.5501).
3. **The prior round scored ≈51st–57th percentile on cases and ≈85th–86th on deaths** — but the target (2026-10-25) is **right-truncated at 6 of 7 days**, so both readings are provisional and are computed two ways (scaled prior, and imputed 7th day) in §3. **What changed:** λ_D up 17.8% and the same-window death:case ratio up from ~0.47 to ~0.51; λ₀ up 3.3%; the case ratio path flattened from 0.9825 to 0.9987; case widths trimmed ~17% and death widths only ~7%, so deaths are now 1.10× cases; the weekly alignment switched to Sun–Sat; the +1 window is 8 days.
4. **The anti-whipsaw rule is retained, and applied to both metrics.** The weekly log-innovations have lag-1 autocorrelation **r₁ = −0.129** for cases (ten observations). I therefore do not extrapolate the newest week in either direction: the central case ratio is below the structural mean rather than at the momentum reading (1.040–1.083), and the death path (method B) *declines* at 0.9887/week even though the death structural mean is 1.0270, because compounding a 24% one-week jump is exactly the error this rule exists to prevent. The rule rests on ten data points and could itself be noise; it is used only to shrink, never to impose oscillation.
5. **The 509-vs-485 question is the most contestable judgement in this round.** The headline week is 509 but the smoothed trailing-7 mean is 485.3 and every non-multiple-of-7 window ending at the anchor reads 478–484/week-equivalent. I resolve it by taking λ₀ (71.0/day = 497/week) *between* the two and by setting the +1 median at 71.4/day — below the last complete week. If the 509 is fully real, the median is ~2% low; if it is fully an end-effect, the median is ~3% high. Both are well inside the published 10% interval.
6. **The death level is raised but deliberately not raised all the way.** The last complete week ran 40.0/day; the median path runs 36.5 → 35.9/day. I split the difference between "the step-up is permanent" and "it reverts", because the repository offers no way to distinguish a genuine rise in reported fatality from a reporting catch-up. Two in-repo facts argue the rise is at least partly real: the increase is spread evenly across seven days (41, 44, 41, 40, 30, 46, 38), and the unresolved confirmed pool *grew* (2286 → 2364 → 2453) rather than shrinking as a backlog clearance would require. One fact argues caution: weekly recoveries fell from 174 to 140 in the same week, which a change in outcome-recording practice could also produce.
7. **Deaths use a blend of three methods, not a single CFR:** (A) same-window ratio 0.515 → 0.506 on the case medians → 1058.6; (B) direct death-series extrapolation at 1.00/0.99/0.985/0.98 from 37.7/day → 1078.2; (C) the 1-week-lagged ratio 0.486 on the case path shifted back one window → 997.7. Weighted 1/1/0.5 → **292 / 257 / 255 / 251**.
8. **The same-window death:case ratio has risen to ~0.512 and the forecast sits just below it (0.504–0.511).** Observed over six Sun–Sat weeks: 0.4746, 0.5114, 0.4465, 0.5115, 0.4717, **0.5501**; aggregates 0.5501 (7 d), 0.5122 (14 d), 0.5120 (21 d), 0.4955 (28 d). Weekly deaths are not capped by weekly new cases: **2453 confirmed cases were unresolved at 10-24, owing ≈ 1581 further deaths** at the observed 0.64452 resolved-outcome ratio — above the 1055 the whole 29-day median path requires.
9. **No backlog dump explains the surge.** The largest single day in the last 30 is +102 (10-03); the largest in the last 14 is +97 (10-18). The 10-17/10-18 case pair (+40, +97) is a weekend reporting shift summing to a wholly ordinary 68.5/day, and it is the main reason the headline 509 overstates the current level. The death increase is distributed across all seven days of the week, so no weekday artefact explains it.
10. **Intervention effects can be neither credited nor excluded from this repository.** There is no vaccination-coverage series, no deployment record of any medical countermeasure, no response-capacity indicator and no narrative source; the mobility mirror is static or ends before the outbreak and contains no case, death or intervention figures. The forecast encodes the observed trajectory empirically and attributes it to nothing. Where the data were too thin for a defensible statement I have said so rather than filled the gap: (a) the cause of the October case uptick or of the late-September dip; (b) whether the death surge is a genuine rise in reported fatality or a change in recording practice — one week cannot separate those, which is why the median reverts most of the way to the 14-day rate and the lower tail stays open; (c) anything about suspected cases or the investigation pool after 2026-08-04; (d) whether the record isolation occupancy (1130 on 10-22) foreshadows more confirmations or reflects a change in admission practice; (e) whether the 10-17 (+40) / 10-18 (+97) pair is a reporting shift or two genuine days.
11. **Dependence between horizons is assumed high (ρ ≈ 0.85), not perfect.** Cumulative quantiles are built as anchor + shrunk running sums of the per-window deviations (§7.1), which is why the +4 cumulative 90% interval for cases (1122 wide) is narrower than the arithmetic sum of the four `new` 90% intervals (1191) but far wider than a single window's.
12. **The +1 window is 8 days (2026-10-25 … 2026-11-01)**, because the anchor is a Saturday and the horizons are Sundays; +2/+3/+4 are clean 7-day weeks. The 8 days are handled inside the piecewise-exponential integration (§5.5), not by pro-rating a weekly figure, and the `new` width at +1 is correspondingly larger in absolute terms than at +2 while being smaller as a fraction of the median.
13. **This forecasts reported *counts* only** — not curve-shape change, not spillover to other countries, not under-ascertainment. Reported confirmed cases are a lower bound on true infections, and nothing here should be read as an estimate of incidence.

---

## 9. Self-check

- Ordering `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` holds in all 16 rows; all values are non-negative integers. ✔
- `new` covers the **8-day** bridging interval at +1 (2026-10-25 … 2026-11-01, `days_from_anchor` = 8) and clean **7-day** weeks at +2/+3/+4; `days_from_anchor` = 8 / 15 / 22 / 29 by day-of-year subtraction from doy 297. ✔
- **+1 cumulative = anchor + +1 new at every one of the 19 quantiles.** Cases: 9964 + (452, 473, 488, 501, 513, 524, 536, 547, 559, 571, 585, 599, 614, 629, 645, 662, 681, 706, 742) = (10416, 10437, 10452, 10465, 10477, 10488, 10500, 10511, 10523, 10535, 10549, 10563, 10578, 10593, 10608, 10626, 10645, 10670, 10706) ✔. Deaths: 4841 + (226, 237, 245, 252, 259, 266, 272, 278, 285, 292, 299, 307, 316, 324, 333, 343, 354, 368, 389) = (5067, 5078, 5086, 5093, 5100, 5107, 5113, 5119, 5126, 5133, 5140, 5148, 5157, 5165, 5174, 5184, 5195, 5209, 5230) ✔
- Cumulative quantiles ≥ anchor everywhere: the minimum case cumulative is 10416 > 9964; the minimum death cumulative is 5067 > 4841. ✔
- Cumulative quantiles non-decreasing across horizons at every one of the 19 levels — verified column by column, e.g. cases lo90 10416 → 10817 → 11208 → 11586, cases median 10535 → 11038 → 11539 → 12037, cases hi90 10706 → 11357 → 12024 → 12708; deaths lo90 5067 → 5267 → 5460 → 5645, deaths median 5133 → 5390 → 5645 → 5896, deaths hi90 5230 → 5573 → 5923 → 6279. ✔
- Cumulative medians = anchor + running sum of `new` medians: cases 9964 + 571 + 503 + 501 + 498 = **12037** ✔; deaths 4841 + 292 + 257 + 255 + 251 = **5896** ✔
- 16 data rows (1 country × 2 metrics × 2 types × 4 horizons) + header; header matches the specified 19-quantile schema exactly. ✔
- Horizon dates are the four Sundays 2026-11-01 / 11-08 / 11-15 / 11-22, all strictly after forecast_date 2026-10-27, weekday verified by day-of-year arithmetic anchored on doy 209 = Tuesday. ✔
- Every current-outbreak figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/outdated_INSP_reports.csv`, `data/processed/README_bdbv2026_mobility_data.md`, `data/processed/uganda/numerical_data_uganda_cases.csv`, or the prior forecast files `forecasts/numbers/2026-10-20.csv` / `reasoning/2026-10-20_numbers-forecast.md`. No figure comes from memory, analogy or any out-of-repo source. ✔
- All arithmetic above was done by hand; no script was written or executed. ✔
