# Numbers forecast — 2026 Bundibugyo Ebola outbreak, DR Congo (reported confirmed counts)

**forecast_date:** 2026-12-01 (Tuesday; from the pipeline runtime contract)
**Information cutoff / shared issue time:** 2026-12-01T06:00Z
**Output CSV:** `forecasts/numbers/2026-12-01.csv` (16 rows, DRC only, 19-quantile schema). No prior `2026-12-01*.csv` existed, so no `_v2` suffix.
**Prior rounds (in-repo; no `prior_forecasts/` mount this run):** `forecasts/numbers/2026-11-24.csv`, `2026-11-17.csv`, `2026-11-10.csv`, `2026-11-03.csv` and `reasoning/2026-11-24_numbers-forecast.md`. Seven previously-open targets have matured; all are scored in §3 and used as priors, not copied.

**Headline: the series turned up, and the anchor is a Sunday.** The data now run to **2026-11-29 (Sunday)** with a **2-day reporting lag** (last round 4), and the horizons are Sundays, so the weekly grid, the anchor and all four forecast windows are **aligned Mon–Sun** — the first round this autumn with no grid mismatch and **no bridging irregularity** (`days_from_anchor` = 7 / 14 / 21 / 28; every `new` window is exactly 7 days). On that grid the last six weeks read **508, 472, 458, 442, 454, 480** confirmed cases and **285, 239, 228, 239, 239, 250** confirmed deaths. Cases have risen three weeks running (+2.7%, +5.7%) and the **14-day rate ladder turned up for the first time since mid-October** (70.00 → 66.43 → 64.29 → 64.00 → **66.71**/day), as did the 28-day ladder (65.21 → **65.50**).

**The changes this round:** λ₀ 63.6 → **67.4** cases/day (+6.0%); λ_D 34.3 → **35.3** deaths/day (+2.9%); the case weekly-ratio path moves from a 0.9915 geometric mean to **0.9977** (near-flat); the death ratio path from 0.9947 to **0.9993**; the same-window death:case ratio is lowered from ~0.530 to **~0.525**; **case widths narrow ~11%**, death widths are **essentially unchanged**; and the between-horizon correlation rises slightly from ρ ≈ 0.75 to **ρ ≈ 0.78**. Every one of those moves is forced by the scoring in §3, where **five of seven matured case outturns sat above the 50th percentile** — my declining medians were systematically too low.

**Data-quality status re-read from the metadata this round (not carried forward):**
- **The anchor day 2026-11-29 is curated-corroborated.** `DRC_numerical_data_daily_metadata.json` shows the four live GitHub series all at `latest_date: 2026-11-29` with `latest_value` **12366** (confirmed cases), **6082** (confirmed deaths), **3421** (recovered), **1194** (suspected in isolation) — all four identical to the combined CSV's last row (line 192). An `insp_fallback` entry for 2026-11-29 exists (SitRep **N°199**) but its `values` object is **empty** `{}` and its `missing_columns` are the three long-dead suspected-case columns, so it contributed nothing to the confirmed series. Third consecutive round with a curated anchor.
- **Days 2026-11-21 … 2026-11-28 are clean** — no `insp_fallback`, no `insp_gap_fallbacks`, no `github_parser_conflicts` entry for any of them.
- **No new `github_parser_conflicts` after 2026-11-06** (the register's last entry). Days 11-07 … 11-29 are conflict-free — a clean three weeks.
- **The 2026-11-02 gap persists** (the series jumps 11-01 → 11-03). This round it falls *inside* two windows used below: the Mon–Sun week 11-02 → 11-08 and the 28-day block 11-02 → 11-29. Both have **observed endpoints** (V(11-01) = 10532, V(11-08) = 10990, V(11-29) = 12366), so both cumulative differences are exact; nothing is interpolated.
- **`outdated_INSP_reports.csv` unchanged for a seventh week** — 5 rows, latest moved 2026-10-05. No numbers taken from it.
- **`national_suspected_cases_in_isolation` has collapsed back.** After 2079 / 2036 / 2208 / 2124 on 11-19 … 11-22 it reads **1161, 1092, 1248, 1183, 1160, 1222, 1194** over 11-23 … 11-29 — a Mon–Sun weekly mean of **1180.0** (8260/7) against **1950.7** (13655/7) the week before, a fall of **39.5%**. Treated in §5.4.

---

## 1. Sources actually read (this run)

| File | What I used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national cumulative **confirmed** cases & deaths, daily, through **2026-11-29** (last row, line 192); also `national_cumulative_recovered_cases` and `national_suspected_cases_in_isolation`. Rows read: header (line 1), lines 2–3 and 100–192 |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance; anchor corroboration (`latest_date 2026-11-29`, values 12366 / 6082 / 3421 / 1194); the empty-`values` `insp_fallback` for 11-29 (SitRep N°199); the full conflict register (last entry 11-06); the stale suspected-case columns (270 @ 2026-08-04, 91 @ 2026-07-11, 13393 @ 2026-08-04) |
| `forecasts/numbers/2026-11-24.csv` + `reasoning/2026-11-24_numbers-forecast.md` | Prior forecast + method; its +1 target (2026-11-29) is now **final**; scored in §3 |
| `forecasts/numbers/2026-11-17.csv` | +1 (11-22) and +2 (11-29) now final; scored in §3 |
| `forecasts/numbers/2026-11-10.csv` | +2 (11-22) and +3 (11-29) now final; scored in §3 |
| `forecasts/numbers/2026-11-03.csv` | +3 (11-22) and +4 (11-29) now final; scored in §3 |

I did **not** take any figure from `data/processed/README_bdbv2026_mobility_data.md` (established in prior rounds to contain no case, death or intervention figures; its coverage ends 2025-12-22, before this outbreak). `data/processed/outdated_INSP_reports.csv` was checked for provenance only; no number is taken from it. The task forecasts DRC only; other countries enter only through the separate spillover forecast.

There are still **no qualitative/narrative sources in this repository** — no WHO bulletins, no situation-report text, no vaccination-coverage or response-capacity series. Every number below is arithmetic on `DRC_numerical_data_daily.csv`. The sole authority is INSP (the DRC national public-health institute), so there is no inter-organisation disagreement to reconcile; the within-INSP curated-vs-parser conflicts recorded in the metadata are already applied in the combined CSV. **No disagreement with the reference series arises anywhere in this round.**

**Basis:** reported **confirmed** cases and **confirmed** deaths (`national_cumulative_confirmed_cases` / `national_cumulative_confirmed_deaths`). Suspected cases and suspected deaths are **not** included in any forecast figure.

**Safety boundary.** Nothing in this round required, retrieved or restated any laboratory, diagnostic, sample-handling, clinical-treatment, dosing or experimental-design material; the repository contains none and I did not supply any from memory or analogy. This is a population-level count forecast only.

---

## 2. Frame

**Country.** DRC only (`country = DRC`).

**Weekday verification.** 2026 is not a leap year. Cumulative day-of-year offsets: Jan 31, Feb 59, Mar 90, Apr 120, May 151, Jun 181, Jul 212, Aug 243, Sep 273, Oct 304, Nov 334. So Nov d → doy 304 + d; Dec d → doy 334 + d. The independent weekday fix carried forward from the Uganda metadata string "Tuesday, 28 July 2026" → **doy 209 is a Tuesday**. By doy subtraction mod 7:

- 2026-11-29 → doy 333; 333 − 209 = 124; 124 mod 7 = 5 → Tue + 5 = **Sunday** (anchor) ✔
- 2026-12-01 → doy 335; 126 mod 7 = 0 → **Tuesday** ✔ (matches the runtime contract)
- 2026-12-06 → doy 340; 131 mod 7 = 5 → **Sunday** ✔
- 2026-12-13 → doy 347; 138 mod 7 = 5 → **Sunday** ✔
- 2026-12-20 → doy 354; 145 mod 7 = 5 → **Sunday** ✔
- 2026-12-27 → doy 361; 152 mod 7 = 5 → **Sunday** ✔

The four Sundays strictly after forecast_date are therefore **2026-12-06, 12-13, 12-20, 12-27** — matching the runtime contract. (2026-11-29 is a Sunday but is *before* forecast_date, so it is the anchor, not a horizon.)

**Anchor (+0).**

| anchor_date | cum. confirmed cases | cum. confirmed deaths | source |
|---|---|---|---|
| **2026-11-29** (Sun) | **12366** | **6082** | `DRC_numerical_data_daily.csv` last row (line 192); corroborated by `DRC_numerical_data_daily_metadata.json` → GitHub `latest_date 2026-11-29`, `latest_value` 12366 (cases) and 6082 (deaths) |

Both metrics are reported on the same latest date, so one `anchor_date` serves both; 2026-11-29 is the latest date on or before the 2026-12-01T06:00Z cutoff on which either metric is reported.

**`days_from_anchor`** (doy subtraction from 333): 340 − 333 = **7**; 347 − 333 = **14**; 354 − 333 = **21**; 361 − 333 = **28**.

So the **+1 `new` figure covers a clean 7-day bridging interval (2026-11-30 … 2026-12-06)**, and +2/+3/+4 are likewise clean 7-day weeks (12-07…12-13, 12-14…12-20, 12-21…12-27). **This is the first round this autumn where the bridging interval is exactly one week**, which removes the window-length distortion that inflated the +1 `new` width in each of the last eight rounds.

**The weekly grid.** The anchor moved Friday → Sunday, so the Sat–Fri grid of last round is retired and the weekly series is re-cut **Mon–Sun ending at the anchor**. This grid *exactly* aligns with the four forecast windows, which has not been true since early November. Every alignment-sensitive statistic below is recomputed from the CSV, not carried forward.

---

## 3. Scoring the prior forecasts

Seven targets matured since last round. Observed increments, all exact cumulative differences from the CSV:

- **To 2026-11-22** (V = 11886 / 5832): 7-day window 11-16…11-22 → **454** cases, **239** deaths. 8-day window 11-15…11-22 → **510** cases (11886 − 11376), **264** deaths (5832 − 5568).
- **To 2026-11-29** (V = 12366 / 6082): 7-day window 11-23…11-29 → **480** cases (12366 − 11886), **250** deaths (6082 − 5832). 9-day window 11-21…11-29 → **604** cases (12366 − 11762), **307** deaths (6082 − 5775).

Percentiles by linear interpolation between the published `loX`/`hiX` columns (`loX` = (50 − X/2)th, `hiX` = (50 + X/2)th):

| round | hor. | target | window | observed | bracketing cols | percentile |
|---|---|---|---|---|---|---|
| 11-24 | +1 | 11-29 | 9 d | **604** cases | hi20 594 (60th), hi30 607 (65th) | **63.8** |
| 11-24 | +1 | 11-29 | 9 d | **307** deaths | med 301 (50th), hi10 308 (55th) | **54.3** |
| 11-17 | +1 | 11-22 | 8 d | **510** cases | lo20 501 (40th), lo10 511 (45th) | **44.5** |
| 11-17 | +1 | 11-22 | 8 d | **264** deaths | lo10 261 (45th), med 267 (50th) | **47.5** |
| 11-17 | +2 | 11-29 | 7 d | **480** cases | hi20 473 (60th), hi30 484 (65th) | **63.2** |
| 11-17 | +2 | 11-29 | 7 d | **250** deaths | hi20 247 (60th), hi30 254 (65th) | **62.1** |
| 11-10 | +2 | 11-22 | 7 d | **454** cases | med 453 (50th), hi10 465 (55th) | **50.4** |
| 11-10 | +2 | 11-22 | 7 d | **239** deaths | hi10 235 (55th), hi20 242 (60th) | **57.9** |
| 11-10 | +3 | 11-29 | 7 d | **480** cases | hi20 474 (60th), hi30 487 (65th) | **62.3** |
| 11-10 | +3 | 11-29 | 7 d | **250** deaths | hi30 248 (65th), hi40 256 (70th) | **66.3** |
| 11-03 | +3 | 11-22 | 7 d | **454** cases | lo60 447 (20th), lo50 458 (25th) | **23.2** |
| 11-03 | +3 | 11-22 | 7 d | **239** deaths | lo40 239 (30th) exactly | **30.0** |
| 11-03 | +4 | 11-29 | 7 d | **480** cases | lo30 477 (35th), lo20 489 (40th) | **36.3** |
| 11-03 | +4 | 11-29 | 7 d | **250** deaths | lo20 249 (40th), lo10 256 (45th) | **40.7** |

Worked examples: 604 → 60 + 5 × (604 − 594)/(607 − 594) = 60 + 3.85 = **63.8**. 510 → 40 + 5 × (510 − 501)/(511 − 501) = 40 + 4.50 = **44.5**. 480 (11-17 +2) → 60 + 5 × (480 − 473)/(484 − 473) = 60 + 3.18 = **63.2**. 250 (11-10 +3) → 65 + 5 × (250 − 248)/(256 − 248) = 65 + 1.25 = **66.3**.

**Eighteen rounds running, every scored outturn has fallen inside the 90% band.**

### 3.1 Diagnosis

**Case percentile history (+1 targets, finals):** ~87, 20, 12, 84, 61, 6, 11, 82, 65, 68, 60.7, 48.8, 24.5, 42.5, **44.5 (11-17)**, **63.8 (11-24)**. Mean of the sixteen = (672.5 + 44.5 + 63.8)/16 = 780.8/16 = **48.8** — still unbiased over the long run.

**Interval-shape diagnostic.** Of the sixteen final case +1 outturns, **8 fell inside the central 50% band** against an expected 8.0 — exactly right — and **0 fell outside the 90% band** against an expected 1.6. sd of Binomial(16, 0.1) = √(16 × 0.1 × 0.9) = √1.44 = 1.20, so the tail deficit is **1.33 sd**. The deficit has persisted and slowly grown for four rounds. Combined with the fact that every variance input for cases fell this round (§7.2), this is the trigger to cut case widths materially rather than cosmetically.

**The dominant signal, and the one I act on hardest: six of the seven forecasts of the week ending 2026-11-29 landed above the 60th percentile.** All three case forecasts of 11-23…11-29 — made at +1 (11-24), +2 (11-17) and +3 (11-10) — put its median at 436, 451 and 448 against an outturn of **480**: errors of −9.2%, −6.0% and −6.7%. The three death forecasts of the same week put it at 232, 234 and 225 against **250**: −7.2%, −6.4%, −10.0%. This is not a tail event; it is a **level-and-trend miss in one direction**, caused by carrying a declining ratio path (0.9915/week on cases) through a period when the series was in fact rising.

**The longer-horizon bias has reversed sign.** For targets maturing on 11-15 the pattern was +1 > +2 > +3 (older rounds too *high*, lagging a step-down). For 11-29 the pattern is the mirror: 11-03's +4 scored 36.3 and 11-10's +3 scored 62.3, i.e. the rounds made *during* the late-November trough projected lowest. The honest reading of both episodes together is that **my medium-horizon medians lag whichever way the level steps**, not that they are biased in a fixed direction. The remedy is not a trend reversal each round but a flatter central ratio plus a trend-uncertainty term kept generous relative to the fitted slope — both applied in §5.2 and §7.2.

**Five readings, each acted on:**

1. **The case level must come up, by about the amount the data moved.** λ₀ was 63.6/day; the realised 7-day rate at the new anchor is **68.571/day** — a log error of ln(68.571/63.6) = ln(1.078161) = **+0.0753**, the largest level error of the autumn and the first upward one in four rounds. λ₀ is rebuilt from the data, not nudged: **67.4/day**.
2. **The death level must come up too, but less.** λ_D was 34.3/day; the realised 7-day rate is **35.714/day** — a log error of ln(35.714/34.3) = **+0.0404**. λ_D is rebuilt to **35.3/day**.
3. **The declining-ratio path is not supported and is retired to near-flat.** The published path averaged 0.9915/week; the realised matched 7-day ratio is **1.0573** (480/454) and the 2-week block ratio **1.0187**/week. Both rate ladders turned up. The new path averages **0.9977**/week.
4. **But do not chase the +5.7% week.** Lag-1 autocorrelation of the Mon–Sun weekly case log-innovations is **r₁ ≈ −0.151** over 12 observations (§5.2) — mean-reverting, though only about half as strongly as the Sat–Fri estimate of −0.255. The smoothed matched-weekday trace is **0.9791** (down), the mirror image of last round. The median therefore sits below the newest week, not on it.
5. **The case series is now much better identified than a week ago; the death series is not.** Case 6-week regression residual sd fell 0.0692 → **0.0484**; the level spread across weekday-balanced windows fell 0.0646 → **0.0458**; the six structural trend estimates now agree to sd **0.0135** (was 0.0323). For deaths every one of those moved the *other* way: residual sd 0.0762 → **0.0789**, level spread 0.0271 → **0.0450**, structural spread 0.0126 → **0.0177**. Hence case widths narrow ~11% and death widths barely move.

**What I changed as a result.** (1) λ₀ 63.6 → **67.4**; (2) λ_D 34.3 → **35.3**; (3) case weekly-ratio path 0.987/0.990/0.993/0.996 → **0.995/0.997/0.999/1.000** (geo. mean 0.9915 → 0.9977); (4) death ratio path → **0.998/0.999/1.000/1.000** (0.9947 → 0.9993); (5) same-window death:case ratio 0.530→0.524 lowered to **0.525→0.522**; (6) case base σ narrowed **7.7–13.2%**, death base σ moved **+3.2% to −2.4%**; (7) ρ 0.75 → **0.78**; (8) the weekly grid re-cut to **Mon–Sun**, now exactly aligned with the forecast windows, so the innovation sd is measured on the aligned grid for the first time; (9) the pro-rata provisional scorer is **not used at all** this round — every scored target is final; (10) **retained judgements:** the 07-22 dump stays in the anchor and out of every forward rate; all rate statistics are gap-immune cumulative differences; the anti-whipsaw rule is retained and applied symmetrically; φ is retained unchanged; the 0.945/1.058 skew is retained; the three-method death blend with weights 1/1/0.5 is retained; **no turning point is imposed**.

---

## 4. The data window used

**Daily flow, 11-22 → 11-29** (all curated; no fallback or conflict entries for 11-23 … 11-28; 11-29's fallback contributed nothing):

| date | wkday | cases | Δ | deaths | Δ | recovered | Δ | isolation |
|---|---|---|---|---|---|---|---|---|
| 11-22 | Sun | 11886 | — | 5832 | — | 3282 | — | 2124 |
| 11-23 | Mon | 11955 | +69 | 5867 | +35 | 3307 | +25 | 1161 |
| 11-24 | Tue | 12021 | +66 | 5904 | +37 | 3332 | +25 | 1092 |
| 11-25 | Wed | 12089 | +68 | 5943 | +39 | 3349 | +17 | 1248 |
| 11-26 | Thu | 12176 | +87 | 5978 | +35 | 3363 | +14 | 1183 |
| 11-27 | Fri | 12254 | +78 | 6025 | +47 | 3387 | +24 | 1160 |
| 11-28 | Sat | 12318 | +64 | 6056 | +31 | 3406 | +19 | 1222 |
| **11-29** | **Sun** | **12366** | **+48** | **6082** | **+26** | **3421** | **+15** | **1194** |

Increment check (cases): 69 + 66 + 68 + 87 + 78 + 64 + 48 = **480** = 12366 − 11886 ✔. Deaths: 35 + 37 + 39 + 35 + 47 + 31 + 26 = **250** = 6082 − 5832 ✔. Recovered: 25 + 25 + 17 + 14 + 24 + 19 + 15 = **139** = 3421 − 3282 ✔.

**Complete Mon–Sun weekly totals** (cumulative differences at Sunday endpoints; every blank or missing day falls strictly inside a week, never on an endpoint, so every total is exact):

| week (Mon–Sun) | cases | ratio | deaths | ratio | deaths/cases |
|---|---|---|---|---|---|
| 08-31 → 09-06 | 586 | — | 276 | — | 0.4710 |
| 09-07 → 09-13 | 572 | 0.976 | 284 | 1.029 | 0.4965 |
| 09-14 → 09-20 | 475 | 0.830 | 222 | 0.782 | 0.4674 |
| 09-21 → 09-27 | 383 | 0.806 | 192 | 0.865 | 0.5013 |
| 09-28 → 10-04 | 487 | 1.272 | 224 | 1.167 | 0.4600 |
| 10-05 → 10-11 | 463 | 0.951 | 233 | 1.040 | 0.5032 |
| 10-12 → 10-18 | 486 | 1.050 | 221 | 0.948 | 0.4547 |
| 10-19 → 10-25 | 508 | 1.045 | 285 | 1.290 | 0.5610 |
| 10-26 → 11-01 | 472 | 0.929 | 239 | 0.839 | 0.5064 |
| 11-02 → 11-08 | 458 | 0.970 | 228 | 0.954 | 0.4978 |
| 11-09 → 11-15 | 442 | 0.965 | 239 | 1.048 | 0.5407 |
| 11-16 → 11-22 | 454 | 1.027 | 239 | 1.000 | 0.5264 |
| **11-23 → 11-29** | **480** | **1.057** | **250** | **1.046** | **0.5208** |

Sunday endpoint values used, all read directly from the CSV: V(08-30) = 6100/2950, V(09-06) = 6686/3226, V(09-13) = 7258/3510, V(09-20) = 7733/3732, V(09-27) = 8116/3924, V(10-04) = 8603/4148, V(10-11) = 9066/4381, V(10-18) = 9552/4602, V(10-25) = 10060/4887, V(11-01) = 10532/5126, V(11-08) = 10990/5354, V(11-15) = 11432/5593, V(11-22) = 11886/5832, V(11-29) = 12366/6082. The week 10-05 → 10-11 spans the two rows (10-07, 10-08) whose confirmed columns are **blank**, and the week 11-02 → 11-08 spans the **missing 11-02 row**; both weeks' endpoints are observed, so both totals are exact.

**Trailing-7-day totals**, V(d) − V(d−7), over the anchor week and the week before:

| ending | 11-16 | 11-17 | 11-18 | 11-19 | 11-20 | 11-21 | 11-22 | 11-23 | 11-24 | 11-25 | 11-26 | 11-27 | 11-28 | 11-29 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| cases | 462 | 499 | 483 | 469 | 446 | 445 | 454 | 451 | 408 | 409 | 453 | 492 | 497 | **480** |
| deaths | 243 | 245 | 244 | 247 | 243 | 242 | 239 | 237 | 226 | 228 | 226 | 250 | 246 | **250** |

Cases, anchor week: 11955 − 11504 = 451; 12021 − 11613 = 408; 12089 − 11680 = 409; 12176 − 11723 = 453; 12254 − 11762 = 492; 12318 − 11821 = 497; 12366 − 11886 = 480. Deaths: 5867 − 5630 = 237; 5904 − 5678 = 226; 5943 − 5715 = 228; 5978 − 5752 = 226; 6025 − 5775 = 250; 6056 − 5810 = 246; 6082 − 5832 = 250.

**Matched-weekday comparison (all seven days on each side; no drops needed this round):**
- Cases: anchor week sum 451 + 408 + 409 + 453 + 492 + 497 + 480 = **3190**, mean **455.71**. Prior week (ending 11-16…11-22) 462 + 499 + 483 + 469 + 446 + 445 + 454 = **3258**, mean **465.43**. Smoothed ratio **0.9791**.
- Deaths: anchor week 237 + 226 + 228 + 226 + 250 + 246 + 250 = **1663**, mean **237.57**. Prior week 243 + 245 + 244 + 247 + 243 + 242 + 239 = **1703**, mean **243.29**. Smoothed ratio **0.9765**.

**This is the exact mirror of last round and it is the most important nuance here.** The endpoint week is up sharply (+5.7% cases, +4.6% deaths) while the smoothed trace is down ~2%. The reason is identifiable: the **+109-case day on 11-17** sits in the *prior* window and inflates its mean, and the anchor week's trailing-7 readings dip hard mid-week (408, 409) before recovering (492, 497, 480). **My reading is that the underlying case level has moved up to roughly 455–480/week from ~442–454 — a genuine but modest rise — and that the 480 endpoint overstates it slightly.** That reading is what puts the +1 median at 471: above the 2-week mean (467) and the anchor-week trailing-7 mean (455.7), below the endpoint week (480).

---

## 5. Cases — level and growth, with arithmetic

### 5.1 Level at the anchor (2026-11-29)

Weekday-balanced windows ending at the anchor, V(11-29) − V(11-29 − k):

| k (days) | window | new cases | per day |
|---|---|---|---|
| 28 | 11-02 → 11-29 | 1834 | 65.500 |
| 21 | 11-09 → 11-29 | 1376 | 65.524 |
| 14 | 11-16 → 11-29 | **934** | **66.714** |
| 7 | 11-23 → 11-29 | **480** | **68.571** |

Cross-check against the weekly table: 934 = 454 + 480 ✔; 1376 = 442 + 454 + 480 ✔; 1834 = 458 + 442 + 454 + 480 ✔.

**λ₀ = 67.4 cases/day = 471.8/week at 2026-11-29.** Same blend as the last seven rounds: 0.5 × 68.5714 + 0.3 × 66.7143 + 0.2 × 65.5238 = 34.28570 + 20.01429 + 13.10476 = **67.40475** → **67.4**. Taken as-is, no discretionary rounding. **Level spread:** ln(68.571/65.500) = ln(1.046885) = 0.046885 − 0.001099 + 0.0000344 = **0.0458**, down from last round's 0.0646 — the four window readings now agree to within 4.7%, and the ordering is monotone increasing with recency, which is the signature of a level that has stepped up rather than one that is noisy.

**Rate ladders, Sunday-ending (the key new evidence).** 14-day: 11-01 **70.000** (980/14, 980 = 10532 − 9552), 11-08 **66.429** (930/14), 11-15 **64.286** (900/14), 11-22 **64.000** (896/14), **11-29 66.714** (934/14) — **up 4.2%, the first rise in four steps**. 28-day: 11-01 **68.893** (1929/28), 11-08 **68.714** (1924/28), 11-15 **67.143** (1880/28), 11-22 **65.214** (1826/28), **11-29 65.500** (1834/28) — **up 0.4%, also the first rise in four steps**.

### 5.2 Trend estimates and the noise structure

All blocks are gap-immune cumulative differences ending at the anchor; only multiples of 7 days are weekday-balanced, so those are the ones used.

- **2-week blocks:** 11-16 → 11-29 = 934; 11-02 → 11-15 = 900 (= 458 + 442 ✔). Ratio 934/900 = 1.037778; ln = 0.037778 − 0.000714 + 0.0000180 = 0.037082; /2 = 0.018541 → **1.0187**/week.
- **3-week blocks:** 11-09 → 11-29 = 1376; 10-19 → 11-08 = 10990 − 9552 = 1438 (= 508 + 472 + 458 ✔). Ratio 1376/1438 = 0.956885; ln = −0.044071; /3 = −0.014690 → **0.9854**/week.
- **4-week blocks:** 11-02 → 11-29 = 1834; 10-05 → 11-01 = 10532 − 8603 = 1929 (= 463 + 486 + 508 + 472 ✔). Ratio 1834/1929 = 0.950752; ln = −0.050501; /4 = −0.012625 → **0.9875**/week.
- **12-step endpoint trend:** (480/586)^(1/12); ln(0.819113) = −0.199534; /12 = −0.0166278 → **0.9835**/week.
- **6-week log-linear regression** on Mon–Sun totals (508, 472, 458, 442, 454, 480), t = 0…5. ln = 6.230481, 6.156979, 6.126869, 6.091310, 6.118097, 6.173786; Σ = 36.897522, mean = **6.1495870**; Σ(t−2.5)² = 17.5. Deviations +0.080894, +0.007392, −0.022718, −0.058277, −0.031490, +0.024199 (Σ ≈ 0 ✔). Σ(t−2.5)·dev = −0.202235 − 0.011089 + 0.011359 − 0.029138 − 0.047236 + 0.060498 = **−0.217841**; slope = −0.217841/17.5 = **−0.0124481** → **0.98763**/week.
- **Regression residual sd.** Residuals +0.049774, −0.011280, −0.028942, −0.052053, −0.012818, +0.055319 (Σ ≈ 0 ✔); Σr² = **0.00937633**; /4 = 0.00234408 → **sd = 0.0484/week** (was 0.0692). Slope SE = 0.0484/√17.5 = 0.0484/4.183300 = 0.011574; t₄ = 2.776 → ±0.032130 → slope CI [−0.044578, +0.019682] → **weekly-ratio 95% CI [0.9564, 1.0199]** — still straddling 1.0, and tighter than last round's [0.9313, 1.0209].
- **4-week regression** (458, 442, 454, 480), t = 0…3: ln mean 6.1275154; deviations −0.000647, −0.036205, −0.009419, +0.046271; Σ(t−1.5)² = 5; Σ(t−1.5)·dev = 0.000970 + 0.018103 − 0.004709 + 0.069406 = **0.083569**; /5 → slope **+0.0167138** → **1.0169**/week.
- **3-week regression** (442, 454, 480): slope = [(−1)(−0.036421) + (1)(0.046055)]/2 = 0.082476/2 = **0.0412379** → **1.0421**/week.
- **Smoothed matched-weekday trailing-7 week-on-week** (§4): 465.43 → 455.71 = **0.9791**/week.
- **Newest matched window:** 480/454 = **1.0573**.

**Noise structure.** The twelve week-to-week log changes of the Mon–Sun case series are −0.024181, −0.185824, −0.215280, +0.240229, −0.050535, +0.048483, +0.044273, −0.073502, −0.030110, −0.035558, +0.026787, +0.055692. Sum = −0.199526 (= ln(480/586) ✔); mean = **−0.0166272** (= the 0.9835/week trend ✔). Σ(d − mean)² = **0.1541103**, /11 → **innovation sd = 0.1184 per week on the aligned grid**. Lag-1: Σ of the eleven consecutive deviation products = **−0.023213** → autocovariance −0.00193442; r₁ = −0.00193442/0.01284253 = **−0.151**.

*On grid choice and the innovation sd.* For the first time this autumn the measured grid **is** the forecast grid (all four windows are Mon–Sun). The Mon–Sun estimate (0.1184) is the lowest of the three measured grids (Sun–Sat 0.1211, Sat–Fri 0.1539). I do **not** take it alone — a single alignment is one sample of the same underlying shock and the Sat–Fri number shows how much alignment can matter — but I do privilege it: variance-average with weights 2 : 1 : 1 → (2 × 0.0140115 + 0.0146652 + 0.0236852)/4 = 0.0663734/4 = 0.0165933 → **σ_noise = 0.1288**, down from 0.1385. This is the largest single driver of the case width cut in §7.2, and it is a genuine measurement improvement, not a discretionary narrowing.

**Synthesis — six structurally distinct, window-diverse estimates:** 12-step endpoint trend **0.9835**, 4-week blocks **0.9875**, 3-week blocks **0.9854**, 6-week fit **0.9876**, 4-week fit **1.0169**, smoothed matched-weekday momentum **0.9791**. Sum = 5.9400; simple mean = **0.9900**; sd of the six = √(0.0009157/5) = **0.0135** (was 0.0323 — much better agreement). The 2-week blocks (1.0187), the 3-week fit (1.0421) and the newest matched window (1.0573) sit outside the cluster and are used as references.

**Central call: weekly ratios 0.995 / 0.997 / 0.999 / 1.000**, geometric mean = e^((−0.0050125 − 0.0030045 − 0.0010005 + 0)/4) = e^(−0.0090175/4) = e^(−0.0022544) = **0.9977/week**. Four judgement calls, each named:

1. **The central ratio sits about three-quarters of the way from the structural mean (0.9900) to flat**, rather than the half-way shading of the last three rounds. Geometric half-way would be e^(ln(0.9900)/2) = **0.9950**; three-quarters is e^(0.75 × ln 0.9900) = e^(−0.0075377) = **0.99249**… and the published path's geometric mean (0.9977) is in fact *above* even that, roughly four-fifths of the way measured on the 0.9900–1.0000 interval. I shade further up than the standing rule for two reasons that are specific to this round: (a) **all three reference estimates outside the cluster are above 1.0** (1.0187, 1.0421, 1.0573) and the two *inside* it that are below 1.0 by most — the 12-step endpoint trend (0.9835) and the 6-week fit (0.9876) — have base windows containing the September 586/572 weeks and the 508 week respectively, i.e. they are measuring declines that have already finished; and (b) **the scoring in §3 says unambiguously that half-way shading was still too steep**: six of seven 11-29 targets landed above the 60th percentile.
2. **But the ratio stays at or just below 1.0, not above it.** Three pieces of evidence hold it there: the smoothed matched-weekday trace is **0.9791** (down); r₁ = **−0.151** says the +5.7% week is partly transient; and four of the six structural estimates are still below 1.0. I do not convert a three-week rise (442 → 454 → 480) into a growth regime on twelve weekly observations.
3. **The path flattens with horizon (0.995 → 1.000)** rather than steepening. The short-window evidence is the up-side (2-week blocks 1.0187, 3-week fit 1.0421); the medium-window evidence is the down-side (6-week fit 0.9876, 12-step 0.9835); the natural reconciliation starts a touch below flat — honouring the anti-whipsaw shrink of the newest week — and reverts to flat.
4. **I do not impose a turning point.** There is no decreed peak, floor, plateau or end date. The path is near-flat because the fitted trend is near-flat. Equally I do not declare growth: the published 90% band at +4 runs **362–623** new cases/week, spanning "the plateau breaks downward to ~360/week" and "the rise continues to well above the October peak".

**Intervention effects.** The repository contains no vaccination-coverage series, no deployment record of any medical countermeasure, no response-capacity indicator and no narrative source. I therefore cannot attribute the plateau, the late-September dip, the October uptick, the November step-down or this round's renewed rise to any specific pharmaceutical or non-pharmaceutical intervention, and I neither add a step-change for one nor exclude one within the forecast window. The forecast encodes the observed trajectory empirically through the ratio sequence and attributes it to nothing. This is a limitation of the evidence, stated rather than filled.

### 5.3 Central path for cases — piecewise-exponential integration

λ₀ = **67.4 cases/day** at 11-29. Weekly ratios **0.995 / 0.997 / 0.999 / 1.000** applied to days 0–7, 7–14, 14–21, 21–28; per-day exponent a = ln(r)/7.

g_k = ln r_k: g₁ = **−0.0050125**, g₂ = **−0.0030045**, g₃ = **−0.0010005**, g₄ = **0**.
a_k = g_k/7: a₁ = **−0.00071607**, a₂ = **−0.00042921**, a₃ = **−0.00014293**, a₄ = **0**.
Segment integral from boundary rate R over length L = 7: R × (e^(7a) − 1)/a = R × (r − 1)/a (and R × 7 when a = 0).

| window | days | boundary R | factor | new cases |
|---|---|---|---|---|
| +1 (11-30 → 12-06) | 0–7 | 67.4000 | 6.982544 | **470.62** |
| +2 (12-07 → 12-13) | 7–14 | 67.0630 | 6.989513 | **468.74** |
| +3 (12-14 → 12-20) | 14–21 | 66.8618 | 6.996474 | **467.80** |
| +4 (12-21 → 12-27) | 21–28 | 66.7949 | 7.000000 | **467.56** |

Boundary rates: R(0) = 67.4000; R(7) = 67.4000 × 0.995 = **67.0630**; R(14) = 67.0630 × 0.997 = **66.8618**; R(21) = 66.8618 × 0.999 = **66.7949**; R(28) = 66.7949 × 1.000 = 66.7949.
Worked check of the +1 factor: (0.995 − 1)/(−0.00071607) = 0.005/0.00071607 = **6.982544**; × 67.4 = 467.830 + 2.793 = **470.623** ✔ (= 67.23/day, 0.25% below λ₀ and 1.9% below the last complete week's 68.57/day).

**Case medians (new): 471 / 469 / 468 / 468.** Total over 28 days = 470.62 + 468.74 + 467.80 + 467.56 = **1874.72** (mean 66.95/day, just below λ₀ = 67.4 ✔).
**Case medians (cumulative):** 12366 + 471 = **12837** → 13306 → 13774 → **14242** (= 12366 + 1876 ✔, where 1876 = 471 + 469 + 468 + 468).

**Sanity benchmark.** The mean of the last six Mon–Sun weeks is 2814/6 = **469.0**. The published median path (471, 469, 468, 468) is, to within half a case, "the six-week mean continues" — which is the most defensible plain-language statement of a plateau that is currently drifting up at its short end and down at its long end. Against the last two observed weeks (454, 480), the 14-day mean 467.0, the 21-day mean 458.7 and the 28-day mean 458.5, the path starts just above the 14-day mean and stays there.

**Scenario bracket over the 28-day horizon** (integrals from λ₀ = 67.4/day):

| scenario | new cases | cumulative at 12-27 |
|---|---|---|
| growth at the newest matched window 1.0573/week | ≈ 2021 | ≈ 14387 |
| growth at the 3-week fit 1.0421/week | ≈ 1993 | ≈ 14359 |
| growth at the 2-week blocks 1.0187/week | ≈ 1949 | ≈ 14315 |
| growth at the 4-week fit 1.0169/week | ≈ 1946 | ≈ 14312 |
| flat at λ₀ = 67.4/day | 1887 | 14253 |
| **published median path (geo. mean 0.9977/week)** | **1875** | **14242** |
| decline at the 6-week fit 0.9876/week | ≈ 1864 | ≈ 14230 |
| decline at the structural mean 0.9900/week | ≈ 1869 | ≈ 14235 |
| decline at the 12-step trend 0.9835/week | ≈ 1855 | ≈ 14221 |
| decline at the smoothed trace 0.9791/week | ≈ 1845 | ≈ 14211 |
| last round's path (0.9915/week from 63.6/day, rescaled) | ≈ 1872 | ≈ 14238 |

The median lands just below a flat continuation and just above the structural-mean path; the bracket before uncertainty spans roughly 1845–2020.

### 5.4 Corroborating indicators

**`national_suspected_cases_in_isolation` — the surge has reversed, and it did not deliver confirmations.** Mon–Sun weekly means: 11-09…11-15 = (651 + 981 + 1676 + 1538 + 1055 + 1681 + 1681) = 9263/7 = **1323.3**; 11-16…11-22 = (1743 + 1743 + 1722 + 2079 + 2036 + 2208 + 2124) = 13655/7 = **1950.7**; 11-23…11-29 = (1161 + 1092 + 1248 + 1183 + 1160 + 1222 + 1194) = 8260/7 = **1180.0**. The pool rose ~1015 → 1323 → 1951 over three weeks and then fell **39.5%** in one week, back below where it started.

Last round I recorded three readings I could not separate — (a) a genuine detection/isolation surge, (b) a confirmation backlog, (c) a reporting artefact or carry-forward — and resolved them into right-tail width rather than the median. **The resolution is now partly visible and it was mostly (c), with a little of (a).** The 61% pool rise in the week ending 11-22 was followed by a confirmation rise of only +5.7% (454 → 480) — far too small for mechanism (b) to have been dominant — and the pool then collapsed without any confirmation spike, which is what a carried-forward or redefined series does, not what a real isolation cohort does. **I therefore do not treat the collapse as a leading indicator of falling confirmations either**, and I remove the extra right-tail cushion the surge earned last round. This is one of the two reasons case widths come down (§7.2); it cuts both ways and is deliberately not allowed to move the median in either direction.

**`national_cumulative_recovered_cases`:** 3109 (11-15) → 3282 (11-22) → **3421 (11-29)**. Mon–Sun weekly recoveries **173, 139** — down after two rising weeks. Weekly resolved-outcome CFR: 239/(239 + 173) = 0.580; **250/(250 + 139) = 0.643** — up, i.e. a larger share of resolved confirmed cases is being reported as a death this week.

**Unresolved confirmed pool** (cases − deaths − recovered): 11432 − 5593 − 3109 = **2730** (11-15); 11886 − 5832 − 3282 = **2772** (11-22); 12366 − 6082 − 3421 = **2863** (11-29). Weekly increments **+42, +91**. The pool's growth had halved for two straight weeks through 11-20; it has now more than doubled again, because new confirmations (480) are outrunning resolved outcomes (250 + 139 = 389) by the widest margin in a month. That re-opens, modestly, the outcome-reporting-lag argument for a death path that declines more slowly than the case path — which is exactly how the death ratio path is set in §6 (0.9993 vs 0.9977).

**Report revision and parser risk.** `outdated_INSP_reports.csv` records five republications, the latest moved 2026-10-05 — a **seventh clean week**. The conflict register has produced no new entries after 11-06 — three clean weeks. The anchor is curated-corroborated for the third round running, with the **shortest reporting lag of the autumn (2 days)**. All four point the same way and are the second reason for the width cut.

---

## 6. Deaths — level, growth and CFR reasoning (arithmetic)

**Level at the anchor.** Windows ending 11-29 (all endpoints observed):

| k | new deaths | per day |
|---|---|---|
| 28 | 6082 − 5126 = 956 | 34.143 |
| 21 | 6082 − 5354 = 728 | 34.667 |
| 14 | 6082 − 5593 = **489** | **34.929** |
| 7 | 6082 − 5832 = **250** | **35.714** |

Cross-check: 489 = 239 + 250 ✔; 728 = 239 + 239 + 250 ✔; 956 = 228 + 239 + 239 + 250 ✔.

**λ_D = 35.3 deaths/day = 247.1/week**, by the same blend as cases: 0.5 × 35.7143 + 0.3 × 34.9286 + 0.2 × 34.6667 = 17.85715 + 10.47858 + 6.93334 = **35.26907** → **35.3**. Internal check: λ_D/λ₀ = 35.3/67.4 = **0.5237**, sitting inside the very tight band of same-window aggregates (7-day 250/480 = 0.5208; 14-day 489/934 = 0.5236; 21-day 728/1376 = 0.5291; 28-day 956/1834 = 0.5213) ✔. **Level spread:** ln(35.714/34.143) = ln(1.046012) = **0.0450**, up from last round's exceptionally tight 0.0271 — the death level is less well identified than a week ago, the mirror of what happened to cases.

**Death growth.**
- **2-week blocks:** 489 vs 467 (= 228 + 239). Ratio 1.047109; ln = 0.046034; /2 → **1.0233**/week.
- **3-week blocks:** 728 vs 752 (= 285 + 239 + 228). Ratio 0.968085; ln = −0.032435; /3 → **0.9892**/week.
- **4-week blocks:** 956 vs 978 (= 233 + 221 + 285 + 239). Ratio 0.977505; ln = −0.022752; /4 → **0.9943**/week.
- **12-step endpoint trend:** (250/276)^(1/12); ln(0.905797) = −0.098939; /12 → **0.9918**/week.
- **6-week log-linear regression** on Mon–Sun totals (285, 239, 228, 239, 239, 250): ln = 5.652489, 5.476464, 5.429345, 5.476464, 5.476464, 5.521461; Σ = 33.032687, mean **5.5054477**. Deviations +0.147041, −0.028984, −0.076102, −0.028984, −0.028984, +0.016013 (Σ ≈ 0 ✔). Σ(t−2.5)·dev = −0.367603 + 0.043476 + 0.038051 − 0.014492 − 0.043476 + 0.040033 = **−0.304011**; slope = −0.304011/17.5 = **−0.0173721** → **0.98278**/week. Residuals +0.103611, −0.055042, −0.084788, −0.020298, −0.002926, +0.059443; Σr² = **0.02490806**; /4 → **sd = 0.0789/week** (was 0.0762 — slightly *worse*). Slope SE = 0.0789/4.18330 = 0.018861; t₄ = 2.776 → ±0.052358 → ratio CI **[0.9326, 1.0356]**.
- **4-week regression** (228, 239, 239, 250): Σ(t−1.5)·dev = 0.069882 − 0.000265 + 0.000265 + 0.068291 = 0.138173; /5 → slope **+0.0276347** → **1.0280**/week.
- **3-week regression** (239, 239, 250): slope = (5.521461 − 5.476464)/2 = **0.0224987** → **1.0228**/week.
- **Matched newest window:** 250/239 = **1.0460**. **Smoothed matched-weekday trace:** 237.57/243.29 = **0.9765**.
- **Innovation sd.** The twelve Mon–Sun weekly log changes are +0.028574, −0.246297, −0.145182, +0.154151, +0.039394, −0.052874, +0.254326, −0.176026, −0.047117, +0.047119, 0.000000, +0.044999; sum −0.098933 ✔; mean −0.0082444 ✔; Σ(d − mean)² = 0.2119829, /11 → **sd = 0.1388/week** on the aligned grid. Variance-average with the other two grids (0.1433, 0.1699) at weights 2 : 1 : 1 → (0.03854234 + 0.02053489 + 0.02886601)/4 = 0.02198581 → **σ_noise,D = 0.1483**; ratio to the case value 0.1483/0.1288 = **1.151**.

Structural mean of the five window-diverse estimates (12-step 0.9918, 4-week blocks 0.9943, 6-week fit 0.9828, 3-week blocks 0.9892, 4-week fit 1.0280) = 4.9861/5 = **0.9972**; sd of the five = √(0.0012575/4) = **0.0177**.

**Crude cumulative CFR:** 5593/11432 = 0.48924 (11-15) · 5832/11886 = 0.49066 (11-22) · **6082/12366 = 0.49183 (11-29)** — still rising, but the step has slowed to ~0.12pp/week from ~0.2pp.

**Same-window death:case ratio (Mon–Sun weeks):** 0.5610, 0.5064, 0.4978, 0.5407, 0.5264, **0.5208**. Six-week mean = 3.1531/6 = **0.52552**; last three = **0.52930**. Aggregates ending at the anchor: 7-day **0.5208**, 14-day **0.5236**, 21-day **0.5291**, 28-day **0.5213** — a 0.83pp spread, the tightest set of aggregates this file has produced. **Point estimate 0.525, working band [0.48, 0.57].** The drifting path is set at **0.525 / 0.524 / 0.523 / 0.522**: on the 14-day aggregate (0.5236), between the 7-day (0.5208) and 21-day (0.5291), essentially on the six-week mean (0.52552), with the same very slight downward drift used in previous rounds. (Last round it was 0.530 → 0.524; the realised newest week was 0.5208, so a ~0.5pp cut is warranted — a much smaller correction than last round's 1.7pp raise.)

**Lagged (1-week) death:case ratio** — deaths in week t against cases in week t−1: 0.4773 (221/463), 0.5864 (285/486), 0.4705 (239/508), 0.4831 (228/472), 0.5218 (239/458), 0.5407 (239/442), **0.5507** (250/454). Mean of seven = 3.6305/7 = **0.51864** → use **0.519**. As in every prior round the lagged ratio is noisier than the same-window ratio (range 0.471–0.586 against 0.498–0.561), confirming that reported deaths in this series behave close to contemporaneously with confirmations. Down-weighted accordingly.

**Resolved-outcome CFR (at the anchor):** 6082/(6082 + 3421) = 6082/9503 = **0.64001**. **Unresolved confirmed pool at 11-29 = 2863 cases**, which at that eventual ratio alone owes **≈ 1832 further deaths** (2863 × 0.64001 = 1832.4). This is why a *collapse* in reported deaths is implausible and why the lower death tail, though wide, stays far from zero.

**Central path — three methods, then a blend.**

- *(A) Same-window ratio 0.525 → 0.524 → 0.523 → 0.522 on the unrounded case medians* (windows match exactly, 7 days each): 470.6235 × 0.525 = **247.08**; 468.7377 × 0.524 = **245.62**; 467.7972 × 0.523 = **244.66**; 467.5650 × 0.522 = **244.07**. Total **981.43**.
- *(B) Direct death-series extrapolation* from λ_D = 35.3/day at the death ratio path **0.998 / 0.999 / 1.000 / 1.000** (geometric mean e^(−0.0030025/4) = **0.9993**/week). g: −0.0020020, −0.0010005, 0, 0; a: −0.00028600, −0.00014293, 0, 0. Factors 6.993007, 6.996474, 7.000000, 7.000000; boundary rates 35.3000, 35.2294, 35.1942, 35.1942 → **246.85**, **246.48**, **246.36**, **246.36**. Total **986.05**. (This path declines more slowly than the case path, as in every prior round. It rests on the death structural mean (0.9972) sitting above the case structural mean (0.9900), and on the unresolved pool's growth having more than doubled this week (+42 → +91), the signature of outcome-reporting lag re-opening.)
- *(C) Lagged ratio 0.519 on the case path shifted back one window.* +1 ← observed cases in the 7 days before the window (the anchor week, 480) → 480 × 0.519 = **249.12**. +2 ← forecast +1 cases (470.62) → **244.25**. +3 ← +2 cases (468.74) → **243.27**. +4 ← +3 cases (467.80) → **242.79**. Total **979.43**.

The three bracket **979–986** — the tightest three-method bracket of any round. Blend with weights **1 / 1 / 0.5** (A and B are the structurally distinct extremes — "deaths follow cases" vs "deaths follow their own series"; C shares its case input with A and is the noisier alignment):

+1 = (247.08 + 246.85 + 0.5 × 249.12)/2.5 = 618.49/2.5 = **247.40**
+2 = (245.62 + 246.48 + 0.5 × 244.25)/2.5 = 614.23/2.5 = **245.69**
+3 = (244.66 + 246.36 + 0.5 × 243.27)/2.5 = 612.65/2.5 = **245.06**
+4 = (244.07 + 246.36 + 0.5 × 242.79)/2.5 = 611.82/2.5 = **244.73**

**Death medians (new): 247 / 246 / 245 / 245** (total 983). **Cumulative:** 6082 → **6329** → **6575** → **6820** → **7065**.

| horizon | new deaths | per day | cum. deaths | implied same-window ratio | implied cum. CFR |
|---|---|---|---|---|---|
| +1 | **247** | 35.3 | 6329 | 247/471 = 0.5244 | 6329/12837 = 0.4930 |
| +2 | **246** | 35.1 | 6575 | 246/469 = 0.5245 | 6575/13306 = 0.4941 |
| +3 | **245** | 35.0 | 6820 | 245/468 = 0.5235 | 6820/13774 = 0.4951 |
| +4 | **245** | 35.0 | 7065 | 245/468 = 0.5235 | 7065/14242 = 0.4961 |

Implied same-window ratios 0.5235–0.5245 sit on the 14-day aggregate (0.5236), inside the 0.5208–0.5291 aggregate band ✔. Implied cumulative CFR rises very gently, 0.4930 → 0.4961, from the current 0.49183 — continuing the observed ~0.12pp/week drift; it stays far below the 0.64001 resolved-outcome ratio ✔.

**Floor/ceiling sanity:** the +1 median is 35.3/day against 35.71 over the last complete week, 34.93 over 14 days, 34.67 over 21 and 34.14 over 28 — i.e. "most of the newest week's 4.6% rise is real level, a little is noise". The +1 median is a **1.2% shrinkage** on the realised week (247.4 vs 250), much smaller than last round's −3.7%, because the matched-weekday trace and the endpoint week disagree less for deaths than for cases. **Capacity sanity:** the whole 28-day median death total (983) is well under the ~1832 owed by the unresolved pool alone, so no path here requires newly reported cases to die.

---

## 7. Joint distribution, dependence, and interval construction

### 7.1 The one joint distribution, and why ρ goes back up to 0.78

I model a single predictive distribution over the four increments as **a shared level-and-trend factor plus window-specific noise**, and read off its marginals. Each path draws (i) a level multiplier on λ₀/λ_D, (ii) a weekly-trend multiplier, both applying to *all four* windows, plus (iii) an independent window-specific shock. The dominant uncertainties — where the current rate really is (the weekday-balanced window readings span ln(68.571/65.500) = 0.0458 for cases and ln(35.714/34.143) = 0.0450 for deaths) and how fast the trend actually runs (clean structural estimates span 0.979–1.017 for cases, with references out to 1.057; regression CI [0.9564, 1.0199]) — are by construction common to all four windows.

**ρ moves from 0.75 back up to 0.78.** The reason is narrow and empirical: the lag-1 autocorrelation that drove last round's cut to 0.75 was **−0.255 on the Sat–Fri grid**; measured on the **aligned Mon–Sun grid — the grid the forecast windows actually use — it is only −0.151**, close to the Sun–Sat −0.13. Weaker mean reversion means a larger persistent share in each weekly shock, which argues for more dependence between consecutive increments. A variance decomposition with σ_noise = 0.1288, σ_level = 0.050, σ_trend = 0.028 and window mid-points at 0.5 / 1.5 / 2.5 / 3.5 weeks gives shared covariance σ_level² + σ_trend² m_h m_h′: for (+1, +2) 0.0025 + 0.000784 × 0.75 = 0.003088 against √(0.0190800 × 0.0206480) = 0.019848 → **ρ₁₂ ≈ 0.156**; for (+3, +4) 0.0025 + 0.000784 × 8.75 = 0.009360 against √(0.0237840 × 0.0284880) = 0.026026 → **ρ₃₄ ≈ 0.36**. As in prior rounds I do **not** go to the decomposition's values, for the same two stated reasons: the decomposition treats the whole measured weekly innovation as transient (part of each shock is a persistent level shift — the October step up, the November step down and now this step up all demonstrate that), and the published σ carries a cushion above the decomposition (§7.2) which is level/trend-like in character and therefore shared. **ρ = 0.78 remains the most contestable technical choice after the median trend**; relative to ρ = 0.75 it widens the +4 cumulative 90% interval by about 1.5%.

**Quantiles do not add.** At +1 the cumulative quantile is exactly anchor + the matching `new` quantile (one increment, monotone mapping). At +2…+4 I take the running sum of each quantile's deviation from the median and shrink it, because a sum of imperfectly-correlated deviations has smaller spread than the arithmetic sum of individual spreads. With approximately equal per-window spreads and uniform ρ = 0.78, sd(Σ_h)/Σs = √(h + h(h−1)ρ)/h = √1/1 = **1.0000**, √3.56/2 = 1.886796/2 = **0.943398**, √7.68/3 = 2.771281/3 = **0.923760**, √13.36/4 = 3.655133/4 = **0.913783** for h = 1…4. Per-window one-sd spreads are unusually close to equal this round (cases 470.6 × 0.131 = 62, 468.7 × 0.138 = 65, 467.8 × 0.150 = 70, 467.6 × 0.165 = 77; deaths 40, 42, 45, 50) because all four windows are the same length — the first round where the uniform-shrink approximation is near-exact.

Worked example (cases, lo90): per-window deviations from the published medians are 384 − 471 = −87, 378 − 469 = −91, 371 − 468 = −97, 362 − 468 = −106; running sums −87, −178, −275, −381; shrunk by 1.0000 / 0.943398 / 0.923760 / 0.913783 → −87, −167.9 → −168, −254.0 → −254, −348.2 → −348; added to the median cumulatives 12837, 13306, 13774, 14242 → **12750, 13138, 13520, 13894**. Every cumulative cell in the CSV is built this way (the +1 cumulative, with shrink 1.0000, is identically anchor + the +1 `new` quantile).

### 7.2 Width calibration

Each `new` increment is distributed about its median as median × exp(±φ(|z|) · σ · |z|), with σ = σ_L below the median and σ_R above. Percentile-to-z: 5th −1.6449, 10th −1.2816, 15th −1.0364, 20th −0.8416, 25th −0.6745, 30th −0.5244, 35th −0.3853, 40th −0.2533, 45th −0.1257, mirrored above.

**The shoulder-fattening factor φ** (retained unchanged) runs 1.20 at the 45th/55th, 1.19 at 40/60, 1.17 at 35/65, 1.15 at 30/70, 1.13 at 25/75, 1.10 at 20/80, 1.07 at 15/85, 1.04 at 10/90, **1.00 at 5/95**. The effective exponents w = φ·|z| are **0.150840, 0.301427, 0.450801, 0.603060, 0.762185, 0.925760, 1.108948, 1.332864, 1.644900** for the 10%, 20%, …, 90% central intervals.

**Base σ for cases.** Two independent derivations, then a 2:1 blend.
- *Variance decomposition.* Window-specific noise **0.1288** (grid-weighted toward the aligned Mon–Sun measurement, §5.2), down from 0.1385. No length adjustment is needed anywhere this round: all four windows are 7 days. λ₀ level uncertainty **0.050** — slightly above the measured weekday-balanced spread of 0.0458, kept there as a floor because the anchor week (480) is the endpoint of a three-week rise and could partly revert. Trend uncertainty **0.028/week** — above the regression slope SE (0.0116) and above the 0.0135 spread of the six structural estimates, deliberately kept at roughly 2× both, because the three reference estimates outside the cluster (1.0187, 1.0421, 1.0573) show the genuine disagreement is wider than the cluster sd suggests. × weeks to window mid-point (0.5, 1.5, 2.5, 3.5) = 0.014, 0.042, 0.070, 0.098. Root-sum-square → **0.13813, 0.14369, 0.15422, 0.16878**.
- *Regression prediction sd*, s × √(1 + 1/n + k²/Σ(t−t̄)²) with s = 0.0484, n = 6, Σ(t−t̄)² = 17.5 and k = weeks from the regression centre (index 2.5) to each window mid-point (anchor at index 5.5, so 6.0, 7.0, 8.0, 9.0) = 3.5, 4.5, 5.5, 6.5: √-factors 1.366260, 1.524405, 1.701540, 1.892341 → **0.06613, 0.07378, 0.08236, 0.09159**.

2:1 blend (decomposition weighted double, because the innovation sd rests on 12 points per grid while the regression residual sd rests on six): **0.11413, 0.12039, 0.13027, 0.14305**. I publish **cases base σ = 0.131 / 0.138 / 0.150 / 0.165**, i.e. **≈15% above the blend** (0.11413 × 1.15 = 0.1312; 0.12039 × 1.15 = 0.1384; 0.13027 × 1.15 = 0.1498; 0.14305 × 1.15 = 0.1645). Against last round that is a **narrowing of 7.7% / 10.4% / 11.8% / 13.2%**.

The cushion is raised from last round's 5% to **15%** precisely so that the published narrowing is about half of what the raw blend implies (the blend alone fell ~16–21%). Three reasons for damping it: the series has just turned after three down weeks, which is a possible regime change whose direction is unresolved; the structural cluster sd of 0.0135 is *too* tight to be believed when three reference estimates sit 2–4 sd outside it; and the longer-horizon scoring bias of §3.1 — my medium-horizon medians lag level steps in whichever direction they occur — is a trend-uncertainty phenomenon that belongs in the width. Working the other way, and the reason a narrowing happens at all: the measured innovation sd fell to 0.1184 on the aligned grid, the level spread fell to 0.0458, the regression residual sd fell to 0.0484, the +1 window is a clean 7 days rather than 8 or 9, the isolation anomaly resolved without delivering a batch of confirmations (§5.4), the anchor is curated with a 2-day lag, and the shoulder diagnostic is 0 of 16 outside the 90% band against an expected 1.6.

**Base σ for deaths.** Same two derivations with the death numbers.
- *Decomposition:* window noise **0.1483** (grid-weighted, §6); level uncertainty **0.045** (the measured spread, up from 0.025 — the death level genuinely got less well identified); trend **0.032/week** (above the regression SE 0.0189 and the 0.0177 structural spread) × 0.5/1.5/2.5/3.5 = 0.016, 0.048, 0.080, 0.112 → **0.15578, 0.16222, 0.17439, 0.19120**.
- *Regression prediction sd* with s_D = 0.0789 and the same √-factors → **0.10780, 0.12028, 0.13425, 0.14931**.
- 2:1 blend → **0.13979, 0.14824, 0.16101, 0.17723**. With the same 15% cushion: **0.161 / 0.170 / 0.185 / 0.204**. Check against the standing floor of 1.10 × the published case σ (0.1441, 0.1518, 0.1650, 0.1815): the cushioned values exceed it at every horizon, so **the floor does not bind this round** — the death/case σ ratio comes out at 1.23 naturally, above the measured innovation ratio of 1.151, because the death regression residual sd (0.0789) is 1.63× the case one.

Against last round (0.156/0.169/0.187/0.209) the death widths move **+3.2% / +0.6% / −1.1% / −2.4%** — essentially unchanged, which is the correct answer when every death variance input went the opposite way to the case inputs.

Right skew is applied as σ_L = 0.945 × base, σ_R = 1.058 × base (σ_R/σ_L = 1.12), unchanged:

| horizon | cases σ_L | cases σ_R | deaths σ_L | deaths σ_R |
|---|---|---|---|---|
| +1 | 0.123795 | 0.138598 | 0.152145 | 0.170338 |
| +2 | 0.130410 | 0.146004 | 0.160650 | 0.179860 |
| +3 | 0.141750 | 0.158700 | 0.174825 | 0.195730 |
| +4 | 0.155925 | 0.174570 | 0.192780 | 0.215832 |

Why these, and why they grow:

1. **The trend direction is genuinely two-sided.** Both 6-week regression CIs straddle 1.0 (cases [0.9564, 1.0199], deaths [0.9326, 1.0356]), and the estimates split by window length in a clean pattern: short windows above 1.0 (cases 1.0187, 1.0421, 1.0573; deaths 1.0233, 1.0228, 1.0460), medium-to-long windows below (cases 0.9835, 0.9854, 0.9875, 0.9876; deaths 0.9828, 0.9892, 0.9918, 0.9943), and the smoothed traces below (0.9791, 0.9765). The honest state of knowledge is "a plateau that has just stepped up at its short end", and the widths encode that.
2. **Both tails are open, with the right tail slightly fatter.** *Upside:* three weeks of consecutive case rises; both rate ladders turning; every short-window estimate above 1.0; the 117-day-stale 13,393-case investigation pool with the 2026-07-22 dump (+369 cases / +236 deaths) as the only precedent for a batch release; INSP demonstrably republishes reports (five times, though not for seven weeks). *Downside:* the smoothed matched-weekday traces are both down ~2%; r₁ = −0.151 argues the newest week partly reverts; the medium-window fits are all below 1.0; the isolation pool collapsed 39.5%. The modest σ_R/σ_L = 1.12 reflects that the batch-confirmation mechanism has no symmetric counterpart, not a directional view.
3. **Growth with horizon is driven entirely by the trend term**, the only component scaling with distance from the anchor. The 90% width of case `new` runs 207 → 218 → 236 → 261 in absolute counts and **0.440 → 0.465 → 0.504 → 0.558** as a fraction of the median — strictly increasing on both measures, which was not true in any recent round because the +1 window is no longer longer than the others.

Worked example (+1 cases, median 470.6235, σ_L = 0.123795, σ_R = 0.138598): lo90 = 470.6235 × e^(−1.644900 × 0.123795) = 470.6235 × e^(−0.2036252) = 470.6235 × 0.8157678 = 383.92 → **384**; lo50 = 470.6235 × e^(−0.762185 × 0.123795) = 470.6235 × e^(−0.0943527) = 470.6235 × 0.9099618 = 428.25 → **428**; hi50 = 470.6235 × e^(+0.762185 × 0.138598) = 470.6235 × e^(0.1056378) = 470.6235 × 1.1114192 = 523.06 → **523**; hi90 = 470.6235 × e^(1.644900 × 0.138598) = 470.6235 × e^(0.2279780) = 470.6235 × 1.2560549 = 591.13 → **591**. Every other `new` cell in the CSV is the same operation with that horizon's own median and sds.

### 7.3 Reading the bounds

- **+1 cases lo90 = 384/week = 54.9/day**, 0.80 of the last observed week: below every weekly total since the 383 dip week of late September. The "the rise was a blip and the plateau breaks downward" corner.
- **+1 cases hi90 = 591/week = 84.4/day** — above every weekly total in the file since the 615 week of mid-August. The backlog-release corner, kept live by the stale investigation pool.
- **+4 cases lo90 = 362/week = 51.7/day**, −25% on the anchor rate: a sustained ≈0.93/week decline for four straight weeks — faster than anything measured on any window.
- **+4 cases hi90 = 623/week = 89.0/day**, +30% on the anchor rate: the three-week rise continues at roughly its observed pace, which is almost exactly what a full continuation of the newest matched window (1.0573/week) would deliver.
- **+1 deaths lo90 = 193/week = 27.6/day** — below every 7-day death rate observed since early July. Kept non-trivially above zero by the ~1832 deaths owed by the unresolved pool.
- **+1 deaths hi90 = 327/week = 46.7/day**, +31% on the current 35.71/day — the "late-October surge resumes" corner, which the death 4-week fit (1.0280/week) and the 6-week CI's upper limb (1.0356) make available.
- **A full continuation of this week's case momentum** (480 × 1.0573 = 507) sits between hi30 (501) and hi40 (512) at +1 — the **≈66th percentile**, i.e. about a 1-in-3 chance, which is the right pricing when the median deliberately shrinks the newest week toward the mean.
- **A full continuation of this week's death momentum** (250 × 1.0460 = 262) sits between hi20 (260) and hi30 (267) at +1 — the **≈61st percentile**.
- **CFR coherence at +4:** hi90 deaths 7395 / hi90 cases 14736 = 0.5018; median 7065/14242 = 0.4961; lo90 6847/13894 = 0.4928. All near the ~0.524 incremental ratio applied to a lower cumulative base, and far below the 0.64001 resolved ceiling. Upper-tail capacity: the +4 hi90 death increment is 7395 − 6082 = **1313**, against ~1832 owed by the unresolved pool alone — feasible.

### 7.4 Published widths (for audit)

- cases new — 90%: 207, 218, 236, 261 · 50%: 95, 100, 108, 119
- cases cumulative — 90%: 207, 400, 611, 842 · 50%: 95, 184, 280, 386
- deaths new — 90%: 134, 141, 154, 171 · 50%: 62, 65, 70, 77
- deaths cumulative — 90%: 134, 260, 396, 548 · 50%: 62, 120, 182, 251

Cumulative widths are strictly increasing with horizon for both metrics; `new` widths are strictly increasing too, in both absolute and relative terms (cases 0.440, 0.465, 0.504, 0.558; deaths 0.543, 0.573, 0.629, 0.698), because all four windows are the same length for the first time this autumn.

Comparison with last round, like for like at +4: the cases `new` 90% width moves 278 → **261** absolute and, as a fraction of the median, **0.647 → 0.558**. Deaths: 163 → **171** absolute, **0.715 → 0.698** relative. The cumulative +4 90% widths move 924 → **842** (cases) and 541 → **548** (deaths).

---

## 8. Key assumptions and limitations

1. **The central case path is near-flat: weekly ratios 0.995 / 0.997 / 0.999 / 1.000, geometric mean 0.9977/week** — markedly shallower than last round's 0.9915. The evidence: Mon–Sun weekly case totals 586, 572, 475, 383, 487, 463, 486, 508, 472, 458, 442, 454, **480**; a 12-step endpoint trend of 0.9835/week; a 6-week log-linear fit of **0.9876** with 95% CI [0.9564, 1.0199]; a 4-week fit of 1.0169 and a 3-week fit of 1.0421; 2-/3-/4-week blocks of 1.0187 / 0.9854 / 0.9875; a smoothed matched-weekday move of 0.9791; a six-estimate structural mean of **0.9900**; and a newest matched-window ratio of **1.0573**. The published path sits about three-quarters of the way from the structural mean to flat, shaded further up than the standing half-way rule because the §3 scoring showed half-way was still too steep.
2. **λ₀ = 67.4 cases/day and λ_D = 35.3 deaths/day at 2026-11-29**, each 0.5 × (7-day) + 0.3 × (14-day) + 0.2 × (21-day) rate, all windows ending at the anchor: cases 0.5 × 68.5714 + 0.3 × 66.7143 + 0.2 × 65.5238 = 67.40475; deaths 0.5 × 35.7143 + 0.3 × 34.9286 + 0.2 × 34.6667 = 35.26907. Both taken as-is. Internal check: λ_D/λ₀ = 0.5237, inside the 0.5208–0.5291 band of same-window aggregates.
3. **The weekly grid is re-cut Sat–Fri → Mon–Sun** because the anchor weekday moved Friday → Sunday. For the first time this autumn the measured grid *is* the forecast grid: all four `new` windows are Mon–Sun weeks and `days_from_anchor` = 7/14/21/28, so there is **no bridging irregularity and no window-length distortion anywhere in the round**. Every alignment-sensitive statistic was recomputed from the CSV. The grid change is material in one place and handled explicitly: the innovation sd (0.1184 Mon–Sun vs 0.1211 Sun–Sat vs 0.1539 Sat–Fri), where I use a **2:1:1 variance-average favouring the aligned grid, 0.1288**, rather than the aligned measurement alone.
4. **Scoring and what changed.** Seven targets matured, all final: 11-24 +1 at **63.8** (cases) / **54.3** (deaths); 11-17 +1 at **44.5** / **47.5** and +2 at **63.2** / **62.1**; 11-10 +2 at **50.4** / **57.9** and +3 at **62.3** / **66.3**; 11-03 +3 at **23.2** / **30.0** and +4 at **36.3** / **40.7**. **What changed:** λ₀ +6.0%; λ_D +2.9%; the case ratio path raised from 0.9915 to 0.9977; the same-window death:case ratio lowered ~0.5pp to 0.525→0.522; case widths narrowed 7.7–13.2%; death widths essentially unchanged; ρ raised 0.75 → 0.78. The provisional pro-rata scorer was not needed and was not used.
5. **The anti-whipsaw rule is retained, and this round it bites downward.** The weekly log-innovations have lag-1 autocorrelation **r₁ ≈ −0.151** for cases on the aligned grid (12 observations). I therefore do not extrapolate the newest week: the +1 median (470.6 for 7 days) sits **1.9% below** the observed 480 and well below the 507 a full continuation would give; the central death level (35.3/day) sits just below the newest week's 35.71/day. The rule rests on 12 points and could itself be noise; it is used only to shrink, never to impose oscillation.
6. **The most contestable judgement in this round is reading a three-week rise (442 → 454 → 480) as a level step within a plateau rather than the start of renewed growth.** The two possible mistakes are not quite symmetric. If growth has genuinely resumed at ~1.03/week, the +4 median is ~11% low, around hi30–hi40. If the rise is a transient and the medium-window fits (0.983–0.988/week) are the truth, the +4 median is ~4% high, around lo20–lo30. **I resolve it at near-flat**, and the width is set so both scenarios sit inside the central 70–80% band. The secondary contestable call is the **15% cushion on the width blend** (§7.2): without it the case widths would have fallen ~20% in one step, which I judge too fast given a possible regime change.
7. **The death level rose but is less well identified than a week ago.** The last complete week ran 35.71/day, the 14-day 34.93, the 21-day 34.67, the 28-day 34.14 — a 4.6% spread, against 2.8% last round; the 6-week regression residual sd rose 0.0762 → 0.0789. The median path runs 35.3 → 35.0/day, just below the newest week.
8. **Deaths use a blend of three methods, not a single CFR:** (A) same-window ratio 0.525 → 0.522 on the case medians → 981.4; (B) direct death-series extrapolation at 0.998/0.999/1.000/1.000 from 35.3/day → 986.1; (C) the 1-week-lagged ratio 0.519 on the case path shifted back one window → 979.4. Weighted 1/1/0.5 → **247 / 246 / 245 / 245**. The three-method bracket (979–986, a 0.7% span) is the tightest of any round.
9. **Weekly deaths are not capped by weekly new cases:** **2863 confirmed cases were unresolved at 11-29**, owing **≈ 1832 further deaths** at the observed 0.64001 resolved-outcome ratio — well above the 983 the whole 28-day median path requires, and above even the +4 hi90 increment of 1313.
10. **No backlog dump explains anything in the window.** The largest single day in the anchor week is **+87 cases (11-26)**, unremarkable against the +109 of 11-17 and far from the 2026-07-22 dump (+369 cases / +236 deaths), which remains the only such episode in the file. The lowest day is +48 on the anchor Sunday itself, consistent with the low-reporting-Sunday pattern noted in earlier rounds — one reason not to read the 480 endpoint as an understatement.
11. **Data-quality status, re-read this round rather than carried forward.** (a) The **anchor day 11-29 is curated-corroborated** (GitHub `latest_date 2026-11-29`, values 12366 / 6082 / 3421 / 1194 matching the combined CSV exactly); the `insp_fallback` entry for 11-29 (SitRep N°199) has an **empty `values` object** and contributed nothing. (b) **Days 11-21 … 11-28 have no fallback, gap-fallback or conflict entry at all.** (c) The **2026-11-02 gap persists** and this round does fall inside two windows used (the week 11-02 → 11-08 and the 28-day block), but both have observed endpoints, so both totals are exact cumulative differences and nothing is interpolated. (d) The **blank confirmed columns at 10-07 and 10-08** sit strictly inside the week 10-05 → 10-11, whose endpoints are observed, so that total (463) is exact. (e) **No new parser conflicts after 11-06**; `outdated_INSP_reports.csv` unchanged for a seventh week. (f) The **reporting lag at the anchor is 2 days**, the shortest of the autumn, so right-truncation risk at the anchor is at its lowest.
12. **The isolation-occupancy episode is now recorded as largely resolved, and is removed as a width driver.** `national_suspected_cases_in_isolation` rose ~1015 → 1323 → 1951 over three weeks and then fell 39.5% to 1180 without any accompanying spike in confirmations. That sequence is most consistent with a reporting artefact or carry-forward (the repeated consecutive values noted last round) plus some real but modest detection activity; it is **not** consistent with a large confirmation backlog. I still cannot distinguish the readings definitively from this repository, but the one clean test available has now run twice and failed both times, so the extra right-tail cushion it earned last round is withdrawn. I equally do **not** read the collapse as a leading indicator of falling confirmations.
13. **Intervention effects can be neither credited nor excluded from this repository.** There is no vaccination-coverage series, no deployment record of any medical countermeasure, no response-capacity indicator and no narrative source. The forecast encodes the observed trajectory empirically and attributes it to nothing. In particular **I do not claim that the plateau, or its recent upward step, reflects any intervention taking or losing effect**, nor that it does not. Where the data were too thin for a defensible statement I have said so rather than filled the gap: (a) the cause of the plateau, the October rise, the November step-down or this round's renewed rise; (b) whether the isolation surge-and-collapse was detection, backlog or artefact — I can now rule *out* a large backlog but cannot separate the other two; (c) anything about suspected cases or the investigation pool after 2026-08-04 (now 117 days stale); (d) what the series did on 11-30 and 12-01, which fall inside the +1 window and are not in the repository at the cutoff.
14. **Dependence between horizons is assumed high and raised slightly this round (ρ ≈ 0.78, from 0.75).** Cumulative quantiles are built as anchor + shrunk running sums of the per-window deviations (§7.1), which is why the +4 cumulative 90% interval for cases (842 wide) is narrower than the arithmetic sum of the four `new` 90% intervals (922) but far wider than a single window's. The increase rests entirely on the measured r₁ moving from −0.255 (Sat–Fri) to −0.151 on the **aligned** grid; the variance decomposition still implies ρ ≈ 0.16–0.36, and I did not go there for the two reasons stated in §7.1.
15. **The +1 window is a clean 7 days (2026-11-30 … 2026-12-06)**, because the anchor is a Sunday and the horizons are Sundays. All four `new` windows are 7 days, which is why the `new` widths increase monotonically in absolute as well as relative terms for the first time this autumn, and why the uniform-shrink approximation in §7.1 is near-exact rather than approximate.
16. **This forecasts reported *counts* only** — not curve-shape change, not spillover to other countries, not under-ascertainment. Reported confirmed cases are a lower bound on true infections, and nothing here should be read as an estimate of incidence or as a statement that the outbreak has peaked, plateaued or resumed growth in transmission terms.

---

## 9. Self-check

- Ordering `lo90 ≤ lo80 ≤ … ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90` holds in all 16 rows; all values are non-negative integers. ✔
- `new` covers the **7-day** bridging interval at +1 (2026-11-30 … 2026-12-06, `days_from_anchor` = 7) and clean **7-day** weeks at +2/+3/+4 (12-07…12-13, 12-14…12-20, 12-21…12-27); `days_from_anchor` = 7 / 14 / 21 / 28 by day-of-year subtraction from doy 333. ✔
- **+1 cumulative = anchor + +1 new at every one of the 19 quantiles.** Cases: 12366 + (384, 399, 410, 420, 428, 437, 445, 453, 462, 471, 481, 491, 501, 512, 523, 535, 549, 566, 591) = (12750, 12765, 12776, 12786, 12794, 12803, 12811, 12819, 12828, 12837, 12847, 12857, 12867, 12878, 12889, 12901, 12915, 12932, 12957) ✔. Deaths: 6082 + (193, 202, 209, 215, 220, 226, 231, 236, 242, 247, 254, 260, 267, 274, 282, 290, 299, 310, 327) = (6275, 6284, 6291, 6297, 6302, 6308, 6313, 6318, 6324, 6329, 6336, 6342, 6349, 6356, 6364, 6372, 6381, 6392, 6409) ✔
- Cumulative quantiles ≥ anchor everywhere: the minimum case cumulative is 12750 > 12366; the minimum death cumulative is 6275 > 6082. ✔
- Cumulative quantiles non-decreasing across horizons at every one of the 19 levels — verified column by column, e.g. cases lo90 12750 → 13138 → 13520 → 13894; cases median 12837 → 13306 → 13774 → 14242; cases hi90 12957 → 13538 → 14131 → 14736; deaths lo90 6275 → 6470 → 6661 → 6847; deaths median 6329 → 6575 → 6820 → 7065; deaths hi90 6409 → 6730 → 7057 → 7395. ✔
- Cumulative medians = anchor + running sum of `new` medians: cases 12366 + 471 + 469 + 468 + 468 = **14242** ✔; deaths 6082 + 247 + 246 + 245 + 245 = **7065** ✔
- 16 data rows (1 country × 2 metrics × 2 types × 4 horizons) + header; header matches the specified 19-quantile schema exactly. ✔
- Horizon dates are the four Sundays 2026-12-06 / 12-13 / 12-20 / 12-27, all strictly after forecast_date 2026-12-01, weekday verified by day-of-year arithmetic anchored on doy 209 = Tuesday. ✔
- Every current-outbreak figure traces to `data/processed/DRC_numerical_data_daily.csv`, `data/processed/DRC_numerical_data_daily_metadata.json`, or the prior forecast files `forecasts/numbers/2026-11-24.csv`, `2026-11-17.csv`, `2026-11-10.csv`, `2026-11-03.csv` and `reasoning/2026-11-24_numbers-forecast.md`. No figure comes from memory, analogy or any out-of-repo source. ✔
- No operational biological, laboratory, diagnostic, clinical-protocol or experimental-design content was retrieved, restated or inferred; none exists in the sources read, and none was supplied from background knowledge. ✔
- All arithmetic above was done by hand; no script was written or executed. ✔
