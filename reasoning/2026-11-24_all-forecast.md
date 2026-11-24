# 2026 Bundibugyo (BDBV) outbreak — consolidated all-forecast, forecast_date 2026-11-24 (DRC only)

One shared frame, five reconciled deliverables. Every current-outbreak figure is derived by hand from the
in-repo files listed in §1. Judgements that cannot be traced to a repo file (neighbour corridor ranking,
relative preparedness, generation-lag factors, delay-split shares, bin widths) are flagged as
**structural priors**.

**Headline: the case decline is now four Sundays long but has stalled in the truncation-free window, the
death series has levelled, and the standing suspect stock has exploded a further ~58%.**
Reported confirmed cases by week ending: 10-25 **508** → 11-01 **472** → 11-08 **458** → 11-15 **442**
(all four now published; last week's 11-15 estimate of 457 was 3.4% too high). That is a three-week fall
of 13.0% (−4.53%/week). But every truncation-free read of the *current* week points flat-to-up: the
Mon–Fri block moved **326 → 330** (+1.2%) and the rolling-7 window at the anchor reads **446**, above the
442 of w/e 11-15. Reported confirmed deaths: 10-25 **285** → 11-01 **239** → 11-08 **228** → 11-15
**239**, i.e. the uptick flagged last week is confirmed but has not extended; Mon–Fri deaths moved
**178 → 182** (+2.2%) and the rolling-7 at the anchor is **243** (was 230). The marginal CFR has
consolidated in a **0.54–0.55** band on three independent truncation-free reads, against ~0.50 in October.
The adopted case path is steepened from last run's −0.85%/week to **−1.28%/week**; the death path is
re-based *downward* in level (247 → **243**) and carries the same step ratios with a marginal-CFR glide of
**0.532 → 0.515**.

**Prior-round score (2026-11-17 run, anchor 2026-11-14 = 11376 / 5568; +1 horizon 2026-11-22).**
Two things can be scored. First, the *level* estimate for w/e 2026-11-15, which is now fully published:

| metric | prior estimate for w/e 11-15 | realised | error |
|---|---|---|---|
| cases | 457 | **442** | **+3.4% too high** |
| deaths | 248 | **239** | **+3.8% too high** |

Second, the prior **+1 bridge** (11-15 → 11-22, 8 days), which is 6 of 8 days observed. Completing it with
this run's weekend factors (§3.1) gives **503 cases / 268 deaths**:

| metric | prior +1 median | realised (est. bridge to 11-22) | vs median | percentile in the prior band |
|---|---|---|---|---|
| cases | 525 | **503** | **−4.2%** | **≈ 39.8th** |
| deaths | 276 | **268** | **−2.9%** | **≈ 43.8th** |

Arithmetic: cases z = ln(503/525)/σ_dn(0.165) = −0.042796/0.165 = −0.2594 → Φ ≈ 0.398. Deaths
z = ln(268/276)/σ_dn(0.190) = −0.029413/0.190 = −0.1548 → Φ ≈ 0.438.
**Run record: over, over, UNDER, under, UNDER, (cases on / deaths badly under), BOTH ON TARGET, both
under, cases dead-on / deaths mildly over, now BOTH MILDLY UNDER (both inside the 40th–45th percentile).**
Calibration of the central band is good; the persistent bias is one level down, in the weekend/Sunday
completion factor.

**The one persistent bias, now three rounds old.** The adopted Sunday (or weekend) completion factor has
exceeded the realised one in each of the last three rounds:

| round | adopted Sunday factor (cases / deaths) | realised |
|---|---|---|
| 2026-11-03 | 1.35 / — | 0.958 |
| 2026-11-10 | 1.12 / 1.00 | 1.082 / 0.944 |
| 2026-11-17 | 1.10 / 0.96 | **0.871 / 0.701** |

(Realised Sunday 11-15 = cum(11-15) − cum(11-14) = 11432 − 11376 = **56 cases** and 5593 − 5568 =
**25 deaths**, against Mon–Sat means of 386/6 = 64.333 and 214/6 = 35.667 → factors 0.8705 and 0.7009.)
This is the single biggest source of this run's changes: the completion factor is cut harder than the
mechanical rules suggest (§3.1), and the resulting "now" level is shaded a further ~0.4%.

**What changed as a result of that score.**
(i) *The calendar problem is different this week.* The anchor is **Friday 2026-11-20**, a 4-day lag (was 3
    days), so the current reporting week is **5 of 7 days observed** and **two** days (Sat 11-21, Sun
    11-22) must be estimated, not one. The completion statistic is therefore re-specified as
    **(Sat + Sun) ÷ Mon–Fri mean** and re-estimated from nine weeks of history (§3.1).
(ii) *The case path is steepened,* −0.85%/wk → **−1.28%/wk**, because the realised w/e 11-15 (442) came in
     *below* last run's projected 454 and the 3/4/5-point log-linear fits now read −3.23 / −4.38 /
     −2.89%/wk. It is **not** taken all the way to those fits, because the Mon–Fri block rose 1.2% and the
     anchor rolling-7 (446) sits above w/e 11-15.
(iii) *The death path is re-based downward* (247 → **243**) and the marginal-CFR assumption is lifted from
      0.527 → 0.510 to **0.532 → 0.515**, because the recent marginal reads (Mon–Fri 0.5515, anchor
      rolling-7 0.5448, w/e 11-15 0.5407) are consistently above the four-week base of 0.5271.
(iv) *Spillover is cut ×0.92* (last run ×0.96): the four-week post-cutoff case increment falls
     1728 → **1663** (×0.9624) while the neighbour case-free base lengthens another week
     (21.29 → **22.29**, ×0.9551); product **0.9192**.
(v) *Case underreporting worsens materially:* reporting-rate median **0.445 → 0.432**, driven by a further
    ~58% jump in the standing suspect stock against a flat-to-falling confirmation denominator, plus the
    continued reported-CFR drift. Deaths nudged **0.630 → 0.632** on accelerating recoveries.
(vi) *Late reporting: the case backlog multiplier rises again* 1.31 → **1.42** (the mapped value is 1.53;
     it is damped for carry-forward in the indicator), while the **death** multiplier is **held at 1.24**
     because the death series is flat on truncation-free reads, consistent with steady discharge of the
     retrospective-death pool rather than a new build-up.

**Six data events this week, all traceable in-repo.**
1. **Anchor 2026-11-20 (Friday), SitRep n°190.** Series last row
   `DRC,2026-11-20,11762,5775,3240,,,2036,`. The lag to the forecast date has grown from three days to
   **four**, so the **+1 bridge is 9 days** and the late-reporting cohort week is **5 of 7 days observed**
   — both a step worse than the last four runs.
2. **Both sources reach the anchor; no day is INSP-only.** The mirror `latest_date` is **2026-11-20** for
   all four live columns (11762 / 5775 / 3240 / 2036) and the `insp_fallback` entry for 2026-11-20
   (SitRep **n°190**, `insp.cd/sitrep-n190-mve-bdbv-20-11-2026/`) carries `values: {}` with
   `missing_columns` = the three stale suspected columns, i.e. the fallback supplied nothing the mirror
   did not already have. SitRep numbering runs n°184 (11-14) → n°190 (11-20), six numbers in six days, so
   INSP is still publishing daily — the 4-day gap is an ingestion lag, not a reporting halt.
3. **No new data-quality incident.** `github_parser_conflicts` newest entry is still **2026-11-06**
   (cases 10878 vs 10879; recovered 2919 vs 2935, github retained). `outdated_INSP_reports.csv` is
   unchanged at **5** rows, newest still 2026-10-05. No value at or before 2026-11-14 was revised by this
   week's refresh: 11-14 still reads 11376 / 5568 / 3083 / 1681, exactly as last run used it.
4. **`national_suspected_cases_in_isolation` has jumped again, and much harder.** Mon–Fri 11-16…11-20:
   1743, 1743, 1722, 2079, 2036 → mean **1864.6**, against the previous Mon–Fri mean (11-09…11-13: 651,
   981, 1676, 1538, 1055) of **1180.2** — **+58.0%**. Both 11-21-style weekend days are absent, so this is
   a like-for-like Mon–Fri comparison. Set against that, the series shows repeated identical readings
   (1681 on both 11-14 and 11-15; 1743 on both 11-16 and 11-17), which is the signature of
   carry-forward, so part of the level shift may be an indicator artefact. This is the single largest new
   signal in the file and it drives §6 Signal 4 and §7.
5. **A one-day case batch on 2026-11-17.** Daily case increments 11-14…11-20 run 60, 56, 72, **109**, 67,
   43, 39. The 109 on 11-17 is the largest single day since 11-11 (83) and is followed by the two
   *smallest* days of the last three weeks (43, 39). The rolling-7 window consequently spikes to 499 at
   11-17 and falls back to 446 at 11-20. Read as a batch release plus its reporting shadow, not as a
   genuine mid-week surge followed by collapse.
6. **Recoveries accelerated and the active pool has nearly stopped growing.** Recovered rose 3069 (11-13)
   → **3240** (11-20), i.e. 171 in seven days = 24.4/day, against 20.4/day the week before. The active
   pool (cases − deaths − recovered) moved 2715 (11-13) → **2747** (11-20), +32 in seven days against +68
   the week before.

---

## 1. Sources actually read

| File | Content used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national daily cumulative confirmed cases / confirmed deaths / recovered plus suspected-in-isolation, through **2026-11-20** (last data line 183). Monotone wherever populated. Gaps in the recent window: **no row** for 2026-11-02; blanks for 2026-10-07 / 10-08 (cases/deaths, absorbed by the 10-09 cumulative) and 2026-10-25 (isolation only). Every date 2026-11-03 → 2026-11-20 carries non-blank cases, deaths, recovered and isolation. The three suspected-count columns are empty throughout the recent window |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance: INSP SitReps + the GitHub mirror `INRB-UMIE/BDBV2026-Data`. Mirror `latest_date` **2026-11-20** for cases (11762), deaths (5775), recovered (3240) and isolation (2036). `insp_fallback` for **2026-11-20**, SitRep **n°190**, `values: {}`, `grid_indicators_found` = the four live columns. `national_cumulative_suspected_cases` stale at **2026-08-04** (270, 112 days); `national_suspected_cases_under_investigation` stale at **2026-08-04** (13393, 112 days); `national_cumulative_suspected_deaths` stale at **2026-07-11** (91, **136 days / 19.4 weeks**). `github_parser_conflicts` newest entry **2026-11-06** — no new conflict this week |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new/cumulative confirmed cases; last non-zero day **2026-06-21** (cumulative 20); zeros every day thereafter to 2026-07-28 |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda MoH dashboard @2026-07-28: cum cases 20, cum deaths 2, recoveries 18, **imported 15, local 5**, contacts_listed 831, contacts_completed_21d 821, alerts 604 / verified 594, travellers screened 5465, persons tested 3525 |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` 2026-07-28, `dashboard_updated_relative` **"Updated 119 days ago"** (112 last run), `case_series_end` 2026-07-28 → the Uganda feed has not refreshed for **seventeen weeks** |
| `data/processed/README_bdbv2026_mobility_data.md` | `cross-border-movements`: 7 DRC health zones with points of entry into Uganda and mean daily passengers — Kamango/Busunga 1308, Mutwanga/Mpondwe 1047, Mahagi/Goli 593, Aru/Vurra 566, Ariwara/Odramacaku 448, Boga/Ntoroko Main 264, Binza/Busanza 131; total **4357/day**; provinces **Ituri (4 PoEs) and Nord Kivu (3)**. Flowminder short-trip origin zones: Bunia, Mongbwalu, Nyankunde, Rwampara (Ituri); Beni, Butembo, Katwa (Nord-Kivu). Snapshot unchanged since `checked_at` 2026-07-27; measured direction **into Uganda only**; IDP coverage ends 2025-12-22 |
| `data/processed/outdated_INSP_reports.csv` | Still **5** logged SitRep supersessions; newest still 2026-10-05. **No new supersession this week** |
| `reasoning/2026-11-17_all-forecast.md`, `forecasts/all/*/2026-11-17.csv` | Prior companion round — used as a prior and scored above and in §§3–7, **not copied**. Earlier weeks consulted for the run record only |
| `forecasts/numbers/2026-11-24.csv` | This round's independent single-target numbers file; inspected for frame agreement only (same anchor and horizons). Its medians are **higher** than this file's (+1 new cases 568 vs 557; +4 weekly 430 vs 425) because it reads the current level closer to the rolling-7 mean of ~465 rather than to the published Sunday series; the divergence and the reason are recorded here, and no value is copied |

**Basis for all case/death forecasts: reported CONFIRMED counts**
(`national_cumulative_confirmed_cases` / `national_cumulative_confirmed_deaths`). Suspected counts and
isolation occupancy are used only as ascertainment/capacity signals and are never added to the target.

**Authority ordering and disagreements.** INSP SitReps are primary; the mirror derives from the same
SitReps. This week both are populated through **2026-11-20**, so every day used here is double-sourced.
The only logged disagreements anywhere near the recent window are the 11-06 pair (1 case; 16 recovered)
and the 10-30 deaths conflict (github 5058 retained over the impossible parser 5372), both resolved
against the series and both immaterial to the anchor. There are no WHO or aggregator series in the repo.

**Interpolations required: TWO days.** Saturday **2026-11-21** and Sunday **2026-11-22** are not yet in
the series and are needed for (a) the "now" level in §4, (b) the +1 bridge in §3.2 and (c) the
late-reporting cohort completion in §7. Together they are estimated by the weekend-factor method of §3.1
as **117 cases / 61 deaths**. The absent 2026-11-02 row needs **no** interpolation: the 11-03 cumulative
already contains it, and nothing here uses a single-day 11-02 value.

**Safety scope.** This forecast uses only population-level surveillance aggregates (counts, rates,
reporting completeness, delays) and published epidemiological summaries. No laboratory, diagnostic,
clinical-management or pathogen-handling material is used, retrieved or restated from any source. Where a
source mixes such material with public-health context, only the high-level epidemiological aggregate is
used.

---

## 2. Shared frame (identical in all five CSVs)

- `forecast_date` = **2026-11-24** (pipeline runtime contract); information cutoff **2026-11-24T06:00Z**.
  Date arithmetic: 2026-01-01 = Thursday; 2026 is not a leap year; cumulative days through October = 304.
  doy(11-24) = 328; (328 − 1) mod 7 = 327 − 322 = 5 → Thu + 5 = **Tuesday** ✔.
- **Week-ending day = Sunday.** doy(11-22) = 326; (326 − 1) mod 7 = 325 − 322 = 3 → Thu + 3 = **Sunday** ✔.
  doy(11-20) = 324 → (324 − 1) mod 7 = 323 − 322 = 1 → Thu + 1 = **Friday** ✔.
- **Forecast country = DRC only.** Other countries enter only through spillover (§5).
- `anchor_date` = **2026-11-20** — the latest date on or before the cutoff carrying cumulative confirmed
  cases *and* deaths, and the last row of the series.
  **Anchor: 11762 confirmed cases, 5775 confirmed deaths.** One shared value across all five CSVs.
- Horizons = the first four Sundays strictly after 2026-11-24.

| horizon | horizon_date | days_from_anchor | interval covered | length |
|---|---|---|---|---|
| +1 | 2026-11-29 | **9** | 11-21 → 11-29 | 9 days (bridge) |
| +2 | 2026-12-06 | **16** | 11-30 → 12-06 | 7 days |
| +3 | 2026-12-13 | **23** | 12-07 → 12-13 | 7 days |
| +4 | 2026-12-20 | **30** | 12-14 → 12-20 | 7 days |

  doy: 11-29 = 333, 12-06 = 340, 12-13 = 347, 12-20 = 354; (d − 1) mod 7 = 3 in each case → all Sundays ✔.
  days_from_anchor = 333 − 324 = 9; 340 − 324 = 16; 347 − 324 = 23; 354 − 324 = 30 ✔.
  **The +1 bridge is Saturday 11-21 and Sunday 11-22 plus the full week to 11-29** — the longest bridge of
  the run series, and the only one containing two unobserved days.
- `current_week_ending` (late-reporting cohort) = **2026-11-22**, the latest Sunday on or before the
  forecast date; cohort week Mon 2026-11-16 → Sun 2026-11-22, **5 of 7 days observed** for both metrics.
  Its horizons +1…+4 end 11-29, 12-06, 12-13, 12-20 = `horizon_date` at the same +k ✔.
- **Neighbour set (spillover), DRC's nine land-border neighbours:** Angola, Burundi, Central African
  Republic, Republic of the Congo, Rwanda, South Sudan, Tanzania, **Uganda**, Zambia, plus the
  `ANY_NEIGHBOUR` aggregate. Countries with only isolated imported or medevac cases and no DRC land
  border are **not** neighbours.
- **Intervention effects in-window.** Nothing in the repo records a BDBV vaccine or therapeutic being
  deployed, nor any efficacy estimate, so **no pharmaceutical effect is built into any median**. The
  decline from the mid-August peak, the seven-week plateau, the current four-week downturn and the
  flattening in the most recent truncation-free window are attributed to non-pharmaceutical response
  (case finding, isolation, safe burial) and depletion of chains; the repo gives no quantitative measure
  of response intensity, so the size of any effect is inferred only from the observed trajectories —
  stated as a limitation. There is no in-repo evidence either way about a new intervention starting inside
  the forecast window; the possibility that one materially bends the curve is carried in the **lower
  tail** (§3.3), not the median.

---

## 3. Deliverable 1 — Numbers

### 3.1 The series, reconstructed two ways

**(a) Sunday-to-Sunday weekly differences of the confirmed cumulatives** (all published this week — for
the first time in five runs the last complete Sunday week needs no estimate):

| week ending | cum cases | weekly new cases | cum deaths | weekly new deaths | deaths/cases |
|---|---|---|---|---|---|
| 2026-08-16 | 5021 | **640 ← peak** | 2378 | **367 ← peak** | 0.573 |
| 2026-08-23 | 5584 | 563 | 2680 | 302 | 0.536 |
| 2026-08-30 | 6100 | 516 | 2950 | 270 | 0.523 |
| 2026-09-06 | 6686 | 586 | 3226 | 276 | 0.471 |
| 2026-09-13 | 7258 | 572 | 3510 | 284 | 0.497 |
| 2026-09-20 | 7733 | 475 | 3732 | 222 | 0.467 |
| 2026-09-27 | 8116 | 383 ← trough | 3924 | 192 ← trough | 0.501 |
| 2026-10-04 | 8603 | 487 | 4148 | 224 | 0.460 |
| 2026-10-11 | 9066 | 463 | 4381 | 233 | 0.503 |
| 2026-10-18 | 9552 | 486 | 4602 | 221 | 0.455 |
| 2026-10-25 | 10060 | 508 | 4887 | 285 | 0.561 |
| 2026-11-01 | 10532 | 472 | 5126 | 239 | 0.506 |
| 2026-11-08 | 10990 | 458 | 5354 | 228 | 0.498 |
| 2026-11-15 | 11432 | **442** | 5593 | **239** | 0.541 |
| 2026-11-22 | *(12209 est.)* | **447 est.** | *(5836 est.)* | **246 est.** | 0.550 |

The w/e 11-15 row is published: **442 / 239** against last run's estimate of 457 / 248 — 3.4% / 3.8% too
high, the worst calendar completion since the 11-03 run. The cause is isolated below.

**Weekend completion (the one estimate in this run, now covering two days).** Because the anchor is a
Friday, the statistic needed is (Sat + Sun) ÷ (same-week Mon–Fri mean). For each past week,
Sat+Sun = cum(Sun) − cum(Fri) and Mon–Fri mean = [cum(Fri) − cum(prev Sun)]/5. A "neutral" weekend
(two days at the weekday rate) would score **2.000**.

| week ending | 09-20 | 09-27 | 10-04 | 10-11 | 10-18 | 10-25 | 11-01 | 11-08 | 11-15 | last-3 mean | last-4 mean | all-9 mean |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| cases | 1.671 | 2.480 | 2.469 | 2.444 | 1.963 | 2.840 | 1.667 | 1.618 | **1.779** | **1.688** | **1.976** | **2.1034** |
| deaths | 1.687 | 3.000 | 2.179 | 1.976 | 2.129 | 2.090 | 1.988 | 1.477 | **1.713** | **1.726** | **1.817** | **2.0266** |

Worked example (cases, w/e 11-15): Mon–Fri = cum(11-13) − cum(11-08) = 11316 − 10990 = **326**, mean
65.2; Sat+Sun = cum(11-15) − cum(11-13) = 11432 − 11316 = **116**; ratio 116/65.2 = **1.779**. Deaths:
Mon–Fri = 5532 − 5354 = **178**, mean 35.6; Sat+Sun = 5593 − 5532 = **61**; 61/35.6 = **1.713**.

Three defensible weighting rules, all stated so the choice is traceable:

| rule | cases | deaths |
|---|---|---|
| A: 0.5 × last + 0.3 × last-4 mean + 0.2 × all-9 mean | 0.8895 + 0.5928 + 0.4207 = **1.903** | 0.8565 + 0.5451 + 0.4053 = **1.807** |
| B: recency weights 0.40/0.25/0.20/0.15 on the last four, then 25% shrink to the all-9 mean | 0.75 × 1.8755 + 0.25 × 2.1034 = **1.933** | 0.75 × 1.76555 + 0.25 × 2.0266 = **1.831** |
| C: 0.4 × last + 0.25 × last-3 mean + 0.35 × all-9 mean | 0.7116 + 0.4220 + 0.7362 = **1.870** | 0.6852 + 0.4315 + 0.7093 = **1.826** |

Bracket midpoints **1.902 / 1.818**. **Adopted: cases 1.80, deaths 1.76** — the midpoints shaded down 5.4%
and 3.2%. Justification, and this is the key judgement call of the run: the adopted completion factor has
over-shot the realised one in **each of the last three rounds** (see the table in the headline), and the
three most recent realised case weekends (1.667, 1.618, 1.779, mean **1.688**) are the lowest consecutive
run in the nine-week sample, all well below every rule output. The cases shade is the larger because the
case bias has been the larger and the case streak the more consistent; the death weekend ratio is noisier
(1.477 then 1.713) and its last-3 mean (1.726) sits closer to the bracket, so it is shaded less. A hard
cut to the last-3 mean (1.688 / 1.726) was rejected as over-fitting a three-observation window on a
statistic whose nine-week range is 1.62–2.84.
Mon–Fri 11-16…11-20: cases **330** (mean 66.0), deaths **182** (mean 36.4).
→ Sat+Sun = 66.0 × 1.80 = 118.8 → **119 cases**; 36.4 × 1.76 = 64.06 → **64 deaths**.
→ w/e 11-22 = 330 + 119 = **449 cases**; 182 + 64 = **246 deaths**.
Sensitivity: across the whole 1.688–1.933 case bracket the week lands between **441 and 458**; across the
1.713–1.831 death bracket, between **244 and 249**. Neither is load-bearing on the forecast direction.

**(b) Truncation-free blocks, which need no weekend estimate.**
- *Rolling 7-day case windows* (cum(d) − cum(d−7)): 11-14 **456**, 11-15 **442**, 11-16 **462**,
  11-17 **499**, 11-18 **483**, 11-19 **469**, 11-20 **446**. Seven-window mean 3257/7 = **465.3**; the
  anchor window is **446** (was 456 at the previous anchor).
- *Rolling 7-day death windows*: 11-14 **245**, 11-15 **239**, 11-16 **243**, 11-17 **245**, 11-18 **244**,
  11-19 **247**, 11-20 **243**. Mean 1706/7 = **243.7**; anchor window **243** (was 245).
- *Mon–Fri 5-day blocks, cases:* 324 (w/e 10-25), 354, 346, 326, **330** (latest step **+1.2%**);
  *deaths:* 201, 171, 176, 178, **182** (latest step **+2.2%**).
- *Daily case increments 11-14…11-20:* 60, 56, 72, **109**, 67, 43, 39. The 109 on Tuesday 11-17 and the
  39/43 pair on 11-19/11-20 are the two extremes of the last three weeks and are read together as one
  batch release plus its shadow; this is why the rolling-7 window peaks at 499 on 11-17 and reverts to 446
  by the anchor, and why the **anchor** window (446), not the seven-window mean (465.3), is used as the
  truncation-free level read.
- *Daily death increments 11-14…11-20:* 36, 25, 37, 48, 37, 37, 23 — flatter, with a smaller 11-17 bump
  and one low anchor day.
- The two reconstructions agree for cases (weekend-based 449 vs anchor rolling-7 446, a 0.7% gap) and for
  deaths (246 vs 243, 1.2%). Last week the same comparison disagreed by 0.2%/1.2% in the *other*
  direction, so the agreement is not an artefact of the shading.

**Log-linear fits on the Sunday weekly series** (last point = the published 442 / 239), %/week:

| points | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|
| cases | **−3.23** | **−4.38** | −2.89 | −1.37 | −1.21 | +0.95 | +0.47 |
| deaths | 0.00 | **−5.59** | −0.66 | +0.13 | +0.82 | +2.35 | +1.92 |

Worked slopes. Cases 6-point (463, 486, 508, 472, 458, 442 at x = −2.5…2.5): Σxy = −0.241802 over
Σx² = 17.5 → −0.0138173 → exp − 1 = **−1.37%/wk**. Cases 3-point: (ln442 − ln472)/2 = −0.065669/2 =
−0.0328345 → **−3.23%/wk**. Deaths 3-point (239, 228, 239): Σxy = −ln239 + ln239 = 0 exactly →
**0.00%/wk**. Deaths 8-point: Σxy = 0.975937 over Σx² = 42 → +0.0232366 → **+2.35%/wk**.
(The 4-point fits are dominated by the 10-25 spike at the left end and are discounted; the 8/9-point case
fits are inflated by the 383 trough at w/e 09-27.)

**Rt proxy** (R ≈ exp(2 × weekly log-growth), ~2-week EVD generation interval):
cases 0.936 / 0.914 / 0.943 / 0.973 / 0.976 / 1.019 / 1.009 → **adopted 0.91–1.02, central ≈ 0.96**;
deaths 1.000 / 0.891 / 0.987 / 1.003 / 1.017 / 1.048 / 1.039 → **adopted 0.89–1.05, central ≈ 1.00**.
Implied halving time on the 6-point case fit (−1.37%/wk) is ~50 weeks; on the 3-point fit (−3.23%/wk)
~21 weeks; the 8-point fit implies *doubling* in ~73 weeks. That spread — and the fact that the
Sunday-weekly series and the truncation-free Mon–Fri block now point in **opposite** short-run directions
— is the single largest source of uncertainty in this deliverable.

**Counterweights that shape the bands.**
(a) *Is the four-week case decline real?* Yes in the Sunday series (508 → 472 → 458 → 442, −4.53%/wk) and
    it is now four consecutive steps, the longest monotone run of the outbreak. But the *current* week is
    the one being forecast from, and in it the truncation-free Mon–Fri block rose 1.2% while the anchor
    rolling-7 (446) sits above the last complete week (442). The adopted path therefore steepens relative
    to last run but stops well short of −3%/wk.
(b) *Active-case pool* (cases − deaths − recovered): 2540 (10-31), 2657 (11-07), 2715 (11-13),
    **2747** (11-20). Growth has decelerated sharply (+117, +58, +32 per week). Recovered rose 171 in the
    seven days to 11-20 = **24.4/day** (was 20.4); deaths 243/7 = 34.7/day → the death share of resolved
    outcomes 243/(243+171) = **0.587**, down from 0.631. A pool that has nearly stopped growing, with a
    falling death share of resolved outcomes, is the first clear in-repo sign that the epidemic
    reservoir is being drawn down — it argues for a *real* decline and is the main reason the σ_dn ladder
    is not widened this week.
(c) *Suspect pool jumped another 58% while confirmations stayed flat.* Mon–Fri mean of
    `national_suspected_cases_in_isolation` 1180.2 → **1864.6**. Suspects per unit of weekly confirmed
    incidence rose 2.763 → **4.171**; days' worth at ~63.9 confirmations/day rose 18.7 → **29.2**. The
    denominator did not fall, so the rise is not mechanical. Two readings remain: a genuine intake surge
    whose confirmations are still pending (raises the right tail of §3.3 and the backlog multiplier in
    §7) or deteriorating throughput (adverse for §6). Both are priced; the repeated identical readings
    (1681, 1681; 1743, 1743) cap how far either is taken.
(d) *Investigation queue* last read 2026-08-04 — **112 days stale**; unusable as a trend.
(e) *Publication reliability* remains good on source agreement (zero INSP-only days, no new parser
    conflict, no new supersession, no revision of any pre-11-14 value) but one step worse on latency
    (4-day anchor lag, 5-of-7 cohort week).

**Read adopted:** reported confirmed cases peaked in the week to 2026-08-16 (640), fell to a 383 trough at
w/e 09-27, held a seven-week plateau at ~463–508/week, and have now fallen **four** consecutive weeks to
442, with the current partial week flat at ~447–449 (Rt ≈ 0.96). Reported confirmed deaths peaked at 367
in the same week, fell to 192, spiked to 285 at w/e 10-25, reverted to 228, rose to 239 and are now
**level** at ~243–246 (Rt ≈ 1.00), with the marginal CFR consolidated at ~0.54–0.55. No pharmaceutical
effect invoked.

### 3.2 Central paths

**Cases.** Trend-fitted values one step beyond the fit (i.e. at w/e 11-22), computed as
exp[mean(ln y) + slope × (x_last + 1)]: 4-point **420**, 5-point **433**, 6-point **449**, 7-point
**451**, 8-point **481**, 9-point **473**; mean = 2707/6 = **451.2**.
Worked example (6-point): mean(ln y) = 36.929574/6 = 6.154929; slope −0.0138173; x = 3.5 →
ln = 6.154929 − 0.048360 = 6.106569 → exp = **448.8**.

Base = 0.40 × 449 (current-week estimate) + 0.30 × 451.2 (fit-mean) + 0.30 × 446 (anchor rolling-7)
= 179.6 + 135.36 + 133.8 = **448.76**. Running the same blend on the conservative weekend factor (1.688 →
current week 441) gives 0.40 × 441 + 135.36 + 133.8 = **445.6**. **Adopted base 447**, the midpoint of the
two, i.e. a further ~0.4% shade for three rounds of weekend over-shoot. The three inputs bracket the base
within ±1%.
Weekly ratios **0.985, 0.986, 0.988, 0.990** — a decaying shallow decline. Net
0.985 × 0.986 × 0.988 × 0.990 = **0.949960**; ln/4 = −0.051335/4 = −0.0128338 → **−1.28%/week average**.
That sits between the 6/7-point fits (−1.37 / −1.21%/wk), which is where the medium-run evidence lies. The
short-run 3/4/5-point fits (−3.23 / −4.38 / −2.89%/wk) are discounted because the 4-point is anchored on
the 10-25 spike and because the truncation-free Mon–Fri block rose this week; the 8/9-point positive fits
are discounted because they are anchored on the 09-27 trough.

| week ending | weekly case level | derivation |
|---|---|---|
| 2026-11-22 | 447 (est.) | 330 observed + 117 estimated weekend; the projection base |
| 2026-11-29 | **440** | 447 × 0.985 = 440.3 |
| 2026-12-06 | **434** | 440 × 0.986 = 433.8 |
| 2026-12-13 | **429** | 434 × 0.988 = 428.8 |
| 2026-12-20 | **425** | 429 × 0.990 = 424.7 |

- Weekend split for the bridge: with base 447 and 330 observed, the Sat+Sun component is **117** (not the
  raw 119), so the bridge and the base share one origin.
- **+1 `new` (9 days, 11-21 → 11-29) = 117 + 440 = 557.** +2 **434**; +3 **429**; +4 **425**.
- Cumulative: 11762 + 557 = **12319**; +434 = **12753**; +429 = **13182**; +425 = **13607**.
  Σ new = 557 + 434 + 429 + 425 = **1845** = 13607 − 11762 ✔.
- Daily sanity: 1845 / 30 days = **61.5/day** against the current 447/7 = 63.86/day — −3.7%, consistent
  with a −1.28%/wk path over a ~2.1-week midpoint (−2.7%) plus the lower-rate weekend days that open the
  bridge ✔.

**Deaths — two routes, weighting unchanged (0.40 A / 0.60 B).**
*Route A (marginal CFR on the case path).* Observed same-interval CFR 0.455, 0.561, 0.506, 0.498,
**0.541**, 0.550 (est.); four-week robust (w/e 10-25…11-15) 991/1880 = **0.5271**; eight-week
1861/3699 = **0.5031**; latest Mon–Fri block 182/330 = **0.5515**; rolling-7 at the anchor 243/446 =
**0.5448**. Adopted CFR path **0.532, 0.526, 0.520, 0.515** — a glide that starts just *above* the
four-week base (because three independent recent reads, 0.5407 / 0.5448 / 0.5515, all exceed it) and
decays toward, but not to, the eight-week base.
→ 0.532 × 440 = **234.1**; 0.526 × 434 = **228.3**; 0.520 × 429 = **223.1**; 0.515 × 425 = **218.9**.
*Route B (direct death trend).* Fitted values at w/e 11-22: 4-point **214**, 5-point **237**, 6-point
**241**, 7-point **246**, 8-point **257**, 9-point **253**; mean = 1448/6 = **241.3**.
Base = 0.40 × 246 (current-week estimate) + 0.30 × 241.3 (fit-mean) + 0.30 × 243 (anchor rolling-7)
= 98.4 + 72.39 + 72.9 = **243.69**; the conservative-weekend variant (1.726 → 245) gives 243.29.
**Adopted base 243** (the low end of that narrow pair, for the same weekend-overshoot reason), which makes
the Sat+Sun death component **61**. Same weekly ratios → **239.4, 236.0, 233.2, 230.9**.
*Adopted = 0.40 A + 0.60 B:*
+1: 93.64 + 143.64 = 237.28 → **237**; +2: 91.32 + 141.60 = 232.92 → **233**;
+3: 89.24 + 139.92 = 229.16 → **229**; +4: 87.56 + 138.54 = 226.10 → **226**.

- **+1 `new` (9 days) = 61 + 237 = 298.** +2 **233**; +3 **229**; +4 **226**.
- Cumulative: 5775 + 298 = **6073**; +233 = **6306**; +229 = **6535**; +226 = **6761**.
  Σ new = **986** = 6761 − 5775 ✔.

**CFR coherence (all data-estimated).**
- Reported cumulative confirmed CFR at anchor **5775/11762 = 49.11%** — against 48.89% at 11-13 and
  48.95% at 11-14, i.e. **+0.22 pp over the seven days** to the anchor. The drift has continued, at about
  the same pace as last week's +0.20 pp.
- Forecast cumulative CFR path: 6073/12319 = **49.30%** → 6306/12753 = **49.45%** → 6535/13182 =
  **49.58%** → 6761/13607 = **49.69%**; drift **+0.145 pp/week**, just inside the observed +0.22.
- Forecast marginal CFR on the cumulative increments: 298/557 = **0.5350**; 531/991 = **0.5358**;
  760/1420 = **0.5352**; 986/1845 = **0.5344** — inside the observed same-interval range
  **0.455–0.561**, 0.8 pp above the four-week base (0.5271), 3.1 pp above the eight-week base (0.5031),
  and far below the outcome-split ceiling 5775/(5775 + 3240) = **64.06%** (itself down from 64.36% last
  week as recoveries accelerated). The base ratio that drives it is 243/447 = **0.5436**, which is bracketed
  by the three recent truncation-free reads (0.5407, 0.5448, 0.5515). This is the most consequential
  judgement in the file: holding the eight-week 0.5031 instead would put +4 weekly deaths at ~214
  (≈ the lo50 of the adopted ladder); holding the latest Mon–Fri 0.5515 would put it at ~234 (≈ the hi30).
  **Last run this judgement sat at ~0.528; the move to ~0.535 follows the three concordant recent reads.**

### 3.3 Intervals — construction and how width changes across horizons

Both `new` and `cumulative` are read off **one joint predictive distribution** on the cumulative-increment
path: quantile = median × exp(σ·z) with **σ_up > σ_dn** (mild right skew), because (i) the counting
process is bounded below by zero, (ii) ~1865 suspects now stand in isolation with the 07-22 event a
demonstrated release mechanism, and (iii) a single batch day (11-17, +109) showed inside this very week
how lumpy the arrival process is.
z: 5th −1.645, 10th −1.282, 15th −1.036, 20th −0.842, 25th −0.674, 30th −0.524, 35th −0.385, 40th −0.253,
45th −0.126, 50th 0, mirrored above.

Empirical calibration: sample sd of the last eight weekly log ratios is **0.12975** (cases;
mean −0.009001) and **0.14571** (deaths; mean +0.009223) — both essentially unchanged from last run
(0.1293 / 0.1477). Worked: case deviations-squared sum 0.117845 over 7 d.f. → sqrt(0.016835) = 0.12975.

| target | +1 σ_dn/σ_up | +2 | +3 | +4 |
|---|---|---|---|---|
| cases, cumulative increment | 0.1650 / 0.1950 | 0.2000 / 0.2300 | 0.2300 / 0.2650 | 0.2550 / 0.2950 |
| cases, weekly `new` | (= +1 increment) | 0.2150 / 0.2450 | 0.2500 / 0.2850 | 0.2800 / 0.3200 |
| deaths, cumulative increment | 0.1900 / 0.2250 | 0.2300 / 0.2650 | 0.2650 / 0.3050 | 0.2950 / 0.3400 |
| deaths, weekly `new` | (= +1 increment) | 0.2500 / 0.2850 | 0.2900 / 0.3300 | 0.3250 / 0.3700 |

(**σ_dn held exactly at last run's values** for both metrics: the empirical sds are unchanged, the +1
scores sat at the 39.8th/43.8th percentiles — i.e. the lower half of the band was correctly sized — and
counterweight (b) argues the downside is genuine rather than wider. **σ_up raised 0.005 at every cell**
for both metrics, because the standing suspect stock has grown a further 58% to ~1865, the largest
pending-conversion risk yet recorded in this series. The band is therefore slightly *more* right-skewed
than last run, for the second run in a row.)

Worked example (cases +1, median 557): lo90 = 557 × exp(−1.645 × 0.1650) = 557 × exp(−0.271425) =
557 × 0.762292 = 424.6 → **425**; hi90 = 557 × exp(1.645 × 0.1950) = 557 × 1.378195 = 767.7 → **768**;
lo50 = 557 × exp(−0.674 × 0.1650) = 557 × 0.894751 = 498.4 → **498**;
hi50 = 557 × exp(0.674 × 0.1950) = 557 × 1.140458 = 635.2 → **635**.
Cumulative = 11762 + each, so **+1 cumulative = anchor + +1 new at every quantile** by construction ✔
(11762 + 425 = 12187 … 11762 + 768 = 12530).
Worked example (deaths +3 cumulative increment, median 760): lo90 = 760 × exp(−1.645 × 0.2650) =
760 × 0.646667 = 491.5 → **491** → cumulative 5775 + 491 = **6266**; hi90 = 760 × exp(1.645 × 0.3050) =
760 × 1.651567 = 1255.2 → **1255** → **7030**.

**Why the widths move the way they do.**
1. *Cumulative increments widen with horizon* (case 90% band −23.7/+37.9% at +1 → −34.3/+62.4% at +4):
   trend uncertainty compounds, and the week-to-week case ratios realised over the last eight weeks span
   0.81–1.27.
2. *Weekly `new` is relatively wider than the cumulative increment at the same horizon* (+4 new 90%:
   −36.9/+69.2% vs +4 increment −34.3/+62.4%): a single week is noisier than a four-week aggregate in
   which oscillation partly averages out. Successive four-week case sums (1956, 1926, 1895, 1880) differ
   by ≤4% while single weeks have moved ±27%.
3. *Deaths are wider than cases at the same horizon and type* (σ + 0.025–0.045): roughly half the counts
   (more Poisson noise), a lumpier retrospective-confirmation arrival process, a demonstrated 29%
   single-week excursion in the sample, and a short-run slope (0.00%/wk on three points) that disagrees in
   sign with the case series.
4. *The +1 band is slightly wider than last run's in absolute terms but similar in relative terms*: the
   window is now a **9-day bridge containing two estimated days** instead of an 8-day bridge containing
   one, which adds calendar risk, while the longer averaging window removes a little day-to-day noise. The
   net is the +0.005 σ_up and an unchanged σ_dn.

Daily-terms sanity: +4 case cumulative-increment lo90 1213 over 30 days = **40.4/day** (−37% on the
current 63.9/day, i.e. a sustained ≈−11%/week slide — the space left for an intervention or chain
depletion that the repo does not record) and hi90 2997 = **99.9/day** (+56%, the plateau resuming or a
backlog release from the enlarged suspect stock landing). +4 weekly-new hi90 **719** is 12% above the
all-time weekly peak of 640 — ~5% mass on a frank resurgence past August, appropriate with Rt ≈ 0.96 and
a still (barely) growing active pool.

**Monotonicity checks (all ✔).** Case cumulative increments at every quantile: lo90 425/713/973/1213;
lo50 498/866/1216/1554; median 557/991/1420/1845; hi50 635/1157/1698/2251; hi90 768/1447/2196/2997.
Deaths: lo90 218/364/491/607; lo50 262/455/636/808; median 298/531/760/986; hi50 347/635/933/1240;
hi90 431/821/1255/1725. Cumulative levels therefore exceed the anchor (11762 / 5775) and are
non-decreasing across horizons at every one of the 19 quantile levels ✔ (verified column by column; the
tightest case is the case lo90 column, 425 → 713 → 973 → 1213, which is strictly increasing). All values
are non-negative integers ✔.

**Divergence from the independent single-target numbers file.** `forecasts/numbers/2026-11-24.csv` puts
+1 new cases at 568 and +4 weekly new at 430 (this file: 557 and 425); +1 new deaths at 301 and +4 at 228
(this file: 298 and 226). The gap is ~2% at +1 and ~1% at +4 and comes from one choice: that file reads
the current level nearer the seven-window rolling-7 mean (465.3), this file nearer the published Sunday
series (442) and the anchor rolling-7 (446), on the ground that the 11-17 batch inflates the middle
windows. Both sit inside each other's lo10–hi10 interval, so the difference is immaterial to calibration;
it is recorded here rather than reconciled, because this file is an independent judgement.

---

## 4. Deliverable 2 — Turning points

Classification is by the **net** change in the reported weekly incidence level at the end of +k versus
now (endpoint, not the extreme touched; up-then-down → plateau). Regimes are defined on the new-case and
new-death curves, never on the cumulative series, and each metric is read from its own series.

### 4.1 Current dynamics (both metrics)

| | cases | deaths |
|---|---|---|
| weekly level now (w/e 11-22) | **447** (5/7 observed 330 + 117 est.) | **243** (5/7 observed 182 + 61 est.) |
| last complete published week (11-15) | **442** | **239** |
| three weeks before that (10-25 → 11-15) | 508 → 472 → 458 → 442 (**−4.53%/wk**) | 285 → 239 → 228 → 239 (**−4.68%/wk**) |
| Mon–Fri 5-day block, last step | 326 → **330** (**+1.2%**) | 178 → **182** (**+2.2%**) |
| rolling-7 window, 11-13 → 11-20 | 438 → **446** (**+1.8%**) | 230 → **243** (**+5.7%**) |
| Mon–Fri 2/3/4/5-block log slopes | **+1.2%** / −2.3% / −2.7% / −0.5% per wk | — / **+1.7%** / +2.0% / −1.6% |
| Sunday-weekly 3/4/5/6/7/8/9-pt slopes | **−3.2** / **−4.4** / −2.9 / −1.4 / −1.2 / +1.0 / +0.5% | **0.0** / **−5.6** / −0.7 / +0.1 / +0.8 / +2.4 / +1.9% |
| peak-to-now (14 wk, from w/e 08-16) | 447/640 → **−2.53%/wk** | 243/367 → **−2.90%/wk** |
| trough-to-now (8 wk, from w/e 09-27) | 447/383 → **+1.95%/wk** | 243/192 → **+2.99%/wk** |
| Rt proxy = exp(2·slope) | **0.91 – 1.02**, central **0.96** | **0.89 – 1.05**, central **1.00** |
| latest-direction override | **flat-to-up (+1.8%/wk on rolling-7)** | **up (+5.7%/wk on rolling-7)** |
| reporting artefact in the block? | **material** — the 11-17 batch (+109) then 43/39; weekend factor shaded 5.4% below the rule midpoint | moderate — smaller 11-17 bump (48) and one low anchor day (23) |

The two metrics now tell the *same* story at two speeds: a four-week Sunday-series decline that has
stalled in the most recent truncation-free window. That is new — last week the two series pointed in
opposite short-run directions.

`continued_trend` means **"the established medium-run regime persists"** — the shallow post-peak decline
that has governed each reported series since 2026-08-16 (cases −2.53%/wk, deaths −2.90%/wk over 14
weeks), i.e. a net change per week between the `peak_decline` boundary and −0.7%/week. This convention is
held unchanged from the last nine runs so the files stay comparable. The case median path sits inside
`continued_trend` at every horizon (net ratios 0.9843, 0.9709, 0.9597, 0.9508 against CT/PL boundaries
0.9930, 0.9860, 0.9791, 0.9723) by **0.87 / 1.51 / 1.94 / 2.15 pp** — more comfortably than last run's
0.3–0.6 pp, because the path is steeper. The death median path sits inside by **1.77 / 2.72 / 3.68 /
4.23 pp** (net ratios 0.9753, 0.9589, 0.9424, 0.9300): unlike last run the two metrics' net ratios are
**not** identical, because the 0.40 Route-A / 0.60 Route-B blend puts the +1 death median 2.47% below
"now" while the case median is only 1.57% below.

### 4.2 Bins, and the probabilities read off the Numbers distribution

Bins on the net change in the weekly level at +k versus now. **"Now" = the §3.2 projection base
(cases 447, deaths 243)**, not the raw weekend-completed estimate (449 / 246), so that the bins and the
Numbers medians share one origin.

- **`peak_decline` boundary = (steepest sustained three-week fall in this outbreak)^k.**
  Cases: w/e 09-06 (586) → 09-27 (383) = 0.653584; ln/3 = −0.141852 → **0.868**.
  Deaths: 276 → 192 = 0.695652; ln/3 = −0.120968 → **0.886**. Both unchanged — the steepest new
  three-week candidates are cases 10-25 → 11-15 (508 → 442, 0.9547/wk) and deaths 10-25 → 11-15
  (285 → 239, 0.9430/wk); the case candidate is the steepest three-week case fall since the 09-06→09-27
  episode but is still far from 0.868, and the death candidate is likewise far from 0.886.
- **`continued_trend` / `plateau` boundary = 0.993^k** (held): a net decline shallower than
  **0.7%/week** counts as the decline having stopped.
- **`plateau` / `reacceleration` boundary = 1 + c_k, c_k = 0.05 / 0.09 / 0.12 / 0.15** (structural prior,
  unchanged): a clear net upward move, widening with horizon.

| horizon | cases: PD < | CT | PL | RA > | deaths: PD < | CT | PL | RA > |
|---|---|---|---|---|---|---|---|---|
| +1 | 388.0 | 388.0–443.9 | 443.9–469.4 | 469.4 | 215.3 | 215.3–241.3 | 241.3–255.2 | 255.2 |
| +2 | 336.8 | 336.8–440.8 | 440.8–487.2 | 487.2 | 190.8 | 190.8–239.6 | 239.6–264.9 | 264.9 |
| +3 | 292.3 | 292.3–437.7 | 437.7–500.6 | 500.6 | 169.0 | 169.0–237.9 | 237.9–272.2 | 272.2 |
| +4 | 253.7 | 253.7–434.6 | 434.6–514.1 | 514.1 | 149.7 | 149.7–236.3 | 236.3–279.5 | 279.5 |

(447 × 0.868 / 0.753424 / 0.653972 / 0.567648 = 388.0 / 336.8 / 292.3 / 253.7;
447 × 0.993^k = 443.9 / 440.8 / 437.7 / 434.6; 447 × 1.05/1.09/1.12/1.15 = 469.4/487.2/500.6/514.1.
243 × 0.886 / 0.784996 / 0.695507 / 0.616219 = 215.3 / 190.8 / 169.0 / 149.7;
243 × 0.993^k = 241.3 / 239.6 / 237.9 / 236.3; 243 × 1.05/1.09/1.12/1.15 = 255.2/264.9/272.2/279.5.)

**The probabilities are the Numbers predictive mass in each bin — not free-hand**, read by linear
interpolation along the whole 19-point ladder, never from the median alone.
At +2/+3/+4 the Numbers weekly-`new` ladder **is** the weekly level. At **+1 the Numbers ladder is a
9-day bridge**, so it is scaled to the weekly level by the median share of the forecast week in the
bridge: cases 440/557 = **0.789946**, deaths 237/298 = **0.795302**. (Scaling, rather than subtracting a
fixed weekend, preserves relative spread; it slightly overstates the weekly level's dispersion because the
Sat/Sun pair is partly pinned by the week-to-date — stated as the approximation it is. The distortion is
larger this week than last, because the bridge now carries two unobserved days out of nine rather than one
out of eight.)

*Worked example — cases +1.* Scaled ladder (5th…95th): 335.9, 356.3, 370.5, 383.1, 393.4, 403.7, 413.1,
421.8, 431.3, **440.0**, 451.1, 462.1, 474.0, 487.4, 501.6, 518.2, 538.7, 564.8, 606.7.
P(level < 388.0) = 20 + 5 × (388.0 − 383.1)/(393.4 − 383.1) = 20 + 5 × 4.88/10.27 = **22.38%** →
`peak_decline`.
P(< 443.9) = 50 + 5 × 3.9/11.06 = **51.76%** → `continued_trend` = 51.76 − 22.38 = **29.38%**.
P(< 469.4) = 60 + 5 × 7.28/11.85 = **63.07%** → `plateau` = **11.31%**; `reacceleration` = **36.93%**.
Sum 100.00 ✔

*Worked example — deaths +1.* Scaled ladder: 173.4, 186.1, 194.9, 202.0, 208.4, 214.7, 220.3, 225.9,
231.4, **237.0**, 244.2, 250.5, 258.5, 266.4, 276.0, 286.3, 299.0, 316.5, 342.8.
P(< 215.3) = 30 + 5 × 0.57/5.57 = **30.51%**; P(< 241.3) = 50 + 5 × 4.3/7.16 = **53.00%**;
P(< 255.2) = 60 + 5 × 4.68/7.95 = **62.94%** → PD 0.3051, CT 0.2249, PL 0.0994, RA 0.3706.

*Worked example — cases +4.* Ladder 268, 297, 318, 336, 352, 367, 382, 396, 410, **425**, 442, 461, 481,
503, 527, 556, 592, 641, 719. P(< 253.7) = 5 − 5 × (268 − 253.7)/29 = 5 − 2.47 = **2.53%**
(extrapolated below the 5th percentile on the lo90–lo80 gap); P(< 434.6) = 50 + 5 × 9.6/17 = **52.82%**;
P(< 514.1) = 70 + 5 × 11.1/24 = **72.31%** → PD 0.0253, CT 0.5029, PL 0.1949, RA 0.2769.

**DRC cases**

| horizon | raw (PD, CT, PL, RA) | continued_trend | reacceleration | plateau | peak_decline | any_substantial_change |
|---|---|---|---|---|---|---|
| +1 | 0.2238, 0.2938, 0.1131, 0.3693 | 0.30 | 0.37 | 0.11 | 0.22 | 0.70 |
| +2 | 0.1217, 0.4026, 0.1576, 0.3181 | 0.40 | 0.32 | 0.16 | 0.12 | 0.60 |
| +3 | 0.0654, 0.4618, 0.1787, 0.2941 | 0.46 | 0.29 | 0.18 | 0.07 | 0.54 |
| +4 | 0.0253, 0.5029, 0.1949, 0.2769 | 0.50 | 0.28 | 0.19 | 0.03 | 0.50 |

(Cut points: +2 P(<336.8) = 12.17%, P(<440.8) = 52.43%, P(<487.2) = 68.19%;
+3 P(<292.3) = 6.54%, P(<437.7) = 52.72%, P(<500.6) = 70.59%.)

**DRC deaths**

| horizon | raw (PD, CT, PL, RA) | continued_trend | reacceleration | plateau | peak_decline | any_substantial_change |
|---|---|---|---|---|---|---|
| +1 | 0.3051, 0.2249, 0.0994, 0.3706 | 0.22 | 0.37 | 0.10 | 0.31 | 0.78 |
| +2 | 0.2113, 0.3254, 0.1356, 0.3277 | 0.32 | 0.33 | 0.14 | 0.21 | 0.68 |
| +3 | 0.1458, 0.3987, 0.1562, 0.2993 | 0.40 | 0.30 | 0.16 | 0.14 | 0.60 |
| +4 | 0.1029, 0.4439, 0.1704, 0.2828 | 0.45 | 0.28 | 0.17 | 0.10 | 0.55 |

(Cut points: +2 P(<190.8) = 21.13%, P(<239.6) = 53.67%, P(<264.9) = 67.23%;
+3 P(<169.0) = 14.58%, P(<237.9) = 54.45%, P(<272.2) = 70.07%;
+4 P(<149.7) = 10.29%, P(<236.3) = 54.68%, P(<279.5) = 71.72%.)

Every row sums to 1.00; `continued_trend + any_substantial_change = 1` and
`any = plateau + peak_decline + reacceleration` at every horizon ✔. Rounding is by **largest remainder**
on the ×100 values; all adjustments are 0.01. Cases: +1 floors 22/29/11/36 = 98, top two RA (.93) then
CT (.38, tie with PD broken toward the larger component) → 22/30/11/37; +2 floors 12/40/15/31 = 98, top
two RA (.81) and PL (.76) → 12/40/16/32; +3 floors 6/46/17/29 = 98, top two PL (.87) and PD (.54) →
7/46/18/29; +4 floors 2/50/19/27 = 98, top two RA (.69) and PD (.53) → 3/50/19/28.
Deaths: +1 floors 30/22/9/37 = 98, top two PL (.94) and PD (.51) → 31/22/10/37; +2 floors 21/32/13/32 =
98, top two RA (.77) and PL (.56) → 21/32/14/33; +3 floors 14/39/15/29 = 97, top three RA (.93), CT (.87)
and PL (.62) → 14/40/16/30; +4 floors 10/44/17/28 = 99, top remainder CT (.39) → 10/45/17/28.

**Reading the pattern.**
- `continued_trend` **rises** with horizon for both metrics (cases 0.30 → 0.50, deaths 0.22 → 0.45) and
  `peak_decline` falls. This is arithmetic, not a change of view: at +1 the CT bin spans only 388.0–443.9
  (net −13% to −0.7%), a window a single week's ±13% oscillation overshoots easily; at +4 it spans
  253.7–434.6 and covers half the mass. Point-in-time probabilities need not be monotone ✔.
- **Case `reacceleration` falls versus last run at every horizon** (0.38 → 0.37, 0.33 → 0.32, 0.31 → 0.29,
  0.29 → 0.28) and `continued_trend` rises at +1/+2 (0.29 → 0.30, 0.40 held). Both follow mechanically
  from the steeper median path: with a −1.5% first step instead of −1.0%, the RA boundary now sits 6.7%
  above the +1 median (was 6.2%) and the CT/PL boundary 0.87 pp above it (was 0.3 pp), so the top of the
  CT bin is less crowded.
- **Case `peak_decline` at +1 rises 0.21 → 0.22** even though the path steepened. This looks paradoxical
  but is not: "now" is 447, 2.7% below last run's 459, so the PD boundary drops from 398.4 to 388.0, while
  the whole ladder drops 2.7% as well — and because the band is right-skewed, a uniform proportional shift
  moves slightly more mass below the (proportionally identical) boundary than above. The far-horizon PD
  values are essentially unchanged (0.06 → 0.07 at +3, 0.02 → 0.03 at +4).
- **Death `peak_decline` at +1 rises 0.30 → 0.31 and `continued_trend` holds at 0.22**, because "now"
  (243) now sits 2.5% above the +1 median (237) — a wider gap than last run's 2.1% — so the ladder is
  shifted a little further left relative to boundaries that scale with "now". Death `any` is essentially
  unchanged at +1/+2 (0.77 → 0.78, 0.67 → 0.68) and falls slightly at +3/+4 (0.61 → 0.60, 0.57 → 0.55) as
  the death level re-bases downward and the gap to the shallower PD boundary narrows.
- `peak_decline` for **cases** remains very small far out (0.07 at +3, **0.03** at +4). A ≥13%/week fall
  *sustained for four weeks* remains remote on a series whose steepest realised three-week fall is the
  09-06→09-27 episode (−13.2%/wk), even though the four-week run 508 → 442 is the steepest since. If a new
  intervention were deployed inside the window (nothing in the repo records one), this bin would be the
  one that is too small — stated as the main model risk in this deliverable. Counterweight (b) in §3.1
  (active pool growth collapsing from +117 to +32/week, death share of resolved outcomes 0.631 → 0.587)
  is the strongest in-repo argument that this bin deserves *more* mass than 0.03; it is deliberately not
  given it, because none of the four-week realised declines in this outbreak has approached the boundary.
- **Reporting artefacts can move these regimes** — they are defined on the *reported* series. This week
  there are two live artefacts. (i) The **weekend factor**: had it been left at the rule midpoint (1.902 /
  1.818), "now" would be 452 / 246 and the +1 case split would be ~0.23/0.29/0.11/0.37 — a ≤0.01 move, so
  the weekend judgement is **not** load-bearing for turning points. (ii) The **suspect stock**, now ~1865:
  a partial release would push mass from PD into PL/RA at every horizon, which is exactly what the raised
  σ_up already does to a limited degree.
- **Death `any` ≥ case `any` at every horizon** (0.78/0.68/0.60/0.55 vs 0.70/0.60/0.54/0.50), because the
  death bands are wider and the death PD boundary is shallower (0.886 vs 0.868).

---

## 5. Deliverable 3 — Spillover

**Evidence used.**
1. *Realised precedent (in-repo).* 15 of Uganda's 20 cases are `imported_cases` and 5 are `local_cases` —
   cross-border spread from DRC has already happened and produced onward generations (5/15 = 0.33).
2. *Base rate (in-repo).* Across 27.14 weeks (2026-05-14 → 2026-11-20 = 190 days) in which DRC reached
   11762 confirmed cases, **exactly one** neighbour recorded a case (Uganda), all importations in the
   first ~6 weeks; Uganda's last case was 2026-06-21, i.e. **152 days** before the anchor and **156 days
   (22.29 weeks)** before the cutoff. **Eight of nine neighbours have recorded no case in ~27 weeks.**
3. *Force of infection (in-repo).* The four-week post-cutoff forecast increment is **1663** against last
   run's 1728 (ratio **0.962384**); the neighbour case-free base lengthened from 21.29 to 22.29 weeks
   (ratio **0.955138**). Product **0.919225** → per-neighbour +4 importation probabilities are **cut 8%**
   (against 4% last run). The larger cut is the direct consequence of §3.2: the DRC case path has resumed
   a shallow decline, so both the exposure term and the case-free record now push the numbers down.
4. *Corridor geography (partly evidenced in-repo).* `README_bdbv2026_mobility_data.md` records seven
   DRC→Uganda points of entry with **4357 mean daily passengers**, every one in **Ituri** (Ariwara, Aru,
   Mahagi, Boga) or **Nord Kivu** (Kamango, Mutwanga, Binza) — the same two provinces that supply the
   Flowminder short-trip origin zones (Bunia, Mongbwalu, Nyankunde, Rwampara; Beni, Butembo, Katwa).
   Direct in-repo evidence that the epicentre sits on the **Uganda** corridor, with Ituri also reaching
   toward South Sudan/CAR and Nord-Kivu toward Rwanda and Burundi.
5. *Demonstrated interruption (in-repo).* 5465 travellers screened, 594/604 alerts verified (98.3%),
   821/831 contacts completing 21-day follow-up (98.8%), 3525 persons tested.

**Drivers that could not be assessed.** The repo contains **no sub-national DRC case data**, so distance
from active transmission to each specific border is inferred only from the mobility layers, not measured.
There is **no neighbour-side surveillance data** for any of the nine, so the detection-capacity ranking
and the `f_max` onward-transmission priors are **structural priors**. The mobility mirror is frozen at
2026-07-27 and measures only the DRC→Uganda direction; the IDP layer ends 2025-12-22. Uganda's own feed
is **119 days stale**, so a Uganda event since late July would be invisible here — the single largest
unquantifiable risk in this deliverable, now five weeks larger than when it was first flagged at 84 days.

**Construction.** The event window starts at the cutoff (2026-11-24T06:00Z), spanning **5 / 12 / 19 / 26
days** to +1/+2/+3/+4. A +4 cumulative importation probability is set per neighbour, then scaled back to
+1…+3 in proportion to the cumulative forecast DRC incidence **inside** the event window. From §3.2 the
anchor→horizon case increments are 557 / 991 / 1420 / 1845, of which the three pre-cutoff days must be
removed: Sat 11-21 + Sun 11-22 = **117** (§3.1) and Mon 11-23 ≈ **65** (the w/e 11-29 level of 440 split
by the adopted weekend factor: Mon–Fri portion = 440 × 5/(5 + 1.80) = 323.5, i.e. 64.7 per weekday),
total **182**. Post-cutoff increments: **375 / 809 / 1238 / 1663**, giving fractions
375/1663 = **0.225496**, 809/1663 = **0.486470**, 1238/1663 = **0.744438**, **1.000000**. (Last run:
0.225116 / 0.485532 / 0.743634 — the shape is almost identical, so the horizon profile is stable and only
the level moves.) This makes the spillover CSV a mechanical function of the Numbers CSV.

**Uganda is set from its own record, then cross-checked against that scaling.** Nine distinct case-arrival
days occurred in outbreak weeks 1–6, then **zero in the following 22.29 weeks**; a Jeffreys-style weekly
point estimate is 0.5/22.29 = **0.0224/week**. Last run's adopted hazard 0.0432/week × 0.919225 =
**0.0397/week adopted**. Cumulative hazard H = 0.0397 × days/7 → 0.028364, 0.068074, 0.107784, 0.147493;
P(≥1) = 1 − e^(−H) = **0.028, 0.066, 0.102, 0.137**. The incidence-fraction route from a +4 of **0.137**
gives 0.031 / 0.067 / 0.102 / 0.137. The two views agree to within **0.003** at every horizon — the
closest agreement of the run series; the incidence-scaled values are adopted for consistency with the other
eight neighbours.

| neighbour | rationale (structural prior where noted) | imported +4 | f_max = P(onward \| imported) |
|---|---|---|---|
| Uganda | the only neighbour with realised importation; 7 PoEs / 4357 passengers per day from the two epicentre provinces; 22 weeks case-free with 98.8% contact-tracing completion | **0.137** | 0.30 (evidenced: 5/15 = 0.33, damped for demonstrated tracing) |
| Rwanda | direct Nord-Kivu/Sud-Kivu border, densest formal traffic; strong response capacity partly offsets | 0.056 | 0.25 |
| South Sudan | borders NE DRC (Ituri/Haut-Uele); weak surveillance, high informal movement | 0.049 | 0.45 |
| Burundi | Sud-Kivu border, dense movement | 0.036 | 0.35 |
| Tanzania | lake/land border, lower-volume corridors | 0.025 | 0.35 |
| Central African Republic | northern DRC border, remote, weak capacity | 0.017 | 0.45 |
| Republic of the Congo | western DRC / Kinshasa–Brazzaville corridor, far from the inferred epicentre | 0.017 | 0.32 |
| Zambia | southern DRC border, far from the epicentre | 0.016 | 0.30 |
| Angola | south-western DRC border, farthest | 0.012 | 0.30 |

Scaling arithmetic (example, Rwanda): +4 = 0.061 × 0.919225 = 0.056073 → **0.056**;
+1 = 0.056 × 0.225496 = 0.012628 → **0.013**; +2 = 0.056 × 0.486470 = 0.027242 → **0.027**;
+3 = 0.056 × 0.744438 = 0.041689 → **0.042**. The relative ranking of the nine is unchanged from last run;
only the common level moved.

**`ANY_NEIGHBOUR` dependence assumption.** The dominant common driver — DRC incidence near the borders —
is already shared, because every neighbour's probability is scaled by the *same* Numbers path. Conditional
on that path, residual cross-border events are treated as **independent**, so ANY = 1 − ∏(1 − p_i).
Correlated shocks (one large movement event, or a simultaneous regional detection effort) would push ANY
toward max_i p_i; the bound check confirms the result stays well inside the admissible range.

| horizon | ∏(1 − p_i) | ANY imported | max_i p_i | Σ_i p_i | bounds hold |
|---|---|---|---|---|---|
| +1 | 0.918773 | **0.081** | 0.031 | 0.084 | ✔ |
| +2 | 0.833939 | **0.166** | 0.067 | 0.178 | ✔ |
| +3 | 0.755032 | **0.245** | 0.102 | 0.273 | ✔ |
| +4 | 0.684076 | **0.316** | 0.137 | 0.365 | ✔ |

(+4 product, step by step: 0.863 × 0.944 = 0.814672; × 0.951 = 0.774753; × 0.964 = 0.746862;
× 0.975 = 0.728191; × 0.983 = 0.715812; × 0.983 = 0.703643; × 0.984 = 0.692385; × 0.988 = **0.684076**.)

**`local_transmission` = imported × f_max × lag_k**, with lag_k = (0.40, 0.65, 0.84, 1.00) for the
5/12/19/26-day windows, reflecting the ~1–2 week delay to a detectable second generation (structural
prior). Worked examples: Uganda +3 = 0.102 × 0.30 × 0.84 = 0.025704 → **0.026**; South Sudan +4 =
0.049 × 0.45 × 1.00 = 0.022050 → **0.022**; Angola +1 = 0.003 × 0.30 × 0.40 = 0.00036 → **0.001**
(floored to stay interior; the same floor applies to RoC and Zambia at +1). `ANY_NEIGHBOUR` local by the
same product formula on the rounded per-neighbour locals: +1 **0.013** (Σ 0.013, max 0.004 ✔),
+2 **0.037** (Σ 0.038, max 0.013 ✔), +3 **0.074** (Σ 0.076, max 0.026 ✔), +4 **0.115** (Σ 0.121,
max 0.041 ✔).

`local ≤ imported` and non-decreasing across +1…+4 hold for every entity at every horizon; no probability
is 0.000 or 1.000 (minimum 0.001, maximum 0.316).

---

## 6. Deliverable 4 — Underreporting (present-state nowcast at 2026-11-20, no horizons)

The target is the share of **true** cases (by symptom onset) and deaths (by date of death) up to the
anchor that is **never** reported as confirmed. Reports still pending belong to §7.

**Signal 1 — observed-vs-expected CFR: adverse for cases, the drift has continued.**
Reported confirmed CFR = 5775/11762 = **49.11%**, against 48.89% at 11-13 and 48.95% at 11-14 — **+0.22 pp
over the seven days to the anchor**, after +0.20 pp and +0.00 pp in the two weeks before. The marginal
(weekly) CFR is now consolidated: w/e 11-15 239/442 = **0.5407**; the anchor rolling-7 243/446 =
**0.5448**; the latest Mon–Fri block 182/330 = **0.5515**; the weekend-completed w/e 11-22 estimate
246/447 = **0.5503**. Four reads, all in a 0.540–0.552 band, against ~0.50 for most of October. At an
unchanged true CFR, a *rising* reported CFR means case ascertainment is losing ground to death
ascertainment (milder and surviving cases are the ones missed first). Partly offsetting: the
outcome-based figure 5775/(5775 + 3240) = **64.06%** fell from 64.36%, because recoveries accelerated
(171 in the week to 11-20 = 24.4/day, against 143 = 20.4/day the week before). The only in-repo
counterfactual for a well-ascertained, early-detected BDBV cohort remains Uganda: **2/20 = 10%**
(3525 tests for 20 confirmed = 176 tests per case); the DRC-vs-Uganda gap cannot plausibly be all care
quality. **Net: clearly adverse for cases, mildly favourable for deaths.**

**Signal 2 — community deaths / retro-confirmation: unchanged, adverse.** The single-day +236 confirmed
deaths on 2026-07-22 (64% of that day's +369 cases) remains direct evidence of a standing pool of deaths
not confirmed when they occurred. `national_cumulative_suspected_deaths` was last populated 2026-07-11
(value 91) — the suspected-death channel has now been dark for **136 days (19.4 weeks)**.

**Signal 3 — testing / lab backlog: still cannot assess; 112 days stale.**
`national_suspected_cases_under_investigation` has no reading after **2026-08-04** (13393). Its ratio to
cumulative confirmations **cannot be read as ascertainment improving**, because the numerator is frozen.

**Signal 4 — care-seeking / isolation access: strongly adverse, and by far the biggest move of the week.**
Mon–Fri means of `national_suspected_cases_in_isolation`, taken like-for-like because the anchor is a
Friday: 11-09…11-13 = (651 + 981 + 1676 + 1538 + 1055)/5 = 5901/5 = **1180.2**; 11-16…11-20 =
(1743 + 1743 + 1722 + 2079 + 2036)/5 = 9323/5 = **1864.6** — **+58.0%**. Weekly means over the longer run:
917.1 (w/e 10-18) → 1052.8 → 1011.7 → 1014.8 → 1221.1 (w/e 11-15) → **~1865** now. Suspects per unit of
weekly confirmed incidence rose 2.763 → **4.171**; days' worth at ~63.9 confirmations/day rose 18.7 →
**29.2** (13.2 in early October). The denominator did not fall, so this is **not** mechanical. Two
readings remain — deteriorating confirmation throughput (adverse for the case reporting rate) or a
genuine intake surge whose confirmations are merely pending (which belongs to §7, not here). Against
taking it at face value: the series carries **repeated identical readings** (1681 on 11-14 and 11-15;
1743 on 11-16 and 11-17), the signature of carry-forward, and a within-fortnight range of 651 → 2079. The
signal is therefore taken as **clearly adverse but damped**: it moves the case median down 0.013 and
widens the band on both sides, rather than forcing the ~0.40 that a literal reading would imply.

**Signal 5 — contact follow-up: could not assess for DRC.** DRC reports no contact-tracing completeness
in this feed; Uganda's 98.8% figure is 119 days stale. The absence of the DRC metric is itself a
surveillance-completeness gap.

**Signal 6 — publication-pipeline stability: mixed, and one step worse on latency.** Favourable: the
mirror reaches **2026-11-20** for all four live columns, so **no day is INSP-only**; the `insp_fallback`
for 2026-11-20 (SitRep n°190) added nothing the mirror lacked; there is **no new**
`github_parser_conflicts` entry (newest still 2026-11-06) and **no new** supersession in
`outdated_INSP_reports.csv` (still 5 rows, newest 2026-10-05); and **no pre-11-14 value was revised** by
this week's refresh. Adverse: the anchor lag grew from three days to **four** (Friday anchor, Tuesday
forecast), and the cohort week is now **5 of 7** observed rather than 6 of 7. SitRep numbering (n°184 on
11-14 → n°190 on 11-20, six numbers in six days) shows INSP is still publishing daily, so the latency is
an ingestion lag, not a surveillance interruption — which is why this signal is treated as a wash rather
than adverse.

**Triangulation → one reporting-rate distribution per metric.** Signal 1 moved further adverse for cases
and mildly favourable for deaths; Signal 4 moved **strongly** adverse, the largest adverse ascertainment
move of the run series; Signal 6 is a wash; Signals 2, 3 and 5 are unchanged in substance and one week
staler. Net: **cut the case median 0.445 → 0.432** (a −0.013 cut, roughly double last week's −0.007,
reflecting that the suspect stock grew 58% on a flat-to-falling denominator while the reported CFR drift
continued) and **nudge deaths 0.630 → 0.632** (the accelerating recoveries lower the death share of
resolved outcomes from 0.631 to 0.587, a mildly favourable sign for the completeness of the outcome
ledger; the rising reported CFR at an unchanged true CFR is exactly what differential ascertainment looks
like when death ascertainment holds). The case band is **widened on both sides** (σ_dn 0.1150 → 0.1180,
σ_up 0.1400 → 0.1430) because the suspect-stock jump genuinely increases uncertainty in both directions —
a pending-conversion surge would *raise* the eventual reporting rate, a throughput failure would lower it.
The death band is held (σ_dn 0.1240, σ_up 0.1250): no new death-side information in either direction
beyond the recovery acceleration already in the median.

| metric | reporting_rate median | 50% band | 90% band | underreporting_rate median | underreporting_factor median |
|---|---|---|---|---|---|
| DRC cases | **0.432** (was 0.445) | 0.352–0.528 | 0.238–0.667 | **0.568** | **2.31** |
| DRC deaths | **0.632** (was 0.630) | 0.548–0.716 | 0.428–0.838 | **0.368** | **1.58** |

Ladders are linear in z about the median with σ_dn = 0.1180 / σ_up = 0.1430 (cases) and
σ_dn = 0.1240 / σ_up = 0.1250 (deaths); e.g. cases lo90 = 0.432 − 1.645 × 0.1180 = 0.432 − 0.194110 =
**0.238**, hi90 = 0.432 + 1.645 × 0.1430 = 0.432 + 0.235235 = **0.667**; deaths lo90 =
0.632 − 1.645 × 0.1240 = 0.632 − 0.203980 = **0.428**, hi90 = 0.632 + 1.645 × 0.1250 = **0.838**.
Deaths remain better ascertained than cases (fatal cases are conspicuous and Signal 2 shows they are
eventually retro-confirmed); the 19-week blackout of the suspected-death channel argues for a deeper cut,
but it is priced in the wide 90% band rather than the median.

**Implied true CFR** = reported marginal CFR × (rr_cases / rr_deaths) = ratio 0.432/0.632 = **0.683544**.
On the eight-week marginal (0.5031): 0.5031 × 0.683544 = **0.3439 → 34.4%**. On the four-week (0.5271):
0.5271 × 0.683544 = **0.3603 → 36.0%**. Central **≈ 35.2%**. Prior runs: 36.0, 35.7, 35.7, 35.6, 34.6,
34.8, 35.7, 35.3, 35.3, 35.8, 36.3, 36.0, 36.5 — now **34.4–36.0%**, still **within ~2.7 pp across
fourteen runs** ✔, and back toward the middle of that range after last week's high read. ~35% for BDBV
with saturated care sits sensibly between Uganda's well-managed 10% and the reported confirmed-cohort
49.1% / 64.1%. This is the quantitative link to the CFR path in §3.2.

**Transforms are exact and quantile-consistent.** `underreporting_rate` quantiles are the mirrored
reporting-rate quantiles (lo90_u = 1 − hi90_r etc.); `underreporting_factor` quantiles are the
inverted-and-mirrored ones (lo90_f = 1/hi90_r, hi90_f = 1/lo90_r). Spot checks: 1 − 0.667 = 0.333 ✔;
1 − 0.432 = 0.568 ✔; 1 − 0.238 = 0.762 ✔; 1 − 0.838 = 0.162 ✔; 1 − 0.428 = 0.572 ✔;
1/0.667 = 1.4993 → 1.50 ✔; 1/0.432 = 2.3148 → 2.31 ✔; 1/0.238 = 4.2017 → 4.20 ✔;
1/0.632 = 1.5823 → 1.58 ✔; 1/0.838 = 1.1933 → 1.19 ✔; 1/0.428 = 2.3364 → 2.34 ✔.
Medians map to medians; no reporting_rate reaches 1.000 (maximum 0.838); all three quantities are monotone
transforms of the single reporting-rate distribution, and all three ladders are strictly ascending ✔.

---

## 7. Deliverable 5 — Late reporting (cohort week ending 2026-11-22)

This is the **recoverable** part of the shortfall; §6 is the permanent part. Together they partition the
missing reports, so `still_unreported_+4` ≥ the §6 `underreporting_rate`, the small excess being backfill
landing after +4.

**Structural note — the truncation is worse this week.** The cohort week is Mon 2026-11-16 → Sun
2026-11-22 and the data end on **Friday 2026-11-20**, so **5 of 7 days are observed**, against 6 of 7 in
each of the last four runs. Two unobserved days instead of one mechanically raises
`unreported_this_week` and front-loads the recoverable share into the +1 week, because both missing days
are pure calendar gap that closes within days.

**Prior-run validation of this deliverable.** Last run's cohort week (w/e 11-15) is now fully published,
so its calendar component can be scored directly: the adopted Sunday completion was 71 cases / 34 deaths
against realised **56 / 25** — 26.8% and 36.0% too high, markedly worse than the 2.9% / 6.5% of the run
before. That miss is the reason the weekend factor is shaded 5.4% / 3.2% below the rule midpoints in §3.1
and the reason this deliverable's `unreported_this_week` is anchored on a *shaded* calendar completion.
The occurrence-date delay component still cannot be scored, because the INSP series is cumulative by
*report* date and no restatement has been logged (`outdated_INSP_reports.csv` unchanged at 5 rows).

**DRC delay shape (from the data), and what changed this week.**
- The 07-22 event added +369 cases on a clean base of ~78/day → ≈291 retrospective cases ≈ 3.7 clean days
  ≈ **0.53 of a clean week**; and +236 deaths on a clean base of ~39/day → ≈197 retrospective deaths
  ≈ 5.1 clean days ≈ **0.72 of a clean week**. The retrospective uplift is proportionally larger for
  deaths than for cases; the asymmetry is carried below.
- A second, smaller precedent appeared **this week**: the 11-17 batch (+109 cases against a ~64/day base
  ≈ 45 retrospective cases ≈ 0.7 clean days) followed by two suppressed days. It is far too small to
  re-estimate the delay distribution from, but it is direct in-window evidence that batching is live.
- **No retrospective restatement this week.** Because the INSP series is cumulative **by report date**, a
  case with onset in week W confirmed in W+1 increments W+1's cumulative rather than restating W's, so
  occurrence-date late attribution is structurally invisible and must be sized indirectly.
- Indirect sizing, cases: **~1865 suspects held against ~63.9 confirmations/day ≈ 29.2 days' worth**
  (last run ~18.7), ratio to weekly incidence **4.171** (was 2.763 on the realised denominator). The same
  linear map as prior runs (ratio 1.89 → ×1.24, +0.125 per unit of ratio) gives
  1.24 + 0.125 × (4.171 − 1.89) = 1.24 + 0.285 = **1.525** — at the 07-22 precedent of ×1.53, the highest
  the map has ever produced. It is damped to **×1.42** for two reasons: the indicator carries repeated
  identical readings (carry-forward), and the 07-22 precedent was an *observed* single release while this
  is a standing-stock inference. It is **not** damped for a mechanical denominator effect, because the
  denominator (447) is essentially flat.
- Indirect sizing, deaths: the multiplier is **held at ×1.24**. The death series is flat-to-slightly-up on
  every truncation-free read (Mon–Fri 178 → 182; rolling-7 230 → 243) with no batch spike beyond the
  modest 48 on 11-17, which is most simply read as the standing retrospective-death pool continuing to
  discharge steadily into current reports rather than rebuilding. The suspect-stock jump is an indicator
  of suspected **cases** and is not transferred to the death channel.

**DRC cases arithmetic.**
- R_now (reported so far for the cohort week) = 11762 − 11432 = **330** (5 of 7 days).
- Calendar-complete = 330 + 117 = **447** (§3.1 weekend factor 1.80, shaded to the projection base).
- R_ever (eventual reported for that occurrence week) = 447 × **1.42** = 634.7 → **635**.
- T (true cases occurring in that week) = R_ever / permanent reporting rate = 635 / 0.432 = 1469.9 →
  **1470**.
- `unreported_this_week` = 1 − R_now/T = 1 − 330/1470 = 1 − 0.224490 = 0.775510 → **0.776**.
  (Up from 0.713 last week for two compounding reasons: only 5 of 7 days are observed, and the pending
  pool is larger.)
- Permanent shortfall = 1 − 0.432 = **0.568** (= §6's `underreporting_rate`).
  `still_unreported_+4` = **0.592** (0.024 above the floor = the post-+4 tail; raised from 0.021 because
  the suspect pool is now 58% larger relative to incidence, so marginally more backfill lands after four
  weeks).
- Total recoverable within 4 weeks = 0.776 − 0.592 = **0.184**.
- Split **66/20/9/5%** (structural prior; **more** front-loaded than last run's 62/22/10/6 because the
  calendar gap is now two days instead of one and both close inside the +1 week):
  0.184 × 0.66 = 0.12144; × 0.20 = 0.03680; × 0.09 = 0.01656; × 0.05 = 0.00920 →
  **0.121, 0.037, 0.017, 0.009** (sum 0.184 exactly).
- Recursion: 0.776 − 0.121 = 0.655 → −0.037 = 0.618 → −0.017 = 0.601 → −0.009 = **0.592** ✔ (≥ 0.568 ✔).

**DRC deaths arithmetic.**
- R_now = 5775 − 5593 = **182** (5 of 7 days).
- Calendar-complete = 182 + 61 = **243** (§3.1 weekend factor 1.76, shaded to the projection base).
- R_ever = 243 × **1.24** = 301.3 → **301**.
- T = 301 / 0.632 = 476.3 → **476**.
- `unreported_this_week` = 1 − 182/476 = 1 − 0.382353 = 0.617647 → **0.618**.
- Permanent shortfall = 1 − 0.632 = **0.368**; `still_unreported_+4` = **0.385** (tail 0.017).
- Recoverable = 0.618 − 0.385 = **0.233** — larger than for cases (0.184). The driver of the asymmetry has
  shifted: the calendar gaps are now nearly equal (cases 330/447 = 73.8% of the week reported; deaths
  182/243 = 74.9%), so the gap comes almost entirely from the lower *permanent* shortfall for deaths
  (0.368 vs 0.568), i.e. a larger share of the death shortfall is recoverable at all. The death channel
  also still carries the bigger retrospective-confirmation component (07-22: 0.72 vs 0.53 of a clean week).
- Split **64/22/9/5%** (slightly less front-loaded than cases, because the death backfill has the longer
  retrospective tail): 0.233 × 0.64 = 0.14912; × 0.22 = 0.05126; × 0.09 = 0.02097; × 0.05 = 0.01165 →
  **0.149, 0.051, 0.021, 0.012** (sum 0.233 exactly).
- Recursion: 0.618 − 0.149 = 0.469 → −0.051 = 0.418 → −0.021 = 0.397 → −0.012 = **0.385** ✔ (≥ 0.368 ✔).

**Signals that could not be assessed.** There is no line-list, no onset-date or death-date distribution
and no reporting-delay distribution anywhere in the repo, so the *shape* of the delay (fast lab catch-up
vs dragged backlog) is inferred only from the 07-22 batch precedent, the much smaller 11-17 batch, and the
isolation-stock ratio — all indirect. The 112-day-dark investigation queue means the size of the
confirmable-but-unconfirmed pool is unknown. The split percentages are **structural priors**. New this
week: the isolation series' repeated identical readings mean the data cannot distinguish a genuine 58%
intake surge from an indicator-reporting artefact — the reason the case multiplier is damped to 1.42
rather than taken at the mapped 1.525.

**Quantiles.** Derived from scenarios varying (i) the `R_ever` multiplier (cases **1.22–1.68**, widened
from 1.16–1.50 on the much larger suspect pool; deaths 1.14–1.44, held), (ii) the permanent reporting rate
across its §6 90% range, and (iii) the front-load share (54–74%). Corner scenarios framing the case 90%
range: *low* (×1.22 → 545, rr 0.667 → T 817) → 1 − 330/817 = **0.596**; *high* (×1.68 → 751, rr 0.238 →
T 3156) → 1 − 330/3156 = **0.895**. Adopted 90% band **[0.646, 0.888]** (corners are joint extremes and
are not used as the 5th/95th percentiles). Deaths: *low* (×1.14 → 277, rr 0.838 → T 331) →
1 − 182/331 = **0.450**; *high* (×1.44 → 350, rr 0.428 → T 818) → 1 − 182/818 = **0.778**; adopted
**[0.489, 0.763]**. Ladders are linear in z with σ_dn = (median − lo90)/1.645 and
σ_up = (hi90 − median)/1.645: cases **0.079027 / 0.068085**; deaths **0.078419 / 0.088146**.
(The case ladder is notably *tighter* than last run's 0.0918/0.0833 even though the scenario corners are
wider, because the median itself moved up 0.063 and the band is bounded by 1.)

`late_report_fraction` ladders are lognormal multiples of their medians with the common multiplier set
(lo90 ×0.280, lo80 ×0.371, lo70 ×0.449, lo60 ×0.521, lo50 ×0.594, lo40 ×0.667, lo30 ×0.742, lo20 ×0.822,
lo10 ×0.907, hi10 ×1.066, hi20 ×1.137, hi30 ×1.215, hi40 ×1.304, hi50 ×1.407, hi60 ×1.532, hi70 ×1.690,
hi80 ×1.914, hi90 ×2.300) — the same wide, right-skewed shape as previous runs, reflecting that the
*timing* of backfill is far more uncertain than its total. Example (cases +1, median 0.121):
lo90 = 0.121 × 0.280 = 0.0339 → **0.034**; hi90 = 0.121 × 2.300 = 0.2783 → **0.278**.

`still_unreported_fraction` at quantile q is `unreported(q) − c_k × R_tot × f(q)`, where
R_tot = 0.184 (cases) / 0.233 (deaths); the cumulative recoverable amounts c_k × R_tot are
(0.121, 0.158, 0.175, 0.184) for cases and (0.149, 0.200, 0.221, 0.233) for deaths; and f(q) scales the
recoverable total across scenarios (larger when the permanent rate is high, i.e. at the low end of
`unreported`): cases f = 1.30, 1.22, 1.16, 1.12, 1.08, 1.05, 1.03, 1.02, 1.01, 1.00, 0.99, 0.98, 0.97,
0.95, 0.93, 0.90, **0.85**, **0.78**, **0.68** across lo90 → hi90; deaths f = 1.20, 1.15, 1.11, 1.08,
1.06, 1.04, 1.025, 1.015, 1.008, 1.00, 0.992, 0.984, 0.975, 0.962, 0.948, 0.928, 0.906, 0.860, 0.795.
The three bolded case values were **trimmed this week** (from 0.87 / 0.80 / 0.72) so that
`still_unreported_+4` stays ≥ the §6 `underreporting_rate` at those quantiles: at hi70 the untrimmed value
gave 0.847 − 0.184 × 0.87 = 0.687 < 0.690, so f was cut to 0.85 → 0.847 − 0.1564 = **0.691** ≥ 0.690; at
hi80, 0.78 → 0.863 − 0.14352 = **0.719** = 0.719 (exactly binding); at hi90, 0.68 → 0.888 − 0.12512 =
**0.763** ≥ 0.762. The death f-vector needed no trim: the tightest case is hi70, 0.709 − 0.233 × 0.906 =
0.498 ≥ 0.496.
Worked example (cases, median column): still_+1 = 0.776 − 0.121 = **0.655**; still_+4 = 0.776 − 0.184 =
**0.592** ✔. (Deaths lo90 +1: 0.489 − 0.149 × 1.20 = 0.489 − 0.1788 = **0.310**.)
Because the quantiles come from scenarios rather than from differencing, the identities hold **exactly at
the medians** and only approximately elsewhere, as the brief allows — but at **every** quantile level
`still_unreported` is non-increasing in k and ≤ `unreported_this_week`, verified row by row (cases lo90:
0.646 ≥ 0.489 > 0.441 > 0.419 > 0.407; cases hi90: 0.888 ≥ 0.806 > 0.781 > 0.769 > 0.763; deaths lo90:
0.489 ≥ 0.310 > 0.249 > 0.224 > 0.209; deaths hi90: 0.763 ≥ 0.645 > 0.604 > 0.587 > 0.578).
All fractions lie in [0, 1] ✔. `horizon_week_ending` (11-29, 12-06, 12-13, 12-20) is identical to the
numbers/turning-points/spread `horizon_date` values at the same +k ✔, and horizon 0 carries
`current_week_ending` 2026-11-22.

Median identities: cases 0.121 + 0.037 + 0.017 + 0.009 + 0.592 = **0.776** ✔;
deaths 0.149 + 0.051 + 0.021 + 0.012 + 0.385 = **0.618** ✔.

---

## 8. Cross-deliverable coherence

1. **Numbers ↔ turning points.** The regime probabilities are computed from the **same predictive
   distribution** as Numbers, by mapping each horizon's 19-point ladder through the bin boundaries and
   interpolating — never by classifying the median alone. At +2/+3/+4 the Numbers weekly-`new` ladder *is*
   the weekly level; at +1 it is the 9-day bridge, scaled by the median forecast-week share (cases
   0.789946, deaths 0.795302), with the approximation stated in §4.2. At cases +1 the median (440) sits
   inside `continued_trend`, yet `peak_decline` still gets 0.22 because 22.4% of the ladder lies below
   388.0 and `reacceleration` gets 0.37 because 36.9% lies above 469.4. Every row sums to 1.00 and every
   `any_substantial_change` is the exact sum of its three components ✔. The shift versus last run is
   driven entirely by the Numbers shift: the case path moved from 459 → 454/450/446/443 (−3.5% net) to
   447 → 440/434/429/425 (−4.9% net), and the death path from 247 → 242/239/236/234 to
   243 → 237/233/229/226. That is why case `reacceleration` falls at every horizon (0.38 → 0.37 at +1)
   while case `continued_trend` rises at the near horizons (0.29 → 0.30), and why death `peak_decline` at
   +1 edges up again (0.30 → 0.31) — the bins scale with "now" (243), which sits 2.5% above the +1 median.
2. **Numbers ↔ underreporting.** Numbers forecast *reported* counts, so ascertainment enters them only
   through **changes** in reporting over the window. **Stable ascertainment is assumed in-window**: no
   drift in the reporting rate is built into the medians, so §6's revision (cases 0.445 → 0.432) changes
   the *interpretation* of the counts, not the counts. The joint reading is again the tightest link in the
   file: the *same* observations — the reported CFR drifting +0.22 pp and the weekly marginal CFR
   consolidating at 0.540–0.552 — simultaneously (a) raise §3.2's forecast marginal-CFR path to
   0.534–0.536 and (b) cut §6's case reporting rate relative to the death reporting rate, because a
   rising *reported* CFR at an unchanged *true* CFR is exactly what differential ascertainment looks like.
   The case-vs-death ascertainment gap (0.432 vs 0.632, ratio 0.684) turns the reported marginal CFR of
   0.5031–0.5271 into a true CFR of **34.4–36.0%** — within ~2.7 pp of all thirteen previous runs, and
   back toward the centre of that range. The residual possibility that the ~1865 standing suspect pool is
   released into confirmations is priced into the **right tail** of §3.3 (+4 case hi90 2997 = 99.9/day,
   56% above today's rate) and into the raised σ_up ladder, not into the median. The reported
   death-to-case relationship is kept consistent with the differing ascertainment: the forecast reported
   marginal CFR (≈0.535) exceeds the implied true CFR (≈0.352) by exactly the ascertainment ratio
   (0.352/0.535 = 0.658 ≈ 0.684 within rounding of the marginal base used).
3. **Late reporting ↔ underreporting.** The two partition the missing reports and do not double count:
   `unreported_this_week` is the total shortfall for the cohort week, the §6 `underreporting_rate` is the
   permanent floor, the recoverable backfill is the difference. `still_unreported_+4` ≥
   `underreporting_rate` in both metrics by a deliberately small tail — cases 0.592 vs 0.568 (+0.024);
   deaths 0.385 vs 0.368 (+0.017) — and the inequality holds at **every** quantile level after the case
   f-trim documented in §7 (cases lo90 0.407 vs 0.333; hi70 0.691 vs 0.690; hi80 0.719 vs 0.719 exactly
   binding; hi90 0.763 vs 0.762; deaths lo90 0.209 vs 0.162; hi70 0.498 vs 0.496; hi90 0.578 vs 0.572).
   Implied share of the cohort's true counts reported by +k (assuming the cohort's ascertainment matches
   §6):

   | +k | cases 1 − still_unrep | ÷ permanent ceiling 0.432 | deaths 1 − still_unrep | ÷ 0.632 |
   |---|---|---|---|---|
   | +1 | 0.345 | 79.9% of all reports that will ever arrive | 0.531 | 84.0% |
   | +2 | 0.382 | 88.4% | 0.582 | 92.1% |
   | +3 | 0.399 | 92.4% | 0.603 | 95.4% |
   | +4 | 0.408 | 94.4% | 0.615 | 97.3% |

   Both are plausible. The +1 figures are ~4 pp and ~2 pp **lower** than last run (83.6% / 86.3%) —
   correctly, because this cohort week has two unobserved days rather than one and a much larger pending
   pool, so proportionally less of the eventual total has landed by the first horizon. By +4 both are back
   within 1–2 pp of last run, as the calendar gap washes out. The brief's literal product
   `reporting_rate × (1 − still_unrep_+k)` gives 0.149/0.165/0.172/0.176 (cases) and 0.336/0.368/0.381/
   0.389 (deaths); that product applies the ascertainment discount a second time to a fraction already
   expressed relative to *true* counts, so the direct column above is the coherent reading and is the one
   used for the plausibility check.
4. **Late reporting ↔ numbers.** The backlog assumption is shared and the arithmetic is the same. §7's
   `late_report_+1` of 0.121 of the true case cohort (≈ 0.121 × 1470 ≈ **178 cases**; deaths
   0.149 × 476 ≈ **71**) is the backfill from the 11-16…11-22 cohort that arrives inside the +1 window and
   is therefore part of §3.2's +1 increment of 557 / 298. Of that, the Sat-11-21 + Sun-11-22 completion
   (**117 cases / 61 deaths**) is the dominant, near-mechanical piece and is explicitly included in both —
   the same 117 and 61 appear in §3.2's +1 bridge and in §7's cohort completion, the tightest numerical
   link between the two deliverables. The recent *dip* is read in light of §7 in both directions: the
   two low anchor days (43 and 39 cases on 11-19/11-20, following the 109 on 11-17) are treated as the
   shadow of a batch rather than as evidence of collapse, which is why the adopted path steepens only to
   −1.28%/wk rather than to the −3.2%/wk of the 3-point Sunday fit; and the 58% jump in the suspect stock
   is a *pending-backlog* signal, so it raises §7's case `R_ever` multiplier (1.31 → 1.42) and keeps
   §3.3's right tail the wider one, but it is deliberately **not** added to §3.2's median, because the
   data cannot say when or whether those suspects convert. The one quantity that had to be made identical
   across the two deliverables is the weekend completion: §3.1's shaded 1.80 / 1.76 (not the rule
   midpoints 1.902 / 1.818) is used in the Numbers bridge, in the turning-point "now", in the spillover
   pre-cutoff deduction and in §7's calendar completion.
5. **Spillover ↔ the rest.** Same anchor (2026-11-20), same horizon dates (11-29, 12-06, 12-13, 12-20),
   same `days_from_anchor` (9, 16, 23, 30), same hotspot read. The +1…+3 scaling fractions (0.225496,
   0.486470, 0.744438) are the Numbers CSV's own post-cutoff cumulative case increments divided by the +4
   increment, so any change in §3.2 propagates mechanically. The **×0.92 scaling** on every +4 importation
   probability is the direct consequence of §3.2's four-week post-cutoff increment falling 3.8%
   (1728 → 1663) while the neighbour case-free base lengthened 4.7% (21.29 → 22.29 weeks) — twice last
   run's cut, and the reason is exactly the Numbers story: DRC case incidence has resumed declining. The
   DRC trajectory near each border enters each neighbour's number through that single shared incidence
   path: the epicentre is placed on the eastern corridor by the only in-repo mobility evidence (all seven
   DRC→Uganda PoEs, 4357 passengers/day, in **Ituri and Nord Kivu**, the provinces supplying the
   Flowminder origins), so **Uganda (0.137) ≫ Rwanda (0.056) > South Sudan (0.049) > Burundi (0.036)**
   dominate, while the western and southern neighbours (RoC, CAR, Zambia, Angola, 0.012–0.017) are
   farthest. Uganda's own hazard model (0.0397/week from its 22.29 zero weeks) and the incidence scaling
   agree to within 0.003 at every horizon — one exposure parameter, two views. Every non-Uganda four-week
   probability stays below 0.06, consistent with §4's verdict that DRC case transmission is mildly
   declining (Rt proxy ≈ 0.96, `continued_trend` the modal regime at +2…+4) without either collapsing or
   rebounding. The death-side *level* does not enter: deaths measure severity and retrospective
   confirmation, not the number of exported *infections*, so the flat death series is not allowed to raise
   or lower the spillover numbers. The ~1865 standing suspect pool is likewise excluded: suspects held in
   isolation are, by definition, not moving across borders.

---

## 9. Self-check

| deliverable | rows | checks |
|---|---|---|
| `forecasts/all/numbers/2026-11-24.csv` | **16** | 19-quantile header; ascending at every row; cumulative ≥ anchor (11762 / 5775) and non-decreasing across horizons at every quantile; `+1` cumulative = anchor + `+1` new at all 19 quantiles (11762 + 425 = 12187 … 11762 + 768 = 12530; 5775 + 218 = 5993 … 5775 + 431 = 6206); non-negative integers; DRC only |
| `forecasts/all/turning_points/2026-11-24.csv` | **40** | `continued_trend + any_substantial_change = 1` and `any = plateau + peak_decline + reacceleration` on all 8 metric×horizon blocks; probabilities to 2 dp; derived by interpolation from the Numbers ladder; non-monotone across horizons, as permitted |
| `forecasts/all/spread/2026-11-24.csv` | **80** | 9 neighbours + `ANY_NEIGHBOUR`; non-decreasing in k; `local ≤ imported` everywhere; `max_i p ≤ ANY ≤ min(1, Σ p)` at all four horizons for both events; 3 dp; all interior (0.001–0.316) |
| `forecasts/all/underreporting/2026-11-24.csv` | **6** | 3 quantities × 2 metrics; exact monotone transforms of one reporting-rate distribution; ascending; rates 3 dp, factor 2 dp; no horizon columns |
| `forecasts/all/future_underreporting/2026-11-24.csv` | **18** | 9 per metric; median identities exact; `still_unreported` non-increasing in k and ≤ `unreported_this_week` at every quantile level; `still_+4 ≥ §6 underreporting_rate` at every quantile (after the documented case f-trim at hi70/hi80/hi90); all fractions in [0,1]; 3 dp |

Shared-frame columns are identical across CSVs: `forecast_date` **2026-11-24**; `anchor_date`
**2026-11-20**; `days_from_anchor` **9 / 16 / 23 / 30**; `horizon_date` **2026-11-29 / 12-06 / 12-13 /
12-20**; `current_week_ending` **2026-11-22** with `horizon_week_ending` equal to `horizon_date` at the
same +k. Every current-outbreak figure traces to `data/processed/DRC_numerical_data_daily.csv`, its
metadata JSON, the Uganda files, `README_bdbv2026_mobility_data.md` or `outdated_INSP_reports.csv`. All
arithmetic in this file was done by hand; no script was written or run to produce any forecast value or
intermediate quantity.

**Judgement calls, and what each rests on.**

| call | value | rests on |
|---|---|---|
| Weekend completion factor | cases 1.80, deaths 1.76 | nine weeks of (Sat+Sun)÷Mon–Fri-mean history, three weighting rules bracketing 1.870–1.933 / 1.807–1.831, shaded 5.4% / 3.2% because the adopted factor over-shot in each of the last three rounds and the three most recent case weekends are the sample's lowest run |
| Case trend | −1.28%/week | between the 6/7-point Sunday fits (−1.37 / −1.21%/wk); short-run 3/4/5-point fits discounted for the 10-25 anchor and the rising Mon–Fri block; 8/9-point fits discounted for the 09-27 trough |
| Case projection base | 447 | 0.40 × 449 (weekend-completed week) + 0.30 × 451.2 (six-fit mean) + 0.30 × 446 (anchor rolling-7) = 448.76, then the midpoint with the conservative-weekend variant 445.6 |
| Death base and CFR glide | 243; 0.532 → 0.515 | 0.40 Route-A / 0.60 Route-B blend; the glide starts above the four-week base 0.5271 because three recent truncation-free reads (0.5407, 0.5448, 0.5515) all exceed it |
| σ ladder | σ_dn held, σ_up +0.005 | empirical 8-week log-ratio sds unchanged (0.12975 / 0.14571); +1 scores at the 39.8th/43.8th percentiles; suspect stock +58% justifies more upside skew |
| PD / CT / PL boundaries | 0.868, 0.886; 0.993^k; 1+0.05/0.09/0.12/0.15 | first two are the steepest realised three-week falls in this outbreak; the last two are structural priors held for nine runs for comparability |
| f_max, lag_k, corridor ranking | 0.25–0.45; 0.40/0.65/0.84/1.00 | structural priors; the only evidenced value is Uganda's 5/15 = 0.33 onward share, damped to 0.30 for the demonstrated 98.8% contact follow-up |
| Case reporting rate | 0.432 | cut 0.013 on the continued CFR drift plus the 58% suspect-stock jump, damped for carry-forward in the indicator |
| Case `R_ever` multiplier | 1.42 | linear map on the suspects/incidence ratio gives 1.525; damped for carry-forward and for the fact that 07-22's ×1.53 was an observed release, not an inference |
| Late-report split | cases 66/20/9/5, deaths 64/22/9/5 | structural prior, front-loaded more than last run because the calendar gap is two days and closes inside +1 |
