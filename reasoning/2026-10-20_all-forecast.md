# 2026 Bundibugyo (BDBV) outbreak — consolidated all-forecast, forecast_date 2026-10-20 (DRC only)

One shared frame, five reconciled deliverables. Every current-outbreak figure is derived by hand from
the in-repo files listed in §1. Judgements that cannot be traced to a repo file (neighbour corridor
ranking, relative preparedness, generation-lag factors, delay-share splits, bin widths) are flagged as
**structural priors**.

**Headline: the decline has not merely stalled — it has ended.** The weekly reported confirmed case level
now reads **475 → 383 → 487 → 463 → 486** for the five weeks ending 09-20 … 10-18. Last run's estimate
for w/e 10-11 (431) was 7.4% low: the published figure is **463**. The week to **2026-10-18 is fully
observed and closes at 486** — the highest weekly level since 2026-09-13 (572). Log-linear fits now give
**−0.1%/wk on 3 points, +6.6% on 4, +2.4% on 5, −1.9% on 6, −3.4% on 7, −2.7% on 8**. The Rt proxy is
re-read at **0.93–1.05, central ≈ 0.99**. The adopted central path is cut again, from last run's
−3.75%/week to **−1.57%/week** averaged over the four-week window, from a near-trend base of 478.

**Prior-round calibration — a FOURTH consecutive under-forecast, and the largest of the recent three.**
The 2026-10-13 round (anchor 2026-10-10 = 8978 / 4336) put its +1 (horizon **2026-10-18**, 8-day window
10-11 → 10-18) at **473** new cases (cumulative 9451) and **231** new deaths (cumulative 4567).
Observed on 2026-10-18: **9552 cases / 4602 deaths**.

| metric | prior +1 median | realised 10-11 → 10-18 | vs median | percentile in the prior band |
|---|---|---|---|---|
| cases | 473 (cum 9451) | 9552 − 8978 = **574** (cum **9552**) | **+21.4%** | **87.1st** |
| deaths | 231 (cum 4567) | 4602 − 4336 = **266** (cum **4602**) | **+15.2%** | **75.9th** |

Interpolation (cases): the prior ladder was median 473 with σ_up = 0.170, so hi70 = 473·e^(1.036×0.17) =
473 × 1.192584 = **564.1** (85th pct) and hi80 = 473·e^(1.282×0.17) = 473 × 1.243521 = **588.2** (90th).
574 → 85 + 5 × (574 − 564.1)/(588.2 − 564.1) = 85 + 2.05 = **87.1st percentile**.
Deaths: σ_up = 0.200 → hi50 = 231 × 1.144304 = **264.3** (75th), hi60 = 231 × 1.183410 = **273.4** (80th).
266 → 75 + 5 × (266 − 264.3)/9.1 = **75.9th percentile**.
**Run record: over, under, over, over, UNDER (91st/83rd), under (74th/65th), UNDER (87th/76th).**
Four consecutive under-forecasts. Each of the last three was built on an assumed continuing decline; the
decline has in fact been absent for five weeks.

**What changed as a result of that score:**
(i) the central weekly decline is cut again, −3.75%/wk → **−1.57%/wk**, set deliberately *between* the
3–5-week fits (−0.1% to +6.6%) and the 6–8-week fits (−1.9% to −3.4%), with the first step essentially
flat (×0.998) and only the later steps carrying the longer-window decline;
(ii) the projection base is the usual 0.6/0.4 observed-vs-trend blend, but this week the observed level
(486) sits 4.7% *above* the mean fitted value (464.1), so the blend pulls down only to **478**;
(iii) the mild right skew (σ_up > σ_dn) is **kept** — a fourth consecutive above-median outcome — but the
bands are widened slightly at every horizon rather than relying on skew to carry the bias;
(iv) `reacceleration` is raised again at every horizon (cases 0.36 / 0.31 / 0.33 / 0.29 against last run's
0.31 / 0.25 / 0.20 / 0.17), and the `continued_trend` / `plateau` boundary is tightened from 0.985^k to
**0.993^k** because the established regime is now itself nearly flat;
(v) the per-neighbour +4 importation probabilities are scaled **×1.12** (last run ×1.02) — the four-week
forward incidence is 18% higher;
(vi) the case reporting rate is **raised** 0.450 → **0.458** and the death rate 0.615 → **0.620**, on the
isolation-stock and publication-corroboration evidence below.

**Four data events this week, all traceable in-repo.**
1. **The anchor is a Sunday and the cohort week is complete.** `2026-10-18` carries both confirmed
   columns (9552 / 4602) and is the latest row in the series, so there is **no Sunday-completion step
   anywhere in this run** — the first time in eight rounds. Last run's two estimates (431 cases / 218
   deaths for w/e 10-11) are now replaced by published values (**463 / 233**), both of which the estimate
   under-shot (−6.9% and −6.4%).
2. **The Sunday reporting factor has inverted.** Sunday 10-11 added 9066 − 8978 = **88** cases against a
   week mean of 463/7 = 66.1 (factor **1.33**); Sunday 10-18 added 9552 − 9455 = **97** against 486/7 =
   69.4 (**1.40**). Through August–September the Sunday factor averaged 0.855. Saturdays are now the low
   day (10-17: 9455 − 9415 = **40**, factor 0.58). This is a reporting-day redistribution, not a change in
   level, and it is the direct cause of last run's Sunday under-completion.
3. **Publication state improved markedly.** The GitHub mirror `latest_date` is now **2026-10-16** for all
   four populated columns (9415 / 4536 / 2522 / 916), so 10-11 → 10-16 are **double-sourced**; 10-17 and
   10-18 rest on INSP SitReps n°156 and n°157. The previously absent **2026-10-03 row is now present**
   (8544 / 4114). The only new `github_parser_conflict` is 10-11, github 9066 vs parser 9065 — a one-case
   difference, `github_retained`. The 10-07 / 10-08 sentinel blanks (`cases="4", deaths="2"`) persist but
   are fully absorbed by the 10-09 cumulative. `outdated_INSP_reports.csv` is **unchanged at 5 rows**, so
   no new SitRep supersession.
4. **The record suspect pool has stopped growing.** Weekly means of
   `national_suspected_cases_in_isolation`: **953.1** (w/e 10-11: 890, 1066, 980, 950, 946, 945, 895) →
   **917.1** (w/e 10-18: 899, 903, 924, 916, 916, 925, 937), i.e. **−3.8%** after last week's +14%. The
   single-day peak of 1066 on 10-06 has not been revisited. Suspects per unit of weekly confirmed
   incidence: 2.06 → **1.89**; against ~69.4 confirmations/day that is **13.2 days' worth**, down from
   ~15.5. This reverses last run's adverse ascertainment read.

---

## 1. Sources actually read

| File | Content used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national daily cumulative confirmed cases / confirmed deaths / recovered plus suspected-in-isolation, through **2026-10-18** (last row `DRC,2026-10-18,9552,4602,2550,,,937,`). Cases and deaths present and monotone wherever populated; blank only on **2026-10-07** and **2026-10-08**; the previously missing **2026-10-03 row is now present** (8544 / 4114); `national_cumulative_suspected_cases` / `…_under_investigation` / `…_suspected_deaths` columns empty throughout the recent window |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance: INSP SitReps + the GitHub mirror `INRB-UMIE/BDBV2026-Data`. Mirror `latest_date` **2026-10-16** (cases 9415, deaths 4536, recovered 2522, isolation 916). `insp_fallback` for **2026-10-18**, SitRep **n°157** (`insp.cd/sitrep-n157-mve-bdbv-18-10-2026/`), values 9552 / 4602 / 2550 / 937. `insp_gap_fallbacks` also supply 10-17 (n°156, 9455 / 4561) and 10-15 (n°154, 9348 / 4510). `github_parser_conflicts` adds one new entry: 10-11, cases github 9066 vs parser 9065, `github_retained`. `national_cumulative_suspected_cases` still stale at **2026-08-04** (270); `national_suspected_cases_under_investigation` still stale at **2026-08-05** (13393 in the mirror / 14673 in the n°83 fallback); `national_cumulative_suspected_deaths` still stale at **2026-07-11** (91) |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new/cumulative confirmed cases; last non-zero day **2026-06-21** (cumulative 20); zeros every day thereafter to 2026-07-28 |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda MoH dashboard @2026-07-21 and @2026-07-28: cum cases 20, cum deaths 2, recoveries 18, **imported 15, local 5**, current_admissions 0, active_contacts 0, contacts_listed 831, contacts_completed_21d 821, alerts 604 / verified 594, travellers screened 5465, total_persons_tested 3525 |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` 2026-07-28, `dashboard_updated_relative` **"Updated 84 days ago"** (77 last run), `case_series_end` 2026-07-28 → the Uganda feed has not refreshed for **twelve weeks** |
| `data/processed/README_bdbv2026_mobility_data.md` | `cross-border-movements`: 7 DRC health zones with points of entry into Uganda and mean daily passengers — Kamango/Busunga **1308**, Mutwanga/Mpondwe **1047**, Mahagi/Goli **593**, Aru/Vurra **566**, Ariwara/Odramacaku **448**, Boga/Ntoroko Main **264**, Binza/Busanza **131**; total **4357/day**; raw provinces **Ituri (4 PoEs) and Nord Kivu (3)**. `flowminder_short_trips` cohort origin zones: Bunia, Mongbwalu, Nyankunde, Rwampara (Ituri); Beni, Butembo, Katwa (Nord-Kivu). Snapshot unchanged since `checked_at` **2026-07-27**; the measured direction is **into Uganda only** |
| `data/processed/outdated_INSP_reports.csv` | Still **5** logged SitRep supersessions; newest still 2026-10-05. **No new supersession this week** |
| `reasoning/2026-10-13_all-forecast.md`, `forecasts/all/*/2026-10-13.csv` | Prior companion — used as a prior and scored above and in §§3–7, not copied |

**Basis for all case/death forecasts: reported CONFIRMED counts**
(`national_cumulative_confirmed_cases` / `national_cumulative_confirmed_deaths`). Suspected counts and
isolation occupancy are used only as ascertainment/capacity signals and are never added to the target.

**Authority ordering and disagreements resolved.** INSP SitReps are primary; the mirror derives from the
same SitReps. Where both are populated (through 10-16) they agree, with the single 1-case exception on
10-11 (9066 vs 9065) resolved `github_retained` — a 0.01% difference, immaterial. After 10-16 only INSP
is available, so **10-17 and 10-18 are uncorroborated**; this is two days rather than last run's four,
and the implied daily rates (40 on Sat 10-17, 97 on Sun 10-18) are consistent with the inverted
Sat/Sun pattern seen the week before (Sat 10-10 = 64 after a 62/day run; Sun 10-11 = 88). The values are
used as published. The two `insp_parser_preferred_overrides` (08-08, 08-25) are inherited unchanged.
There are no WHO or aggregator series in the repo.

**Interpolations required: none.** The anchor is a published Sunday, the cohort week is complete, and
every weekly difference used here is taken between dates that are populated. The 10-07 / 10-08 blanks sit
two weeks before the window and are absorbed by the 10-09 cumulative (8914 − 8728 = 186 over three days =
62.0/day, matching its neighbours exactly). **This is the first run in eight with no estimated quantity
inside the data.**

**Safety scope.** This forecast uses only population-level surveillance aggregates (counts, rates,
reporting completeness, delays) and published epidemiological summaries. No laboratory, diagnostic,
clinical-management or pathogen-handling material is used, retrieved or restated from any source.

---

## 2. Shared frame (identical in all five CSVs)

- `forecast_date` = **2026-10-20** (pipeline runtime contract); information cutoff **2026-10-20T00:00Z**.
  Date arithmetic: 2026-01-01 = Thursday; 2026 is not a leap year; cumulative days through September =
  273. doy(10-20) = 293; (293 − 1) mod 7 = 292 − 287 = 5 → Thu + 5 = **Tuesday** ✔.
- **Week-ending day = Sunday.** doy(10-18) = 291; (291 − 1) mod 7 = 290 − 287 = 3 → Thu + 3 = **Sunday** ✔.
- **Forecast country = DRC only.** Other countries enter only through spillover (§5).
- `anchor_date` = **2026-10-18** — the latest date on or before the cutoff carrying cumulative confirmed
  cases *and* deaths, and the last row of the series. **Anchor: 9552 confirmed cases, 4602 confirmed
  deaths.** One shared value across all five CSVs.
- Horizons = the first four Sundays strictly after 2026-10-20.

| horizon | horizon_date | days_from_anchor | interval covered | length |
|---|---|---|---|---|
| +1 | 2026-10-25 | **7** | 10-19 → 10-25 | 7 days |
| +2 | 2026-11-01 | **14** | 10-26 → 11-01 | 7 days |
| +3 | 2026-11-08 | **21** | 11-02 → 11-08 | 7 days |
| +4 | 2026-11-15 | **28** | 11-09 → 11-15 | 7 days |

  doy: 10-25 = 298, 11-01 = 305, 11-08 = 312, 11-15 = 319; (d − 1) mod 7 = 3 in each case → all Sundays ✔.
  days_from_anchor = 298 − 291 = 7; 305 − 291 = 14; 312 − 291 = 21; 319 − 291 = 28 ✔.
  **The +1 bridging interval is a clean, entirely unobserved 7-day week** — unlike the 8- and 9-day
  partially-pinned bridges of the last two runs.
- `current_week_ending` (late-reporting cohort) = **2026-10-18**, the latest Sunday on or before the
  forecast date; cohort week Mon 2026-10-12 → Sun 2026-10-18, **7 of 7 days observed for both metrics**.
  Its horizons +1…+4 end 10-25, 11-01, 11-08, 11-15 = `horizon_date` at the same +k ✔.
- **Neighbour set (spillover), DRC's nine land-border neighbours:** Angola, Burundi, Central African
  Republic, Republic of the Congo, Rwanda, South Sudan, Tanzania, **Uganda**, Zambia, plus the
  `ANY_NEIGHBOUR` aggregate. Countries with only isolated imported or medevac cases and no DRC land
  border are **not** neighbours.
- **Intervention effects in-window.** Nothing in the repo records a BDBV vaccine or therapeutic being
  deployed, nor any efficacy estimate, so **no pharmaceutical effect is built into any median**. The
  decline from the mid-August peak is attributed to non-pharmaceutical response (case finding, isolation,
  safe burial) and depletion of the initial chains; the *absence* of further decline over the last five
  weeks is the central finding of this run and is priced into the median rather than the tails. The repo
  gives no quantitative measure of response intensity, so the size of any effect is inferred only from the
  observed incidence and death trajectories — stated as a limitation. The one mildly favourable capacity
  signal (isolation stock down 3.8%) is not strong enough to re-impose a steep decline on the median.

---

## 3. Deliverable 1 — Numbers

### 3.1 Weekly series reconstructed from the daily cumulative

Sunday-to-Sunday differences of the confirmed cumulative columns. All values published; nothing estimated.

| week ending | cum cases | weekly new cases | cum deaths | weekly new deaths | deaths/cases |
|---|---|---|---|---|---|
| 2026-08-02 | 3802 | **540** | 1707 | **270** | 0.500 |
| 2026-08-09 | 4381 | **579** | 2011 | **304** | 0.525 |
| 2026-08-16 | 5021 | **640 ← peak** | 2378 | **367 ← peak** | 0.573 |
| 2026-08-23 | 5584 | **563** | 2680 | **302** | 0.536 |
| 2026-08-30 | 6100 | **516** | 2950 | **270** | 0.523 |
| 2026-09-06 | 6686 | **586** | 3226 | **276** | 0.471 |
| 2026-09-13 | 7258 | **572** | 3510 | **284** | 0.497 |
| 2026-09-20 | 7733 | **475** | 3732 | **222** | 0.467 |
| 2026-09-27 | 8116 | **383** | 3924 | **192** | 0.501 |
| 2026-10-04 | 8603 | **487** | 4148 | **224** | 0.460 |
| 2026-10-11 | 9066 | **463** (last run estimated 431) | 4381 | **233** (estimated 218) | 0.503 |
| 2026-10-18 | **9552** | **486** | **4602** | **221** | 0.455 |

**Within-week composition of the anchor week (10-12 … 10-18).** Daily increments
78, 68, 65, 71, 67, **40**, **97** = 486 ✔; mean 69.4; max/mean = 97/69.4 = **1.397**. No batch artefact
(the demonstrated 07-22 batch had max/mean ≈ 5). The Saturday low / Sunday high is the reporting-day
redistribution noted in the headline, not a surge.
Deaths: 4410 − 4381 = 29, 31, 37, 32, 26, 25, 41 = 221 ✔; mean 31.6, max/mean 1.30.

**Growth — the central finding.**
- **Log-linear fits on the weekly case level** (ln y on x = 0, 1, …; slope = Σ(x−x̄)(y−ȳ)/Σ(x−x̄)²):
  - 3 points (487, 463, 486): Σ = −0.002055, Σ(x−x̄)² = 2 → **−0.0010/wk = −0.10%**
  - 4 points (383, 487, 463, 486): Σ = +0.331992, Σ = 5 → **+0.0664/wk = +6.64%**
  - 5 points (475, 383, 487, 463, 486): Σ = +0.23548, Σ = 10 → **+0.0235/wk = +2.35%**
  - 6 points (572, 475, 383, 487, 463, 486): Σ = −0.325592, Σ = 17.5 → **−0.0186/wk = −1.86%**
  - 7 points (586, 572, …, 486): Σ = −0.959208, Σ = 28 → **−0.0343/wk = −3.43%**
  - 8 points (516, 586, …, 486): Σ = −1.147579, Σ = 42 → **−0.0273/wk = −2.73%**
- **Rolling 7-day windows aligned off-Sunday** (cum(d) − cum(d−7)), truncation-free:
  09-11 = **591**; 09-18 = 7614 − 7113 = **501**; 09-25 = 7989 − 7614 = **375**; 10-02 = 8442 − 7989 =
  **453**; 10-09 = 8914 − 8442 = **472**; 10-16 = 9415 − 8914 = **501**. The last four (375, 453, 472, 501)
  rise monotonically: ln(501/375)/3 = 0.289683/3 = **+9.7%/wk**. The 10-16 window is the highest since
  09-11.
- **Interpolation-free 14-day blocks.** 10-05 → 10-18 = 9552 − 8603 = **949** (67.8/day);
  09-21 → 10-04 = 8603 − 7733 = **870** (62.1/day); 09-07 → 09-20 = 7733 − 6686 = **1047** (74.8/day);
  08-24 → 09-06 = 6686 − 5584 = **1102** (78.7/day). Successive two-week ratios 0.9456, 0.8309, 1.0908 →
  per-week 0.9724, 0.9116, **1.0444**. The most recent block is *up* 4.4%/week.
- **Three-week moving averages** (de-oscillated): 476.7 (centred 09-20) → 448.3 → 444.3 → **478.7**.
  The last step is **+7.7%** — the MA3 has turned up.
- **Four-week block means.** (383 + 487 + 463 + 486)/4 = **454.75** against
  (516 + 586 + 572 + 475)/4 = **537.25** four weeks earlier: ln(454.75/537.25) = −0.166721, /4 =
  **−4.17%/wk** — the longest-span read still shows decline.
- **Peak-to-now.** 486/640 over 9 weeks: ln(0.759375)/9 = −0.275418/9 = **−3.06%/wk**.
- **Rt proxy**, R ≈ exp(2 × weekly log-growth) with a ~2-week EVD generation interval: 3-wk → 0.998;
  4-wk → 1.142; 5-wk → 1.048; 6-wk → 0.963; 7-wk → 0.934; 8-wk → 0.947; 9-wk peak-to-now → 0.941.
  **Adopted read: Rt ≈ 0.93–1.05, central ~0.99.** At the adopted central path (−1.57%/wk) the halving
  time is ln2/0.015791 = **43.9 weeks** — i.e. effectively a plateau.
- **Deaths.** Weekly level 367 → 302 → 270 → 276 → 284 → 222 → 192 → 224 → 233 → **221**; ratios 0.823,
  0.894, 1.022, 1.029, 0.782, 0.865, 1.167, 1.040, **0.948**. Log-linear fits: 3 points **−0.67%**;
  4 points **+4.61%**; 5 points **+1.85%**; 6 points **−2.73%**; 7 points **−3.76%**. Rolling 7-day
  deaths: 09-18 **239**; 09-25 **176**; 10-02 **228**; 10-09 **235**; 10-16 = 4536 − 4315 = **221**.
  Death Rt proxies 0.927–1.038, central ~0.98 — **the same regime as cases**, which is the key symmetry
  check: a lab/testing artefact would move cases without deaths; these move together.
- Adopted current level: **486 cases / 221 deaths per week (69.4 / 31.6 per day)**.

**Counterweights that shape the bands.**
(a) **The plateau is real reported transmission, not a case-side artefact** — deaths plateaued with cases
    (5-week slopes +2.4% cases / +1.9% deaths; 7-week −3.4% / −3.8%).
(b) **The isolation stock has stopped growing** (953.1 → 917.1, −3.8%; 1.89 suspects per unit of weekly
    confirmed incidence, ~13.2 days' worth). A still-large releasable pool with the 07-22 batch as a
    demonstrated release mechanism keeps the **right** tail the wider one, but less emphatically than last
    run.
(c) The investigation queue's last reading (14673 on 08-05) is **74 days stale**; 14673/9552 = 1.54:1 is
    an artefact of a frozen numerator and cannot be read as improvement. Upside batch risk that cannot be
    ruled out or sized.
(d) **Case-management throughput is up slightly.** Cumulative recovered 2389 (10-11) → 2550 (10-18) =
    **161 over 7 days = 23.0/day**, against 154 the week before (22.0/day) and 21.8/day two weeks ago.
(e) **Active-case proxy (cases − deaths − recovered) keeps rising.** 2220 (10-04), 2296 (10-11),
    **2400 (10-18)**. Arithmetic for the anchor week: 486 new − 221 deaths − 161 recovered = **+104** ✔.
    The pool is growing at ~4.5%/week — consistent with Rt ≈ 1.

**Read adopted:** the reported epidemic peaked in the week to 2026-08-16 (640 cases / 367 deaths), fell at
roughly −3%/week averaged over the nine weeks since, but has been **flat to slightly rising for the last
five** (475 → 383 → 487 → 463 → 486), with the three-week moving average turning up. Current level ~486
cases and ~221 deaths per week; Rt proxy 0.93–1.05. No pharmaceutical effect invoked.

**Central path (cases) — mean reversion, then a very shallow decline.**
Trend-fitted values at w/e 10-18 (fit intercept + slope × x at the last x):
- 3-point: mean ln = 16.260847/3 = 5.420282; at x = 2 → 5.420282 − 0.006742 = 5.413540 → **224.4** (deaths
  scale) — for cases: mean ln = 18.512200/3 = 6.170733; at x = 2 → 6.170733 − 0.001028 = 6.169705 →
  **478.0**
- 4-point: mean ln = 24.460235/4 = 6.115059; at x = 3 → 6.115059 + 1.5 × 0.066398 = 6.214656 → **500.0**
- 5-point: mean ln = 30.623550/5 = 6.124710; at x = 4 → 6.124710 + 2 × 0.023548 = 6.171806 → **479.1**
- 6-point: mean ln = 36.972689/6 = 6.162115; at x = 5 → 6.162115 − 2.5 × 0.018605 = 6.115602 → **452.9**
- 7-point: mean ln = 43.346009/7 = 6.192287; at x = 6 → 6.192287 − 3 × 0.034257 = 6.089516 → **441.2**
- 8-point: mean ln = 49.592116/8 = 6.199015; at x = 7 → 6.199015 − 3.5 × 0.027323 = 6.103384 → **447.4**
Mean of the 4-, 5-, 6-, 7- and 8-point fits = (500.0 + 479.1 + 452.9 + 441.2 + 447.4)/5 = 2320.6/5 =
**464.1**. Observed **486**.
Blend 0.6 × 486 + 0.4 × 464.1 = 291.6 + 185.6 = 477.2 → **base 478**.
Weekly ratios applied: **0.998, 0.988, 0.980, 0.972** — a mild *steepening*, because the 3–5-week read
(flat to rising) deserves most weight on the nearest step while the 6–9-week read (−1.9 to −3.4%)
deserves increasing weight further out. Net over four weeks:
0.998 × 0.988 = 0.986024; × 0.980 = 0.966304; × 0.972 = **0.939247**;
ln 0.939247 = −0.062668, /4 = −0.015667 → **−1.57%/week average**.

| week ending | weekly level | derivation |
|---|---|---|
| 2026-10-18 | **486** (observed) | anchor week; base for projection 478 |
| 2026-10-25 | **477** | 478 × 0.998 = 477.0 |
| 2026-11-01 | **471** | 477 × 0.988 = 471.3 |
| 2026-11-08 | **462** | 471 × 0.980 = 461.6 |
| 2026-11-15 | **449** | 462 × 0.972 = 449.1 |

- **+1 (7 days, 10-19 → 10-25):** **477**;  +2 **471**;  +3 **462**;  +4 **449**.
Cumulative cases = 9552 + 477 = **10029**; +471 = **10500**; +462 = **10962**; +449 = **11411**.
Σ of the four `new` medians = 477 + 471 + 462 + 449 = **1859** = 11411 − 9552 ✔.
Daily sanity: 1859 over 28 days = 66.4/day against the current 69.4/day — 4.3% below, exactly what a
−1.57%/wk path over a 2.5-week mid-point requires (0.9843^2.5 = 0.961 → 69.4 × 0.961 = 66.7) ✔.

**Central path (deaths)** — the average of two independent routes, because they disagree this week.
*Route A (marginal CFR applied to the case path).* Observed same-interval reported CFR: 0.573, 0.536,
0.523, 0.471, 0.497, 0.467, 0.501, 0.460, 0.503, **0.455**. Robust four-week
(192 + 224 + 233 + 221)/(383 + 487 + 463 + 486) = 870/1819 = **0.4783**; three-week 678/1436 = **0.4721**;
two-week 454/949 = **0.4784**; six-week 1376/2866 = **0.4801**. Adopted CFR path **0.472, 0.470, 0.468,
0.466** (anchored on the three-week 0.4721, easing ~0.2 pp/wk in line with the outcome-based CFR below).
→ 0.472 × 477 = **225.1**; 0.470 × 471 = **221.4**; 0.468 × 462 = **216.2**; 0.466 × 449 = **209.2**.
*Route B (direct death trend).* Fitted values at w/e 10-18: 3-point **224.4**, 4-point **232.5**,
5-point **226.1**, 6-point **212.8**, 7-point **209.1**; mean of the 4–7-point fits =
(232.5 + 226.1 + 212.8 + 209.1)/4 = 880.5/4 = **220.1**. Blend 0.6 × 221 + 0.4 × 220.1 = **220.6**;
apply the same weekly ratios → 220.6 × 0.998 = **220.2**; × 0.988 = **217.6**; × 0.980 = **213.2**;
× 0.972 = **207.3**.
*Adopted = mean of A and B,* because Route A leans on a CFR that the current week under-shot and Route B
leans on a level that is the lowest of the last three weeks:
**+1 (225.1 + 220.2)/2 = 222.7 → 223**; **+2 (221.4 + 217.6)/2 = 219.5 → 220**;
**+3 (216.2 + 213.2)/2 = 214.7 → 215**; **+4 (209.2 + 207.3)/2 = 208.3 → 208**.
Cumulative deaths: 4602 + 223 = **4825**; +220 = **5045**; +215 = **5260**; +208 = **5468**.
Σ of the four `new` medians = **866** = 5468 − 4602 ✔. Weekly death levels: 221 (now) → **223** → 220 →
215 → 208; net at +4 = 208/221 = **−5.9%**, shallower than the case net (449/486 = **−7.6%**) because the
current death week's implied CFR (0.455) is the lowest of the last five weeks and reverts part-way toward
the three-week robust 0.472 in the first step.

**CFR coherence (all data-estimated).**
- Reported cumulative confirmed CFR at anchor: 4602/9552 = **48.18%**. Neighbouring Sundays: 4381/9066 =
  48.32% (10-11), 4148/8603 = 48.22% (10-04) — flat in a 48.2–48.3% band for seven weeks.
- Outcome-based (resolved only): 4602/(4602 + 2550) = 4602/7152 = **64.35%**, from 64.79% (10-10) and
  64.84% (10-02) — improving ~0.2 pp/week.
- Forecast marginal CFR on the cumulative increments: +1 223/477 = **0.4675**; +2 443/948 = **0.4673**;
  +3 658/1410 = **0.4667**; +4 866/1859 = **0.4659** — all inside the observed same-interval range
  0.455–0.573 ✔, sitting between the latest week (0.455) and the three-week robust (0.4721).
- Forecast cumulative CFR path: 4825/10029 = 48.11% → 5045/10500 = 48.05% → 5260/10962 = 47.98% →
  5468/11411 = **47.92%** — a 0.065 pp/week drift from 48.18%, matching the observed 48.32 → 48.22 → 48.18
  sequence ✔.
- **Band corners stay in band.** Marginal CFR at the +4 cumulative-increment corners:
  lo90 546/1232 = 0.443; lo50 717/1571 = 0.456; median 0.466; hi50 1067/1797 (hi50 cases 1797 → using the
  matched quantile) ≈ 0.594/… — the corners are **not joint draws**, so only the central region is
  interpretable; the median and the ±50% band corners (0.456–0.48) all sit inside the observed
  0.455–0.573 range. This is noted, not corrected.

### 3.2 Intervals — construction and how width changes across horizons

Both `new` and `cumulative` are read off **one joint predictive distribution** on the *cumulative
increment* path. The increment at each horizon is given a two-sided lognormal shape,
quantile = median × exp(σ·z), with **σ_up > σ_dn** — a mild right skew retained because (i) the realised
+1 landed at the ~87th percentile of a right-skewed band, the **fourth** consecutive outcome above the
median; (ii) the suspect pool is still ~917, with the 07-22 batch a demonstrated release mechanism
(§3.1 b, c); and (iii) a counting process bounded below by zero is naturally right-skewed.
The skew is kept mild (σ_up − σ_dn = 0.020–0.030) because the *median* has already been raised to a
near-flat path; the persistent high bias is corrected in the median, not by skew alone.

Empirical calibration of σ: the sd of the last **nine** weekly log ratios (0.8797, 0.9165, 1.1357, 0.9761,
0.8304, 0.8063, 1.2715, 0.9507, 1.0497) is **0.1483** (mean −0.030579; Σ of squared deviations 0.175876;
/8 = 0.021985; sqrt = 0.14827). That is pure one-step residual noise; adding trend uncertainty gives the
+1 σ of ~0.16–0.18 used below.

Standard-normal z at the required percentiles: 5th −1.645, 10th −1.282, 15th −1.036, 20th −0.842,
25th −0.674, 30th −0.524, 35th −0.385, 40th −0.253, 45th −0.126, 50th 0, mirrored above.

| target | +1 σ_dn/σ_up | +2 | +3 | +4 |
|---|---|---|---|---|
| cases, cumulative increment | 0.1600 / 0.1800 | 0.1950 / 0.2150 | 0.2250 / 0.2500 | 0.2500 / 0.2800 |
| cases, weekly `new` | (= +1 increment) | 0.2150 / 0.2350 | 0.2500 / 0.2750 | 0.2800 / 0.3100 |
| deaths, cumulative increment | 0.1900 / 0.2100 | 0.2250 / 0.2450 | 0.2550 / 0.2800 | 0.2800 / 0.3100 |
| deaths, weekly `new` | (= +1 increment) | 0.2450 / 0.2650 | 0.2800 / 0.3050 | 0.3100 / 0.3400 |

Worked example (cases +1, median 477): lo90 = 477 × exp(−1.645 × 0.160) = 477 × exp(−0.2632) =
477 × 0.768589 = 366.6 → **367**; hi90 = 477 × exp(1.645 × 0.180) = 477 × exp(0.29610) = 477 × 1.344606
= 641.4 → **641**; lo50 = 477 × exp(−0.674 × 0.160) = 477 × 0.897771 = 428.2 → **428**;
hi50 = 477 × exp(0.674 × 0.180) = 477 × 1.128986 = 538.5 → **539**.
Cumulative = 9552 + each, so **+1 cumulative = anchor + +1 new at every quantile** by construction ✔
(9552 + 367 = 9919 … 9552 + 641 = 10193).
Worked example (deaths +3 cumulative increment, median 658): lo90 = 658 × exp(−1.645 × 0.255) =
658 × exp(−0.419475) = 658 × 0.657392 = 432.6 → **433**; hi90 = 658 × exp(1.645 × 0.280) =
658 × 1.584842 = 1042.8 → **1043**; cumulative 4602 + 433 = **5035**, 4602 + 1043 = **5645**.

**Why the widths move the way they do.**
1. *Cumulative increments widen with horizon* (case 90% band: −23.1/+34.4% at +1 → −33.7/+58.5% at +4)
   because trend uncertainty compounds: each extra week multiplies an uncertain ratio, and the realised
   rolling-7 ratios over the last five weeks span 0.749–1.208.
2. *Weekly `new` is relatively wider than the cumulative increment at the same horizon* (+4 new 90%:
   −37.0/+66.6% vs +4 cumulative increment −33.7/+58.5%), because a single week's count is noisier than a
   four-week aggregate in which oscillation partly averages out. The record supports this strongly: single
   weeks have moved ±27%, while the last two four-week sums (1819 and 1917) differ by only 5%.
3. *Deaths are wider than cases at the same horizon and type* (σ +0.03 throughout), because the counts are
   ~half the size (more Poisson noise) and because retrospective death confirmation adds a lumpier arrival
   process — evidenced by the 07-22 event's proportionally larger death uplift.
4. The +1 band is **wider in relative terms than last run's** (−23.1/+34.4% vs −22.4/+32.3%). Two effects
   push in opposite directions and the net is a modest widening: the +1 window is now an *entirely
   unobserved* week (last run's 8-day bridge contained a near-pinned Sunday remainder), which loosens it,
   while the anchor week is fully published and double-sourced through 10-16, which tightens the base.
   Four consecutive above-median outcomes also argue for not tightening.

Daily-terms sanity: +4 cumulative increment lo90 1232 over 28 days = 44.0/day (−37% on the current
69.4/day → a sustained ~−11%/week slide) and hi90 2946 = 105.2/day (+52% → the plateau breaks upward or a
backlog release lands). +4 weekly-new hi90 748 is **17% above the all-time weekly peak of 640** — i.e.
~5% probability is retained on a frank resurgence past the August peak, which is appropriate with Rt ≈ 1
and a growing active-case pool. lo90 at +4 (283) is 58% of the current level.

**Monotonicity checks (all ✔).** Case cumulative increments are non-decreasing across horizons at every
quantile: lo90 367/688/974/1232; lo50 428/831/1212/1571; median 477/948/1410/1859;
hi50 539/1096/1669/2245; hi90 641/1350/2127/2946. Deaths: lo90 163/306/433/546; lo50 196/381/554/717;
median 223/443/658/866; hi50 257/523/795/1067; hi90 315/663/1043/1442. Cumulative levels therefore exceed
the anchor (9552 / 4602) and are non-decreasing across horizons at every quantile ✔. All values are
non-negative integers ✔.

---

## 4. Deliverable 2 — Turning points

Classification is by the **net** change in the reported weekly incidence level at the end of +k versus
now (endpoint, not the extreme touched; up-then-down → plateau). The regimes are defined on the new-case
and new-death curves, never on the cumulative series, and each metric's regime is read from its own
series.

### 4.1 Current dynamics (both metrics)

| | cases | deaths |
|---|---|---|
| weekly level now (w/e 10-18) | **486** (7/7 days observed) | **221** (7/7) |
| last two w/w ratios | 0.951, **1.050** | 1.040, **0.948** |
| rolling-7 ratios (last two) | 1.041, **1.061** | 1.031, **0.940** |
| 3 / 4 / 5 / 6 / 7 / 8-wk log slopes | −0.1% / **+6.6%** / +2.4% / −1.9% / −3.4% / −2.7% per wk | −0.7% / **+4.6%** / +1.9% / −2.7% / −3.8% / — |
| 3-week moving average, last step | 444.3 → **478.7** (+7.7%) | — |
| 14-day block, last step | 870 → **949** (+4.4%/wk) | — |
| peak-to-now (9 wk) | −3.06%/wk | −3.9%/wk (221/367 over 9 wk) |
| Rt proxy = exp(2·slope) | **0.93 – 1.05**, adopted central **0.99** | 0.93 – 1.04, adopted central **0.98** |
| halving time at adopted median path | 43.9 weeks | 118 weeks (−0.59%/wk net) |
| batch artefact in anchor week? | no (max/mean 1.397, a Sat/Sun redistribution) | no (max/mean 1.30) |

`continued_trend` therefore means **"the established near-flat regime — a net decline between roughly
−0.7%/week and −13%/week — persists"**. This is the eighth re-basing of the term (five runs ago −1 to
−4%/wk; four ago 0 to −3.5%; three ago −10 to −20%; two ago −5 to −10%; last run −1.5 to −13%), stated
explicitly so the files remain comparable.

### 4.2 Bins, and the probabilities read off the Numbers distribution

Bins on the net change in the weekly level at +k versus now (cases **486**, deaths **221**).

- **`peak_decline` boundary = (steepest sustained three-week fall observed in this outbreak)^k.**
  Cases: w/e 09-06 (586) → w/e 09-27 (383) = 0.653584; ln = −0.425399, /3 = −0.141800 → 0.867793 →
  adopted **0.868**. Deaths: w/e 09-06 (276) → 09-27 (192) = 0.695652; ln = −0.362905, /3 = −0.120968 →
  0.886062 → adopted **0.886**. Unchanged in substance from last run (0.87 / 0.885) — the record itself
  has not changed.
- **`continued_trend` / `plateau` boundary = 0.993^k** (tightened from last run's 0.985^k). With the
  established regime now essentially flat, "the decline stops" has to be a tighter event, otherwise the
  median path itself would be classified as plateau. A net decline shallower than **0.7%/week** counts as
  the decline having stopped. Check: at +1 the median net ratio is 477/486 = 0.98148 < 0.993 ✔; at +4 it
  is 449/486 = 0.923868, inside [0.868⁴ = 0.567647, 0.993⁴ = 0.972293] ✔. This is a judgement call and
  the single most consequential structural choice in this deliverable: it keeps the median in
  `continued_trend`, and it is why `plateau` stays a modest bin (0.12–0.16 for cases) even though the
  epidemic is in fact plateauing — most of the "the epidemic is flat" probability mass lands in
  `reacceleration` (net ≥ +5%) or in the upper part of `continued_trend`.
- **`plateau` / `reacceleration` boundary = 1 + c_k, c_k = 0.05 / 0.09 / 0.12 / 0.15** at +1/+2/+3/+4 —
  a clear net upward move, widening with horizon because a larger absolute net change is needed to count
  as "substantial" over a longer window (structural prior, unchanged from previous runs).

| horizon | cases: PD < | CT | PL | RA > | deaths: PD < | CT | PL | RA > |
|---|---|---|---|---|---|---|---|---|
| +1 | 421.8 | 421.8–482.6 | 482.6–510.3 | 510.3 | 195.8 | 195.8–219.5 | 219.5–232.1 | 232.1 |
| +2 | 366.2 | 366.2–479.2 | 479.2–529.7 | 529.7 | 173.5 | 173.5–217.9 | 217.9–240.9 | 240.9 |
| +3 | 317.8 | 317.8–475.8 | 475.8–544.3 | 544.3 | 153.7 | 153.7–216.4 | 216.4–247.5 | 247.5 |
| +4 | 275.9 | 275.9–472.5 | 472.5–558.9 | 558.9 | 136.2 | 136.2–214.9 | 214.9–254.2 | 254.2 |

(Arithmetic: 486 × 0.868 = 421.8; × 0.753424 = 366.2; × 0.653972 = 317.8; × 0.567647 = 275.9.
486 × 0.993 = 482.6; × 0.986049 = 479.2; × 0.979147 = 475.8; × 0.972293 = 472.5.
486 × 1.05/1.09/1.12/1.15 = 510.3 / 529.7 / 544.3 / 558.9.
221 × 0.886 = 195.8; × 0.784996 = 173.5; × 0.695506 = 153.7; × 0.616218 = 136.2.
221 × 0.993^k = 219.5 / 217.9 / 216.4 / 214.9. 221 × 1.05/1.09/1.12/1.15 = 232.1 / 240.9 / 247.5 / 254.2.)

**The probabilities are the Numbers predictive mass in each bin — not free-hand.** Because the +1 bridge
is an exact 7-day week this run, the weekly `new` quantile ladder from §3.2 **is** the weekly level at the
horizon at every horizon +1…+4, so the bin probability is read directly by linear interpolation between
adjacent quantiles. (Last run needed a 0.88 scaling at +1 to strip out the Sunday remainder; no such step
is needed now.) Every classification is done on the whole 19-point ladder, never on the median alone.

*Worked example — cases +1.* Ladder (5th…95th): 367, 388, 404, 417, 428, 439, 448, 458, 467, **477**, 488,
499, 511, 524, 539, 555, 575, 601, 641.
P(level < 421.8) = 20 + 5 × (421.8 − 417)/(428 − 417) = 20 + 2.18 = **22.2%** → `peak_decline`.
P(level < 482.6) = 50 + 5 × (482.6 − 477)/(488 − 477) = 50 + 2.55 = **52.5%** → `continued_trend` =
0.525 − 0.222 = **0.303**.
P(level < 510.3) = 60 + 5 × (510.3 − 499)/(511 − 499) = 60 + 4.71 = **64.7%** → `plateau` =
0.647 − 0.525 = **0.122**; `reacceleration` = 1 − 0.647 = **0.353**. Raw sum 1.000 ✔.

*Worked example — cases +4.* Ladder 283, 314, 336, 355, 372, 388, 403, 418, 433, **449**, 467, 486, 506,
528, 553, 583, 619, 668, 748. P(< 275.9) = 5 − 5 × (283 − 275.9)/31 = **3.9%** (extrapolated below the
5th percentile using the lo90–lo80 gap); P(< 472.5) = 55 + 5 × (472.5 − 467)/19 = **56.5%**;
P(< 558.9) = 70 + 5 × (558.9 − 553)/30 = **71.0%** → PD 0.039, CT 0.526, PL 0.145, RA 0.290.

*Worked example — deaths +1.* Ladder 163, 175, 183, 190, 196, 202, 207, 213, 218, **223**, 229, 235, 242,
249, 257, 266, 277, 292, 315. P(< 195.8) = 20 + 5 × (195.8 − 190)/6 = **24.8%**;
P(< 219.5) = 45 + 5 × (219.5 − 218)/5 = **46.5%**; P(< 232.1) = 55 + 5 × (232.1 − 229)/6 = **57.6%**
→ PD 0.248, CT 0.217, PL 0.111, RA 0.424.

**DRC cases**

| horizon | raw (PD, CT, PL, RA) | continued_trend | reacceleration | plateau | peak_decline | any_substantial_change |
|---|---|---|---|---|---|---|
| +1 | 0.222, 0.303, 0.122, 0.353 | 0.30 | 0.36 | 0.12 | 0.22 | 0.70 |
| +2 | 0.122, 0.407, 0.161, 0.310 | 0.41 | 0.31 | 0.16 | 0.12 | 0.59 |
| +3 | 0.070, 0.473, 0.130, 0.327 | 0.47 | 0.33 | 0.13 | 0.07 | 0.53 |
| +4 | 0.039, 0.526, 0.145, 0.290 | 0.53 | 0.29 | 0.14 | 0.04 | 0.47 |

(Raw cut points: +2 P(<366.2) = 12.2%, P(<479.2) = 52.9%, P(<529.7) = 69.0%;
+3 P(<317.8) = 7.0%, P(<475.8) = 54.3%, P(<544.3) = 67.3%.)

**DRC deaths**

| horizon | raw (PD, CT, PL, RA) | continued_trend | reacceleration | plateau | peak_decline | any_substantial_change |
|---|---|---|---|---|---|---|
| +1 | 0.248, 0.217, 0.111, 0.424 | 0.22 | 0.42 | 0.11 | 0.25 | 0.78 |
| +2 | 0.166, 0.319, 0.148, 0.367 | 0.32 | 0.37 | 0.15 | 0.16 | 0.68 |
| +3 | 0.117, 0.392, 0.169, 0.322 | 0.39 | 0.32 | 0.17 | 0.12 | 0.61 |
| +4 | 0.087, 0.451, 0.182, 0.280 | 0.45 | 0.28 | 0.18 | 0.09 | 0.55 |

(Raw cut points: +2 P(<173.5) = 16.6%, P(<217.9) = 48.5%, P(<240.9) = 63.3%;
+3 P(<153.7) = 11.7%, P(<216.4) = 50.9%, P(<247.5) = 67.8%;
+4 P(<136.2) = 8.7%, P(<214.9) = 53.8%, P(<254.2) = 72.0%.)

Every row sums to 1.00; `continued_trend + any_substantial_change = 1` and
`any = plateau + peak_decline + reacceleration` at every horizon ✔. Rounding is by largest remainder on
the ×100 values, all adjustments of 0.01 and all noted: cases +1 RA 0.353 → 0.36 (tie with CT broken
toward the larger bin); cases +3 RA 0.327 → 0.33; cases +4 PD 0.039 → 0.04 and CT 0.526 → 0.53 (PL 0.145
kept at 0.14); deaths +1 PD 0.248 → 0.25 and CT 0.217 → 0.22; deaths +2 PD 0.166 → 0.16 (rounded *down*
by largest remainder so the row sums to 1.00); deaths +3 PD 0.117 → 0.12 and PL 0.169 → 0.17.

**Reading the pattern.**
- `continued_trend` **rises** with horizon (0.30 → 0.53 for cases) and `peak_decline` falls. This is an
  arithmetic consequence of the bin construction, not a change of view: at +1 the CT bin spans only
  421.8–482.6 (net −13% to −0.7%), a window a single week's ±15% oscillation easily overshoots, whereas at
  +4 it spans 275.9–472.5, covering most of the predictive mass. Point-in-time probabilities need not be
  monotone and here they are strongly non-monotone ✔.
- `reacceleration` is **raised again** at every horizon (cases 0.36/0.31/0.33/0.29 against last run's
  0.31/0.25/0.20/0.17; deaths 0.42/0.37/0.32/0.28 against 0.26/0.21/0.18/0.15). The direct cause is that
  the "now" level (486) sits only 1.9% above the +1 median (477), so a +5% net rise is a very short step,
  and the whole median path sits just below "now". The in-repo support is the 4-week fit (+6.6% cases,
  +4.6% deaths), the MA3 turning up (+7.7%), the last 14-day block up 4.4%/week, and the 10-16 rolling-7
  window at 501, the highest since 09-11. It is not raised further because the 6–9-week slopes remain
  negative and no week since 08-16 has exceeded 640.
- `reacceleration` is the **largest single bin for deaths at +1 (0.42)**. This is the mechanical mirror of
  last run (where `peak_decline` was the largest death bin at 0.41 for the opposite reason): the current
  death week's implied CFR of 0.455 is the lowest of the last five weeks, so the median reverts *upward*
  to 223, which leaves the RA boundary (232.1) only 4.1% above the median. A meaningful share of paths
  reverts further than the median. This bin is the single most CFR-sensitive number in the file: had the
  CFR route alone been used (median 225) RA would be ~0.45; had the direct-trend route alone been used
  (median 220) RA would be ~0.38. The adopted blend sits between them, and the sensitivity is stated
  rather than hidden.
- **Reporting artefacts can move these regimes** — they are defined on the *reported* series. A partial
  release from the ~917 standing suspect pool (§3.1 b) would push mass out of PD into PL/RA at every
  horizon; a reversal of the new Sat-low/Sun-high reporting pattern across a week boundary could move a
  single week's level by several per cent without any change in transmission.
- **Death `any` exceeds case `any` at every horizon** (0.78/0.68/0.61/0.55 vs 0.70/0.59/0.53/0.47),
  because the death bands are wider (σ +0.03), because the death PD boundary is shallower (0.886 vs
  0.868), and because the death median reverts upward from the current level while the case median
  reverts downward.

---

## 5. Deliverable 3 — Spillover

**Evidence used.**
1. *Realised precedent (in-repo).* 15 of Uganda's 20 cases are `imported_cases` and 5 are `local_cases` —
   cross-border spread from DRC has already happened and produced onward generations; P(onward |
   importation) is demonstrably not small (5/15 = 0.33 at national level).
2. *Base rate (in-repo).* Across 22.4 weeks (2026-05-14 → 2026-10-18 = 157 days) in which DRC reached
   9552 confirmed cases, **exactly one** neighbour recorded a case (Uganda), all importations in the first
   ~6 weeks; Uganda's last case was **2026-06-21**, i.e. **119 days** before the anchor and **121 days
   (17.3 weeks)** before the cutoff. **Eight of the nine neighbours have recorded no case in ~22 weeks.**
   A strong and still-strengthening empirical brake.
3. *Force of infection (in-repo).* DRC weekly incidence is now **~486** against the 431 last run assumed
   (ratio 1.128), and the **four-week post-cutoff forecast increment is 1791 against 1514**
   (ratio **1.183**) because the decline has ended. §4 moves mass further toward persistence and
   reacceleration. Each per-neighbour +4 importation probability is therefore scaled **×1.12** from the
   2026-10-13 run: 1.183 (forward incidence) × 0.942 (the case-free base lengthening from 16.3 to 17.3
   neighbour-weeks) = 1.114, rounded to **1.12** for the §4 shift toward persistence.
4. *Corridor geography (partly evidenced in-repo).* `README_bdbv2026_mobility_data.md` records seven
   DRC→Uganda points of entry with **4357 mean daily passengers**, every one in **Ituri** (Ariwara, Aru,
   Mahagi, Boga) or **Nord Kivu** (Kamango, Mutwanga, Binza) — the same two provinces that supply the
   Flowminder short-trip cohort origin zones (Bunia, Mongbwalu, Nyankunde, Rwampara; Beni, Butembo,
   Katwa). Direct in-repo evidence that the epicentre sits on the **Uganda** corridor, with Ituri also
   reaching toward South Sudan/CAR in the north and Nord-Kivu toward Rwanda and Burundi in the south.
5. *Demonstrated interruption (in-repo).* 5465 travellers screened, 594/604 alerts verified (98.3%),
   821/831 contacts completing 21-day follow-up (98.8%), 3525 persons tested — active border/alert control
   is in place regionally and has worked.

**Drivers that could not be assessed.** The repo contains **no sub-national DRC case data**, so the
distance from active transmission to each specific border is inferred only from the mobility layers, not
measured. There is **no neighbour-side surveillance data at all** for any of the nine, so the relative
detection-capacity ranking and the `f_max` onward-transmission priors are **structural priors**, not data.
The mobility mirror is frozen at `checked_at` 2026-07-27 and measures only the DRC→Uganda direction; there
is no quantified corridor for any other neighbour. Uganda's own feed is **84 days stale**, so a Uganda
event in August, September or October would be invisible here — the single largest unquantifiable risk in
this deliverable, and it has now grown by another week.

**Construction.** The event window starts at the information cutoff (2026-10-20T00:00Z), so it spans
**5 / 12 / 19 / 26 days** to +1/+2/+3/+4. A +4 cumulative importation probability is set per neighbour,
then scaled back to +1…+3 in proportion to the **cumulative forecast DRC incidence inside the event
window**. From §3.1 the anchor→horizon increments are 477 / 948 / 1410 / 1859, of which the one
pre-cutoff day 10-19 (≈ 477/7 = 68) is removed: **409 / 880 / 1342 / 1791**, giving fractions
409/1791 = **0.2284**, 880/1791 = **0.4913**, 1342/1791 = **0.7493**, **1.0000**. This makes the spillover
CSV a mechanical function of the Numbers CSV.

**Uganda is set from its own record, then cross-checked against that scaling.** Nine distinct case-arrival
days occurred in DRC's outbreak weeks 1–6, then **zero in the following 17.3 weeks**; a Jeffreys-style
weekly point estimate is 0.5/17.3 = **0.029/week**. Last run's adopted hazard was 0.047/week; scaling by
the forward-incidence ratio and the lengthened case-free base gives 0.047 × 1.183 × 0.942 = 0.0524 →
**0.052/week adopted**. Cumulative hazard H = 0.052 × days/7 → 0.03714, 0.08914, 0.14114, 0.19314;
P(≥1) = 1 − e^(−H) = **0.037, 0.085, 0.132, 0.176**. The incidence-fraction route gives
0.170 × 1.12 = **0.190** at +4. The two are reconciled by adopting **+4 = 0.183** (between them), then
scaling: +1 = 0.183 × 0.2284 = **0.042**; +2 = 0.183 × 0.4913 = **0.090**; +3 = 0.183 × 0.7493 = **0.137**.
The two views agree to within **0.007** at every horizon.

| neighbour | rationale (structural prior where noted) | imported +4 | f_max = P(onward \| imported) |
|---|---|---|---|
| Uganda | the only neighbour with realised importation in this outbreak; 7 PoEs / 4357 passengers per day from the two epicentre provinces; 17 weeks case-free with 98.8% contact-tracing completion | **0.183** | 0.30 (evidenced: 5 local / 15 imported = 0.33, damped for demonstrated tracing) |
| Rwanda | direct Nord-Kivu/Sud-Kivu border, densest formal traffic; strong response capacity partly offsets | 0.072 | 0.25 |
| South Sudan | borders NE DRC (Ituri/Haut-Uele); weak surveillance, high informal movement | 0.062 | 0.45 |
| Burundi | Sud-Kivu border, dense movement | 0.047 | 0.35 |
| Tanzania | lake/land border, lower-volume corridors | 0.032 | 0.35 |
| Central African Republic | northern DRC border, remote, weak capacity | 0.022 | 0.45 |
| Republic of the Congo | western DRC / Kinshasa–Brazzaville corridor, far from the inferred epicentre | 0.022 | 0.32 |
| Zambia | southern DRC border, far from the epicentre | 0.020 | 0.30 |
| Angola | south-western DRC border, farthest | 0.015 | 0.30 |

Scaling arithmetic (example, Rwanda): 0.064 (prior +4) × 1.12 = 0.07168 → **0.072**;
+1 = 0.072 × 0.2284 = 0.01644 → **0.016**; +2 = 0.072 × 0.4913 = 0.03537 → **0.035**;
+3 = 0.072 × 0.7493 = 0.05395 → **0.054**.

**`ANY_NEIGHBOUR` dependence assumption.** The dominant common driver — DRC incidence near the borders —
is already shared, because every neighbour's probability is scaled by the *same* Numbers path. Conditional
on that path, the residual cross-border events are treated as **independent**, so ANY = 1 − ∏(1 − p_i).
This is a mild assumption: correlated shocks (one large cross-border movement event) would push ANY down
toward max_i p_i, and the bound check confirms the result stays well inside the admissible range.

| horizon | ∏(1 − p_i) | ANY imported | max_i p_i | Σ_i p_i | bounds hold |
|---|---|---|---|---|---|
| +1 | 0.896495 | **0.104** | 0.042 | 0.108 | ✔ |
| +2 | 0.787421 | **0.213** | 0.090 | 0.233 | ✔ |
| +3 | 0.691910 | **0.308** | 0.137 | 0.354 | ✔ |
| +4 | 0.605733 | **0.394** | 0.183 | 0.475 | ✔ |

(+4 product: 0.817 × 0.928 = 0.758176; × 0.938 = 0.711169; × 0.953 = 0.677744; × 0.968 = 0.656056;
× 0.978 = 0.641623; × 0.978 = 0.627507; × 0.980 = 0.614957; × 0.985 = **0.605733**.)

**`local_transmission` = imported × f_max × lag_k**, with lag_k = (0.40, 0.65, 0.84, 1.00) for the
5/12/19/26-day windows, reflecting the ~1–2 week delay to a detectable second generation (structural
prior). Worked examples: Uganda +3 = 0.137 × 0.30 × 0.84 = 0.034524 → **0.035**; South Sudan +4 =
0.062 × 0.45 × 1.00 = 0.0279 → **0.028**; Angola +1 = 0.003 × 0.30 × 0.40 = 0.00036 → **0.001**
(floored at 0.001 to stay interior). `ANY_NEIGHBOUR` local by the same product formula on the rounded
per-neighbour locals: +1 **0.017** (Σ 0.017, max 0.005 ✔), +2 **0.049** (Σ 0.050, max 0.018 ✔),
+3 **0.093** (Σ 0.097, max 0.035 ✔), +4 **0.147** (Σ 0.156, max 0.055 ✔).

`local ≤ imported` and non-decreasing across +1…+4 hold for every entity at every horizon; no probability
is 0.000 or 1.000 (minimum 0.001, maximum 0.394).

---

## 6. Deliverable 4 — Underreporting (present-state nowcast at 2026-10-18, no horizons)

The target is the share of **true** cases (by symptom onset) and deaths (by date of death) up to the
anchor that is **never** reported as confirmed. Reports still pending belong to §7.

**Signal 1 — observed-vs-expected CFR: unchanged, mildly favourable.** Reported confirmed CFR =
4602/9552 = **48.18%**, inside a 48.2–48.3% band for seven weeks. On the resolved cohort
4602/(4602 + 2550) = **64.35%**, improving ~0.2 pp/week. Marginal same-interval 0.501 → 0.460 → 0.503 →
**0.455**; four-week robust **0.4783**, six-week **0.4801**. The only in-repo counterfactual for a
well-ascertained, early-detected BDBV cohort is Uganda: **2/20 = 10%** (18/20 recovered, all cases
detected via screening/contact tracing, **3525 tests for 20 confirmed = 176 tests per case**). The
DRC-vs-Uganda gap (0.48 vs 0.10) cannot plausibly be all care quality — a large part remains selective
confirmation of severe/fatal presentations. Both channels plateaued together, so the plateau is not an
ascertainment shift in either direction.

**Signal 2 — community deaths / retro-confirmation: unchanged, adverse.** The single-day +236 confirmed
deaths on 2026-07-22 (64% of that day's +369 cases) remains direct evidence of a standing pool of deaths
not confirmed when they occurred. `national_cumulative_suspected_deaths` was last populated 2026-07-11
(value 91) and is in `missing_columns` for every subsequent INSP fallback — the suspected-death channel
has now been dark for **99 days (14.1 weeks)**.

**Signal 3 — testing / lab backlog: still cannot assess; now 74 days stale.**
`national_suspected_cases_under_investigation` has no reading after **2026-08-05 (14673)**. Ratio to
cumulative confirmations 14673/9552 = **1.54:1** (was 1.63) — but the numerator is 74 days stale while the
denominator grew 6.4% in eight days, so the apparent improvement is purely an artefact of a frozen
numerator and **cannot be read as ascertainment improving**.

**Signal 4 — care-seeking / isolation access: FAVOURABLE this run, reversing last run's adverse read.**
Clean weekly means of `national_suspected_cases_in_isolation`: 855.6 (w/e 09-13) → 902.7 (09-20) → 840.4
(09-27) → 904.3 (10-04, from the now-complete 10-03 row: 869, 846, 824, 896, 890, 1066 over 09-29…10-06
is the wrong window — the w/e 10-04 clean mean is (759 + 851 + 842 + 869 + 846 + 824 + 896)/7 = 5887/7 =
**841.0**) → **953.1** (10-11: 890, 1066, 980, 950, 946, 945, 895 = 6672/7) → **917.1** (10-18: 899, 903,
924, 916, 916, 925, 937 = 6420/7). The record single-day value of 1066 (10-06) has not been revisited and
the weekly mean has fallen **3.8%**. Suspects held per unit of weekly confirmed incidence: 1.73 → 2.06 →
**1.89**. Against ~69.4 confirmations/day that is **~13.2 days' worth** of unresolved suspects (last run
~15.5). The pool is shrinking while confirmations rise: throughput has improved. This is the direct
evidence for raising the case reporting rate.

**Signal 5 — contact follow-up: could not assess for DRC.** DRC reports no contact-tracing completeness in
this feed, whereas Uganda reports 821/831 contacts completing 21-day follow-up (98.8%) and 594/604 alerts
verified (98.3%). The absence of the DRC metric is itself a surveillance-completeness gap.

**Signal 6 — publication-pipeline stability: MARKEDLY IMPROVED.** The mirror now reaches **2026-10-16**,
so 10-11 → 10-16 are double-sourced; the previously absent **10-03 row has been backfilled** (8544/4114);
only 10-17 and 10-18 are uncorroborated (two days, against four last run); the one new parser conflict
(10-11, 9066 vs 9065) is a single case; and `outdated_INSP_reports.csv` logged **no new supersession**.
The 10-07/10-08 sentinel blanks persist but are two weeks old and fully absorbed. Net: **favourable for
both the median and the band width**; last run's downgrade is reversed.

**Triangulation → one reporting-rate distribution per metric.** Signals 4 and 6 have both moved from
adverse to favourable; Signals 1 and 5 are unchanged; Signals 2 and 3 are unchanged in substance and one
week more stale. Net: a **small upward revision** of both medians (reversing last run's cut), larger for
cases because the improving signal is a *suspected-case* throughput signal, and a **slight narrowing** of
both 90% bands on the better corroboration.

| metric | reporting_rate median | 50% band | 90% band | underreporting_rate median | underreporting_factor median |
|---|---|---|---|---|---|
| DRC cases | **0.458** (was 0.450) | 0.384–0.551 | 0.277–0.685 | **0.542** | **2.18** |
| DRC deaths | **0.620** (was 0.615) | 0.537–0.706 | 0.418–0.829 | **0.380** | **1.61** |

Ladders are linear in z about the median with σ_dn = 0.1100 / σ_up = 0.1380 (cases) and
σ_dn = 0.1230 / σ_up = 0.1270 (deaths); e.g. cases lo90 = 0.458 − 1.645 × 0.1100 = 0.458 − 0.180950 =
**0.277**, hi90 = 0.458 + 1.645 × 0.1380 = 0.458 + 0.227010 = **0.685**; deaths lo90 =
0.620 − 1.645 × 0.1230 = 0.620 − 0.202335 = **0.418**, hi90 = 0.620 + 1.645 × 0.1270 = **0.829**.
Deaths remain better ascertained than cases (fatal cases are conspicuous, and Signal 2 shows they are
eventually retro-confirmed); the 14-week blackout of the suspected-death channel argues for a deeper cut,
but it is priced in the wide 90% band rather than the median, because the observed death channel is
monotone and tracked the case channel exactly (six-week marginal CFR 0.4801).

**Implied true CFR** = reported CFR × (reporting_rate_cases / reporting_rate_deaths) =
0.4783 × (0.458/0.620) = 0.4783 × 0.738710 = **0.3533 → 35.3%**. Prior runs: 36.0%, 35.7%, 35.7%, 35.6%,
34.6%, 34.8%, 35.7%, 35.3% — now 35.3%, **stable within 1.4 pp across nine runs** ✔. ~35% for BDBV with
saturated care sits sensibly between Uganda's well-managed 10% and the reported confirmed-cohort
48.2% / 64.4%. This is the quantitative link to the CFR path in §3.1.

**Transforms are exact and quantile-consistent.** `underreporting_rate` quantiles are the mirrored
reporting-rate quantiles (lo90_u = 1 − hi90_r etc.); `underreporting_factor` quantiles are the
inverted-and-mirrored ones (lo90_f = 1/hi90_r, hi90_f = 1/lo90_r). Spot checks: 1 − 0.685 = 0.315 ✔;
1 − 0.458 = 0.542 ✔; 1 − 0.277 = 0.723 ✔; 1 − 0.829 = 0.171 ✔; 1 − 0.418 = 0.582 ✔;
1/0.685 = 1.4599 → 1.46 ✔; 1/0.458 = 2.1834 → 2.18 ✔; 1/0.277 = 3.6101 → 3.61 ✔;
1/0.620 = 1.6129 → 1.61 ✔; 1/0.829 = 1.2063 → 1.21 ✔; 1/0.418 = 2.3923 → 2.39 ✔.
Medians map to medians; no reporting_rate reaches 1.000 (maximum 0.829); all three quantities are monotone
transforms of the single reporting-rate distribution ✔.

---

## 7. Deliverable 5 — Late reporting (cohort week ending 2026-10-18)

This is the **recoverable** part of the shortfall; §6 is the permanent part. The two partition the missing
reports: `still_unreported_+4` ≥ the §6 `underreporting_rate` for the same metric, the small excess being
backfill that lands after +4.

**Structural note — there is NO calendar truncation this week.** The cohort week is Mon 2026-10-12 → Sun
2026-10-18 and the data end on Sunday 2026-10-18, so **7 of 7 days are observed for both metrics**. For
the first time in this series of runs, `unreported_this_week` measures *only* occurrence-date reporting
delay plus the permanent shortfall — no weekend-completion component at all. This is the dominant reason
both `unreported_this_week` values fall sharply (cases 0.689 → 0.631; deaths 0.591 → 0.515).

**Prior-run validation of this deliverable.** Last run's cohort week (w/e 10-11) had R_now = 375 of a
now-published calendar-complete **463**, i.e. **19.0%** of the week was missing from the 1-day gap; the
estimated calendar-complete value (431) was **6.9% low**. For deaths, R_now = 188 of a published **233** →
**19.3%** missing; the estimate (218) was **6.4% low**. The adopted Sunday factors (cases 0.90, deaths
1.00) versus realised (**1.33** and **1.35**) explain the miss exactly: the Sunday reporting factor has
inverted (headline event 2). No Sunday factor is needed this run, so this error class cannot recur here;
it is instead folded into the §3.2 band width, because a week boundary that lands on an unusually heavy or
light reporting day now moves a weekly level by ±5%.

**DRC delay shape (from the data), and what changed this week.**
- The 07-22 event added +369 cases on a clean base of ~78/day → ≈ 291 retrospective cases ≈ 3.7 clean days
  ≈ **0.53 of a clean week**; and +236 deaths on a clean base of ~39/day → ≈ 197 retrospective deaths
  ≈ 5.1 clean days ≈ **0.72 of a clean week**. The retrospective uplift is proportionally *larger* for
  deaths than for cases — the asymmetry is carried below.
- **No retrospective restatement this week**: `outdated_INSP_reports.csv` is unchanged at 5 rows. Because
  the INSP series is cumulative **by report date**, a case with onset in week W confirmed in week W+1
  increments W+1's cumulative rather than restating W's, so occurrence-date late attribution is
  structurally invisible and must be sized indirectly.
- Indirect sizing, and the change this week: **~917 suspects are held in isolation against ~69.4
  confirmations/day — roughly 13.2 days' worth** (last run ~15.5), and the suspects-per-weekly-confirmation
  ratio is **1.89**, down from 2.06. The pool is draining. That lowers `R_ever` for cases from 1.26 to
  **1.24**; the death multiplier is cut from 1.30 to **1.28** (the 07-22 asymmetry and the 14-week
  blackout of the suspected-death channel are unchanged, but general backlog pressure has eased).

**DRC cases arithmetic.**
- R_now (reported so far for the cohort week) = 9552 − 9066 = **486** (7 of 7 days).
- Calendar-complete = **486** — no completion step needed.
- R_ever (eventual reported for that occurrence week) = 486 × **1.24** = 602.6 → **603**.
  Counterweights keeping it well below the 07-22 precedent of ×1.53: a monotone, double-sourced series
  through 10-16 and a draining suspect pool.
- T (true cases occurring in that week) = R_ever / permanent reporting rate = 603 / 0.458 = 1316.6 →
  **1317**.
- `unreported_this_week` = 1 − R_now/T = 1 − 486/1317 = 1 − 0.369020 = 0.630980 → **0.631**
  (last run 0.689; the fall is the removal of the calendar gap, partly offset by nothing else — the
  reporting rate moved favourably too).
- Permanent shortfall = 1 − 0.458 = **0.542** (= §6's `underreporting_rate`).
  `still_unreported_+4` = **0.559** (0.017 above the permanent floor = the post-+4 tail; trimmed from
  0.018 because the suspect pool is draining, so slightly less backfill lands after four weeks).
- Total recoverable within 4 weeks = 0.631 − 0.559 = **0.072**.
- Split **52/26/13/9%** (structural prior; **less front-loaded** than last run's 58/24/11/7 because there
  is no calendar gap for +1 to close — the whole recoverable total is now occurrence-date lab/investigation
  catch-up, which arrives more evenly):
  0.072 × 0.52 = 0.03744; × 0.26 = 0.01872; × 0.13 = 0.00936; × 0.09 = 0.00648 → rounded
  **0.038, 0.019, 0.009, 0.006** (sum 0.072 exactly after assigning the 0.001 rounding residue to +1).
- Recursion: 0.631 − 0.038 = 0.593 → −0.019 = 0.574 → −0.009 = 0.565 → −0.006 = **0.559** ✔ (≥ 0.542 ✔).

**DRC deaths arithmetic.**
- R_now = 4602 − 4381 = **221** (7 of 7 days); calendar-complete = **221**.
- R_ever = 221 × **1.28** = 282.9 → **283** (larger uplift than cases, per the 0.72-vs-0.53 batch
  asymmetry and the 14-week suspected-death blackout).
- T = 283 / 0.620 = 456.5 → **456**.
- `unreported_this_week` = 1 − 221/456 = 1 − 0.484649 = 0.515351 → **0.515** (last run 0.591).
- Permanent shortfall = 1 − 0.620 = **0.380**; `still_unreported_+4` = **0.398** (tail 0.018, held).
- Recoverable = 0.515 − 0.398 = **0.117** — still much larger than for cases (0.072), the correct
  asymmetry: the death channel carries the bigger retrospective-confirmation component.
- Split **50/27/14/9%** → 0.0585, 0.03159, 0.01638, 0.01053 → rounded **0.058, 0.032, 0.016, 0.011**
  (sum 0.117 exactly after trimming the +1 rounding residue).
- Recursion: 0.515 − 0.058 = 0.457 → −0.032 = 0.425 → −0.016 = 0.409 → −0.011 = **0.398** ✔ (≥ 0.380 ✔).

**Signals that could not be assessed.** There is no line-list, no onset-date or death-date distribution,
and no reporting-delay distribution anywhere in the repo, so the *shape* of the delay (fast lab catch-up
vs dragged backlog) is inferred only from the 07-22 batch precedent and the isolation-stock ratio — both
indirect. The 74-day-dark investigation queue means the size of the confirmable-but-unconfirmed pool is
unknown. The split percentages (52/26/13/9 and 50/27/14/9) are **structural priors**. A factor this week
that cannot be sized is whether the new Sat-low/Sun-high reporting pattern reflects a within-week
processing schedule that could itself shift the apparent cohort composition; it is carried in the right
tail of `unreported_this_week`.

**Quantiles.** They are derived from scenarios that vary (i) the `R_ever` multiplier (cases 1.10–1.44,
deaths 1.13–1.48), (ii) the permanent reporting rate over its §6 90% range, and (iii) the front-load share
(45–70%). Two corner scenarios frame the case 90% range: *low* (R_ever ×1.10 → 535, rr 0.685 → T 781) →
unreported = 1 − 486/781 = **0.378**; *high* (×1.44 → 700, rr 0.277 → T 2527) → 1 − 486/2527 = **0.808**.
Adopted 90% band **[0.452, 0.790]** (the corners are joint extremes and are not used as the 5th/95th
percentiles). Deaths: *low* (×1.13 → 250, rr 0.829 → T 301) → 1 − 221/301 = **0.266**;
*high* (×1.48 → 327, rr 0.418 → T 782) → 1 − 221/782 = **0.717**; adopted **[0.340, 0.690]**.
The ladders are then linear in z with σ_dn = (median − lo90)/1.645 and σ_up = (hi90 − median)/1.645:
cases **0.108815 / 0.096657**; deaths **0.106383 / 0.106383** (symmetric).

`late_report_fraction` ladders are lognormal multiples of their medians with a common multiplier set
(lo90 ×0.280, lo80 ×0.371, lo70 ×0.449, lo60 ×0.521, lo50 ×0.594, lo40 ×0.667, lo30 ×0.742, lo20 ×0.822,
lo10 ×0.907, hi10 ×1.066, hi20 ×1.137, hi30 ×1.215, hi40 ×1.304, hi50 ×1.407, hi60 ×1.532, hi70 ×1.690,
hi80 ×1.914, hi90 ×2.300) — the same wide, right-skewed shape as previous runs, reflecting that the
*timing* of backfill is far more uncertain than its total. Example (cases +1, median 0.038):
lo90 = 0.038 × 0.280 = 0.01064 → **0.011**; hi90 = 0.038 × 2.300 = 0.0874 → **0.087**.

`still_unreported_fraction` at quantile q is `unreported(q) − c_k × R_tot × f(q)`, where
R_tot = 0.072 (cases) / 0.117 (deaths); c_k = (0.5278, 0.7917, 0.9167, 1.0000) for cases and
(0.4957, 0.7692, 0.9060, 1.0000) for deaths are the cumulative shares of the recoverable total; and f(q)
scales the recoverable total across scenarios (larger when the permanent rate is high, i.e. at the low end
of `unreported`): cases f = 1.30, 1.22, 1.16, 1.12, 1.08, 1.05, 1.03, 1.02, 1.01, 1.00, 0.99, 0.98, 0.97,
0.95, 0.93, 0.90, 0.87, 0.83, 0.78 across lo90 → hi90; deaths f = 1.20, 1.15, 1.11, 1.08, 1.06, 1.04,
1.025, 1.015, 1.008, 1.00, 0.992, 0.984, 0.975, 0.962, 0.948, 0.928, 0.906, 0.875, 0.835 (gentler, so the
death lo90 `still_unreported_+4` of 0.200 stays above the §6 death `underreporting_rate` lo90 of 0.171).
Worked example (cases, median column): still_+1 = 0.631 − 0.5278 × 0.072 × 1.00 = 0.631 − 0.038 =
**0.593**; still_+4 = 0.631 − 0.072 = **0.559** ✔. (Deaths lo90 +1: 0.340 − 0.4957 × 0.117 × 1.20 =
0.340 − 0.0696 = **0.270**.)
Because the quantiles come from scenarios rather than from differencing, the identities hold **exactly at
the medians** and only approximately elsewhere, as the brief allows — but at **every** quantile level
`still_unreported` is non-increasing in k and ≤ `unreported_this_week`, verified row by row (cases lo90:
0.452 ≥ 0.403 > 0.378 > 0.366 > 0.358; cases hi90: 0.790 ≥ 0.760 > 0.746 > 0.739 > 0.734; deaths lo90:
0.340 ≥ 0.270 > 0.232 > 0.213 > 0.200; deaths hi90: 0.690 ≥ 0.642 > 0.615 > 0.601 > 0.592).
All fractions lie in [0, 1] ✔. `horizon_week_ending` (10-25, 11-01, 11-08, 11-15) is identical to the
numbers/turning-points/spread `horizon_date` values at the same +k ✔.

Median identities: cases 0.038 + 0.019 + 0.009 + 0.006 + 0.559 = **0.631** ✔;
deaths 0.058 + 0.032 + 0.016 + 0.011 + 0.398 = **0.515** ✔.

---

## 8. Cross-deliverable coherence

1. **Numbers ↔ turning points.** The regime probabilities are computed from the **same predictive
   distribution** as Numbers, by mapping each horizon's 19-point weekly-level quantile ladder through the
   bin boundaries and interpolating — never by classifying the median alone. This run the mapping is
   exact at every horizon, because the +1 bridge is a clean 7-day week, so the Numbers `new` ladder *is*
   the weekly level (no Sunday-remainder scaling was needed, unlike the last two runs). At +1 the median
   (477 cases) sits inside `continued_trend`, yet `peak_decline` gets 0.22 because 22.2% of the ladder
   lies below 421.8, and `reacceleration` gets 0.36 because 35.3% lies above 510.3. Every row sums to 1.00
   and every `any_substantial_change` is the exact sum of its three components ✔. The shift versus last
   run is driven entirely by the Numbers shift: the median weekly path moved from 431 → 417 → 402 → 386 →
   369 (−14.4% net) to 486 → 477 → 471 → 462 → 449 (−7.6% net), which is what pushes mass into
   `reacceleration` (cases 0.31/0.25/0.20/0.17 → 0.36/0.31/0.33/0.29) and out of `peak_decline`
   (0.25/0.16/0.11/0.07 → 0.22/0.12/0.07/0.04).
2. **Numbers ↔ underreporting.** Numbers forecast *reported* counts, so ascertainment enters them only
   through **changes** in reporting over the window. **Stable ascertainment is assumed in-window**: no
   drift in the reporting rate is built into the medians, which is why the §6 adjustment (0.450 → 0.458
   for cases) shifts the *interpretation* of the counts, not the counts. This is a deliberate judgement
   call, and it is the right one this week: Signal 4 shows the suspect pool draining *while* confirmations
   rise, which is consistent with a constant ascertainment rate and more true cases, rather than with a
   rising ascertainment rate on a falling epidemic. The alternative reading — that the five-week plateau
   is an ascertainment artefact — is rejected because deaths plateaued with cases (§3.1 a), and a
   case-side testing artefact would not move the death channel. The residual possibility that the ~917
   standing pool is released into confirmations is priced into the **right tail** of §3.2 (hi90 at +4 =
   2946 cases, 52% above today's daily rate), not into the median. The case-vs-death ascertainment gap
   (0.458 vs 0.620, ratio 0.739) is exactly what turns the reported CFR of 47.8–48.2% into a true CFR of
   **35.3%** — within 1.4 pp of all eight previous runs — and the reported death-to-case relationship in
   §3.1 is kept consistent with it: the forecast marginal CFR path (0.4675 → 0.4659 on the cumulative
   increments) interpolates the *observed* 0.455 (latest week) and 0.4721 (three-week robust), not an
   assumed improvement.
3. **Late reporting ↔ underreporting.** The two partition the missing reports and do not double count:
   `unreported_this_week` is the total shortfall for the cohort week; the §6 `underreporting_rate` is the
   permanent floor; the recoverable backfill is the difference. `still_unreported_+4` ≥
   `underreporting_rate` in both metrics by a deliberately small tail — cases 0.559 vs 0.542 (+0.017);
   deaths 0.398 vs 0.380 (+0.018) — and the inequality holds at **every** quantile level (cases lo90 0.358
   vs 0.315; hi90 0.734 vs 0.723; deaths lo90 0.200 vs 0.171; hi90 0.592 vs 0.582). Implied share of the
   cohort's true counts reported by +k (assuming the cohort's ascertainment matches §6):

   | +k | cases 1 − still_unrep | ÷ permanent ceiling 0.458 | deaths 1 − still_unrep | ÷ 0.620 |
   |---|---|---|---|---|
   | +1 | 0.407 | 88.9% of all reports that will ever arrive | 0.543 | 87.6% |
   | +2 | 0.426 | 93.0% | 0.575 | 92.7% |
   | +3 | 0.435 | 95.0% | 0.591 | 95.3% |
   | +4 | 0.441 | 96.3% | 0.602 | 97.1% |

   Both are plausible, and both are **higher at +1 than last run's 84.9% / 83.6%** — correctly, because
   this cohort week carries zero calendar truncation whereas last week's carried one missing day and the
   week before two. The brief's literal product `reporting_rate × (1 − still_unrep_+k)` gives
   0.186/0.195/0.199/0.202 (cases) and 0.337/0.357/0.366/0.373 (deaths); that product applies the
   ascertainment discount a second time to a fraction already expressed relative to *true* counts, so the
   direct column above is the coherent reading and is the one used for the plausibility check.
4. **Late reporting ↔ numbers.** The backlog arrival assumption is shared and the arithmetic is the same.
   The +1 increment of 477 cases is a clean forecast week (no cohort-week remainder is embedded in it this
   run, unlike the last two), and §7's `late_report_+1` of 0.038 of the true cohort
   (≈ 0.038 × 1317 ≈ **50 cases**; deaths 0.058 × 456 ≈ **26**) is the occurrence-date backfill from the
   10-12…10-18 cohort that arrives inside that same +1 window and is therefore part of the 477 / 223.
   The recent dip is read in light of §7 exactly as the brief requires, and this run the reading is again
   decisive: the w/e 09-27 dip (383) was neither truncation nor the level — the following three weeks
   published at 487, 463 and 486, averaging **478.7**. That is why the +1 median applies a step of only
   −1.9% from the observed 486 (via a base of 478) rather than carrying any dip or any steep decline
   forward. The low Saturday (40 on 10-17) is likewise read as within-week redistribution, not as a
   genuine fall, because the following day added 97 — this is the clearest in-repo instance of §7's
   "recoverable delay" operating inside a single week.
5. **Spillover ↔ the rest.** Same anchor (2026-10-18), same horizon dates (10-25, 11-01, 11-08, 11-15),
   same `days_from_anchor` (7, 14, 21, 28), same hotspot read. The +1…+3 scaling fractions (0.2284,
   0.4913, 0.7493) are the Numbers CSV's own post-cutoff cumulative case increments divided by the +4
   increment, so any change in §3.1 propagates mechanically. The **×1.12 scaling** on every +4 importation
   probability is the direct consequence of §3.1's four-week post-cutoff increment rising to 1791 from
   1514 (ratio 1.183) and §4's further shift of mass toward persistence and reacceleration, damped by the
   neighbour-side case-free base lengthening another week (×0.942). The DRC trajectory near each border
   enters each neighbour's number through that single shared incidence path: the epicentre is placed on
   the eastern corridor by the only in-repo mobility evidence (all seven DRC→Uganda PoEs, 4357
   passengers/day, in **Ituri and Nord Kivu**, the provinces supplying the Flowminder cohort origins), so
   **Uganda (0.183) ≫ Rwanda (0.072) > South Sudan (0.062) > Burundi (0.047)** dominate, while the western
   and southern neighbours (RoC, CAR, Zambia, Angola, 0.015–0.022) are farthest from it. Uganda's own
   hazard model (0.052/week, from its 17.3 zero weeks) and the incidence scaling agree to within 0.007 at
   every horizon — one exposure parameter, two views. Every non-Uganda per-neighbour 4-week probability
   stays below 0.08, consistent with §4's verdict that DRC transmission has stopped contracting but has
   not resumed clear growth (no week since 2026-08-16 has exceeded 640, and the 7–9-week slopes remain
   −3.1 to −3.4%).

---

## 9. Self-check

| deliverable | rows | checks |
|---|---|---|
| `forecasts/all/numbers/2026-10-20.csv` | **16** | 19-quantile header; ascending at every row; cumulative ≥ anchor (9552 / 4602) and non-decreasing across horizons at every quantile; `+1` cumulative = anchor + `+1` new at all 19 quantiles (9552 + 367 = 9919 … 9552 + 641 = 10193; 4602 + 163 = 4765 … 4602 + 315 = 4917); non-negative integers; DRC only |
| `forecasts/all/turning_points/2026-10-20.csv` | **40** | `continued_trend + any_substantial_change = 1` and `any = plateau + peak_decline + reacceleration` on all 8 metric×horizon blocks; probabilities to 2 dp; derived by interpolation from the Numbers ladder; strongly non-monotone across horizons, as permitted |
| `forecasts/all/spread/2026-10-20.csv` | **80** | 9 neighbours + `ANY_NEIGHBOUR`; non-decreasing in k; `local ≤ imported` everywhere; `max_i p ≤ ANY ≤ min(1, Σ p)` at all four horizons for both events; 3 dp; all interior (0.001–0.394) |
| `forecasts/all/underreporting/2026-10-20.csv` | **6** | 3 quantities × 2 metrics; exact monotone transforms of one reporting-rate distribution; ascending; rates 3 dp, factor 2 dp; no horizon columns |
| `forecasts/all/future_underreporting/2026-10-20.csv` | **18** | 9 per metric; median identities exact; `still_unreported` non-increasing in k and ≤ `unreported_this_week` at every quantile level; `still_+4 ≥ §6 underreporting_rate` at every quantile; all fractions in [0,1]; 3 dp |

Shared-frame columns are identical across CSVs: `forecast_date` **2026-10-20**; `anchor_date`
**2026-10-18**; `days_from_anchor` **7 / 14 / 21 / 28**; `horizon_date` **2026-10-25 / 11-01 / 11-08 /
11-15**; `current_week_ending` **2026-10-18** with `horizon_week_ending` equal to `horizon_date` at the
same +k. Every current-outbreak figure traces to `data/processed/DRC_numerical_data_daily.csv`, its
metadata JSON, the Uganda files, `README_bdbv2026_mobility_data.md` or `outdated_INSP_reports.csv`.

**One-line story.** Reported confirmed BDBV incidence in DRC peaked in the week to 2026-08-16
(640 cases / 367 deaths) and fell at about −3%/week over the nine weeks since, but it has now been **flat
to slightly rising for five consecutive weeks** (475 → 383 → 487 → 463 → **486** cases; 222 → 192 → 224 →
233 → **221** deaths), with 4-week log slopes of **+6.6%** (cases) and **+4.6%** (deaths) and the
three-week moving average turning up by 7.7%, so the Rt proxy is re-read at **0.93–1.05** and the
four-week central path is cut again from −3.75%/week to **−1.57%/week**, to ~449 cases and ~208 deaths in
the week to 2026-11-15, adding **~1859 cases and ~866 deaths** to reach **~11411 / ~5468**;
`reacceleration` is consequently the second-largest case bin (0.36 / 0.31 / 0.33 / 0.29) and the largest
death bin at +1 (0.42). The reported cumulative CFR is flat at 48.18% while the suspect pool in isolation
has fallen 3.8% to a weekly mean of 917 (1.89 per unit of weekly incidence, 13.2 days' worth) and the
publication pipeline is double-sourced through 10-16, so DRC reporting rates are raised to **0.458**
(cases) and **0.620** (deaths) — a true epidemic ~2.18× the reported one with a true CFR near **35.3%**,
stable across nine runs — while the current cohort week, uniquely, carries **no calendar truncation** and
is ~63% unreported for cases and ~52% for deaths, and the four-week chance that at least one of the nine
land-border neighbours records a newly confirmed case is **~39%**, dominated by Uganda (0.183) on the
Ituri/Nord-Kivu corridor.
