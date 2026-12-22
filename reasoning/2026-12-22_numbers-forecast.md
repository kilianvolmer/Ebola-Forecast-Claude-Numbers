# Numbers forecast — 2026 Bundibugyo Ebola outbreak, DR Congo (reported confirmed counts)

**forecast_date:** 2026-12-22 (Tuesday; from the pipeline runtime contract)
**Information cutoff / shared issue time:** 2026-12-22T05:59Z
**Output CSV:** `forecasts/numbers/2026-12-22.csv` (16 data rows + header, DRC only, 19-quantile schema). No prior `2026-12-22*.csv` existed in `forecasts/numbers/`, so no `_v2` suffix.
**Priors (in-repo; no `prior_forecasts/` mount this run):** `forecasts/numbers/2026-12-15.csv`, `2026-12-08.csv`, `2026-12-01.csv`, `2026-11-24.csv`, `2026-11-17.csv` and `reasoning/2026-12-15_numbers-forecast.md`.

**Headline: one week of system-wide reporting slowdown, and the first rebound day already visible.** The confirmed series now runs to **2026-12-18 (Friday)**; the 2026-12-19 row exists but carries **no confirmed case or death value**, so the anchor is **13566 confirmed cases / 6800 confirmed deaths at 2026-12-18**. The newest anchor-aligned week (Sat–Fri, 12-12 → 12-18) reads **408 cases / 225 deaths**, against the previous week's **490 / 286**. Recoveries fell in the same week (150 → 100) while the suspected-in-isolation pool *rose* (weekly mean 1041.9 → 1105.3). All three outcome counters slowing together, with the holding pool rising, is the signature of a **reporting/confirmation-throughput dip**, not of four independent epidemiological declines. The repository's own metadata supplies the first day of the next window: SitRep N°219 (12-19) reports **+71 cases and +43 deaths**, both above the newest week's daily means — i.e. an immediate partial rebound.

**The frame changed shape this round.** The anchor is a **Friday**, not a Saturday, so (a) the measurement grid is re-cut to **Sat–Fri**, (b) the +1 bridging interval is **9 days** (2026-12-19 … 2026-12-27), the longest in this file, and (c) **Christmas falls inside +1** and New Year inside +2, rather than +2/+3 as last round.

**The changes this round:** λ₀ 64.6 → **60.9** cases/day (−5.7%); λ_D 38.1 → **34.4** deaths/day (−9.7%); the case weekly-ratio path moves from a 0.99975 geometric mean to **0.99325**; the death ratio path from 1.0080 to **1.0000** (the death structural trend collapsed from 1.02444 to 1.00098); the same-window death:case ratio from 0.590→0.578 to **0.572→0.578**; the width **cushions are removed** (cases 1.15 → 1.00, deaths 1.22 → 1.00) on the twenty-two-round no-breach record, which still leaves case widths **+16 to +25%** and death widths **+8 to +18%** wider than last round because every measured dispersion input roughly doubled; ρ falls **0.75 → 0.72**; the holiday variance term is re-timed to **+1/+2/+3** and shrunk at +4.

---

## 0. Data-quality status (re-read this round, not carried forward)

- **The confirmed series ends 2026-12-18.** `DRC_numerical_data_daily.csv` line 211 is `DRC,2026-12-18,13566,6800,3815,,,1036,`; line 212 is `DRC,2026-12-19,,,3849,,,909,` — recovered and isolation present, **both confirmed columns blank**. Verified directly, as instructed.
- **The anchor is curated-corroborated.** `DRC_numerical_data_daily_metadata.json` shows the live GitHub series at `latest_date: 2026-12-18` with `latest_value` **13566** (confirmed cases), **6800** (confirmed deaths), **3815** (recovered), **1036** (suspected in isolation) — all four identical to CSV line 211.
- **Why 12-19 is blank, and what it nevertheless tells us.** The `insp_fallback` block for 2026-12-19 (SitRep **N°219**) carries `values` = cases **"71"**, deaths **"43"**, recovered **"3849"**, isolation **"909"**. 71 and 43 cannot be cumulative confirmed counts (the series stands at 13566/6800), so the pipeline rejected them and kept the columns blank, while accepting recovered and isolation. The same parser behaviour is documented all week in `github_parser_conflicts`: for **12-13 … 12-18** the `parser_value` for each confirmed column equals that day's **daily increment** of the curated cumulative series — cases 67, 68, 46, 53, 48, 73 against curated increments 68, 68, 46, 53, 48, 73; deaths 36, 43, 32, 31, 26, 33 against curated 37, 43, 32, 31, 26, 33. Five of six days match **to the unit** in both metrics; only **12-13 is off by one in each** (parser 67/36 vs curated 68/37). So the parser is reading the sitreps' "new today" cell, and the natural reading of the 12-19 fallback is **+71 confirmed cases and +43 confirmed deaths on 2026-12-19**.
- **How I use it.** The reference series is `DRC_numerical_data_daily.csv`; it reports nothing confirmed for 12-19, so **the anchor stays at 12-18 and no forecast quantity is computed from 71/43 as data**. I use the pair only as a **corroborating indicator** (§5.1, §6, §7.2) and I flag the one-unit 12-13 discrepancy as the only disagreement anywhere in this round between the curated series and any other in-repo source. Nothing in the CSV changes if the 12-19 pair is discarded entirely; it would only widen my level uncertainty.
- **The 2026-11-02 gap persists** (the series jumps 11-01 → 11-03). It falls strictly inside the Sat–Fri week 10-31 → 11-06, whose endpoints (10-30, 11-06) are observed, so every cumulative difference used below is exact; nothing is interpolated.
- **The blank confirmed columns at 10-07 and 10-08** sit strictly inside the Sat–Fri week 10-03 → 10-09 (endpoints 10-02 and 10-09 observed), so that total is exact.
- **`outdated_INSP_reports.csv` unchanged for a tenth week** — 5 rows, latest `moved_at` 2026-10-05. No number taken from it.
- **Reporting lag at the anchor is 4 days** (12-18 data, 2026-12-22T05:59Z cutoff) — one day longer than last round, itself consistent with a pre-holiday reporting slowdown.
- **Suspected-case columns remain dead:** `national_cumulative_suspected_cases` last at 2026-08-04 (270), `national_cumulative_suspected_deaths` 2026-07-11 (91), `national_suspected_cases_under_investigation` 2026-08-04 (13393) — **140 days stale** at the cutoff. Nothing here uses them except as a stated upper-tail hazard.

---

## 1. Sources actually read (this run)

| File | What I used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative **confirmed** cases & deaths, daily, through **2026-12-18** (line 211); the blank 12-19 row (line 212); also `national_cumulative_recovered_cases` and `national_suspected_cases_in_isolation`. Rows read: header, lines 104–134 and 134–212 |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance and anchor corroboration (`latest_date 2026-12-18`, values 13566 / 6800 / 3815 / 1036); the `insp_fallback` block for 2026-12-19 (SitRep N°219); the six `github_parser_conflicts` entries for 12-13 … 12-18; the stale suspected-case columns |
| `data/processed/outdated_INSP_reports.csv` | Provenance only — 5 rows, latest `moved_at` 2026-10-05. No number taken from it |
| `forecasts/numbers/2026-12-15.csv` + `reasoning/2026-12-15_numbers-forecast.md` | Prior forecast + full method. Its +1 target (2026-12-20) is **not yet observed**; scored provisionally in §3.2 |
| `forecasts/numbers/2026-12-08.csv` | +1 target 2026-12-13 — **fully matured**, scored in §3.1 |
| `forecasts/numbers/2026-12-01.csv` | +2 target 2026-12-13 — fully matured |
| `forecasts/numbers/2026-11-24.csv` | +3 target 2026-12-13 — fully matured |
| `forecasts/numbers/2026-11-17.csv` | +4 target 2026-12-13 — fully matured |

I did **not** read any file dated 2026-12-22 other than the two I wrote (per the runtime contract, the other 2026-12-22 outputs are independent targets by other agents). I did **not** take any figure from `data/processed/README_bdbv2026_mobility_data.md` (established in prior rounds to contain no case, death or intervention figures; its coverage ends 2025-12-22, before this outbreak) or from the Uganda files (DRC-only task).

There are still **no qualitative/narrative sources in this repository** — no WHO bulletins, no situation-report text, no vaccination-coverage or response-capacity series. Every current-outbreak number below is arithmetic on `DRC_numerical_data_daily.csv` (plus the metadata corroborations named above).

**Basis:** reported **confirmed** cases and **confirmed** deaths (`national_cumulative_confirmed_cases` / `national_cumulative_confirmed_deaths`). Suspected cases and suspected deaths are **not** included in any forecast figure.

**Safety boundary.** Nothing in this round required, retrieved or restated any laboratory, diagnostic, sample-handling, clinical-treatment, dosing or experimental-design material; the repository contains none and I supplied none from memory or analogy. This is a population-level count forecast only.

---

## 2. Frame

**Country.** DRC only (`country = DRC`).

**Weekday verification.** 2026 is not a leap year; cumulative day-of-year offsets Jan 31, Feb 59, Mar 90, Apr 120, May 151, Jun 181, Jul 212, Aug 243, Sep 273, Oct 304, Nov 334, so Dec *d* → doy 334 + *d*. The independent fix carried in the Uganda metadata string "Tuesday, 28 July 2026" gives **doy 209 = Tuesday**. By doy subtraction mod 7:

- 2026-12-18 → doy 352; 352 − 209 = 143; 143 mod 7 = 3 → Tue + 3 = **Friday** (anchor)
- 2026-12-22 → doy 356; 147 mod 7 = 0 → **Tuesday** (matches the contract)
- 2026-12-27 → doy 361; 152 mod 7 = 5 → **Sunday**
- 2027-01-03, 01-10, 01-17 → each +7 → **Sundays**

The four Sundays strictly after forecast_date are therefore **2026-12-27, 2027-01-03, 2027-01-10, 2027-01-17**, matching the runtime contract. (2026-12-20 was a Sunday strictly after the anchor but **before** forecast_date, so it is not a horizon; it sits inside the +1 window.)

**Anchor (+0).**

| anchor_date | cum. confirmed cases | cum. confirmed deaths | source |
|---|---|---|---|
| **2026-12-18** (Fri) | **13566** | **6800** | `DRC_numerical_data_daily.csv` line 211; corroborated by metadata GitHub `latest_date 2026-12-18`, `latest_value` 13566 / 6800 |

Both metrics are reported on the same latest date, so one `anchor_date` serves both. 2026-12-18 is the latest date on or before the 2026-12-22T05:59Z cutoff on which **either** confirmed metric is reported (12-19 reports neither).

**`days_from_anchor`** (doy subtraction from 352): 361 − 352 = **9**; 2027-01-03 is 13 days from 12-18 to 12-31 plus 3 = **16**; 01-10 = 13 + 10 = **23**; 01-17 = 13 + 17 = **30**.

So the **+1 `new` figure covers a 9-day bridging interval (2026-12-19 … 2026-12-27)** and +2/+3/+4 are clean 7-day Mon–Sun weeks (12-28 … 01-03, 01-04 … 01-10, 01-11 … 01-17). The 9-day +1 is handled explicitly in the integration (§5.3), in the width (§7.2) and in death Method C (§6).

**The weekly grid is re-cut.** The anchor moved from Saturday to **Friday**, so the anchor-aligned measurement grid is **Sat–Fri** this round (every weekly total is then an exact, weekday-balanced cumulative difference ending at the anchor). The Mon–Sun grid is also measured fresh, because the +2/+3/+4 forecast windows are Mon–Sun.

---

## 3. Scoring the prior forecasts

### 3.1 The 2026-12-13 target — fully matured, four rounds scored

V(12-06) = 12840 / 6384; V(12-13) = 13278 / 6635 → the 7-day window 12-07 → 12-13 delivered **438 confirmed cases** and **251 confirmed deaths**. The 12-08 round's +1 was an 8-day window 12-06 → 12-13: V(12-13) − V(12-05) = 13278 − 12758 = **520 cases**, 6635 − 6332 = **303 deaths**.

| round | hor. | days | metric | published median | observed | percentile |
|---|---|---|---|---|---|---|
| 12-08 | +1 | 8 | cases | 516 | **520** | **51.5** |
| 12-08 | +1 | 8 | deaths | 294 | **303** | **55.0** |
| 12-01 | +2 | 14 | cases | 469 | **438** | **32.8** |
| 12-01 | +2 | 14 | deaths | 246 | **251** | **54.2** |
| 11-24 | +3 | 23 | cases | 432 | **438** | **52.5** |
| 11-24 | +3 | 23 | deaths | 230 | **251** | **65.0** |
| 11-17 | +4 | 29 | cases | 446 | **438** | **46.4** |
| 11-17 | +4 | 29 | deaths | 230 | **251** | **62.2** |

Percentiles by linear interpolation between published `loX`/`hiX` columns (which sit at the 5th, 10th, …, 95th percentiles). Worked examples:
- **12-08 +1 cases.** median 516 (50th), hi10 529 (55th). 520 → 50 + 5 × (520 − 516)/(529 − 516) = 50 + 5 × 4/13 = **51.5**.
- **12-01 +2 cases.** lo40 433 (30th), lo30 442 (35th). 438 → 30 + 5 × (438 − 433)/(442 − 433) = 30 + 5 × 5/9 = **32.8**.
- **11-24 +3 deaths.** hi30 = 251 exactly = **65.0**.
- **11-17 +4 deaths.** hi20 247 (60th), hi30 256 (65th). 251 → 60 + 5 × 4/9 = **62.2**.

**No tail breach** — nothing outside any published 90% band. That is now the **twenty-second consecutive round** with the record intact.

Means: cases **(51.5 + 32.8 + 52.5 + 46.4)/4 = 45.8**; deaths **(55.0 + 54.2 + 65.0 + 62.2)/4 = 59.1**.

### 3.2 Provisional check on the 2026-12-15 round (6 of 8 days curated; 7 of 8 with the parser day)

Last round's +1 window is 2026-12-13 … 12-20 (8 days), published medians **517 cases / 304 deaths**.
- **6 curated days (12-13 … 12-18), plain pro-rata 6/8 = 0.75.** Observed 13566 − 13210 = **356 cases**, 6800 − 6598 = **202 deaths**. Scaled cases: lo50 470 × 0.75 = 352.5 (25th), lo40 479 × 0.75 = 359.25 (30th) → 356 → 25 + 5 × (356 − 352.5)/(359.25 − 352.5) = **27.6**. Scaled deaths: lo60 265 × 0.75 = 198.75 (20th), lo50 272 × 0.75 = 204.0 (25th) → 202 → 20 + 5 × (202 − 198.75)/(204 − 198.75) = **23.1**.
- **7 days including the 12-19 parser pair, pro-rata 7/8 = 0.875.** 356 + 71 = **427 cases**, 202 + 43 = **245 deaths**. Scaled cases: lo30 488 × 0.875 = 427.0 (35th) → **≈35.0**. Scaled deaths: lo40 278 × 0.875 = 243.25 (30th), lo30 285 × 0.875 = 249.4 (35th) → 245 → 30 + 5 × (245 − 243.25)/(249.4 − 243.25) = **31.4**.

As last round, the pro-rata is **plain** (no weekday correction) — §3.2 of the 12-15 file documents why that correction is unsafe in this series, and nothing this round argues for reinstating it.

### 3.3 Diagnosis

**The death location bias is fixed.** Four matured death percentiles average **59.1**, against 89.0 last round. The specific changes made last round — relaxing the death shrink to two-thirds of the way toward flat, cutting Method C's weight to 0.25, raising the same-window ratio to 0.590, raising λ_D to 38.1 — are vindicated. **No further upward correction to deaths is warranted**, and the mechanical death machinery is retained unchanged in structure.

**Cases drifted from "slightly high" to "slightly low-ish", i.e. to centred.** The matured case mean moves 59.9 → **45.8**. Combined, eight matured case percentiles across two rounds average 52.9. The case machinery is also retained in structure.

**Both open-window readings say the published medians are now too high for the *current* level** (cases ≈28–35th, deaths ≈23–31st). That is a **level** message, not a width or trend message, and it is exactly what the raw data say independently (§4): one week in which every counter slowed. The response belongs in λ₀ and λ_D, which the standing blend lowers automatically, and nowhere else.

**Five readings, each acted on:**

1. **The level fell hard and the blend follows it.** λ₀ 64.6 → **60.9**/day (−5.7%); λ_D 38.1 → **34.4**/day (−9.7%). These are the largest one-round level revisions in this file since late August, and they are the direct consequence of a 408-case / 225-death week entering the blend at weight 0.5.
2. **The measured death *trend* collapsed.** The five window-diverse death estimates averaged **1.02444**/week last round and **1.00098** this round; the 6-week regression CI, which last round was the first ever to exclude flat ([1.0111, 1.0667]), now **straddles flat** at [0.9498, 1.0793]. I therefore publish a **flat** death ratio path, and I did *not* re-tighten the shrink (two-thirds is retained) because it now barely matters: two-thirds-to-flat on 1.00098 gives 1.00033/week.
3. **Mean reversion is the dominant noise feature and is measured stronger than ever.** Lag-1 autocorrelation of weekly case log-innovations on the anchor grid is **−0.354** (was −0.277); the Sat–Fri case weeks read 492, 414, 490, **408** — a textbook alternation. The anti-whipsaw rule is therefore retained and applied symmetrically: the low week is **not** extrapolated, which is why the published +1 median (424/week-equivalent) sits 4% *above* the newest observed week rather than below it.
4. **Width cushions removed; widths still rise.** Twenty-two rounds with zero 90%-band breaches across roughly forty quasi-independent target-metric pairs is, at face value, evidence of **over-wide tails** (one would expect ~4 breaches). I therefore cut the case cushion 1.15 → **1.00** and the death cushion 1.22 → **1.00**. Even so the published widths rise **+16…+25%** (cases) and **+8…+18%** (deaths), because the measured inputs genuinely deteriorated: case innovation sd 0.1169 → **0.1394**, case regression residual sd 0.0484 → **0.0886**, case level spread 0.0374 → **0.1002**, death innovation sd 0.1360 → **0.1553**, death regression residual sd 0.0403 → **0.0963**.
5. **The holiday term is re-timed.** Christmas now falls in **+1** (12-19 … 12-27), New Year in **+2**, the catch-up period in **+3**, and **+4** (01-11 … 01-17) is back to routine. h moves from 0/0.045/0.050/0.035 to **0.040/0.050/0.040/0.015**.

**What I changed as a result.** (1) λ₀ 64.6 → **60.9**; (2) λ_D 38.1 → **34.4**; (3) case ratio path 0.999/1.000/1.000/1.000 → **0.991/0.993/0.994/0.995** (geo. mean 0.99975 → **0.99325**); (4) death ratio path 1.011/1.009/1.007/1.005 → **1.000/1.000/1.000/1.000**; (5) same-window death:case ratio 0.590→0.578 becomes **0.572→0.578** (now drifting *up*, toward the longer aggregates, because the newest week's ratio is below them); (6) lagged ratio 0.534 → **0.536**; (7) measurement grid re-cut Sun–Sat → **Sat–Fri**; (8) both width cushions removed; (9) ρ 0.75 → **0.72**; (10) holiday term re-timed; (11) **retained judgements:** the 07-22 dump stays in the anchor and out of every forward rate; all rate statistics are gap-immune cumulative differences; the three-method death blend at weights 1/1/0.25; the 0.945/1.058 right skew; φ unchanged; the death-σ floor at 1.10 × case σ; **no turning point is imposed**.

---

## 4. The data window used

**Daily flow, 12-11 → 12-19** (12-13 … 12-18 each carry a `github_parser_conflicts` entry; 12-19 is the `insp_fallback` row with blank confirmed columns):

| date | wkday | cases | Δ | deaths | Δ | recovered | Δ | isolation |
|---|---|---|---|---|---|---|---|---|
| 12-11 | Fri | 13158 | — | 6575 | — | 3715 | — | 1083 |
| 12-12 | Sat | 13210 | +52 | 6598 | +23 | 3721 | +6 | 1082 |
| 12-13 | Sun | 13278 | +68 | 6635 | +37 | 3729 | +8 | 1102 |
| 12-14 | Mon | 13346 | +68 | 6678 | +43 | 3760 | +31 | 1104 |
| 12-15 | Tue | 13392 | +46 | 6710 | +32 | 3782 | +22 | 1135 |
| 12-16 | Wed | 13445 | +53 | 6741 | +31 | 3790 | +8 | 1135 |
| 12-17 | Thu | 13493 | +48 | 6767 | +26 | 3805 | +15 | 1143 |
| **12-18** | **Fri** | **13566** | **+73** | **6800** | **+33** | **3815** | **+10** | **1036** |
| *12-19* | *Sat* | *(blank)* | *(+71)* | *(blank)* | *(+43)* | 3849 | +34 | 909 |

Increment check (cases, 12-12 … 12-18): 52 + 68 + 68 + 46 + 53 + 48 + 73 = **408** = 13566 − 13158 ✔. Deaths: 23 + 37 + 43 + 32 + 31 + 26 + 33 = **225** = 6800 − 6575 ✔. Recovered: 6 + 8 + 31 + 22 + 8 + 15 + 10 = **100** = 3815 − 3715 ✔. The 12-19 figures in italics are the parser pair of §0 and enter no total.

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
| **12-12 → 12-18** | **408** | **0.833** | **225** | **0.787** | **0.5515** |

Friday endpoint values, all read directly from the CSV: V(09-04) = 6522/3134, V(09-11) = 7113/3437, V(09-18) = 7614/3676, V(09-25) = 7989/3852, V(10-02) = 8442/4080, V(10-09) = 8914/4315, V(10-16) = 9415/4536, V(10-23) = 9876/4803, V(10-30) = 10414/5058, V(11-06) = 10878/5302, V(11-13) = 11316/5532, V(11-20) = 11762/5775, V(11-27) = 12254/6025, V(12-04) = 12668/6289, V(12-11) = 13158/6575, **V(12-18) = 13566/6800**.

**Mon–Sun weekly totals** (Sunday endpoints; used only for the innovation sd, §5.2): cases 586, 572, 475, 383, 487, 463, 486, 508, 472, 458, 442, 454, 480, 474, **438**; deaths 276, 284, 222, 192, 224, 233, 221, 285, 239, 228, 239, 239, 250, 302, **251**. The newest Mon–Sun week is 12-07 → 12-13 = 13278 − 12840 = 438 and 6635 − 6384 = 251.

**Trailing-7-day totals**, V(d) − V(d−7), over the anchor week:

| ending | 12-12 | 12-13 | 12-14 | 12-15 | 12-16 | 12-17 | 12-18 |
|---|---|---|---|---|---|---|---|
| cases | 452 | 438 | 458 | 436 | 408 | 388 | **408** |
| deaths | 266 | 251 | 262 | 265 | 246 | 222 | **225** |

Arithmetic (cases): 13210−12758 = 452; 13278−12840 = 438; 13346−12888 = 458; 13392−12956 = 436; 13445−13037 = 408; 13493−13105 = 388; 13566−13158 = 408. (Deaths): 6598−6332 = 266; 6635−6384 = 251; 6678−6416 = 262; 6710−6445 = 265; 6741−6495 = 246; 6767−6545 = 222; 6800−6575 = 225.

**Matched-weekday comparison (all seven days on each side):**
- Cases: anchor week 452 + 438 + 458 + 436 + 408 + 388 + 408 = **2988**, mean **426.857**. Prior week (ending 12-05 … 12-11) 440 + 474 + 462 + 472 + 487 + 488 + 490 = **3313**, mean **473.286**. Smoothed ratio **0.90190**.
- Deaths: anchor week 266 + 251 + 262 + 265 + 246 + 222 + 225 = **1737**, mean **248.143**. Prior week 276 + 302 + 294 + 283 + 286 + 287 + 286 = **2014**, mean **287.714**. Smoothed ratio **0.86249**.

**Rate ladders ending at the anchor** (exact cumulative differences; only multiples of 7 days are weekday-balanced, so only those are used):

| window | cases | per day | deaths | per day | deaths/cases |
|---|---|---|---|---|---|
| 7 d (12-12 → 12-18) | **408** | **58.286** | **225** | **32.143** | 0.5515 |
| 14 d (12-05 → 12-18) | 898 | 64.143 | 511 | 36.500 | 0.5690 |
| 21 d (11-28 → 12-18) | 1312 | 62.476 | 775 | 36.905 | 0.5907 |
| 28 d (11-21 → 12-18) | 1804 | 64.429 | 1025 | 36.607 | 0.5682 |

Cross-checks: 898 = 490 + 408 ✔; 1312 = 414 + 490 + 408 ✔; 1804 = 492 + 414 + 490 + 408 ✔; deaths 511 = 286 + 225 ✔; 775 = 264 + 286 + 225 ✔; 1025 = 250 + 264 + 286 + 225 ✔.

**My reading of the week.** Four counters moved together: cases −16.7% (490 → 408), deaths −21.3% (286 → 225), recoveries −33.3% (150 → 100), while the suspected-in-isolation weekly mean **rose 6.1%** (1041.9 → 1105.3). An epidemic turning down does not simultaneously reduce recoveries by a third and increase the holding pool; a **confirmation-and-outcome-reporting slowdown** does all four at once. The 12-19 parser pair (+71 cases, +43 deaths, +34 recoveries — each above the preceding week's daily mean of 58.3 / 32.1 / 14.3) is the first day of partial rebound. I therefore treat the 408/225 week as **part level, part artifact**, which is precisely what the 0.5/0.3/0.2 blend encodes, and I do not read a turning point into it.

---

## 5. Cases — level and growth, with arithmetic

### 5.1 Level at the anchor (2026-12-18)

λ₀ by the standing blend, 0.5 × (7-day) + 0.3 × (14-day) + 0.2 × (21-day) rates:

0.5 × 58.28571 + 0.3 × 64.14286 + 0.2 × 62.47619 = 29.142855 + 19.242858 + 12.495238 = **60.880951** → **λ₀ = 60.9 cases/day** (= 426.2/week).

**Independent corroboration, and why I did not override the blend.** λ₀ × 7 = 426.2. The Sun–Sat week 12-13 … 12-19 implied by the 12-19 parser pair is 13637 − 13210 = **427** — a fully weekday-balanced 7-day window, one day fresher than the anchor, landing within **0.2%** of the blend. Two independent routes to "the current level is about 426–427 cases/week" is as good as this series gets. Note what this means: the blend's output sits **4.5% above** the newest Sat–Fri week (408) and **5.2% below** the 28-day mean (451) — it is already a mean-reversion compromise, and the 12-19 evidence says the compromise is about right rather than too timid or too bold.

An alternative level blend weighting the 7/14/21/28-day rates 0.35/0.30/0.15/0.20 gives 0.35 × 58.286 + 0.30 × 64.143 + 0.15 × 62.476 + 0.20 × 64.429 = 20.400 + 19.243 + 9.371 + 12.886 = **61.90**/day (433/week), 1.7% higher. I note it and do not use it: the standing blend is the method of record and the 427 corroboration favours it.

### 5.2 Trend estimates and the noise structure

All blocks are gap-immune cumulative differences ending at the anchor.

- **2-week blocks:** 12-05 → 12-18 = 898; 11-21 → 12-04 = 12668 − 11762 = 906 (= 492 + 414 ✔). Ratio 898/906 = 0.991170; ln = −0.0088690; /2 = −0.0044345 → **0.99558**/week.
- **3-week blocks:** 11-28 → 12-18 = 1312; 11-07 → 11-27 = 12254 − 10878 = 1376 (= 438 + 446 + 492 ✔). Ratio 1312/1376 = 0.953488; ln = −0.0476284; /3 = −0.0158761 → **0.98425**/week.
- **4-week blocks:** 11-21 → 12-18 = 1804; 10-24 → 11-20 = 11762 − 9876 = 1886 (= 538 + 464 + 438 + 446 ✔). Ratio 1804/1886 = 0.956522; ln = −0.0444504; /4 = −0.0111126 → **0.98895**/week.
- **14-step endpoint trend:** (408/591)^(1/14); ln(0.690355) = −0.3705495; /14 = −0.0264678 → **0.97388**/week.
- **6-week log-linear regression** on Sat–Fri totals (438, 446, 492, 414, 490, 408), t = 0…5. ln = 6.0822244, 6.1003154, 6.1984788, 6.0258660, 6.1944054, 6.0112672; Σ = 36.6125572, mean = **6.1020929**; Σ(t−2.5)² = 17.5. Deviations −0.0198685, −0.0017775, +0.0963859, −0.0762269, +0.0923125, −0.0908257 (Σ ≈ 0 ✔). Σ(t−2.5)·dev = 0.0496713 + 0.0026663 − 0.0481930 − 0.0381135 + 0.1384688 − 0.2270643 = **−0.1225644**; slope = −0.1225644/17.5 = **−0.00700368** → **0.99302**/week.
- **Regression residual sd.** Residuals −0.0373777, −0.0122830, +0.0928841, −0.0727251, +0.1028180, −0.0733165 (Σ ≈ 0 ✔); Σr² = **0.03141121**; /4 = 0.0078528 → **sd = 0.0886/week** (was 0.0484 — nearly doubled). Slope SE = 0.0886/√17.5 = 0.0886/4.183300 = 0.021179; t₄ = 2.776 → ±0.058793 → slope CI [−0.065797, +0.051789] → **weekly-ratio 95% CI [0.9363, 1.0532]**, straddling 1.0 and much wider than last round's [0.9682, 1.0324].
- **4-week regression** (492, 414, 490, 408), t = 0…3: ln mean 6.1075044; deviations +0.0909744, −0.0816384, +0.0869010, −0.0962372; Σ(t−1.5)² = 5; Σ(t−1.5)·dev = −0.1364616 + 0.0408192 + 0.0434505 − 0.1443558 = **−0.1965477**; /5 → slope **−0.03930954** → **0.96145**/week.
- **3-week regression** (414, 490, 408): slope = (ln 408 − ln 414)/2 = (6.0112672 − 6.0258660)/2 = **−0.0072994** → **0.99273**/week.
- **Smoothed matched-weekday trailing-7 week-on-week** (§4): 473.286 → 426.857 = **0.90190**/week.
- **Newest matched window:** 408/490 = **0.83265**.

**Noise structure — both grids measured fresh.** The fourteen week-to-week log changes of the **Sat–Fri** case series are −0.165210, −0.289680, +0.188966, +0.041087, +0.059627, −0.083208, +0.154461, −0.147974, −0.057665, +0.018100, +0.098160, −0.172613, +0.168540, **−0.183138**. Sum = −0.370547 (= ln(408/591) = −0.3705495 ✔); mean = **−0.0264676** (= the 0.97388/week trend ✔). Σd² = 0.30986701; n·mean² = 14 × 0.00070054 = 0.00980756; Σ(d − mean)² = **0.30005945**, /13 → **innovation sd = 0.1519 per week**. Lag-1: Σ of the thirteen consecutive deviation products = **−0.106253** → autocovariance −0.0075895; r₁ = −0.0075895/0.0214328 = **−0.354**.

The **Mon–Sun** grid, extended by one point (d₁₄ = ln(438/474) = −0.078988): Σd = −0.291094, mean −0.0207924; Σd² = 0.16382452; n·mean² = 0.00605262; Σ(d − mean)² = **0.15777190**, /13 → **sd = 0.1102**.

*Grid choice.* As in every prior round I variance-average **2 : 1 in favour of the anchor-aligned grid** (here Sat–Fri), because it is anchor-aligned and one week fresher: (2 × 0.02308150 + 0.01213630)/3 = 0.0582993/3 = 0.0194331 → **σ_noise = 0.1394** (was 0.1169). I flag the tension honestly: the Sat–Fri grid is **38% noisier** than Mon–Sun because the alternation (492, 414, 490, 408) lands squarely on its cut points, and the +2/+3/+4 windows are Mon–Sun. Equal weighting would give 0.1327. I keep the standing rule rather than re-tune it opportunistically in the direction of narrower bands, and note that this choice widens the published case σ by about 5%.

**Synthesis — the same six structurally distinct, window-diverse estimates as prior rounds:** 14-step endpoint trend **0.97388**, 4-week blocks **0.98895**, 3-week blocks **0.98425**, 6-week fit **0.99302**, 4-week fit **0.96145**, smoothed matched-weekday momentum **0.90190**. Sum = 5.80345; simple mean = **0.96724**; sd of the six = √(0.0057721/5) = **0.0340**. The smoothed estimate is a **−1.9 sd outlier** within the six — the mirror image of last round, when it was a +1.9 sd outlier upward — and for the same mechanical reason: the mean of trailing-7 totals over the anchor week is a triangular-weighted average peaking on 12-15, and 12-16/12-17 (53, 48) displaced the strong 12-09/12-10 (81, 68). **The median of the six is 0.979065** and the mean of the five excluding the smoothed estimate is **0.98031**. The 2-week blocks (0.99558), the 3-week fit (0.99273) and the newest matched window (0.83265) are used as references.

**Central call: weekly ratios 0.991 / 0.993 / 0.994 / 0.995**, geometric mean = e^((−0.0090407 − 0.0070246 − 0.0060181 − 0.0050125)/4) = e^(−0.0067740) = **0.99325/week**. Four judgement calls, each named:

1. **The standing three-quarters-to-flat rule is applied to both summaries of the six and their results averaged.** From the mean (0.96724): ln = −0.0333087, × 0.25 = −0.00832718 → **0.991707**. From the median (0.979065): ln = −0.0211571, × 0.25 = −0.00528928 → **0.994724**. Log-average = (−0.00832718 − 0.00528928)/2 = **−0.00680823** → **0.993215**/week. The published path's geometric mean is **0.99325** — within 0.004% of the rule's output. Unlike last round I do not shade below it, because the one thing pushing further down (the smoothed trace) is the known outlier.
2. **The newest week is not extrapolated.** r₁ = **−0.354** (Sat–Fri) is the most negative lag-1 autocorrelation measured in this file. A path that extrapolated 408/week would put +4 near 390; the published +4 is **415**. Symmetry note: last round the same rule refused to extrapolate a *high* week and a *positive* smoothed move.
3. **The path decelerates in decline rather than running at a constant ratio.** 0.991 → 0.995 encodes increasing shrinkage toward flat with horizon, which is the right shape when the trend estimate itself is uncertain (regression CI [0.9363, 1.0532] spans ±5%/week) and when the near-term windows are the ones contaminated by a holiday period whose reporting behaviour is unknown.
4. **I do not impose a turning point.** No peak, floor, plateau or end date is decreed. The path declines mildly because every clean structural estimate is below 1.0; equally I do not declare a sustained decline — the published 90% band at +4 runs **306–583** new cases/week, spanning "the plateau finally breaks downward toward 300/week" and "the December dip was reporting and the level returns to ~580/week".

**Intervention effects.** The repository contains no vaccination-coverage series, no deployment record of any medical countermeasure, no response-capacity indicator and no narrative source. I therefore cannot attribute the autumn plateau, the December level drop, or the elevated death ratio to any specific pharmaceutical or non-pharmaceutical intervention, and I neither add a step-change for one nor exclude one within the forecast window. The forecast encodes the observed trajectory empirically through the ratio sequence and attributes it to nothing. This is a limitation of the evidence, stated rather than filled. (Two *reporting* mechanisms are visible in the data and are used below — outcome-reporting throughput against a large unresolved pool, §5.4/§6, and a one-week system-wide slowdown, §4 — but neither is an intervention.)

### 5.3 Central path for cases — piecewise-exponential integration

λ₀ = **60.9 cases/day** at 12-18. Weekly ratios **0.991 / 0.993 / 0.994 / 0.995** applied to days 0–9, 9–16, 16–23, 23–30; per-day exponent a = ln(r)/7. **The first segment is 9 days long**, so its integral uses length 9.

g₁ = ln 0.991 = **−0.00904073**; g₂ = ln 0.993 = **−0.00702461**; g₃ = ln 0.994 = **−0.00601807**; g₄ = ln 0.995 = **−0.00501254**.
a₁ = **−0.001291533**; a₂ = **−0.001003516**; a₃ = **−0.000859724**; a₄ = **−0.000716077**.
Segment integral from boundary rate R over length L: R × (e^(La) − 1)/a.

| window | days | length | boundary R | factor | new cases |
|---|---|---|---|---|---|
| +1 (12-19 → 12-27) | 0–9 | **9** | 60.90000 | 8.94790 | **544.93** |
| +2 (12-28 → 01-03) | 9–16 | 7 | 60.19621 | 6.97551 | **419.90** |
| +3 (01-04 → 01-10) | 16–23 | 7 | 59.77474 | 6.97893 | **417.16** |
| +4 (01-11 → 01-17) | 23–30 | 7 | 59.41589 | 6.98257 | **414.88** |

Worked checks. 9a₁ = −0.01162380; e^(9a₁) = 0.98844353; (e^(9a₁) − 1)/a₁ = (−0.01155647)/(−0.001291533) = **8.94790**; × 60.9 = **544.927** ✔ (= 60.55/day, 0.6% below λ₀). R(9) = 60.9 × 0.98844353 = **60.19621**; factor₂ = (0.993 − 1)/a₂ = (−0.007)/(−0.001003516) = **6.97551**; × 60.19621 = **419.899**. R(16) = 60.19621 × 0.993 = **59.77474**; factor₃ = (−0.006)/(−0.000859724) = **6.97893**; → **417.164**. R(23) = 59.77474 × 0.994 = **59.41589**; factor₄ = (−0.005)/(−0.000716077) = **6.98257**; → **414.876**.

**Case medians (new): 545 / 420 / 417 / 415.** Total over 30 days = 544.93 + 419.90 + 417.16 + 414.88 = **1796.87** (mean 59.90/day, just below λ₀ ✔).
**Case medians (cumulative):** 13566 + 545 = **14111** → 14531 → 14948 → **15363** (= 13566 + 1797 ✔, where 1797 = 545 + 420 + 417 + 415).

**Sanity benchmark.** The +1 median in weekly-equivalent terms is 544.93 × 7/9 = **423.8/week** — 3.9% above the newest observed Sat–Fri week (408), 0.8% below the parser-implied Sun–Sat week 12-13 … 12-19 (427), 5.6% below the 14-day rate (449.0/wk), 3.1% below the 21-day rate (437.3/wk) and 6.0% below the 28-day rate (451.0/wk). That placement — above the newest week, below every multi-week mean — is the arithmetic consequence of the 0.5 weight the standing blend puts on the newest week plus a mild declining ratio path, and it is the honest centre of a week whose level is genuinely contested.

**Scenario bracket over the 30-day horizon** (integrals from λ₀ = 60.9/day, +1 window 9 days):

| scenario | new cases | cumulative at 2027-01-17 |
|---|---|---|
| level returns to the 28-day mean (64.43/day, flat) | ≈ 1933 | ≈ 15499 |
| flat at λ₀ = 60.9/day | 1827 | 15393 |
| **published median path (geo. mean 0.99325/week)** | **1797** | **15363** |
| decline at the 4-week blocks 0.98895/week | ≈ 1783 | ≈ 15349 |
| decline at the 14-step trend 0.97388/week | ≈ 1736 | ≈ 15302 |
| decline at the 4-week fit 0.96145/week | ≈ 1698 | ≈ 15264 |
| the newest week repeated flat (58.29/day) | ≈ 1749 | ≈ 15315 |
| decline at the smoothed trace 0.90190/week | ≈ 1527 | ≈ 15093 |
| last round's path (0.99975/week from 64.6/day) | ≈ 1937 | ≈ 15503 |

The bracket before uncertainty spans roughly 1527–1937; the published 90% cumulative band at +4 (14985–15926, i.e. 30-day new totals of 1419–2360) comfortably contains it on both sides.

### 5.4 Corroborating indicators

**`national_suspected_cases_in_isolation` — rose while confirmations fell.** Sat–Fri weekly means: 11-21 … 11-27 = 1217.1; 11-28 … 12-04 = 1170.6; 12-05 … 12-11 = 7293/7 = **1041.9**; 12-12 … 12-18 = (1082 + 1102 + 1104 + 1135 + 1135 + 1143 + 1036)/7 = 7737/7 = **1105.3**. A 6.1% rise in the holding pool in the same week confirmations fell 16.7% is the single most informative corroboration of the "throughput dip, not epidemic turn" reading. (Caveat: 12-15 and 12-16 both read 1135, and the file contains earlier repeated pairs — 11-14/11-15 at 1681, 11-16/11-17 at 1743 — so single-day isolation values are sometimes carried forward. The weekly mean is robust to one such repeat.)

**`national_cumulative_recovered_cases` — throughput fell for a second week.** Sat–Fri weekly recoveries: 11-14 … 11-20 **182**; 11-21 … 11-27 **132**; 11-28 … 12-04 **178**; 12-05 … 12-11 **150**; 12-12 … 12-18 **100** (3815 − 3715). **Weekly resolved outcomes** (deaths + recoveries): 425, 382, 442, 436, **325**. The newest week's resolution throughput is the lowest since early October.

**Unresolved confirmed pool** (cases − deaths − recovered): 11762 − 5775 − 3240 = **2747** (11-20); 12254 − 6025 − 3387 = **2842** (11-27); 12668 − 6289 − 3565 = **2814** (12-04); 13158 − 6575 − 3715 = **2868** (12-11); **13566 − 6800 − 3815 = 2951** (12-18). Weekly changes **+95, −28, +54, +83**. New confirmations (408) again exceed resolved outcomes (325), so the pool keeps growing.

**What this means for the death reasoning.** The **resolved-outcome CFR at the anchor is 6800/(6800 + 3815) = 6800/10615 = 0.64060**, and the **unresolved pool of 2951 cases owes ≈ 1890 further deaths** at that ratio (2951 × 0.64060 = 1890.4). Reported weekly deaths at ~225–245 are running at an incremental ratio (0.5515 newest week; 0.5690 over 14 days) comfortably below the resolved-outcome ratio. That is both why a collapse in reported deaths is implausible — the arithmetic floor is far from zero — and why the incremental ratio has room to edge back up without anything new happening epidemiologically.

**Report revision and parser risk.** `outdated_INSP_reports.csv` records five republications, the latest moved 2026-10-05 — a **tenth clean week**. The `github_parser_conflicts` register has six new entries (12-13 … 12-18), all of the benign daily-vs-cumulative type described in §0, all resolved `github_retained`, and all of which **corroborate** the curated series to the unit except 12-13, which differs by one case and one death (§0). I take the curated value.

---

## 6. Deaths — level, growth and CFR reasoning (arithmetic)

**Level at the anchor.** Windows ending 12-18 (all endpoints observed):

| k | new deaths | per day |
|---|---|---|
| 28 | 6800 − 5775 = 1025 | 36.607 |
| 21 | 6800 − 6025 = 775 | 36.905 |
| 14 | 6800 − 6289 = **511** | **36.500** |
| 7 | 6800 − 6575 = **225** | **32.143** |

Cross-checks: 511 = 286 + 225 ✔; 775 = 264 + 286 + 225 ✔; 1025 = 250 + 264 + 286 + 225 ✔.

**λ_D = 34.4 deaths/day = 240.8/week**, by the same blend as cases: 0.5 × 32.14286 + 0.3 × 36.50000 + 0.2 × 36.90476 = 16.07143 + 10.95000 + 7.38095 = **34.40238** → **34.4**. Internal check: λ_D/λ₀ = 34.4/60.9 = **0.5648**, inside the band of same-window aggregates (7-day 225/408 = 0.5515; 14-day 511/898 = 0.5690; 21-day 775/1312 = 0.5907; 28-day 1025/1804 = 0.5682). **Corroboration:** λ_D × 7 = 240.8 against the parser-implied Sun–Sat week 12-13 … 12-19 of 6843 − 6598 = **245** — within 1.7%.

**Level spread:** ln(36.905/32.143) = ln(1.148151) = **0.13815**, against the case spread of 0.10020 — a ratio of 1.38, and again monotone in window length, the signature of a level that has stepped (here, down) in the newest window.

**Death growth.**
- **2-week blocks:** 511 vs 514 (= 250 + 264; V(12-04) − V(11-20) = 6289 − 5775 = 514 ✔). Ratio 0.994163; ln = −0.0058540; /2 → **0.99708**/week.
- **3-week blocks:** 775 vs 723 (= 230 + 243 + 250; V(11-27) − V(11-06) = 6025 − 5302 = 723 ✔). Ratio 1.071923; ln = 0.0694539; /3 → **1.02342**/week.
- **4-week blocks:** 1025 vs 972 (= 255 + 244 + 230 + 243; V(11-20) − V(10-23) = 5775 − 4803 = 972 ✔). Ratio 1.054527; ln = 0.0530922; /4 → **1.01336**/week.
- **14-step endpoint trend:** (225/303)^(1/14); ln(0.742574) = −0.2976324; /14 = −0.0212595 → **0.97897**/week.
- **6-week log-linear regression** on Sat–Fri totals (230, 243, 250, 264, 286, 225): ln = 5.4380793, 5.4930614, 5.5214609, 5.5759490, 5.6559915, 5.4161004; Σ = 33.1006425, mean **5.5167738**. Deviations −0.0786945, −0.0237124, +0.0046871, +0.0591752, +0.1392177, −0.1006734 (Σ ≈ 0 ✔). Σ(t−2.5)·dev = 0.1967363 + 0.0355686 − 0.0023436 + 0.0295876 + 0.2088266 − 0.2516835 = **+0.2166920**; slope = 0.2166920/17.5 = **+0.01238240** → **1.01246**/week. Residuals −0.0477385, −0.0051388, +0.0108783, +0.0529840, +0.1206441, −0.1316294 (Σ ≈ 0 ✔); Σr² = **0.03711231**; /4 → **sd = 0.0963/week** (was 0.0403). Slope SE = 0.0963/4.18330 = 0.023025; t₄ = 2.776 → ±0.063918 → slope CI [−0.051536, +0.076300] → ratio CI **[0.9498, 1.0793]** — **it now straddles flat**, reversing last round's [1.0111, 1.0667].
- **4-week regression** (250, 264, 286, 225), t = 0…3: ln mean 5.5423755; deviations −0.0209146, +0.0335735, +0.1136160, −0.1262751; Σ(t−1.5)·dev = 0.0313719 − 0.0167868 + 0.0568080 − 0.1894127 = **−0.1180196**; /5 → slope **−0.02360392** → **0.97667**/week.
- **3-week regression** (264, 286, 225): slope = (5.4161004 − 5.5759490)/2 = **−0.0799243** → **0.92319**/week.
- **Matched newest window:** 225/286 = **0.78671**. **Smoothed matched-weekday trace:** 248.143/287.714 = **0.86249**.
- **Innovation sd.** The fourteen Sat–Fri weekly log changes are −0.237269, −0.305979, +0.258862, +0.030241, −0.061422, +0.189086, −0.045985, −0.044095, −0.059089, +0.054983, +0.028400, +0.054488, +0.080043, **−0.239892**; sum **−0.297630** (= ln(225/303) ✔); mean −0.0212593; Σd² = 0.33567424; Σ(d − mean)² = **0.3293468**, /13 → **sd = 0.1592**. Lag-1 product sum **−0.0279303** → autocovariance −0.0019950; r₁ = −0.0019950/0.0235248 = **−0.085**. The **Mon–Sun** grid extended by d₁₄ = ln(251/302) = −0.184974 gives Σ(d − mean)² = **0.28207816**, /13 → **sd = 0.1473**. Variance-average 2 : 1 in favour of Sat–Fri → (2 × 0.02533437 + 0.02169832)/3 = **0.02412235** → **σ_noise,D = 0.1553**; ratio to the case value 0.1553/0.1394 = **1.114**.

Structural mean of the five window-diverse estimates (14-step 0.97897, 4-week blocks 1.01336, 3-week blocks 1.02342, 6-week fit 1.01246, 4-week fit 0.97667) = 5.00488/5 = **1.00098**; sd of the five = √(0.001864/4) = **0.0216**. Last round all five were above 1.0; now two are below and the mean is flat.

**Crude cumulative CFR:** 6289/12668 = 0.49645 (12-04) · 6575/13158 = 0.49970 (12-11) · **6800/13566 = 0.50125 (12-18)** — the weekly step has eased to ~0.16pp from 0.32pp and 0.47pp in the two preceding weeks.

**Same-window death:case ratio (Sat–Fri weeks):** 0.5259, 0.5251, 0.5448, 0.5081, 0.6377, 0.5837, **0.5515**. Six-week mean (11-07 … 12-18) = 3.3509/6 = **0.55848**; last three = **0.59097**. Aggregates ending at the anchor: 7-day **0.5515**, 14-day **0.5690**, 21-day **0.5907**, 28-day **0.5682** — simple mean **0.56985**.

**Point estimate 0.572**, built as the mean of three summary measures using different information: the four anchor-ending aggregates' mean (**0.56985**), the λ ratio λ_D/λ₀ (**0.56481**), and the smoothed matched ratio 248.143/426.857 (**0.58133**). (0.56985 + 0.56481 + 0.58133)/3 = 1.71599/3 = **0.57200** → **0.572**. Working band [0.44, 0.64] (lower limb the 10-10 week, upper limb the resolved-outcome CFR). The drifting path is **0.572 / 0.574 / 0.576 / 0.578** — a **+0.002/week** partial reversion. Note the sign flip against last round: last round the newest week's ratio (0.5885) stood *above* the 21-/28-day aggregates so the path drifted down; this round the newest week (0.5515) stands *below* them (0.5907, 0.5682) so it drifts up, toward the same ~0.58 attractor. Same rule, opposite direction.

**Lagged (1-week) death:case ratio** — deaths in week *t* against cases in week *t*−1 (Sat–Fri): 0.4044, 0.3513, 0.6080, 0.5188, 0.4682, 0.5329, 0.5531, 0.4535, 0.4957, 0.5548, 0.5605, 0.5366, 0.6908, **0.4592**. Mean of the last seven = 3.7511/7 = **0.53587** → use **0.536**. As in every prior round the lagged ratio is noisier than the same-window ratio, confirming that reported deaths in this series behave close to contemporaneously with confirmations. **Weight 0.25**, as set last round.

**Resolved-outcome CFR at the anchor:** 6800/(6800 + 3815) = **0.64060**. **Unresolved confirmed pool at 12-18 = 2951 cases**, owing **≈ 1890 further deaths** at that ratio. This is the floor argument that keeps the lower death tail far from zero, and the ceiling argument that keeps the ratio path short of 0.64.

**Central path — three methods, then a blend.**

- *(A) Same-window ratio 0.572 → 0.574 → 0.576 → 0.578 on the unrounded case medians* (windows match exactly, including the 9-day +1): 544.93 × 0.572 = **311.70**; 419.90 × 0.574 = **241.02**; 417.16 × 0.576 = **240.28**; 414.88 × 0.578 = **239.80**. Total **1032.80**.
- *(B) Direct death-series extrapolation* from λ_D = 34.4/day at a **flat** ratio path 1.000/1.000/1.000/1.000. Justification: the structural mean is 1.00098 and the standing two-thirds-to-flat shrink gives e^((1/3) × ln 1.00098) = **1.00033**/week; publishing 1.0000 instead costs 0.13% over four weeks, which is immaterial, and avoids pretending to a signal the regression CI no longer supports. +1 = 34.4 × 9 = **309.60**; +2 = +3 = +4 = 34.4 × 7 = **240.80**. Total **1032.00**.
- *(C) Lagged ratio 0.536 on the case series shifted back one window.* +1 ← observed cases in the **9** days before the 9-day window (12-10 … 12-18): 13566 − 13037 = **529** → 529 × 0.536 = **283.54**. +2 ← the 7-day-equivalent of the forecast +1 cases (544.93 × 7/9 = 423.83) → **227.17**. +3 ← +2 cases (419.90) → **225.07**. +4 ← +3 cases (417.16) → **223.60**. Total **959.38**.

The three bracket **959–1033** over 30 days (a 7.6% span, the tightest in this file; last round 11.2%): "deaths follow cases" (A) and "deaths follow their own series" (B) have converged to within **0.08%**, because both series fell by similar proportions in the same week. Blend with weights **1 / 1 / 0.25**:

+1 = (311.70 + 309.60 + 0.25 × 283.54)/2.25 = 692.185/2.25 = **307.64**
+2 = (241.02 + 240.80 + 0.25 × 227.17)/2.25 = 538.6125/2.25 = **239.38**
+3 = (240.28 + 240.80 + 0.25 × 225.07)/2.25 = 537.3475/2.25 = **238.82**
+4 = (239.80 + 240.80 + 0.25 × 223.60)/2.25 = 536.500/2.25 = **238.44**

**Death medians (new): 308 / 239 / 239 / 238** (total 1024). **Cumulative:** 6800 → **7108** → **7347** → **7586** → **7824**.

| horizon | days | new deaths | per day | cum. deaths | implied same-window ratio | implied cum. CFR |
|---|---|---|---|---|---|---|
| +1 | 9 | **308** | 34.22 | 7108 | 308/545 = 0.5651 | 7108/14111 = 0.5037 |
| +2 | 7 | **239** | 34.14 | 7347 | 239/420 = 0.5690 | 7347/14531 = 0.5056 |
| +3 | 7 | **239** | 34.14 | 7586 | 239/417 = 0.5731 | 7586/14948 = 0.5075 |
| +4 | 7 | **238** | 34.00 | 7824 | 238/415 = 0.5735 | 7824/15363 = 0.5093 |

Implied same-window ratios 0.565–0.574 sit just below the 0.572–0.578 point path (Methods B and C pull down) ✔ and inside the 0.5515–0.5907 aggregate band ✔. Implied cumulative CFR rises ~0.19pp/week from 0.50125 and stays far below the 0.64060 resolved-outcome ratio ✔.

**Floor/ceiling sanity.** The +1 median is 34.22/day — 6.5% **above** the last complete week's 32.143/day and 6.3% below the 14-day 36.5/day. In weekly-equivalent terms it is 308 × 7/9 = **239.6/week**, against the observed 225 and the parser-implied 245 for the overlapping Sun–Sat week. **Capacity sanity:** the whole 30-day median death total (1024) is well under the ~1890 owed by the unresolved pool alone, so no path here requires newly confirmed cases to die.

---

## 7. Joint distribution, dependence, and interval construction

### 7.1 The one joint distribution, and why ρ comes down to 0.72

I model a single predictive distribution over the four increments as **a shared level-and-trend factor plus window-specific noise**, and read off its marginals. Each path draws (i) a level multiplier on λ₀/λ_D, (ii) a weekly-trend multiplier — both applying to *all four* windows — plus (iii) an independent window-specific shock, which this round carries the holiday-reporting component at +1/+2/+3. The dominant uncertainties are common to all four windows by construction: where the current rate really is (weekday-balanced window readings span ln(64.429/58.286) = **0.1002** for cases and ln(36.905/32.143) = **0.1382** for deaths) and how fast the trend runs (clean structural estimates 0.902–0.993 for cases and 0.977–1.023 for deaths; regression CIs [0.9363, 1.0532] and [0.9498, 1.0793]).

**ρ moves from 0.75 to 0.72**, on three grounds. First, the measured lag-1 autocorrelation on the anchor grid is more negative than ever: **−0.354** (cases) and **−0.085** (deaths), averaging about −0.22 against last round's ≈ −0.21, and the case figure alone is a strong statement that weekly moves are transient rather than persistent level shifts. Second, the holiday component is **anti-correlated** across adjacent windows (a Christmas dip is followed by a catch-up) and this round it spans **three** consecutive windows rather than two, so more of the total variance is of the non-shared kind. Third, a mechanical point: because the +1 window now already contains one observed day (12-19, via the parser), a slice of +1's variance is resolved and cannot be shared with later windows.

A variance decomposition with σ_noise = 0.1394, σ_level = 0.050, σ_trend = 0.038 and window mid-points at 0.643 / 1.786 / 2.786 / 3.786 weeks gives shared covariance σ_level² + σ_trend² m_h m_h′: for (+1, +2) 0.0025 + 0.001444 × 1.148 = 0.004158 against √(0.0241294 × 0.0290384) = 0.026468 → **ρ₁₂ ≈ 0.157**; for (+3, +4) 0.0025 + 0.001444 × 10.549 = 0.017733 against √(0.0347404 × 0.0428554) = 0.038587 → **ρ₃₄ ≈ 0.460**. As in prior rounds I do **not** adopt the decomposition's values, for the standing reasons: the decomposition treats the whole measured weekly innovation as transient (part of each shock is a persistent level shift — the October step up, the November wobble and the December down-step all demonstrate that), and some of the published σ is level/trend-like in character and therefore shared. **ρ = 0.72 remains the most contestable technical choice after the median path**; relative to ρ = 0.65 it widens the +4 cumulative 90% interval by about 4%.

**Quantiles do not add.** At +1 the cumulative quantile is exactly anchor + the matching `new` quantile (one increment, monotone mapping). At +2…+4 I take the running sum of each quantile's deviation from its median and shrink it, because a sum of imperfectly-correlated deviations has smaller spread than the arithmetic sum of individual spreads. With uniform ρ the factor is √(h + h(h−1)ρ)/h:

- h = 2: √(2 + 2 × 0.72)/2 = √3.44/2 = 1.854724/2 = **0.9274**
- h = 3: √(3 + 6 × 0.72)/3 = √7.32/3 = 2.705550/3 = **0.9019**
- h = 4: √(4 + 12 × 0.72)/4 = √12.64/4 = 3.555278/4 = **0.8888**

Shrink at h = 1 is **1.0000** by construction. (As last round, the exact unequal-spread computation agrees with the uniform formula to a few parts in 10,000 for both metrics, because the per-window one-sd spreads are nearly proportional: cases ≈ (89.3, 67.2, 73.5, 81.2), deaths ≈ (56.2, 42.3, 46.3, 51.3). The same three factors are therefore used for both metrics.)

Worked example (cases, lo90): per-window deviations from the published medians are 422 − 545 = −123, 327 − 420 = −93, 317 − 417 = −100, 306 − 415 = −109; running sums −123, −216, −316, −425; shrunk by 1.0000 / 0.9274 / 0.9019 / 0.8888 → −123, −200.32 → −200, −285.00 → −285, −377.74 → −378; added to the median cumulatives 14111, 14531, 14948, 15363 → **13988, 14331, 14663, 14985**. Every cumulative cell in the CSV is built this way; the +1 cumulative, with shrink 1.0000, is identically anchor + the +1 `new` quantile.

### 7.2 Width calibration

Each `new` increment is distributed about its median as median × exp(±φ(|z|) · σ · |z|), with σ = σ_L below the median and σ_R above. Percentile-to-z: 5th −1.6449, 10th −1.2816, 15th −1.0364, 20th −0.8416, 25th −0.6745, 30th −0.5244, 35th −0.3853, 40th −0.2533, 45th −0.1257, mirrored above.

**The shoulder-fattening factor φ** (retained unchanged) runs 1.20 at the 45th/55th, 1.19 at 40/60, 1.17 at 35/65, 1.15 at 30/70, 1.13 at 25/75, 1.10 at 20/80, 1.07 at 15/85, 1.04 at 10/90, **1.00 at 5/95**. The effective exponents w = φ·|z| are **0.150840, 0.301427, 0.450801, 0.603060, 0.762185, 0.925760, 1.108948, 1.332864, 1.644900** for the 10%, 20%, …, 90% central intervals.

**Window mid-points** (weeks from the anchor): +1 covers days 0–9, mid-point day 4.5 → **0.643** weeks; +2 days 9–16, mid 12.5 → **1.786**; +3 days 16–23, mid 19.5 → **2.786**; +4 days 23–30, mid 26.5 → **3.786**.

**The holiday-reporting term h, re-timed.** +1 is **2026-12-19 … 12-27** (contains Christmas Eve, Christmas Day and Boxing Day), +2 is **12-28 … 2027-01-03** (New Year), +3 is **01-04 … 01-10** (the post-holiday catch-up period) and +4 is **01-11 … 01-17** (routine). Routine national surveillance reporting is more variable across such periods — slowdowns followed by catch-up batches — and the resulting dip-then-rebound shows up in these counts as window-specific noise, not as a change in the epidemic. **This repository contains no within-outbreak precedent** (the series begins in 2026), so this is a judgement from general surveillance knowledge, applied **only as extra variance** and never as a shift in any median. I add h = **0.040 / 0.050 / 0.040 / 0.015** in quadrature. I note explicitly that the anchor's own reporting lag lengthened from 3 to 4 days this round, which is weak in-repo evidence in the same direction, and that the pre-Christmas slowdown may already be part of what the 408/225 week measured — a reason to keep h as variance rather than to shift medians down twice.

**Base σ for cases.** Two independent derivations, then a 2:1 blend.
- *Variance decomposition.* Window-specific noise **0.1394** (grid-weighted, §5.2). λ₀ level uncertainty **0.050**: the measured weekday-balanced spread is **0.1002**, but that is the full range of four heavily-overlapping window means (≈ 1.5–2 sd), and the independent parser-implied week (427 vs λ₀ × 7 = 426.2, a 0.2% gap) pins the level much better than the range suggests; 0.050 sits between the implied sd (~0.05–0.067) and last round's 0.045. Trend uncertainty **0.038/week** — above the regression slope SE (0.0212) and above the 0.0340 spread of the six structural estimates — × weeks to mid-point = 0.024434, 0.067868, 0.105868, 0.143868. Holiday term as above. Root-sum-square (nominal 7-day) → **0.155337, 0.170406, 0.186388, 0.207015**.
- *Regression prediction sd*, s × √(1 + 1/n + k²/Σ(t−t̄)²) with s = 0.0886, n = 6, Σ(t−t̄)² = 17.5 and k = weeks from the regression centre (index 2.5) to each window mid-point (anchor at index 5.5) = 3.643, 4.786, 5.786, 6.786: √-factors 1.387456, 1.573394, 1.754903, 1.948867 → **0.122929, 0.139403, 0.155484, 0.172670**.
- *Window-length adjustment.* The +1 window is **9 days**, so its nominal-7-day σ from both derivations is inflated by √(9/7) = **1.133893**: decomposition 0.155337 → **0.176135**; regression 0.122929 → **0.139388**.

2:1 blend (decomposition weighted double, because the innovation sd rests on 14 points per grid while the regression residual sd rests on six): **0.163886, 0.160072, 0.176087, 0.195567**. **The 15% cushion is removed** (§3.3 reading 4), so I publish **cases base σ = 0.1639 / 0.1601 / 0.1761 / 0.1956**. Against last round (0.1309/0.1375/0.1520/0.1659) that is a **widening of 25.2% / 16.4% / 15.9% / 17.9%** — the cushion removal absorbs roughly 15 points of what would otherwise have been a 33–44% widening.

**Base σ for deaths.** Same two derivations with the death numbers.
- *Decomposition:* window noise **0.1553**; level uncertainty **0.065** (measured spread 0.1382, scaled down on the same logic as cases, and above the case figure in the same proportion as the measured spreads); trend **0.040/week** (above the regression SE 0.0230 and the 0.0216 structural spread) × 0.643/1.786/2.786/3.786 = 0.025720, 0.071440, 0.111440, 0.151440; plus the holiday term → nominal **0.174951, 0.189605, 0.205828, 0.226948**; +1 inflated by √(9/7) → **0.198374**.
- *Regression prediction sd* with s_D = 0.0963 and the same √-factors → **0.133639, 0.151548, 0.169032, 0.187713**; +1 inflated → **0.151531**.
- 2:1 blend → **0.182760, 0.176919, 0.193563, 0.213870**. **The death cushion is removed** (1.22 → 1.00), justified by the §3.1 scoring: the four matured death percentiles now average 59.1, so the location problem the cushion was guarding is resolved. **Standing floor check** (death σ ≥ 1.10 × published case σ = 0.18029, 0.17611, 0.19371, 0.21516): the floor **binds marginally at +3 and +4**, so those two are raised to the floor. Published **deaths base σ = 0.1828 / 0.1769 / 0.1937 / 0.2152**, i.e. **+18.2% / +9.5% / +7.7% / +8.1%** on last round.

Right skew is applied as σ_L = 0.945 × base, σ_R = 1.058 × base (σ_R/σ_L = 1.12), unchanged:

| horizon | cases σ_L | cases σ_R | deaths σ_L | deaths σ_R |
|---|---|---|---|---|
| +1 | 0.154886 | 0.173406 | 0.172746 | 0.193402 |
| +2 | 0.151295 | 0.169386 | 0.167171 | 0.187160 |
| +3 | 0.166415 | 0.186314 | 0.183047 | 0.204935 |
| +4 | 0.184842 | 0.206945 | 0.203364 | 0.227682 |

Why these, and why they grow:

1. **Both trends are genuinely two-sided this round.** The case regression CI straddles 1.0 ([0.9363, 1.0532]) and so, newly, does the death CI ([0.9498, 1.0793]). Last round the widths encoded "flat cases, drifting-up deaths"; this round they encode "mildly declining cases and flat deaths, with *neither* reading remotely pinned down, measured off one week in which every counter slowed at once".
2. **Both tails are open, with the right tail slightly fatter.** *Upside:* r₁ = −0.354 says the low week should bounce, and the 12-19 parser day (+71/+43) says it already began; the investigation pool, 140 days stale at the cutoff (13,393 cases, last reported 2026-08-04), with the 2026-07-22 dump (+369 cases / +236 deaths) remains the only precedent for a batch release; INSP demonstrably republishes reports; and a post-holiday catch-up batch at +2/+3 is a live possibility. *Downside:* five of six case structural estimates are below 1.0 and the smoothed trace is at 0.902; the 4-week case fit is 0.961/week; resolution throughput fell two weeks running; and a deeper Christmas/New Year slowdown could depress +1 and +2 outright. The modest σ_R/σ_L = 1.12 reflects that the batch-confirmation mechanism has no symmetric counterpart, not a directional view.
3. **Growth with horizon is driven by the trend and holiday terms** — the only components scaling with distance from the anchor — plus, at +1 only, the 9-day window length. The 90% width of case `new` runs 303 → 228 → 250 → 277 in absolute counts (non-monotone at +1 purely because the +1 median is 9/7 as large) and **0.556 → 0.543 → 0.600 → 0.667** as a fraction of the median: increasing from +2 onward, with +1 above +2 on the relative measure too because of the Christmas term and the long window.

Worked example (+1 cases, median 544.93, σ_L = 0.154886, σ_R = 0.173406): lo90 = 544.93 × e^(−1.644900 × 0.154886) = 544.93 × e^(−0.254773) = 544.93 × 0.775094 = 422.37 → **422**; lo50 = 544.93 × e^(−0.762185 × 0.154886) = 544.93 × e^(−0.118050) = 544.93 × 0.888652 = 484.25 → **484**; hi50 = 544.93 × e^(+0.762185 × 0.173406) = 544.93 × e^(0.132164) = 544.93 × 1.141296 = 621.93 → **622**; hi90 = 544.93 × e^(1.644900 × 0.173406) = 544.93 × e^(0.285231) = 544.93 × 1.330065 = 724.79 → **725**. Every other `new` cell in the CSV is the same operation with that horizon's own median and sds.

### 7.3 Reading the bounds

- **+1 cases lo90 = 422 over 9 days = 46.9/day = 328/week-equivalent**, 0.80 of the newest observed week: below every weekly total in the file except the 375 of late September. The "the December slowdown is real, deepens over Christmas and does not bounce" corner.
- **+1 cases hi90 = 725 over 9 days = 80.6/day = 564/week-equivalent** — above every weekly total since early September. The "the dip was pure reporting and the backlog clears over the holiday" corner, kept live by the stale investigation pool and by the strong 12-18 (+73) and 12-19 (+71) days.
- **+4 cases lo90 = 306/week = 43.7/day**, −25% on the anchor-blend rate: a sustained ≈0.93/week decline for four straight weeks — faster than any clean multi-week measurement in the file, but slower than the single smoothed reading of 0.902.
- **+4 cases hi90 = 583/week = 83.3/day**, +37% on the anchor rate: roughly a return to the early-September level.
- **+1 deaths lo90 = 232 over 9 days = 25.8/day = 180/week-equivalent** — below every 7-day death rate observed since mid-August. Kept far above zero by the ~1890 deaths owed by the unresolved pool.
- **+1 deaths hi90 = 423 over 9 days = 47.0/day = 329/week-equivalent**, +46% on the current 32.1/day — above any weekly total in the Sat–Fri table (max 303). The corner a post-holiday outcome-reporting catch-up would occupy.
- **A full continuation of the newest week** (408 cases over 7 days → 524.6 over 9) sits between lo40 (496) and lo30 (508) at +1 — around the **32nd percentile**, which is the right pricing when r₁ = −0.354 says most of a weekly move is transient.
- **A full return to the 28-day mean** (451/week → 580 over 9 days) sits between hi30 (589) and hi20 (574) at +1 — around the **64th percentile**.
- **The parser-implied current level** (427/week → 549 over 9 days) sits just above the median (545) — around the **51st percentile**, by design.
- **A Christmas reporting slowdown of 15%** at +1 (545 × 0.85 = 463) sits between lo70 (459) and lo60 (472) — around the **18th percentile**; a 15% catch-up overshoot (627) sits between hi50 (622) and hi60 (640) — around the **77th**. Both inside the 80% band, which is the intended effect of the holiday term.
- **CFR coherence at +4:** hi90 deaths 8186 / hi90 cases 15926 = 0.5140; median 7824/15363 = 0.5093; lo90 7591/14985 = 0.5066. All consistent with a ~0.57 incremental ratio applied to a 0.50125 base, and far below the 0.64060 resolved ceiling. Upper-tail capacity: the +4 hi90 death increment is 8186 − 6800 = **1386**, against ~1890 owed by the unresolved pool alone — feasible.

### 7.4 Published widths (for audit)

- cases new — 90%: 303, 228, 250, 277 · 50%: 126, 95, 104, 115
- cases cumulative — 90%: 303, 492, 704, 941 · 50%: 126, 224, 321, 428
- deaths new — 90%: 191, 144, 158, 176 · 50%: 80, 60, 66, 73
- deaths cumulative — 90%: 191, 310, 445, 595 · 50%: 80, 141, 201, 269

Cumulative widths are strictly increasing with horizon for both metrics. `new` widths dip from +1 to +2 in absolute terms because the +1 window is 9 days rather than 7; relative 90% widths are cases **0.556, 0.543, 0.600, 0.667** and deaths **0.620, 0.602, 0.661, 0.739**.

Comparison with last round, like for like at +4: the cases `new` 90% width moves 254 → **277** absolute and 0.562 → **0.667** relative (the relative jump is larger because the median also fell). Deaths: 180 → **176** absolute, 0.679 → **0.739** relative. The cumulative +4 90% widths move 831 → **941** (cases) and 583 → **595** (deaths).

---

## 8. Key assumptions and limitations

1. **The central case path declines mildly: weekly ratios 0.991 / 0.993 / 0.994 / 0.995, geometric mean 0.99325/week.** The evidence: Sat–Fri weekly case totals 591, 501, 375, 453, 472, 501, 461, 538, 464, 438, 446, 492, 414, 490, **408**; a 14-step endpoint trend of 0.97388/week; a 6-week log-linear fit of **0.99302** with 95% CI [0.9363, 1.0532]; a 4-week fit of 0.96145 and a 3-week fit of 0.99273; 2-/3-/4-week blocks of 0.99558 / 0.98425 / 0.98895; a smoothed matched-weekday move of 0.90190; a six-estimate structural mean of **0.96724** (median **0.979065**); and a newest matched-window ratio of 0.83265. Applying the standing three-quarters-to-flat rule to both the mean and the median of the six and averaging their logs gives **0.993215**; the published path's geometric mean is 0.99325.
2. **λ₀ = 60.9 cases/day and λ_D = 34.4 deaths/day at 2026-12-18**, each 0.5 × (7-day) + 0.3 × (14-day) + 0.2 × (21-day) rate, all windows ending at the anchor: cases 0.5 × 58.28571 + 0.3 × 64.14286 + 0.2 × 62.47619 = 60.88095; deaths 0.5 × 32.14286 + 0.3 × 36.50000 + 0.2 × 36.90476 = 34.40238. Internal check λ_D/λ₀ = 0.5648, mid-band among the same-window aggregates (0.5515–0.5907). **Both are independently corroborated** by the parser-implied Sun–Sat week 12-13 … 12-19 (427 cases vs 426.2; 245 deaths vs 240.8), which is the single most useful new fact this round.
3. **The weekly grid was re-cut from Sun–Sat to Sat–Fri**, because the anchor moved from Saturday to Friday. The anchor grid is one day offset from the +2/+3/+4 Mon–Sun forecast windows; both grids are measured fresh and variance-averaged 2 : 1 in favour of Sat–Fri (cases 0.1519 and 0.1102 → **0.1394**; deaths 0.1592 and 0.1473 → **0.1553**). I flag that the Sat–Fri grid is the noisier of the two by 38% (cases) because the recent alternation lands on its cut points, and that keeping the standing 2:1 rule therefore widens the bands relative to an equal-weight choice.
4. **Scoring.** The 2026-12-13 target delivered **438 cases / 251 deaths** (7-day) and **520 / 303** (the 12-08 round's 8-day window); four rounds scored exactly: cases **51.5 / 32.8 / 52.5 / 46.4** (mean **45.8**), deaths **55.0 / 54.2 / 65.0 / 62.2** (mean **59.1**). No 90%-band breach — the twenty-second consecutive clean round. The 12-15 round's +1 is 6/8 observed (27.6 cases / 23.1 deaths on a plain pro-rata) or 7/8 including the parser day (35.0 / 31.4). **What changed as a result:** no further upward death correction (the 89.0 → 59.1 move says last round's fixes worked); the death trend published **flat** because the data, not the scoring, now say so; both width cushions removed on the no-breach record; and the level response left entirely to the standing blend, which is where an open-window miss of this shape belongs.
5. **The anti-whipsaw rule is retained and applied symmetrically.** Lag-1 autocorrelation of the weekly log-innovations is **−0.354** (cases, Sat–Fri) and **−0.085** (deaths, Sat–Fri). I therefore do not extrapolate the newest low week or the −9.8% / −13.8% smoothed traces: the +1 case median (423.8/week-equivalent) sits **above** the observed 408, and the +1 death median (239.6/week-equivalent) sits **above** the observed 225. Last round the same rule refused to extrapolate a high week upward. The rule rests on 14 points per metric per grid and could itself be noise; it is used only to shrink, never to impose oscillation.
6. **The most contestable judgement this round is how much of the 408/225 week to treat as level and how much as reporting artifact.** Four co-moving counters and a rising holding pool (§4) argue artifact; the longer blocks (28-day 451/week vs the prior 28-day 471.5) argue that a genuine slow decline is also present. The blend splits the difference at 426/week, which the independent 12-19-inclusive week (427) endorses. If the week was essentially all artifact and the level is really ~450/week, my +4 median is ~8% low (around lo30–lo40); if the decline is real and continues at the 4-week-fit rate (0.961/week), my +4 median is ~8% high (around hi30). The width is set so both sit inside the central 60–70% band. The secondary contestable call is **σ_level = 0.050** against a measured range of 0.1002 — justified by the parser corroboration, and the main reason the bands are not wider still.
7. **Both levels are much worse identified than a week ago.** Case window readings: 58.29 (7d), 64.14 (14d), 62.48 (21d), 64.43 (28d) — a 10.0% spread, against 3.8% last round. Death readings: 32.14, 36.50, 36.91, 36.61 — a 13.8% spread against 5.2%. That deterioration is carried into the width as σ_level (0.050 and 0.065, above last round's 0.045 and 0.060 but well below the raw ranges, for the reason in point 6).
8. **Deaths use the same three-method blend, reweighted as last round:** (A) same-window ratio 0.572 → 0.578 on the case medians → 1032.8; (B) direct death-series extrapolation at a flat 1.000/week from 34.4/day → 1032.0; (C) the 1-week-lagged ratio 0.536 on the case series shifted back one window → 959.4. Weighted **1 / 1 / 0.25** → **308 / 239 / 239 / 238**. The A–B gap has closed from 3% to **0.08%**, the tightest agreement in this file, because both series fell by similar proportions in the same week.
9. **Weekly deaths are not capped by weekly new cases:** **2951 confirmed cases were unresolved at 12-18**, owing **≈ 1890 further deaths** at the observed 0.64060 resolved-outcome ratio — well above the 1024 the whole 30-day median path requires and above the +4 hi90 increment of 1386. Conversely this is the ceiling argument: reported weekly deaths cannot run far above the resolved-outcome CFR times reported weekly resolutions for long, which is why the ratio path rises only to ~0.578 and not toward 0.64.
10. **No backlog dump explains anything in the window.** The largest single day in the anchor week is **+73 cases (12-18)** and **+43 deaths (12-14)**, unremarkable against the +109 of 11-17 and far from the 2026-07-22 dump (+369 cases / +236 deaths), which remains the only such episode in the file. The anchor week's deaths are spread across all seven days (23, 37, 43, 32, 31, 26, 33) rather than concentrated. The *absence* of any single weak day — no zeros, no gap — is also why I read the week as a broad slowdown rather than a missed report.
11. **The holiday-reporting term is applied at +1/+2/+3 and is small at +4.** +1 spans Christmas, +2 New Year, +3 the catch-up period. This repository contains no within-outbreak precedent for how INSP reporting behaves across such a period — the series starts in 2026 — so the term (h = 0.040 / 0.050 / 0.040 / 0.015, in quadrature) is a judgement from general surveillance knowledge, applied **only as extra variance**, never as a shift in any median, and never as a claim about transmission. Two in-repo observations point the same way without quantifying it: the reporting lag at the anchor lengthened from 3 to 4 days, and the 12-19 row reached the pipeline only through the fallback scraper.
12. **Data-quality status, re-read this round rather than carried forward.** (a) The **anchor day 12-18 is curated-corroborated** (GitHub `latest_date 2026-12-18`, values 13566 / 6800 / 3815 / 1036 matching the CSV exactly). (b) The **12-19 row carries no confirmed values**; the `insp_fallback` for 12-19 (SitRep N°219) supplies 71 / 43, which the daily-increment convention of the parser identifies as *new-today* figures, used here as corroboration only. (c) **Six `github_parser_conflicts` entries (12-13 … 12-18)** corroborate the curated increments to the unit on five of six days; **12-13 differs by one case and one death**, the only disagreement in the round, resolved in favour of the curated series. (d) The **2026-11-02 gap** and the **blank confirmed columns at 10-07/10-08** fall strictly inside weeks whose endpoints are observed, so every total used is exact. (e) `outdated_INSP_reports.csv` unchanged for a **tenth** week. (f) The **reporting lag at the anchor is 4 days**, one longer than last round.
13. **Intervention effects can be neither credited nor excluded from this repository.** There is no vaccination-coverage series, no deployment record of any medical countermeasure, no response-capacity indicator and no narrative source. The forecast encodes the observed trajectory empirically and attributes it to nothing. In particular **I do not claim that the December level drop reflects any intervention taking effect**, nor that it does not. Where the data were too thin for a defensible statement I say so rather than fill the gap: (a) the cause of the autumn plateau; (b) whether the newest week's simultaneous fall in cases, deaths and recoveries is reporting throughput, a real epidemiological turn, or both — I can see the co-movement and the rising holding pool but cannot distinguish the causes from this repository; (c) anything about suspected cases or the investigation pool after 2026-08-04 (140 days stale at the cutoff); (d) how INSP reporting behaves over Christmas and New Year, for which this repository has no precedent at all (handled as variance only, point 11); (e) what the series did on 12-20 … 12-21, which fall inside the +1 window, have already happened, and are not in the repository at the cutoff; (f) whether the 12-19 pair of 71/43 is exactly right — the 12-13 one-unit discrepancy shows the parser is not infallible.
14. **Dependence between horizons is assumed high and lowered again this round (ρ = 0.72, from 0.75).** Cumulative quantiles are built as anchor + shrunk running sums of the per-window deviations (§7.1), which is why the +4 cumulative 90% interval for cases (941 wide) is narrower than the arithmetic sum of the four `new` 90% intervals (1058) but far wider than a single window's. The decrease rests on the measured r₁ of −0.354 (cases) / −0.085 (deaths), on the holiday term now spanning three windows anti-correlatedly, and on one day of +1 already being resolved. The variance decomposition still implies ρ ≈ 0.16–0.46, and I did not go there for the two reasons stated in §7.1.
15. **The +1 window is 9 days (2026-12-19 … 2026-12-27)**, the longest bridging interval in this file, because the anchor is a Friday and the horizons are Sundays; +2/+3/+4 are clean 7-day Mon–Sun weeks. The extra two days are handled in three places and nowhere else: the integration uses length 9 for the first segment (§5.3); the +1 base σ is inflated by √(9/7) = 1.133893 (§7.2); and Method C uses the **9-day** pre-window case count (529) for the +1 lagged estimate (§6). This is why the +1 `new` median (545) exceeds the +2 median (420) by far more than the trend alone would give.
16. **This forecasts reported *counts* only** — not curve-shape change, not spillover to other countries, not under-ascertainment. Reported confirmed cases are a lower bound on true infections, and nothing here should be read as an estimate of incidence, of true case fatality, or as a statement that the outbreak has peaked, plateaued or resumed growth in transmission terms.

---

## 9. Self-check

- Ordering `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` holds in all 16 rows; all values are non-negative integers. ✔
- `new` covers the **9-day** bridging interval at +1 (2026-12-19 … 12-27, `days_from_anchor` = 9) and clean **7-day** weeks at +2/+3/+4 (12-28 … 01-03, 01-04 … 01-10, 01-11 … 01-17); `days_from_anchor` = 9 / 16 / 23 / 30 by day-of-year subtraction from doy 352 (and across the year boundary: 13 days to 12-31 plus 3, 10, 17). ✔
- **+1 cumulative = anchor + +1 new at every one of the 19 quantiles.** Cases: 13566 + (422, 443, 459, 472, 484, 496, 508, 520, 532, 545, 559, 574, 589, 605, 622, 640, 660, 687, 725) = (13988, 14009, 14025, 14038, 14050, 14062, 14074, 14086, 14098, 14111, 14125, 14140, 14155, 14171, 14188, 14206, 14226, 14253, 14291) ✔. Deaths: 6800 + (232, 244, 254, 262, 270, 277, 285, 292, 300, 308, 317, 326, 336, 346, 357, 368, 381, 398, 423) = (7032, 7044, 7054, 7062, 7070, 7077, 7085, 7092, 7100, 7108, 7117, 7126, 7136, 7146, 7157, 7168, 7181, 7198, 7223) ✔
- Cumulative quantiles ≥ anchor everywhere: the minimum case cumulative is 13988 > 13566; the minimum death cumulative is 7032 > 6800. ✔
- Cumulative quantiles non-decreasing across horizons at every one of the 19 levels — verified column by column, e.g. cases lo90 13988 → 14331 → 14663 → 14985; cases median 14111 → 14531 → 14948 → 15363; cases hi90 14291 → 14823 → 15367 → 15926; deaths lo90 7032 → 7224 → 7410 → 7591; deaths median 7108 → 7347 → 7586 → 7824; deaths hi90 7223 → 7534 → 7855 → 8186. ✔
- Cumulative medians = anchor + running sum of `new` medians: cases 13566 + 545 + 420 + 417 + 415 = **15363** ✔; deaths 6800 + 308 + 239 + 239 + 238 = **7824** ✔
- 16 data rows (1 country × 2 metrics × 2 types × 4 horizons) + header; header matches the specified 19-quantile schema exactly. ✔
- Horizon dates are the four Sundays 2026-12-27 / 2027-01-03 / 01-10 / 01-17, all strictly after forecast_date 2026-12-22, weekday verified by day-of-year arithmetic anchored on doy 209 = Tuesday. ✔
- Every current-outbreak figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, `data/processed/outdated_INSP_reports.csv`, or the prior forecast files `forecasts/numbers/2026-12-15.csv`, `2026-12-08.csv`, `2026-12-01.csv`, `2026-11-24.csv`, `2026-11-17.csv` and `reasoning/2026-12-15_numbers-forecast.md`. No figure comes from memory, analogy or any out-of-repo source; the single non-repo input is the holiday-reporting variance term of §7.2/§8.11, flagged as general surveillance knowledge and affecting widths only. No file dated 2026-12-22 was read. ✔
- All arithmetic above was done by hand; no script was written or run to compute any forecast value or intermediate quantity. ✔
