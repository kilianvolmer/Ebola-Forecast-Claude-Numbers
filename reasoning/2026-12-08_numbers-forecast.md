# Numbers forecast — 2026 Bundibugyo Ebola outbreak, DR Congo (reported confirmed counts)

**forecast_date:** 2026-12-08 (Tuesday; from the pipeline runtime contract)
**Information cutoff / shared issue time:** 2026-12-08T18:00Z
**Output CSV:** `forecasts/numbers/2026-12-08.csv` (16 rows, DRC only, 19-quantile schema). No prior `2026-12-08*.csv` existed, so no `_v2` suffix.
**Priors (in-repo; no `prior_forecasts/` mount this run):** `forecasts/numbers/2026-12-01.csv`, `2026-11-24.csv`, `2026-11-17.csv` and `reasoning/2026-12-01_numbers-forecast.md`. **No target has fully matured since last round** — every open horizon is a Sunday and the series stops on Saturday 2026-12-05, one day short of the 2026-12-06 target. Three open +1/+2/+3 windows are therefore scored **provisionally** on their 6-of-7 observed days in §3, with an explicit weekday correction.

**Headline: the two series have come apart.** The data now run to **2026-12-05 (Saturday)** with a **3-day reporting lag**, so the anchor is a Saturday, the horizons are Sundays, and the **+1 window is an 8-day bridging interval** (2026-12-06 … 2026-12-13); +2/+3/+4 are clean 7-day Mon–Sun weeks. On the Sun–Sat grid that ends at the anchor the last six weeks read **503, 453, 456, 445, 497, 440** confirmed cases and **262, 220, 245, 242, 246, 276** confirmed deaths. **Cases fell 11.5% week-on-week while deaths rose 12.2%** — the largest one-week divergence between the two series in this file. The smoothed (matched-weekday trailing-7) traces say the same thing more quietly: cases **452.0 → 452.9/week (ratio 1.0019, flat)**, deaths **236.0 → 264.1/week (ratio 1.1193, up)**.

**The changes this round:** λ₀ 67.4 → **64.7** cases/day (−4.0%); λ_D 35.3 → **38.2** deaths/day (+8.2%); the case weekly-ratio path moves from a 0.9977 geometric mean to **0.9980** (unchanged in substance); the **death** ratio path moves from 0.9993 to **1.0040** (from mildly declining to mildly *rising*); the same-window death:case ratio is raised from ~0.525 to **~0.570**; **case widths widen 6–12%**, **death widths widen 4–15%**; and the between-horizon correlation falls from ρ ≈ 0.78 to **ρ ≈ 0.76**. Every one of those moves is forced by §3 and §4–6 below.

**Data-quality status re-read from the metadata this round (not carried forward):**
- **The anchor day 2026-12-05 is curated-corroborated.** `DRC_numerical_data_daily_metadata.json` shows the four live GitHub series all at `latest_date: 2026-12-05` with `latest_value` **12758** (confirmed cases), **6332** (confirmed deaths), **3596** (recovered), **1019** (suspected in isolation) — all four identical to the combined CSV's last row (line 198). An `insp_fallback` entry for 2026-12-05 exists (SitRep **N°205**) but its `values` object is **empty** `{}` and its `missing_columns` are the three long-dead suspected-case columns, so it contributed nothing to the confirmed series. Fourth consecutive round with a curated anchor.
- **Days 2026-11-30 … 2026-12-04 are clean** — no `insp_fallback`, no `insp_gap_fallbacks`, no `github_parser_conflicts` entry for any of them.
- **No new `github_parser_conflicts` after 2026-11-06** (the register's last entry). Days 11-07 … 12-05 are conflict-free — a clean four weeks.
- **The 2026-11-02 gap persists** (the series jumps 11-01 → 11-03). This round it falls inside the 28-day block 11-08 → 12-05 only at its interior, never at an endpoint, so every cumulative difference used below is exact; nothing is interpolated.
- **`outdated_INSP_reports.csv` unchanged for an eighth week** — 5 rows, latest moved 2026-10-05. No numbers taken from it.
- **`national_suspected_cases_in_isolation` has stabilised low.** 1194, 1197, 1244, 1194, 1117, 1074, 1019 over 11-29 … 12-05 — a Sun–Sat mean of **1148.4** (8039/7), against **1312.9** the week before. The late-November surge-and-collapse episode has not recurred; the pool is now drifting gently *down*.
- **The reporting lag at the anchor is 3 days** (12-05 data, 12-08T18:00Z cutoff), one day longer than last round.

---

## 1. Sources actually read (this run)

| File | What I used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative **confirmed** cases & deaths, daily, through **2026-12-05** (last row, line 198); also `national_cumulative_recovered_cases` and `national_suspected_cases_in_isolation`. Rows read: header (line 1), lines 2–30 and 100–198 |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance; anchor corroboration (`latest_date 2026-12-05`, values 12758 / 6332 / 3596 / 1019); the empty-`values` `insp_fallback` for 12-05 (SitRep N°205); the full conflict register (last entry 11-06); the stale suspected-case columns (270 @ 2026-08-04, 91 @ 2026-07-11, 13393 @ 2026-08-04) |
| `forecasts/numbers/2026-12-01.csv` + `reasoning/2026-12-01_numbers-forecast.md` | Prior forecast + method; its +1 target (2026-12-06) is **not yet observed**; scored provisionally in §3 |
| `forecasts/numbers/2026-11-24.csv` | +2 target 2026-12-06; scored provisionally in §3 |
| `forecasts/numbers/2026-11-17.csv` | +3 target 2026-12-06; scored provisionally in §3 |

I did **not** take any figure from `data/processed/README_bdbv2026_mobility_data.md` (established in prior rounds to contain no case, death or intervention figures; its coverage ends 2025-12-22, before this outbreak). `data/processed/outdated_INSP_reports.csv` was checked for provenance only; no number is taken from it. The task forecasts DRC only; other countries enter only through the separate spillover forecast.

There are still **no qualitative/narrative sources in this repository** — no WHO bulletins, no situation-report text, no vaccination-coverage or response-capacity series. Every number below is arithmetic on `DRC_numerical_data_daily.csv`. The sole authority is INSP (the DRC national public-health institute), so there is no inter-organisation disagreement to reconcile; the within-INSP curated-vs-parser conflicts recorded in the metadata are already applied in the combined CSV. **No disagreement with the reference series arises anywhere in this round.**

**Basis:** reported **confirmed** cases and **confirmed** deaths (`national_cumulative_confirmed_cases` / `national_cumulative_confirmed_deaths`). Suspected cases and suspected deaths are **not** included in any forecast figure.

**Safety boundary.** Nothing in this round required, retrieved or restated any laboratory, diagnostic, sample-handling, clinical-treatment, dosing or experimental-design material; the repository contains none and I did not supply any from memory or analogy. This is a population-level count forecast only.

---

## 2. Frame

**Country.** DRC only (`country = DRC`).

**Weekday verification.** 2026 is not a leap year. Cumulative day-of-year offsets: Jan 31, Feb 59, Mar 90, Apr 120, May 151, Jun 181, Jul 212, Aug 243, Sep 273, Oct 304, Nov 334. So Nov d → doy 304 + d; Dec d → doy 334 + d. The independent weekday fix carried forward from the Uganda metadata string "Tuesday, 28 July 2026" → **doy 209 is a Tuesday**. By doy subtraction mod 7:

- 2026-12-05 → doy 339; 339 − 209 = 130; 130 mod 7 = 4 → Tue + 4 = **Saturday** (anchor) ✔
- 2026-12-08 → doy 342; 133 mod 7 = 0 → **Tuesday** ✔ (matches the runtime contract)
- 2026-12-13 → doy 347; 138 mod 7 = 5 → **Sunday** ✔
- 2026-12-20 → doy 354; 145 mod 7 = 5 → **Sunday** ✔
- 2026-12-27 → doy 361; 152 mod 7 = 5 → **Sunday** ✔
- 2027-01-03 → 2026-12-27 + 7 days → **Sunday** ✔

The four Sundays strictly after forecast_date are therefore **2026-12-13, 12-20, 12-27 and 2027-01-03**. (2026-12-06 is a Sunday and falls strictly after the anchor but **before** forecast_date, so it is not a horizon; it sits inside the +1 window.)

**Anchor (+0).**

| anchor_date | cum. confirmed cases | cum. confirmed deaths | source |
|---|---|---|---|
| **2026-12-05** (Sat) | **12758** | **6332** | `DRC_numerical_data_daily.csv` last row (line 198); corroborated by `DRC_numerical_data_daily_metadata.json` → GitHub `latest_date 2026-12-05`, `latest_value` 12758 (cases) and 6332 (deaths) |

Both metrics are reported on the same latest date, so one `anchor_date` serves both; 2026-12-05 is the latest date on or before the 2026-12-08T18:00Z cutoff on which either metric is reported.

**`days_from_anchor`** (doy subtraction from 339): 347 − 339 = **8**; 354 − 339 = **15**; 361 − 339 = **22**; and 2027-01-03 is 29 days after 12-05 (26 days to 12-31 plus 3) = **29**.

So the **+1 `new` figure covers an 8-day bridging interval (2026-12-06 … 2026-12-13)**, and +2/+3/+4 are clean 7-day weeks (12-14…12-20, 12-21…12-27, 12-28…2027-01-03). The bridging irregularity is back after one clean round, and it is handled explicitly in the integration (§5.3) and in the width (§7.2).

**The weekly grid.** The anchor moved Sunday → Saturday, so last round's Mon–Sun grid is retired and the weekly series is re-cut **Sun–Sat ending at the anchor**, which is the only grid on which the windows ending at the anchor are weekday-balanced. Note the mismatch this creates: the measurement grid is Sun–Sat, but the +2/+3/+4 forecast windows are **Mon–Sun** (one day offset). That matters only for the innovation sd, where both grids are used (§5.2). Every alignment-sensitive statistic below is recomputed from the CSV, not carried forward.

---

## 3. Scoring the prior forecasts (provisional — nothing has fully matured)

Every open target is a Sunday; the series stops on Saturday 2026-12-05. **No forecast window has closed since last round.** Three rounds had a window running 2026-11-30 → 2026-12-06, of which **6 of 7 days are observed**:

- V(11-29) = 12366 / 6082; V(12-05) = 12758 / 6332 → observed 6-day increments **392 cases**, **250 deaths** (exact cumulative differences).

A naive 6/7 pro-rata scorer is biased here, because the missing day is a **Sunday**, which is systematically the lowest reporting day of the week in this series. Observed Sunday increments: cases 65 (11-01), 70 (11-08), 56 (11-15), 65 (11-22), 48 (11-29) → mean **60.8**; deaths 23, 31, 25, 22, 26 → mean **25.4**. Against a recent weekly level of ~453 cases and ~250 deaths that is a Sunday share of 60.8/453 = **0.1343** for cases (vs 0.1429 uniform) and 25.4/250 = **0.1016** for deaths. So the observed 6 days should be compared against **0.8657 × the forecast weekly total** for cases and **0.8984 ×** it for deaths, not against 6/7 = 0.8571 of it.

| round | hor. | target | metric | published median (7 d) | weekday-adj. expected 6-d | observed 6-d | provisional percentile |
|---|---|---|---|---|---|---|---|
| 12-01 | +1 | 12-06 | cases | 471 | 471 × 0.8657 = **407.8** | **392** | **39.9** |
| 12-01 | +1 | 12-06 | deaths | 247 | 247 × 0.8984 = **221.9** | **250** | **72.7** |
| 11-24 | +2 | 12-06 | cases | 436 | 377.4 | **392** | **57.8** |
| 11-24 | +2 | 12-06 | deaths | 232 | 208.4 | **250** | **82.4** |
| 11-17 | +3 | 12-06 | cases | 448 | 387.8 | **392** | **52.0** |
| 11-17 | +3 | 12-06 | deaths | 232 | 208.4 | **250** | **79.0** |

Percentiles by linear interpolation between the published `loX`/`hiX` columns, each scaled by the same weekday factor. Worked examples:
- **12-01 +1 cases.** Scaled lo20 = 453 × 0.8657 = 392.2 (40th pct); scaled lo30 = 445 × 0.8657 = 385.2 (35th). 392 → 35 + 5 × (392 − 385.2)/(392.2 − 385.2) = 35 + 5 × 6.8/7.0 = **39.9**.
- **12-01 +1 deaths.** Scaled hi40 = 274 × 0.8984 = 246.2 (70th); scaled hi50 = 282 × 0.8984 = 253.3 (75th). 250 → 70 + 5 × (250 − 246.2)/(253.3 − 246.2) = 70 + 5 × 3.8/7.1 = **72.7**.
- **11-24 +2 deaths.** Scaled hi60 = 274 × 0.8984 = 246.2 (80th); scaled hi70 = 283 × 0.8984 = 254.2 (85th). 250 → 80 + 5 × 3.8/8.0 = **82.4**.

### 3.1 Diagnosis

**Cases are well calibrated; deaths are not.** The three provisional case percentiles average (39.9 + 57.8 + 52.0)/3 = **49.9** — essentially dead-centre, and they bracket the median from both sides. The three provisional death percentiles average (72.7 + 82.4 + 79.0)/3 = **78.0**, and all three are above the 70th. That is a **one-directional level miss on deaths only**, and it is confirmed by the complete-week arithmetic in §6: the realised Sun–Sat death week (276) is 11.9% above the smoothed prior-week level and 11.7% above last round's λ_D-implied weekly figure of 247.

**No tail breach.** Nothing is outside any 90% band, provisionally or otherwise; the nineteen-round record of zero 90%-band breaches is intact, though this round adds no *final* observation to it.

**Four readings, each acted on:**

1. **The case level must come down modestly.** λ₀ was 67.4/day; the realised rate over the 6 observed days of the prior +1 window is 392/6 = **65.33/day**, and the 7-day rate at the new anchor is **62.857/day**. Rebuilt from the data by the standing blend: **64.7/day** (−4.0%). The smoothed matched-weekday level (452.86/week = 64.69/day) corroborates this almost exactly.
2. **The death level must come up, and by a lot more than I moved it last round.** λ_D was 35.3/day; the realised 7-day rate at the new anchor is **39.429/day** — a log error of ln(39.429/35.3) = ln(1.116969) = **+0.1106**, the largest level error of the autumn in either metric. Rebuilt by the same blend: **38.2/day** (+8.2%).
3. **The death:case ratio has stepped up and I had it too low.** Last round's point estimate was 0.525; the realised Sun–Sat week is **0.6273** and the 14-day aggregate **0.5571**. New point estimate **0.570** (§6).
4. **Do not chase the newest case week downward.** Lag-1 autocorrelation of the Sun–Sat weekly case log-innovations is **r₁ ≈ −0.256** over 13 observations (§5.2) — strong mean reversion. The −11.5% week is therefore read as mostly transient, which is why the case median sits well above 440/week. The matching death figure is **r₁ ≈ −0.123**, i.e. the death step-up is read as *more* persistent than the case step-down. This asymmetry is measured, not assumed.

**What I changed as a result.** (1) λ₀ 67.4 → **64.7**; (2) λ_D 35.3 → **38.2**; (3) case ratio path 0.995/0.997/0.999/1.000 → **0.996/0.997/0.999/1.000** (geo. mean 0.9977 → 0.9980, i.e. unchanged in substance — the case *trend* evidence did not move, only the level); (4) death ratio path 0.998/0.999/1.000/1.000 → **1.007/1.005/1.003/1.001** (geo. mean 0.9993 → **1.0040**); (5) same-window death:case ratio 0.525→0.522 raised to **0.570→0.558**; (6) case base σ widened **6.4–11.9%**, death base σ widened **4.0–15.4%**; (7) ρ 0.78 → **0.76**; (8) the weekly grid re-cut to **Sun–Sat**, now one day offset from the +2/+3/+4 forecast windows, so the innovation sd is a 2:1 variance-average of the Sun–Sat and (carried) Mon–Sun measurements; (9) the **provisional weekday-adjusted pro-rata scorer is used** this round because nothing has matured, and its results are explicitly labelled provisional; (10) **retained judgements:** the 07-22 dump stays in the anchor and out of every forward rate; all rate statistics are gap-immune cumulative differences; the anti-whipsaw rule is retained and applied symmetrically (it shrinks the case fall *and* the death rise); φ is retained unchanged; the 0.945/1.058 skew is retained; the three-method death blend with weights 1/1/0.5 is retained; the 15% width cushion is retained; **no turning point is imposed**.

---

## 4. The data window used

**Daily flow, 11-28 → 12-05** (all curated; no fallback or conflict entries for 11-30 … 12-04; 12-05's fallback contributed nothing):

| date | wkday | cases | Δ | deaths | Δ | recovered | Δ | isolation |
|---|---|---|---|---|---|---|---|---|
| 11-28 | Sat | 12318 | — | 6056 | — | 3406 | — | 1222 |
| 11-29 | Sun | 12366 | +48 | 6082 | +26 | 3421 | +15 | 1194 |
| 11-30 | Mon | 12426 | +60 | 6122 | +40 | 3451 | +30 | 1197 |
| 12-01 | Tue | 12484 | +58 | 6162 | +40 | 3474 | +23 | 1244 |
| 12-02 | Wed | 12550 | +66 | 6209 | +47 | 3512 | +38 | 1194 |
| 12-03 | Thu | 12617 | +67 | 6258 | +49 | 3543 | +31 | 1117 |
| 12-04 | Fri | 12668 | +51 | 6289 | +31 | 3565 | +22 | 1074 |
| **12-05** | **Sat** | **12758** | **+90** | **6332** | **+43** | **3596** | **+31** | **1019** |

Increment check (cases): 48 + 60 + 58 + 66 + 67 + 51 + 90 = **440** = 12758 − 12318 ✔. Deaths: 26 + 40 + 40 + 47 + 49 + 31 + 43 = **276** = 6332 − 6056 ✔. Recovered: 15 + 30 + 23 + 38 + 31 + 22 + 31 = **190** = 3596 − 3406 ✔.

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
| **11-29 → 12-05** | **440** | **0.885** | **276** | **1.122** | **0.6273** |

Saturday endpoint values used, all read directly from the CSV: V(08-29) = 6041/2911, V(09-05) = 6604/3175, V(09-12) = 7200/3475, V(09-19) = 7672/3699, V(09-26) = 8067/3901, V(10-03) = 8544/4114, V(10-10) = 8978/4336, V(10-17) = 9455/4561, V(10-24) = 9964/4841, V(10-31) = 10467/5103, V(11-07) = 10920/5323, V(11-14) = 11376/5568, V(11-21) = 11821/5810, V(11-28) = 12318/6056, V(12-05) = 12758/6332. The week 10-04 → 10-10 spans the two rows (10-07, 10-08) whose confirmed columns are **blank**, and the week 11-01 → 11-07 spans the **missing 11-02 row**; both weeks' endpoints are observed, so both totals are exact.

**Trailing-7-day totals**, V(d) − V(d−7), over the anchor week and the week before:

| ending | 11-22 | 11-23 | 11-24 | 11-25 | 11-26 | 11-27 | 11-28 | 11-29 | 11-30 | 12-01 | 12-02 | 12-03 | 12-04 | 12-05 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| cases | 454 | 451 | 408 | 409 | 453 | 492 | 497 | 480 | 471 | 463 | 461 | 441 | 414 | **440** |
| deaths | 239 | 237 | 226 | 228 | 226 | 250 | 246 | 250 | 255 | 258 | 266 | 280 | 264 | **276** |

Anchor-week cases: 12366 − 11886 = 480; 12426 − 11955 = 471; 12484 − 12021 = 463; 12550 − 12089 = 461; 12617 − 12176 = 441; 12668 − 12254 = 414; 12758 − 12318 = 440. Deaths: 6082 − 5832 = 250; 6122 − 5867 = 255; 6162 − 5904 = 258; 6209 − 5943 = 266; 6258 − 5978 = 280; 6289 − 6025 = 264; 6332 − 6056 = 276.

**Matched-weekday comparison (all seven days on each side):**
- Cases: anchor week (ending 11-29…12-05) 480 + 471 + 463 + 461 + 441 + 414 + 440 = **3170**, mean **452.857**. Prior week (ending 11-22…11-28) 454 + 451 + 408 + 409 + 453 + 492 + 497 = **3164**, mean **452.000**. Smoothed ratio **1.0019**.
- Deaths: anchor week 250 + 255 + 258 + 266 + 280 + 264 + 276 = **1849**, mean **264.143**. Prior week 239 + 237 + 226 + 228 + 226 + 250 + 246 = **1652**, mean **236.000**. Smoothed ratio **1.1193**.

**This is the most important nuance of the round.** The endpoint case week is down sharply (−11.5%) while the smoothed trace is *exactly flat*; the endpoint death week is up (+12.2%) and the smoothed trace is up by almost the same amount (+11.9%). The case fall is therefore an endpoint artefact of comparing a week containing the big 11-27/11-28 days against one containing the weak 12-04 (+51); the death rise is visible in every one of the seven matched-weekday readings (250, 255, 258, 266, 280, 264, 276 — all above the corresponding prior-week value). **My reading is that the underlying case level is flat at roughly 450–460/week, and that the underlying death level has genuinely stepped up to roughly 260–270/week.** That reading is what puts the +1 case median at 516 over 8 days (= 452/week-equivalent) and the +1 death median at 294 over 8 days (= 257/week-equivalent).

---

## 5. Cases — level and growth, with arithmetic

### 5.1 Level at the anchor (2026-12-05)

Weekday-balanced windows ending at the anchor, V(12-05) − V(12-05 − k):

| k (days) | window | new cases | per day |
|---|---|---|---|
| 28 | 11-08 → 12-05 | 1838 | 65.643 |
| 21 | 11-15 → 12-05 | 1382 | 65.810 |
| 14 | 11-22 → 12-05 | **937** | **66.929** |
| 7 | 11-29 → 12-05 | **440** | **62.857** |

Cross-check against the weekly table: 937 = 497 + 440 ✔; 1382 = 445 + 497 + 440 ✔; 1838 = 456 + 445 + 497 + 440 ✔.

**λ₀ = 64.7 cases/day = 452.9/week at 2026-12-05.** Same blend as the last eight rounds: 0.5 × 62.8571 + 0.3 × 66.9286 + 0.2 × 65.8095 = 31.42855 + 20.07858 + 13.16190 = **64.66903** → **64.7**. Taken as-is, no discretionary rounding. Independent corroboration: the smoothed matched-weekday mean of 452.857/week = **64.694/day** — agreement to 0.04%, the closest these two estimators have come in any round.

**Level spread:** the four window readings are no longer monotone — the 7-day is the *lowest* of the four. ln(66.929/62.857) = ln(1.064780) = 0.06478 − 0.0020982 + 0.0000906 − 0.0000044 = **0.0628**, up from last round's 0.0458. The case level is less well identified than a week ago, and the disagreement is specifically between the newest week and everything before it.

**Rate ladders, Saturday-ending.** 14-day: 11-07 **68.286** (956/14), 11-14 **65.071** (911/14), 11-21 **64.357** (901/14), 11-28 **67.286** (942/14), **12-05 66.929** (937/14) — essentially flat over the last fortnight after a mid-November dip. 28-day: 11-07 **68.286** (1912/28), 11-14 **67.143** (1880/28), 11-21 **66.107** (1851/28), 11-28 **66.464** (1861/28), **12-05 65.643** (1838/28) — drifting down ~1%/step. Neither ladder shows the −11.5% that the endpoint week shows, which is the clearest evidence that the endpoint week overstates the move.

### 5.2 Trend estimates and the noise structure

All blocks are gap-immune cumulative differences ending at the anchor; only multiples of 7 days are weekday-balanced, so those are the ones used.

- **2-week blocks:** 11-22 → 12-05 = 937; 11-08 → 11-21 = 11821 − 10920 = 901 (= 456 + 445 ✔). Ratio 937/901 = 1.039956; ln = 0.039956 − 0.0007982 + 0.0000213 = 0.0391791; /2 = 0.0195896 → **1.0198**/week.
- **3-week blocks:** 11-15 → 12-05 = 1382; 10-25 → 11-14 = 11376 − 9964 = 1412 (= 503 + 453 + 456 ✔). Ratio 1382/1412 = 0.978754; ln = −0.0214749; /3 = −0.0071583 → **0.9929**/week.
- **4-week blocks:** 11-08 → 12-05 = 1838; 10-11 → 11-07 = 10920 − 8978 = 1942 (= 477 + 509 + 503 + 453 ✔). Ratio 1838/1942 = 0.946447; ln = −0.0550403; /4 = −0.0137601 → **0.9863**/week.
- **13-step endpoint trend:** (440/563)^(1/13); ln(0.781528) = −0.2465048; /13 = −0.0189619 → **0.9812**/week.
- **6-week log-linear regression** on Sun–Sat totals (503, 453, 456, 445, 497, 440), t = 0…5. ln = 6.2205902, 6.1158922, 6.1224928, 6.0980745, 6.2085900, 6.0867747; Σ = 36.8524144, mean = **6.1420691**; Σ(t−2.5)² = 17.5. Deviations +0.0785211, −0.0261769, −0.0195763, −0.0439946, +0.0665209, −0.0552944 (Σ ≈ 0 ✔). Σ(t−2.5)·dev = −0.1963028 + 0.0392654 + 0.0097882 − 0.0219973 + 0.0997814 − 0.1382360 = **−0.2077011**; slope = −0.2077011/17.5 = **−0.0118686** → **0.98820**/week.
- **Regression residual sd.** Residuals +0.0488495, −0.0439798, −0.0255106, −0.0380603, +0.0843238, −0.0256228 (Σ ≈ 0 ✔); Σr² = **0.01418690**; /4 = 0.00354673 → **sd = 0.0596/week** (was 0.0484 — noticeably worse). Slope SE = 0.0596/√17.5 = 0.0596/4.183300 = 0.014248; t₄ = 2.776 → ±0.039553 → slope CI [−0.051422, +0.027684] → **weekly-ratio 95% CI [0.9499, 1.0281]** — still straddling 1.0, and wider than last round's [0.9564, 1.0199].
- **4-week regression** (456, 445, 497, 440), t = 0…3: ln mean 6.1289830; deviations −0.0064902, −0.0309085, +0.0796070, −0.0422083; Σ(t−1.5)² = 5; Σ(t−1.5)·dev = 0.0097353 + 0.0154543 + 0.0398035 − 0.0633125 = **0.0016806**; /5 → slope **+0.0003361** → **1.0003**/week.
- **3-week regression** (445, 497, 440): slope = (ln 440 − ln 445)/2 = (6.0867747 − 6.0980745)/2 = **−0.0056499** → **0.9944**/week.
- **Smoothed matched-weekday trailing-7 week-on-week** (§4): 452.000 → 452.857 = **1.0019**/week.
- **Newest matched window:** 440/497 = **0.8853**.

**Noise structure.** The thirteen week-to-week log changes of the Sun–Sat case series are +0.056961, −0.233262, −0.178094, +0.188631, −0.094472, +0.094472, +0.064931, −0.011858, −0.104699, +0.006601, −0.024419, +0.110516, −0.121815. Sum = −0.246505 (= ln(440/563) = −0.2465048 ✔); mean = **−0.0189619** (= the 0.9812/week trend ✔). Σ(d − mean)² = **0.1811415**, /12 → **innovation sd = 0.1229 per week on the Sun–Sat grid**. Lag-1: Σ of the twelve consecutive deviation products = **−0.046296** → autocovariance −0.00356123; r₁ = −0.00356123/0.01393396 = **−0.256**.

*On grid choice and the innovation sd.* The anchor is a Saturday, so the windows ending at the anchor are Sun–Sat; but the +2/+3/+4 forecast windows are **Mon–Sun**. The two relevant measurements are the fresh Sun–Sat estimate **0.1229** (14 weeks, ends at the anchor, includes the newest observation) and last round's Mon–Sun estimate **0.1184** (13 weeks, ends 11-29, the grid the +2…+4 windows actually use; recomputing it is impossible because 12-06 is unobserved). Variance-average with weights 2 : 1 favouring the anchor-aligned, newest measurement → (2 × 0.01510441 + 0.01401856)/3 = 0.04422738/3 = 0.01474246 → **σ_noise = 0.1214**, down slightly from 0.1288.

**Synthesis — six structurally distinct, window-diverse estimates:** 13-step endpoint trend **0.9812**, 4-week blocks **0.9863**, 3-week blocks **0.9929**, 6-week fit **0.9882**, 4-week fit **1.0003**, smoothed matched-weekday momentum **1.0019**. Sum = 5.95086; simple mean = **0.99181**; sd of the six = √(0.00033090/5) = **0.0081** (was 0.0135 — the tightest cluster this file has produced). The 2-week blocks (1.0198), the 3-week fit (0.9944) and the newest matched window (0.8853) sit outside or at the edge of the cluster and are used as references.

**Central call: weekly ratios 0.996 / 0.997 / 0.999 / 1.000**, geometric mean = e^((−0.0040080 − 0.0030045 − 0.0010005 + 0)/4) = e^(−0.0080130/4) = e^(−0.0020033) = **0.9980/week**. Four judgement calls, each named:

1. **The central ratio sits three-quarters of the way from the structural mean (0.99181) to flat**, the same standing rule as last round, applied without further shading. Geometric three-quarters = e^(0.25 × ln 0.99181) = e^(0.25 × (−0.0082237)) = e^(−0.0020559) = **0.99795**, and the published path's geometric mean is **0.99800** — the two agree to 5 parts in 100,000. Last round I shaded *further* up than the rule because the scoring said half-way was too steep; this round the case scoring is centred (mean percentile 49.9), so no extra shading is warranted in either direction and the rule is applied as written.
2. **The newest week is not extrapolated.** r₁ = **−0.256** on this grid says a −11.5% week is substantially transient; the smoothed trace is **1.0019**; neither rate ladder fell more than ~1%. Converting 0.8853 into a trend would put the +4 median near 300/week, which nothing else in the file supports. Symmetry note: the same rule is applied to the *death* rise in §6, where it shrinks a +12% week down to +4%.
3. **The path flattens with horizon (0.996 → 1.000)** rather than steepening, for the same reconciliation as prior rounds: the shortest-window evidence is at or above 1.0 (2-week blocks 1.0198, 4-week fit 1.0003, smoothed 1.0019) and the medium-window evidence below (13-step 0.9812, 4-week blocks 0.9863, 6-week fit 0.9882). Starting a touch below flat honours the anti-whipsaw shrink; reverting to flat honours the short-window evidence.
4. **I do not impose a turning point.** There is no decreed peak, floor, plateau or end date. The path is near-flat because the fitted trend is near-flat. Equally I do not declare decline: the published 90% band at +4 runs **340–612** new cases/week, spanning "the November–December softening continues to ~340/week" and "the 497-case week was the signal and growth resumes".

**Intervention effects.** The repository contains no vaccination-coverage series, no deployment record of any medical countermeasure, no response-capacity indicator and no narrative source. I therefore cannot attribute the plateau, the late-September dip, the October uptick, the November wobble or this round's case/death divergence to any specific pharmaceutical or non-pharmaceutical intervention, and I neither add a step-change for one nor exclude one within the forecast window. The forecast encodes the observed trajectory empirically through the ratio sequence and attributes it to nothing. This is a limitation of the evidence, stated rather than filled. (One mechanism *is* visible in the data and is used in §6 — a rise in outcome-reporting throughput — but that is a reporting phenomenon, not an intervention.)

### 5.3 Central path for cases — piecewise-exponential integration

λ₀ = **64.7 cases/day** at 12-05. Weekly ratios **0.996 / 0.997 / 0.999 / 1.000** applied to days 0–8, 8–15, 15–22, 22–29; per-day exponent a = ln(r)/7. **The first segment is 8 days long**, so its integral uses length 8, not 7.

g_k = ln r_k: g₁ = **−0.0040080**, g₂ = **−0.0030045**, g₃ = **−0.0010005**, g₄ = **0**.
a_k = g_k/7: a₁ = **−0.00057257**, a₂ = **−0.00042921**, a₃ = **−0.00014293**, a₄ = **0**.
Segment integral from boundary rate R over length L: R × (e^(La) − 1)/a (and R × L when a = 0).

| window | days | length | boundary R | factor | new cases |
|---|---|---|---|---|---|
| +1 (12-06 → 12-13) | 0–8 | **8** | 64.7000 | 7.98169 | **516.42** |
| +2 (12-14 → 12-20) | 8–15 | 7 | 64.4043 | 6.98954 | **450.16** |
| +3 (12-21 → 12-27) | 15–22 | 7 | 64.2111 | 6.99643 | **449.25** |
| +4 (12-28 → 01-03) | 22–29 | 7 | 64.1469 | 7.00000 | **449.03** |

Boundary rates: R(0) = 64.7000; R(8) = 64.7000 × e^(8a₁) = 64.7000 × 0.99542993 = **64.4043**; R(15) = 64.4043 × 0.997 = **64.2111**; R(22) = 64.2111 × 0.999 = **64.1469**; R(29) = 64.1469 × 1.000.
Worked check of the +1 factor: 8a₁ = −0.00458056; e^(−0.00458056) = 0.99542993; (e^(8a₁) − 1)/a₁ = (−0.00457007)/(−0.00057257) = **7.98169**; × 64.7 = **516.42** ✔ (= 64.55/day, 0.2% below λ₀ and 2.7% above the last complete week's 62.86/day).

**Case medians (new): 516 / 450 / 449 / 449.** Total over 29 days = 516.42 + 450.16 + 449.25 + 449.03 = **1864.86** (mean 64.31/day, just below λ₀ ✔).
**Case medians (cumulative):** 12758 + 516 = **13274** → 13724 → 14173 → **14622** (= 12758 + 1864 ✔, where 1864 = 516 + 450 + 449 + 449).

**Sanity benchmark.** The +1 median in weekly-equivalent terms is 516.42 × 7/8 = **451.9/week**. Against the six-week mean of Sun–Sat totals (2794/6 = **465.7**), the 4-week mean (1838/4 = **459.5**), the 3-week mean (1382/3 = **460.7**), the 2-week mean (937/2 = **468.5**) and the newest week (**440**), the path sits below all the multi-week means and above the newest week — which is the arithmetic consequence of the 0.5 weight the standing blend puts on the newest, lowest window. It is also within 0.2% of the smoothed matched-weekday level (452.9), which is the independent estimator I trust most for "where is the level right now".

**Scenario bracket over the 29-day horizon** (integrals from λ₀ = 64.7/day, +1 window 8 days):

| scenario | new cases | cumulative at 2027-01-03 |
|---|---|---|
| growth at the 2-week blocks 1.0198/week | ≈ 1940 | ≈ 14698 |
| growth at the smoothed trace 1.0019/week | ≈ 1878 | ≈ 14636 |
| growth at the 4-week fit 1.0003/week | ≈ 1877 | ≈ 14635 |
| flat at λ₀ = 64.7/day | 1876 | 14634 |
| **published median path (geo. mean 0.9980/week)** | **1865** | **14622** |
| decline at the 3-week blocks 0.9929/week | ≈ 1853 | ≈ 14611 |
| decline at the structural mean 0.9918/week | ≈ 1849 | ≈ 14607 |
| decline at the 6-week fit 0.9882/week | ≈ 1838 | ≈ 14596 |
| decline at the 13-step trend 0.9812/week | ≈ 1818 | ≈ 14576 |
| decline at the newest matched window 0.8853/week | ≈ 1544 | ≈ 14302 |
| last round's path (0.9977/week from 67.4/day, rescaled to 29 days) | ≈ 1943 | ≈ 14701 |

The median lands just below a flat continuation and just above the structural-mean path; the bracket before uncertainty spans roughly 1544–1940, the lower end driven entirely by the single newest week.

### 5.4 Corroborating indicators

**`national_suspected_cases_in_isolation` — stable and gently falling, no longer a width driver.** Sun–Sat weekly means, each from the seven daily values in the CSV: 11-15…11-21 = (1681 + 1743 + 1743 + 1722 + 2079 + 2036 + 2208) = 13212/7 = **1887.4**; 11-22…11-28 = (2124 + 1161 + 1092 + 1248 + 1183 + 1160 + 1222) = 9190/7 = **1312.9**; 11-29…12-05 = (1194 + 1197 + 1244 + 1194 + 1117 + 1074 + 1019) = 8039/7 = **1148.4**. The late-November surge is fully unwound and the pool is now drifting down ~12.5% week-on-week from an already-normal level. Consistent with last round's conclusion that the surge was largely a reporting artefact; it delivered no confirmation spike on the way up and no confirmation collapse on the way down. **No width adjustment either way.**

**`national_cumulative_recovered_cases` — the key corroborator this round.** Sun–Sat weekly recoveries: 11-01…11-07 = 2940 − 2824 = **116**; 11-08…11-14 = 3083 − 2940 = **143**; 11-15…11-21 = 3265 − 3083 = **182**; 11-22…11-28 = 3406 − 3265 = **141**; 11-29…12-05 = 3596 − 3406 = **190**. **Weekly resolved outcomes** (deaths + recoveries): 220 + 116 = **336**; 245 + 143 = **388**; 242 + 182 = **424**; 246 + 141 = **387**; 276 + 190 = **466**. Resolution throughput has risen ~39% in five weeks and is at its highest in the file.

**Unresolved confirmed pool** (cases − deaths − recovered): 10467 − 5103 − 2824 = **2540** (10-31); 10920 − 5323 − 2940 = **2657** (11-07); 11376 − 5568 − 3083 = **2725** (11-14); 11821 − 5810 − 3265 = **2746** (11-21); 12318 − 6056 − 3406 = **2856** (11-28); 12758 − 6332 − 3596 = **2830** (12-05). Weekly changes **+117, +68, +21, +110, −26**. **The pool shrank for the first time this autumn.** New confirmations (440) are now *below* resolved outcomes (466).

**This is the mechanism behind the death step-up, and it is the single most consequential new finding of the round.** While the pool was growing, weekly deaths/weekly cases necessarily ran below the eventual resolved-outcome CFR (deaths + recoveries < new cases). With the pool now flat, the incremental ratio converges toward that CFR — which is **6332/(6332 + 3596) = 6332/9928 = 0.63780**. The newest week's incremental ratio (0.6273) is almost exactly there. So the rise in reported deaths is best read as **outcome-reporting throughput catching up with a 2830-case backlog**, not as a rise in case fatality or in transmission. Two consequences follow, and both are used: (a) the elevated death rate can plausibly persist for several weeks, because at 466 resolved/week the pool still represents ~6 weeks of work — hence a death ratio path that *rises* rather than falls; (b) it is not a case-growth signal, so the case path is left alone.

**Report revision and parser risk.** `outdated_INSP_reports.csv` records five republications, the latest moved 2026-10-05 — an **eighth clean week**. The conflict register has produced no new entries after 11-06 — four clean weeks. The anchor is curated-corroborated for the fourth round running, though the reporting lag has lengthened from 2 to **3 days**.

---

## 6. Deaths — level, growth and CFR reasoning (arithmetic)

**Level at the anchor.** Windows ending 12-05 (all endpoints observed):

| k | new deaths | per day |
|---|---|---|
| 28 | 6332 − 5323 = 1009 | 36.036 |
| 21 | 6332 − 5568 = 764 | 36.381 |
| 14 | 6332 − 5810 = **522** | **37.286** |
| 7 | 6332 − 6056 = **276** | **39.429** |

Cross-check: 522 = 246 + 276 ✔; 764 = 242 + 246 + 276 ✔; 1009 = 245 + 242 + 246 + 276 ✔.

**λ_D = 38.2 deaths/day = 267.4/week**, by the same blend as cases: 0.5 × 39.4286 + 0.3 × 37.2857 + 0.2 × 36.3810 = 19.71430 + 11.18571 + 7.27620 = **38.17621** → **38.2**. Independent corroboration: the smoothed matched-weekday mean is 264.143/week = **37.735/day**, 1.2% below the blend — the blend sits between the smoothed level and the newest week, as intended. Internal check: λ_D/λ₀ = 38.2/64.7 = **0.5905**, inside the band of same-window aggregates (7-day 276/440 = 0.6273; 14-day 522/937 = 0.5571; 21-day 764/1382 = 0.5528; 28-day 1009/1838 = 0.5490) but near its top — a flag I act on by setting the Method-A ratio below 0.5905 (see below). **Level spread:** ln(39.429/36.036) = ln(1.094152) = **0.0900**, double last round's 0.0450 — the death level is now the *less* well identified of the two series, the mirror of last round.

**Death growth.**
- **2-week blocks:** 522 vs 487 (= 245 + 242). Ratio 1.071869; ln = 0.0694034; /2 → **1.0353**/week.
- **3-week blocks:** 764 vs 727 (= 262 + 220 + 245). Ratio 1.050894; ln = 0.0496411; /3 → **1.0167**/week.
- **4-week blocks:** 1009 vs 987 (= 225 + 280 + 262 + 220). Ratio 1.022290; ln = 0.0220453; /4 → **1.0055**/week.
- **13-step endpoint trend:** (276/264)^(1/13); ln(1.045455) = 0.0444521; /13 = 0.0034194 → **1.0034**/week.
- **6-week log-linear regression** on Sun–Sat totals (262, 220, 245, 242, 246, 276): ln = 5.5683445, 5.3936276, 5.5012582, 5.4889377, 5.5053315, 5.6204008; Σ = 33.0779003, mean **5.5129834**. Deviations +0.0553611, −0.1193558, −0.0117252, −0.0240457, −0.0076519, +0.1074174 (Σ ≈ 0 ✔). Σ(t−2.5)·dev = −0.1384028 + 0.1790337 + 0.0058626 − 0.0120229 − 0.0114779 + 0.2685435 = **+0.2915362**; slope = 0.2915362/17.5 = **+0.0166592** → **1.0168**/week. Residuals +0.0970091, −0.0943670, −0.0033956, −0.0323753, −0.0326407, +0.0657694; Σr² = **0.02476661**; /4 → **sd = 0.0787/week** (was 0.0789 — unchanged). Slope SE = 0.0787/4.18330 = 0.018813; t₄ = 2.776 → ±0.052225 → ratio CI **[0.9651, 1.0713]**.
- **4-week regression** (245, 242, 246, 276): Σ(t−1.5)·dev = 0.0415859 + 0.0200222 − 0.0118253 + 0.1371282 = 0.1869110; /5 → slope **+0.0373822** → **1.0381**/week.
- **3-week regression** (242, 246, 276): slope = (5.6204008 − 5.4889377)/2 = **0.0657316** → **1.0679**/week.
- **Matched newest window:** 276/246 = **1.1220**. **Smoothed matched-weekday trace:** 264.143/236.000 = **1.1193**.
- **Innovation sd.** The thirteen Sun–Sat weekly log changes are +0.127834, −0.292136, −0.103378, +0.053024, +0.041386, +0.013424, +0.218689, −0.066445, −0.174717, +0.107630, −0.012321, +0.016394, +0.115069; sum +0.044453 ✔; mean +0.0034194 ✔; Σ(d − mean)² = 0.2249361, /12 → **sd = 0.1369/week** on the Sun–Sat grid. Variance-average with the carried Mon–Sun estimate (0.1388) at weights 2 : 1 → (2 × 0.01874161 + 0.01926544)/3 = 0.01891622 → **σ_noise,D = 0.1375**; ratio to the case value 0.1375/0.1214 = **1.133**. Lag-1: Σ of the twelve consecutive deviation products = **−0.027641** → autocovariance −0.00212623; r₁ = −0.00212623/0.01730278 = **−0.123** — about half the mean reversion of the case series.

Structural mean of the five window-diverse estimates (13-step 1.0034, 4-week blocks 1.0055, 6-week fit 1.0168, 3-week blocks 1.0167, 4-week fit 1.0381) = 5.08053/5 = **1.01611**; sd of the five = √(0.00075664/4) = **0.0138**. **Every one of the five is above 1.0** — the first round in which that is true for either metric.

**Crude cumulative CFR:** 5832/11886 = 0.49066 (11-22) · 6056/12318 = 0.49163 (11-28) · **6332/12758 = 0.49632 (12-05)** — the step has accelerated to ~0.47pp/week from ~0.10pp.

**Same-window death:case ratio (Sun–Sat weeks):** 0.5209, 0.4856, 0.5373, 0.5438, 0.4950, **0.6273**. Six-week mean = 3.2099/6 = **0.53498**; last three = **0.55537**; sd of the six = √(0.012840/5) = **0.0507**, so the newest reading is **+1.82 sd** above the six-week mean — notable, not extreme. Aggregates ending at the anchor: 7-day **0.6273**, 14-day **0.5571**, 21-day **0.5528**, 28-day **0.5490**. **Point estimate 0.570**, set as the midpoint of the 14-day aggregate (0.5571) and the smoothed matched ratio 264.143/452.857 = **0.5832**: (0.5571 + 0.5832)/2 = **0.57015**. Working band [0.49, 0.64] (lower limb the 11-07 week, upper limb the resolved-outcome CFR). The drifting path is set at **0.570 / 0.566 / 0.562 / 0.558** — a −0.004/week drift back toward the 28-day aggregate (0.5490), i.e. partial reversion, not full. (Last round it was 0.530 → 0.522; the realised newest week was 0.6273, so a ~4.5pp *raise* is warranted — much the largest ratio correction of any round, and it is still deliberately short of the newest week.)

**Lagged (1-week) death:case ratio** — deaths in week t against cases in week t−1 (Sun–Sat): 0.4654 (222/477), 0.5184 (225/434), 0.5870 (280/477), 0.5147 (262/509), 0.4374 (220/503), 0.5408 (245/453), 0.5307 (242/456), 0.5528 (246/445), **0.5553** (276/497). Mean of the last seven = 3.7187/7 = **0.53124** → use **0.531**. As in every prior round the lagged ratio is noisier than the same-window ratio (range 0.437–0.587 against 0.486–0.627), confirming that reported deaths in this series behave close to contemporaneously with confirmations. Down-weighted accordingly.

**Resolved-outcome CFR (at the anchor):** 6332/(6332 + 3596) = 6332/9928 = **0.63780**. **Unresolved confirmed pool at 12-05 = 2830 cases**, which at that eventual ratio alone owes **≈ 1805 further deaths** (2830 × 0.63780 = 1805.0). This is why a *collapse* in reported deaths is implausible and why the lower death tail, though wide, stays far from zero.

**Central path — three methods, then a blend.**

- *(A) Same-window ratio 0.570 → 0.566 → 0.562 → 0.558 on the unrounded case medians* (windows match exactly, including the 8-day +1): 516.42 × 0.570 = **294.36**; 450.157 × 0.566 = **254.79**; 449.249 × 0.562 = **252.48**; 449.028 × 0.558 = **250.56**. Total **1052.19**.
- *(B) Direct death-series extrapolation* from λ_D = 38.2/day at the death ratio path **1.007 / 1.005 / 1.003 / 1.001** (geometric mean e^(0.0159581/4) = **1.0040**/week). This is the same standing rule as for cases — three-quarters of the way from the structural mean to flat — applied symmetrically to a trend that happens to be *above* 1.0: e^(0.25 × ln 1.01611) = e^(0.25 × 0.0159709) = **1.00400** ✔. g: +0.0069756, +0.0049875, +0.0029955, +0.0009995; a: +0.00099651, +0.00071250, +0.00042793, +0.00014279. Factors 8.03198 (8 days), 7.01754, 7.01049, 7.00329; boundary rates 38.2000, 38.5058, 38.6983, 38.8144 → **306.82**, **270.22**, **271.29**, **271.83**. Total **1120.16**.
- *(C) Lagged ratio 0.531 on the case series shifted back one window.* +1 ← observed cases in the **8** days before the 8-day window (11-28 … 12-05): 12758 − 12254 = **504** → 504 × 0.531 = **267.62**. +2 ← the 7-day-equivalent of the forecast +1 cases (516.42 × 7/8 = 451.87) → **239.94**. +3 ← +2 cases (450.16) → **239.03**. +4 ← +3 cases (449.25) → **238.55**. Total **985.14**.

The three bracket **985–1120** over 29 days — the widest three-method bracket of any round, which is itself diagnostic: "deaths follow cases" (A) and "deaths follow their own series" (B) now disagree by 6%, because the two series moved in opposite directions this week. Blend with weights **1 / 1 / 0.5** (A and B are the structurally distinct extremes; C shares its case input with A and is the noisier alignment):

+1 = (294.36 + 306.82 + 0.5 × 267.62)/2.5 = 734.99/2.5 = **294.00**
+2 = (254.79 + 270.22 + 0.5 × 239.94)/2.5 = 644.98/2.5 = **257.99**
+3 = (252.48 + 271.29 + 0.5 × 239.03)/2.5 = 643.29/2.5 = **257.32**
+4 = (250.56 + 271.83 + 0.5 × 238.55)/2.5 = 641.67/2.5 = **256.67**

**Death medians (new): 294 / 258 / 257 / 257** (total 1066). **Cumulative:** 6332 → **6626** → **6884** → **7141** → **7398**.

| horizon | days | new deaths | per day | cum. deaths | implied same-window ratio | implied cum. CFR |
|---|---|---|---|---|---|---|
| +1 | 8 | **294** | 36.75 | 6626 | 294/516 = 0.5698 | 6626/13274 = 0.4992 |
| +2 | 7 | **258** | 36.86 | 6884 | 258/450 = 0.5733 | 6884/13724 = 0.5016 |
| +3 | 7 | **257** | 36.71 | 7141 | 257/449 = 0.5724 | 7141/14173 = 0.5039 |
| +4 | 7 | **257** | 36.71 | 7398 | 257/449 = 0.5724 | 7398/14622 = 0.5060 |

Implied same-window ratios 0.5698–0.5733 sit on the 0.570 point estimate ✔, inside the 0.5490–0.6273 aggregate band ✔. Implied cumulative CFR rises ~0.23pp/week from 0.49632 — faster than the previous ~0.12pp/week, slower than this week's 0.47pp; it stays far below the 0.63780 resolved-outcome ratio ✔.

**Floor/ceiling sanity:** the +1 median is 36.75/day against 39.43 over the last complete week, 37.29 over 14 days, 36.38 over 21 and 36.04 over 28 — i.e. "most of the newest week's 12% rise is real level, part of it is noise". In weekly-equivalent terms the +1 median is 257.3/week, a **6.8% shrinkage** on the realised 276 and **2.6% below** the smoothed level of 264.1. That is a deliberately conservative placement: the smoothed trace and all five structural estimates point higher, and only r₁ = −0.123 and the three-method blend pull it down. **Capacity sanity:** the whole 29-day median death total (1066) is well under the ~1805 owed by the unresolved pool alone, so no path here requires newly reported cases to die.

---

## 7. Joint distribution, dependence, and interval construction

### 7.1 The one joint distribution, and why ρ comes down to 0.76

I model a single predictive distribution over the four increments as **a shared level-and-trend factor plus window-specific noise**, and read off its marginals. Each path draws (i) a level multiplier on λ₀/λ_D, (ii) a weekly-trend multiplier, both applying to *all four* windows, plus (iii) an independent window-specific shock. The dominant uncertainties — where the current rate really is (the weekday-balanced window readings span ln(66.929/62.857) = 0.0628 for cases and ln(39.429/36.036) = 0.0900 for deaths) and how fast the trend actually runs (clean structural estimates span 0.981–1.002 for cases and 1.003–1.038 for deaths, with references out to 0.885 and 1.122; regression CIs [0.9499, 1.0281] and [0.9651, 1.0713]) — are by construction common to all four windows.

**ρ moves from 0.78 down to 0.76.** The reason is narrow and empirical: the lag-1 autocorrelation measured on the grid that ends at the anchor is **−0.256** (Sun–Sat), against the **−0.151** measured last round on Mon–Sun. Neither grid is aligned with the whole window set this round (+1 is an 8-day Sun–Sun window; +2…+4 are Mon–Sun), so I take the two roughly equally: mean r₁ ≈ −0.20, between last round's −0.151 (which supported ρ = 0.78) and the −0.255 of two rounds ago (which supported ρ = 0.75). Hence **ρ = 0.76**.

A variance decomposition with σ_noise = 0.1214, σ_level = 0.063, σ_trend = 0.030 and window mid-points at 0.571 / 1.643 / 2.643 / 3.643 weeks gives shared covariance σ_level² + σ_trend² m_h m_h′: for (+1, +2) 0.003969 + 0.0009 × 0.938 = 0.004813 against √(0.02110529 × 0.02113646) = 0.021121 → **ρ₁₂ ≈ 0.228**; for (+3, +4) 0.003969 + 0.0009 × 9.628 = 0.012634 against √(0.02499386 × 0.03065126) = 0.027679 → **ρ₃₄ ≈ 0.456**. As in prior rounds I do **not** go to the decomposition's values, for the same two stated reasons: the decomposition treats the whole measured weekly innovation as transient (part of each shock is a persistent level shift — the October step up, the November step down and this month's death step up all demonstrate that), and the published σ carries a 15% cushion above the decomposition (§7.2) which is level/trend-like in character and therefore shared. **ρ = 0.76 remains the most contestable technical choice after the median trend**; relative to ρ = 0.70 it widens the +4 cumulative 90% interval by about 4%.

**Quantiles do not add.** At +1 the cumulative quantile is exactly anchor + the matching `new` quantile (one increment, monotone mapping). At +2…+4 I take the running sum of each quantile's deviation from the median and shrink it, because a sum of imperfectly-correlated deviations has smaller spread than the arithmetic sum of individual spreads. Per-window one-sd spreads are **not** equal this round (the +1 window is 8 days with a larger median), so I computed the shrink factors from the actual spreads rather than the uniform formula: with s = (75.71, 66.08, 72.20, 79.97) for cases,

- h = 2: Σs = 141.79; Σs² = 10098.6; 2ρ·s₁s₂ = 1.52 × 5002.9 = 7604.4; sd = √17703.0 = 133.05 → shrink **0.9384**
- h = 3: Σs = 213.99; Σs² = 15311.4; 1.52 × (5002.9 + 5466.3 + 4771.0) = 23165.1; sd = √38476.5 = 196.16 → shrink **0.9167**
- h = 4: Σs = 293.96; Σs² = 21706.6; 1.52 × 32352.7 = 49176.1; sd = √70882.7 = 266.24 → shrink **0.9057**

(The uniform-ρ formula √(h + h(h−1)ρ)/h gives 0.9381, 0.9165, 0.9055 — agreement to 3 parts in 10,000, so the same three factors are used for deaths, whose relative spread profile is nearly identical.) Shrink at h = 1 is **1.0000** by construction.

Worked example (cases, lo90): per-window deviations from the published medians are 411 − 516 = −105, 358 − 450 = −92, 350 − 449 = −99, 340 − 449 = −109; running sums −105, −197, −296, −405; shrunk by 1.0000 / 0.9384 / 0.9167 / 0.9057 → −105, −184.87 → −185, −271.34 → −271, −366.81 → −367; added to the median cumulatives 13274, 13724, 14173, 14622 → **13169, 13539, 13902, 14255**. Every cumulative cell in the CSV is built this way (the +1 cumulative, with shrink 1.0000, is identically anchor + the +1 `new` quantile).

### 7.2 Width calibration

Each `new` increment is distributed about its median as median × exp(±φ(|z|) · σ · |z|), with σ = σ_L below the median and σ_R above. Percentile-to-z: 5th −1.6449, 10th −1.2816, 15th −1.0364, 20th −0.8416, 25th −0.6745, 30th −0.5244, 35th −0.3853, 40th −0.2533, 45th −0.1257, mirrored above.

**The shoulder-fattening factor φ** (retained unchanged) runs 1.20 at the 45th/55th, 1.19 at 40/60, 1.17 at 35/65, 1.15 at 30/70, 1.13 at 25/75, 1.10 at 20/80, 1.07 at 15/85, 1.04 at 10/90, **1.00 at 5/95**. The effective exponents w = φ·|z| are **0.150840, 0.301427, 0.450801, 0.603060, 0.762185, 0.925760, 1.108948, 1.332864, 1.644900** for the 10%, 20%, …, 90% central intervals.

**Window mid-points** (weeks from the anchor): +1 covers days 0–8, mid-point day 4 → **0.571** weeks; +2 days 8–15, mid-point 11.5 → **1.643**; +3 days 15–22, mid-point 18.5 → **2.643**; +4 days 22–29, mid-point 25.5 → **3.643**.

**Base σ for cases.** Two independent derivations, then a 2:1 blend.
- *Variance decomposition.* Window-specific noise **0.1214** (grid-weighted, §5.2). λ₀ level uncertainty **0.063** — set at the measured weekday-balanced spread, which doubled this round. Trend uncertainty **0.030/week** — above the regression slope SE (0.0142) and well above the 0.0081 spread of the six structural estimates, deliberately kept there because the newest matched window (0.8853) sits ~14 cluster-sd away and the 2-week blocks (1.0198) ~3.4 sd the other way; the cluster is too tight to be believed. × weeks to window mid-point = 0.01713, 0.04929, 0.07929, 0.10929. Root-sum-square (nominal 7-day) → **0.13784, 0.14538, 0.15810, 0.17508**.
- *Regression prediction sd*, s × √(1 + 1/n + k²/Σ(t−t̄)²) with s = 0.0596, n = 6, Σ(t−t̄)² = 17.5 and k = weeks from the regression centre (index 2.5) to each window mid-point (anchor at index 5.5) = 3.571, 4.643, 5.643, 6.643: √-factors 1.376720, 1.548714, 1.728088, 1.920507 → **0.08205, 0.09230, 0.10299, 0.11446**.
- *Window-length adjustment.* The +1 window is **8 days**, so its nominal-7-day σ from both derivations is inflated by √(8/7) = **1.069045**: decomposition 0.13784 → **0.14736**; regression 0.08205 → **0.08772**.

2:1 blend (decomposition weighted double, because the innovation sd rests on 13–14 points per grid while the regression residual sd rests on six): **0.12748, 0.12769, 0.13973, 0.15487**. I publish **cases base σ = 0.1466 / 0.1468 / 0.1607 / 0.1781**, i.e. **15% above the blend** (0.12748 × 1.15 = 0.14660; 0.12769 × 1.15 = 0.14684; 0.13973 × 1.15 = 0.16069; 0.15487 × 1.15 = 0.17810). Against last round that is a **widening of 11.9% / 6.4% / 7.1% / 7.9%**.

The 15% cushion is **retained unchanged** from last round — I did not use it as a free parameter. The widening is entirely driven by measured inputs that got worse: the level spread rose 0.0458 → 0.0628 and the regression residual sd rose 0.0484 → 0.0596, both because the newest week broke the monotone pattern of the window readings. Working the other way, and keeping the widening to ~6–12% rather than more: the innovation sd fell 0.1288 → 0.1214, the structural cluster tightened to sd 0.0081, the isolation anomaly has fully unwound without incident, the anchor is curated for a fourth round, and the shoulder diagnostic still shows no 90%-band breach in nineteen rounds. Note that +1 and +2 end up with almost identical *relative* widths: the 8-day inflation at +1 (×1.069) almost exactly cancels its shorter distance from the anchor.

**Base σ for deaths.** Same two derivations with the death numbers.
- *Decomposition:* window noise **0.1375** (grid-weighted, §6); level uncertainty **0.090** (the measured spread, doubled from 0.045 — the death level genuinely got much less well identified); trend **0.035/week** (above the regression SE 0.0188 and the 0.0138 structural spread) × 0.571/1.643/2.643/3.643 = 0.019985, 0.057505, 0.092505, 0.127505 → nominal **0.16555, 0.17411, 0.18858, 0.20800**; +1 inflated by √(8/7) → **0.17698**.
- *Regression prediction sd* with s_D = 0.0787 and the same √-factors → **0.10835, 0.12188, 0.13600, 0.15114**; +1 inflated → **0.11583**.
- 2:1 blend → **0.15659, 0.15670, 0.17106, 0.18905**. With the same 15% cushion: **0.1801 / 0.1802 / 0.1967 / 0.2174**. Check against the standing floor of 1.10 × the published case σ (0.16126, 0.16148, 0.17677, 0.19591): the cushioned values exceed it at every horizon, so **the floor does not bind this round** — the death/case σ ratio comes out at 1.23 naturally, above the measured innovation ratio of 1.133, because the death level spread (0.090) is 1.43× the case one and the death regression residual sd (0.0787) is 1.32× the case one.

Against last round (0.156/0.169/0.187/0.209) the death widths move **+15.4% / +6.6% / +5.2% / +4.0%** — a real widening at the short end, which is the correct answer when the death level spread doubled and the newest week missed last round's band centre by 12%.

Right skew is applied as σ_L = 0.945 × base, σ_R = 1.058 × base (σ_R/σ_L = 1.12), unchanged:

| horizon | cases σ_L | cases σ_R | deaths σ_L | deaths σ_R |
|---|---|---|---|---|
| +1 | 0.138537 | 0.155103 | 0.170195 | 0.190546 |
| +2 | 0.138726 | 0.155314 | 0.170289 | 0.190652 |
| +3 | 0.151862 | 0.170021 | 0.185882 | 0.208109 |
| +4 | 0.168305 | 0.188430 | 0.205443 | 0.230009 |

Why these, and why they grow:

1. **The trend direction is genuinely two-sided, and the two metrics disagree.** Both 6-week regression CIs straddle 1.0 (cases [0.9499, 1.0281], deaths [0.9651, 1.0713]). For cases the estimates split by window length: short windows at or above 1.0 (1.0198, 1.0003, 1.0019), medium-to-long below (0.9812, 0.9863, 0.9882, 0.9929), and the newest matched window far below (0.8853). For deaths **every** structural estimate is above 1.0 (1.0034 … 1.0381) with the newest window at 1.1220. The honest state of knowledge is "a flat case plateau alongside a death series that has stepped up", and the widths encode that neither reading may hold.
2. **Both tails are open, with the right tail slightly fatter.** *Upside:* the death step-up is corroborated by five of five structural estimates and by the resolution-throughput mechanism (§5.4); the 2-week case blocks are up 2%; the investigation pool, 126 days stale at the cutoff (13,393 cases, last reported 2026-08-04), with the 2026-07-22 dump (+369 cases / +236 deaths) remains the only precedent for a batch release; INSP demonstrably republishes reports (five times, though not for eight weeks). *Downside:* the newest case week is −11.5%; r₁ = −0.256 for cases; the 13-step and 6-week case fits are both ~0.985/week; the isolation pool is drifting down; the unresolved pool shrinking could equally mean the backlog is being cleared and the elevated death rate will fall back. The modest σ_R/σ_L = 1.12 reflects that the batch-confirmation mechanism has no symmetric counterpart, not a directional view.
3. **Growth with horizon is driven by the trend term**, the only component scaling with distance from the anchor — plus, at +1 only, the 8-day window length. The 90% width of case `new` runs 256 → 223 → 244 → 272 in absolute counts (non-monotone at +1 purely because the +1 median is 8/7 as large) and **0.496 → 0.496 → 0.543 → 0.606** as a fraction of the median — non-decreasing on the relative measure, which is the right invariant when window lengths differ.

Worked example (+1 cases, median 516.42, σ_L = 0.138537, σ_R = 0.155103): lo90 = 516.42 × e^(−1.644900 × 0.138537) = 516.42 × e^(−0.2278683) = 516.42 × 0.7962291 = 411.19 → **411**; lo50 = 516.42 × e^(−0.762185 × 0.138537) = 516.42 × e^(−0.1055914) = 516.42 × 0.8997923 = 464.67 → **465**; hi50 = 516.42 × e^(+0.762185 × 0.155103) = 516.42 × e^(0.1182168) = 516.42 × 1.1254881 = 581.21 → **581**; hi90 = 516.42 × e^(1.644900 × 0.155103) = 516.42 × e^(0.2551265) = 516.42 × 1.2906252 = 666.52 → **667**. Every other `new` cell in the CSV is the same operation with that horizon's own median and sds.

### 7.3 Reading the bounds

- **+1 cases lo90 = 411 over 8 days = 51.4/day = 360/week-equivalent**, 0.82 of the last observed week: below every weekly total since the 395 dip week of late September. The "the −11.5% week was the signal and the plateau is breaking downward" corner.
- **+1 cases hi90 = 667 over 8 days = 83.4/day = 583/week-equivalent** — above every weekly total in the file since mid-August. The backlog-release corner, kept live by the stale investigation pool.
- **+4 cases lo90 = 340/week = 48.6/day**, −25% on the anchor rate: a sustained ≈0.93/week decline for four straight weeks — faster than anything measured on any window except the single newest week.
- **+4 cases hi90 = 612/week = 87.4/day**, +35% on the anchor rate: roughly what a continuation of the 2-week-block growth (1.0198/week) from the *2-week* level (468.5/week) would deliver, plus a level surprise.
- **+1 deaths lo90 = 222 over 8 days = 27.8/day = 194/week-equivalent** — below every 7-day death rate observed since early July, i.e. "the step-up was a one-week backlog flush and reporting reverts below its November level". Kept non-trivially above zero by the ~1805 deaths owed by the unresolved pool.
- **+1 deaths hi90 = 402 over 8 days = 50.3/day = 352/week-equivalent**, +27% on the current 39.43/day — above any weekly total in the Sun–Sat table. The "throughput keeps accelerating against a 2830-case backlog" corner, which the death 4-week fit (1.0381/week) and the 6-week CI's upper limb (1.0713) make available.
- **A full continuation of this week's case momentum** (440 × 0.8853 = 389/week → 445 over 8 days) sits between lo60 (454) and lo50 (465) at +1 — around the **22nd percentile**, i.e. about a 1-in-5 chance, which is the right pricing when r₁ = −0.256 says the move is mostly transient.
- **A full continuation of this week's death momentum** (276 × 1.1220 = 310/week → 354 over 8 days) sits between hi60 (351) and hi70 (363) at +1 — the **≈81st percentile**.
- **CFR coherence at +4:** hi90 deaths 7784 / hi90 cases 15156 = 0.5136; median 7398/14622 = 0.5060; lo90 7148/14255 = 0.5014. All near the ~0.57 incremental ratio applied to a lower cumulative base, and far below the 0.63780 resolved ceiling. Upper-tail capacity: the +4 hi90 death increment is 7784 − 6332 = **1452**, against ~1805 owed by the unresolved pool alone — feasible.

### 7.4 Published widths (for audit)

- cases new — 90%: 256, 223, 244, 272 · 50%: 116, 102, 111, 123
- cases cumulative — 90%: 256, 450, 662, 901 · 50%: 116, 204, 302, 409
- deaths new — 90%: 180, 158, 172, 192 · 50%: 82, 71, 79, 87
- deaths cumulative — 90%: 180, 317, 467, 636 · 50%: 82, 144, 213, 289

Cumulative widths are strictly increasing with horizon for both metrics. `new` widths dip from +1 to +2 in absolute terms and are flat there in relative terms, because the +1 window is 8 days rather than 7; from +2 onward they increase strictly on both measures (cases 0.496, 0.543, 0.606; deaths 0.612, 0.669, 0.747).

Comparison with last round, like for like at +4: the cases `new` 90% width moves 261 → **272** absolute and, as a fraction of the median, **0.558 → 0.606**. Deaths: 171 → **192** absolute, **0.698 → 0.747** relative. The cumulative +4 90% widths move 842 → **901** (cases) and 548 → **636** (deaths).

---

## 8. Key assumptions and limitations

1. **The central case path is near-flat: weekly ratios 0.996 / 0.997 / 0.999 / 1.000, geometric mean 0.9980/week** — statistically the same as last round's 0.9977 despite the −11.5% endpoint week. The evidence: Sun–Sat weekly case totals 563, 596, 472, 395, 477, 434, 477, 509, 503, 453, 456, 445, 497, **440**; a 13-step endpoint trend of 0.9812/week; a 6-week log-linear fit of **0.9882** with 95% CI [0.9499, 1.0281]; a 4-week fit of 1.0003 and a 3-week fit of 0.9944; 2-/3-/4-week blocks of 1.0198 / 0.9929 / 0.9863; a smoothed matched-weekday move of **1.0019**; a six-estimate structural mean of **0.99181**; and a newest matched-window ratio of **0.8853**. The published path sits exactly three-quarters of the way from the structural mean to flat, per the standing rule, with no extra shading in either direction because the case scoring in §3 is centred.
2. **λ₀ = 64.7 cases/day and λ_D = 38.2 deaths/day at 2026-12-05**, each 0.5 × (7-day) + 0.3 × (14-day) + 0.2 × (21-day) rate, all windows ending at the anchor: cases 0.5 × 62.8571 + 0.3 × 66.9286 + 0.2 × 65.8095 = 64.66903; deaths 0.5 × 39.4286 + 0.3 × 37.2857 + 0.2 × 36.3810 = 38.17621. Both taken as-is. Internal check: λ_D/λ₀ = 0.5905, inside the 0.5490–0.6273 band of same-window aggregates but near its top, which is why the Method-A ratio is set lower at 0.570.
3. **The weekly grid is re-cut Mon–Sun → Sun–Sat** because the anchor weekday moved Sunday → Saturday. The measurement grid is now **one day offset** from the +2/+3/+4 forecast windows (Mon–Sun) and two days from the 8-day +1 window. This is handled in exactly one place — the innovation sd, where I use a **2:1 variance-average of the fresh Sun–Sat measurement (0.1229) and last round's Mon–Sun measurement (0.1184), giving 0.1214** (deaths: 0.1369 and 0.1388 → 0.1375). Every other alignment-sensitive statistic is recomputed from the CSV on the Sun–Sat grid, which is the only grid whose windows end at the anchor and are weekday-balanced.
4. **Scoring and what changed — provisional only.** **No target matured**: every open horizon is a Sunday and the series stops Saturday 2026-12-05. Three windows ending 2026-12-06 are 6/7 observed and were scored with a **weekday-corrected** pro-rata (Sunday share 0.1343 for cases, 0.1016 for deaths, from five observed Sundays): 12-01 +1 at **39.9** (cases) / **72.7** (deaths); 11-24 +2 at **57.8** / **82.4**; 11-17 +3 at **52.0** / **79.0**. Cases average 49.9 (centred); deaths average 78.0 (systematically under-forecast). **What changed:** λ₀ −4.0%; λ_D +8.2%; the case ratio path essentially unchanged (0.9977 → 0.9980); the **death** ratio path 0.9993 → **1.0040**; the same-window death:case ratio raised 0.525 → **0.570**; case widths +6.4 to +11.9%; death widths +4.0 to +15.4%; ρ lowered 0.78 → 0.76. Because the scoring is provisional, I deliberately did **not** move the death median all the way to the newest week — see §6 and point 6 below.
5. **The anti-whipsaw rule is retained and applied symmetrically, which this round means it bites in opposite directions on the two metrics.** Lag-1 autocorrelation of the weekly log-innovations on the Sun–Sat grid is **r₁ ≈ −0.256** for cases and **r₁ ≈ −0.123** for deaths (13 observations each). I therefore do not extrapolate either newest week: the +1 case median (451.9/week-equivalent) sits **2.7% above** the observed 440 and 3.5% below the 2-week mean; the +1 death median (257.3/week-equivalent) sits **6.8% below** the observed 276 and 2.6% below the smoothed 264.1. The measured asymmetry in r₁ is what justifies shrinking the death rise less than I would shrink a case rise of the same size. The rule rests on 13 points per metric and could itself be noise; it is used only to shrink, never to impose oscillation.
6. **The most contestable judgement in this round is treating the +12% death week as a persistent level step while treating the −11.5% case week as largely transient.** The asymmetry is not arbitrary — it rests on four measured things: (a) the smoothed matched-weekday traces (deaths 1.1193 up, cases 1.0019 flat); (b) all seven matched-weekday death readings above their prior-week counterparts versus a case series whose rate ladders barely moved; (c) r₁ = −0.123 for deaths versus −0.256 for cases; (d) the resolution-throughput mechanism in §5.4, which supplies a reason for deaths to rise without cases rising. But it could be wrong. If the death step-up is a one-week flush and reverts to ~250/week, the +4 death median is ~3% high (around hi10). If instead it persists at 276/week or keeps rising, the +4 median is ~7–10% low (around lo30–lo40). **I resolve it about two-thirds of the way toward persistence**, and the width is set so both scenarios sit inside the central 60–70% band. The secondary contestable call is the **0.570 same-window ratio**, which is above every aggregate except the newest week.
7. **The case level is less well identified than a week ago, and so is the death level — much more so.** Case window readings: 62.86 (7d), 66.93 (14d), 65.81 (21d), 65.64 (28d) — a 6.5% spread, against 4.7% last round, and no longer monotone. Death readings: 39.43, 37.29, 36.38, 36.04 — a 9.4% spread against 4.6%, and monotone decreasing with window length (the signature of a level that has stepped *up*). Both spreads are carried straight into the width as σ_level (0.063 and 0.090).
8. **Deaths use a blend of three methods, not a single CFR:** (A) same-window ratio 0.570 → 0.558 on the case medians → 1052.2; (B) direct death-series extrapolation at 1.007/1.005/1.003/1.001 from 38.2/day → 1120.2; (C) the 1-week-lagged ratio 0.531 on the case series shifted back one window → 985.1. Weighted 1/1/0.5 → **294 / 258 / 257 / 257**. The three-method bracket (985–1120 over 29 days, a 13.7% span) is **the widest of any round**, which is itself a statement that the two series are currently telling different stories; the blend is correspondingly less certain and the widths reflect it.
9. **Weekly deaths are not capped by weekly new cases:** **2830 confirmed cases were unresolved at 12-05**, owing **≈ 1805 further deaths** at the observed 0.63780 resolved-outcome ratio — well above the 1066 the whole 29-day median path requires, and above even the +4 hi90 increment of 1452. Conversely this is the ceiling argument: reported weekly deaths cannot run far above the resolved-outcome CFR times reported weekly resolutions for long, which is why the death ratio path rises only to ~0.573 and not toward 0.64.
10. **No backlog dump explains anything in the window.** The largest single day in the anchor week is **+90 cases (12-05)** and **+49 deaths (12-03)**, both unremarkable against the +109 of 11-17 and far from the 2026-07-22 dump (+369 cases / +236 deaths), which remains the only such episode in the file. The death rise is spread evenly across six consecutive days (40, 40, 47, 49, 31, 43), not concentrated — which is why I read it as a throughput change rather than a one-day release.
11. **Data-quality status, re-read this round rather than carried forward.** (a) The **anchor day 12-05 is curated-corroborated** (GitHub `latest_date 2026-12-05`, values 12758 / 6332 / 3596 / 1019 matching the combined CSV exactly); the `insp_fallback` entry for 12-05 (SitRep N°205) has an **empty `values` object** and contributed nothing. (b) **Days 11-30 … 12-04 have no fallback, gap-fallback or conflict entry at all.** (c) The **2026-11-02 gap persists** but falls only in the interior of the windows used, never at an endpoint, so every total is an exact cumulative difference. (d) The **blank confirmed columns at 10-07 and 10-08** sit strictly inside the week 10-04 → 10-10, whose endpoints are observed, so that total (434) is exact. (e) **No new parser conflicts after 11-06**; `outdated_INSP_reports.csv` unchanged for an eighth week. (f) The **reporting lag at the anchor is 3 days** (up from 2), which is one reason the level uncertainty is set at the full measured spread rather than below it.
12. **The isolation-occupancy episode is closed.** `national_suspected_cases_in_isolation` has settled at a Sun–Sat mean of **1148.4**, below the **1312.9** of the previous week and far below the **1887.4** of the surge week, with no confirmation spike or collapse attached to either move. It is recorded as a resolved reporting artefact and carries **no width or median adjustment** this round, in either direction.
13. **Intervention effects can be neither credited nor excluded from this repository.** There is no vaccination-coverage series, no deployment record of any medical countermeasure, no response-capacity indicator and no narrative source. The forecast encodes the observed trajectory empirically and attributes it to nothing. In particular **I do not claim that the flat case plateau, or the death step-up, reflects any intervention taking or losing effect**, nor that it does not. Where the data were too thin for a defensible statement I have said so rather than filled the gap: (a) the cause of the plateau or of the case/death divergence; (b) whether the rise in resolved outcomes reflects a real change in care-seeking, a reporting catch-up, or a redefinition — I can see the arithmetic but cannot distinguish the causes from this repository; (c) anything about suspected cases or the investigation pool after 2026-08-04 (123 days stale at the anchor, 126 at the cutoff); (d) what the series did on 12-06 and 12-07, which fall inside the +1 window, have already happened, and are not in the repository at the cutoff — this is the single largest piece of knowable-but-unknown information in the round and is one reason the +1 width is not cut despite the window being only 8 days away.
14. **Dependence between horizons is assumed high and lowered slightly this round (ρ ≈ 0.76, from 0.78).** Cumulative quantiles are built as anchor + shrunk running sums of the per-window deviations (§7.1), which is why the +4 cumulative 90% interval for cases (901 wide) is narrower than the arithmetic sum of the four `new` 90% intervals (995) but far wider than a single window's. The decrease rests on the measured r₁ being −0.256 on the anchor-aligned Sun–Sat grid against −0.151 on last round's Mon–Sun grid; averaging the two gives ≈ −0.20 and hence a value between the 0.75 and 0.78 used in the two preceding rounds. The variance decomposition still implies ρ ≈ 0.23–0.46, and I did not go there for the two reasons stated in §7.1.
15. **The +1 window is 8 days (2026-12-06 … 2026-12-13)**, because the anchor is a Saturday and the horizons are Sundays; +2/+3/+4 are clean 7-day Mon–Sun weeks. The extra day is handled in three places and nowhere else: the integration uses length 8 for the first segment (§5.3); the +1 base σ is inflated by √(8/7) = 1.069045 (§7.2); and Method C uses the **8-day** pre-window case count (504) for the +1 lagged estimate (§6). This is why the +1 `new` median (516) exceeds the +2 median (450) by more than the trend alone would give, and why +1 and +2 have nearly identical *relative* widths.
16. **This forecasts reported *counts* only** — not curve-shape change, not spillover to other countries, not under-ascertainment. Reported confirmed cases are a lower bound on true infections, and nothing here should be read as an estimate of incidence, of true case fatality, or as a statement that the outbreak has peaked, plateaued or resumed growth in transmission terms. In particular the rise in reported deaths is read as a **reporting-throughput** phenomenon and must not be read as a worsening of clinical outcomes.

---

## 9. Self-check

- Ordering `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` holds in all 16 rows; all values are non-negative integers. ✔
- `new` covers the **8-day** bridging interval at +1 (2026-12-06 … 2026-12-13, `days_from_anchor` = 8) and clean **7-day** weeks at +2/+3/+4 (12-14…12-20, 12-21…12-27, 12-28…2027-01-03); `days_from_anchor` = 8 / 15 / 22 / 29 by day-of-year subtraction from doy 339 (and +29 for the year boundary: 26 days to 12-31 plus 3). ✔
- **+1 cumulative = anchor + +1 new at every one of the 19 quantiles.** Cases: 12758 + (411, 429, 443, 454, 465, 475, 485, 495, 506, 516, 529, 541, 554, 567, 581, 596, 613, 635, 667) = (13169, 13187, 13201, 13212, 13223, 13233, 13243, 13253, 13264, 13274, 13287, 13299, 13312, 13325, 13339, 13354, 13371, 13393, 13425) ✔. Deaths: 6332 + (222, 234, 243, 251, 258, 265, 272, 279, 287, 294, 303, 311, 320, 330, 340, 351, 363, 379, 402) = (6554, 6566, 6575, 6583, 6590, 6597, 6604, 6611, 6619, 6626, 6635, 6643, 6652, 6662, 6672, 6683, 6695, 6711, 6734) ✔
- Cumulative quantiles ≥ anchor everywhere: the minimum case cumulative is 13169 > 12758; the minimum death cumulative is 6554 > 6332. ✔
- Cumulative quantiles non-decreasing across horizons at every one of the 19 levels — verified column by column, e.g. cases lo90 13169 → 13539 → 13902 → 14255; cases median 13274 → 13724 → 14173 → 14622; cases hi90 13425 → 13989 → 14564 → 15156; deaths lo90 6554 → 6757 → 6956 → 7148; deaths median 6626 → 6884 → 7141 → 7398; deaths hi90 6734 → 7074 → 7423 → 7784. ✔
- Cumulative medians = anchor + running sum of `new` medians: cases 12758 + 516 + 450 + 449 + 449 = **14622** ✔; deaths 6332 + 294 + 258 + 257 + 257 = **7398** ✔
- 16 data rows (1 country × 2 metrics × 2 types × 4 horizons) + header; header matches the specified 19-quantile schema exactly. ✔
- Horizon dates are the four Sundays 2026-12-13 / 12-20 / 12-27 / 2027-01-03, all strictly after forecast_date 2026-12-08, weekday verified by day-of-year arithmetic anchored on doy 209 = Tuesday. ✔
- Every current-outbreak figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, or the prior forecast files `forecasts/numbers/2026-12-01.csv`, `2026-11-24.csv`, `2026-11-17.csv` and `reasoning/2026-12-01_numbers-forecast.md`. No figure comes from memory, analogy or any out-of-repo source. ✔
- No operational biological, laboratory, diagnostic, clinical-protocol or experimental-design content was retrieved, restated or inferred; none exists in the sources read, and none was supplied from background knowledge. ✔
- All arithmetic above was done by hand; no script was written or executed. ✔
