# 2026 Bundibugyo (BDBV) outbreak — consolidated all-forecast, forecast_date 2026-11-10 (DRC only)

One shared frame, five reconciled deliverables. Every current-outbreak figure is derived by hand from the
in-repo files listed in §1. Judgements that cannot be traced to a repo file (neighbour corridor ranking,
relative preparedness, generation-lag factors, delay-split shares, bin widths) are flagged as
**structural priors**.

**Headline: the case plateau has broken downward.** Reported confirmed cases have now fallen two weeks
running — w/e 10-25 **508** → w/e 11-01 **472** (published this week) → w/e 11-08 **≈460** (6 of 7 days
observed) — the first back-to-back weekly decline since late September. Deaths have fallen with them,
**285 → 239 → ≈230**, holding the marginal CFR flat near 0.50. Both declines are partly *arithmetic*:
last week's forecast was built on an estimated Sunday 11-01 of 92 cases / 45 deaths, and the realised
values were **65 / 23**. The three-week "inverted Sunday" pattern (factors 1.408, 1.496, 1.398) collapsed
to **0.958** for cases and **0.639** for deaths. The central path is therefore cut from last run's
−0.68%/week to **−1.40%/week**, and the Sunday completion factor is cut from 1.35/1.25 to **1.12/1.00**.

**Prior-round score (2026-11-03 run, anchor 2026-10-31 = 10467 / 5103; +1 horizon 2026-11-08).**
The +1 bridge (11-01 → 11-08, 8 days) is 7/8 observed; completing Sunday 11-08 with this run's factors
(§3.1) gives **525 cases / 253 deaths**.

| metric | prior +1 median | realised (est. bridge to 11-08) | vs median | percentile in the prior band |
|---|---|---|---|---|
| cases | 591 | **525** | **−11.2%** | **≈ 24.3rd** |
| deaths | 304 | **253** | **−16.8%** | **≈ 17.9th** |

Arithmetic: cases z = ln(525/591)/σ_dn(0.170) = −0.118403/0.170 = −0.6965 → Φ ≈ 0.243. Deaths
z = ln(253/304)/σ_dn(0.200) = −0.183631/0.200 = −0.9182 → Φ ≈ 0.179.
**Run record: over, over, UNDER, under, UNDER, (cases on target / deaths badly under), BOTH ON TARGET,
now BOTH UNDER (inside the 10–25% band, so covered but clearly high).** The single identifiable error is
the Sunday factor: adopted 1.35 / 1.25, realised **0.958 / 0.639**, i.e. the Sunday estimate was 41% high
for cases and 96% high for deaths. That alone put ~27 cases and ~22 deaths of the miss into the +1 bridge,
and because the same estimate set last run's "now" level (499 / 261 against realised 472 / 239), it
propagated into every subsequent step of the ladder.

**What changed as a result of that score.**
(i) *The Sunday factor is cut hard and its rule is made explicit.* Three recency-weighting rules on the
    eight-week factor history bracket **1.09–1.20** for cases and **0.87–1.04** for deaths (§3.1);
    the midpoints **1.12 / 1.00** are adopted, against 1.35 / 1.25 last run.
(ii) *The projection base is rebuilt to lean on truncation-free windows.* Last run used
    0.6 × observed + 0.4 × fit-mean and the fits (inflated by the 09-27 trough and the 10-25 death spike)
    pulled it up. This run uses **0.5 × current-week level + 0.25 × fit-mean + 0.25 × the rolling-7 window
    ending at the anchor**, which is agnostic about the Sunday factor. Cases **462**, deaths **231**.
(iii) *The case path steepens* from −0.68%/wk to **−1.40%/wk** average, with the step ratios *decaying*
    (0.983 / 0.985 / 0.987 / 0.989) rather than steepening — the short-run slopes are now the negative
    ones and the long-run slopes the flat ones, the mirror of last run's configuration.
(iv) *No calibration haircut on deaths this run* (last run applied −0.5% for a +1 overshoot); the base
    rebuild in (ii) already removes more than that, and the marginal-CFR assumption is pulled from ~0.517
    to **~0.500**, essentially the eight-week base (0.4944).
(v) *Spillover is cut ×0.90* (last run ×0.98): the four-week post-cutoff case increment fell 10%
    (1902 → 1713) while the neighbour case-free base lengthened another week (19.29 → 20.29).
(vi) *Underreporting medians are held* (cases **0.452**, deaths 0.627 → **0.628**): the favourable
    signals (flat reported CFR, resolved data corruption) are offset by a flat suspect stock against
    falling confirmations, which is weakly consistent with a *uniform* ascertainment slip that the CFR
    cannot detect. The case lower tail is widened slightly instead of narrowed.

**Five data events this week, all traceable in-repo.**
1. **Anchor 2026-11-07 (Saturday), SitRep n°177.** Series last row `DRC,2026-11-07,10920,5323,2940,,,1010,`.
   Three-day lag to the forecast date, same structure as last run, so the **+1 bridge is again 8 days**
   and the late-reporting cohort week is again **6 of 7 days observed**.
2. **No row at all for 2026-11-02.** The series jumps 11-01 → 11-03; the 11-03 cumulative carries both
   days (+136 over two days = 68/day, squarely in line with its neighbours 73, 62, 75). No count is lost,
   because every quantity used here is a difference of cumulatives. This is a one-day *publication* gap,
   not a data gap.
3. **Last week's corrupt death cell is resolved by the upstream re-sync.** `2026-10-30` now carries
   **5058**, and the metadata logs it as a `github_parser_conflicts` entry (github 5058 retained over
   parser 5372). The impossible 5372 is gone from the series' effective record, and w/e 10-31 is complete
   for the first time. Logged as a **favourable** move in §6 Signal 6.
4. **Corroboration improved.** The mirror `latest_date` is **2026-11-06** for cases/deaths/recovered/
   isolation (10878 / 5302 / 2919 / 1016), so only **one** day (11-07) is INSP-only, against two last run.
   A new minor conflict at 11-06 (cases github 10878 vs parser 10879; recovered 2919 vs 2935) is resolved
   to github; the 1-case difference is immaterial to the anchor.
5. **The Sunday inversion broke** (event (i) above), and with it the case plateau: two consecutive weekly
   declines, 3-point and 4-point log-linear case slopes negative for the first time in seven runs.

---

## 1. Sources actually read

| File | Content used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national daily cumulative confirmed cases / confirmed deaths / recovered plus suspected-in-isolation, through **2026-11-07**. Monotone wherever populated. Gaps in the recent window: **no row** for 2026-11-02; blanks for 2026-10-07 / 10-08 (cases/deaths, absorbed by the 10-09 cumulative) and 2026-10-25 (isolation only). The 2026-10-30 deaths cell, blank last run, is **now populated (5058)**. The three suspected-count columns are empty throughout the recent window |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance: INSP SitReps + the GitHub mirror `INRB-UMIE/BDBV2026-Data`. Mirror `latest_date` **2026-11-06** for all four live columns. `insp_fallback` for **2026-11-07**, SitRep **n°177** (`insp.cd/sitrep-n177-mve-bdbv-07-11-2026/`, PDF `…_final_corrige.pdf`). `national_cumulative_suspected_cases` stale at **2026-08-04** (270); `national_suspected_cases_under_investigation` stale at **2026-08-04/05**; `national_cumulative_suspected_deaths` stale at **2026-07-11** (91). `github_parser_conflicts` now include **2026-10-30** (deaths 5058 vs 5372, github retained) and **2026-11-06** (cases 10878 vs 10879; recovered 2919 vs 2935, github retained); the two `insp_parser_preferred_overrides` (08-08, 08-25) are inherited unchanged |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new/cumulative confirmed cases; last non-zero day **2026-06-21** (cumulative 20); zeros every day thereafter to 2026-07-28 |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda MoH dashboard @2026-07-28: cum cases 20, cum deaths 2, recoveries 18, **imported 15, local 5**, contacts_listed 831, contacts_completed_21d 821, alerts 604 / verified 594, travellers screened 5465, persons tested 3525 |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` 2026-07-28, `dashboard_updated_relative` **"Updated 105 days ago"** (98 last run), `case_series_end` 2026-07-28 → the Uganda feed has not refreshed for **fifteen weeks** |
| `data/processed/README_bdbv2026_mobility_data.md` | `cross-border-movements`: 7 DRC health zones with points of entry into Uganda and mean daily passengers — Kamango/Busunga 1308, Mutwanga/Mpondwe 1047, Mahagi/Goli 593, Aru/Vurra 566, Ariwara/Odramacaku 448, Boga/Ntoroko Main 264, Binza/Busanza 131; total **4357/day**; provinces **Ituri (4 PoEs) and Nord Kivu (3)**. Flowminder short-trip origin zones: Bunia, Mongbwalu, Nyankunde, Rwampara (Ituri); Beni, Butembo, Katwa (Nord-Kivu). Snapshot unchanged since `checked_at` 2026-07-27; measured direction **into Uganda only**; IDP coverage ends 2025-12-22 |
| `data/processed/outdated_INSP_reports.csv` | Still **5** logged SitRep supersessions; newest still 2026-10-05. **No new supersession this week** |
| `reasoning/2026-11-03_all-forecast.md`, `forecasts/all/*/2026-11-03.csv` | Prior companion round — used as a prior and scored above and in §§3–7, not copied. Earlier weeks consulted for the run record only |

**Basis for all case/death forecasts: reported CONFIRMED counts**
(`national_cumulative_confirmed_cases` / `national_cumulative_confirmed_deaths`). Suspected counts and
isolation occupancy are used only as ascertainment/capacity signals and are never added to the target.

**Authority ordering and disagreements.** INSP SitReps are primary; the mirror derives from the same
SitReps. Where both are populated (through 11-06) they agree except at the two logged conflicts, both
resolved to the mirror and both immaterial (1 case on 11-06; the impossible 5372 on 10-30). After 11-06
only INSP is available, so **11-07 alone is uncorroborated**. Its implied daily rates (42 cases,
21 deaths) are low but not unprecedented for a Saturday (10-17: 40 / 25; 10-10: 64 / 21). The one clear
disagreement with the series — the metadata's parser value **5372** for 10-30 deaths — is rejected by the
series and by this file. There are no WHO or aggregator series in the repo.

**Interpolations required: ONE.** Sunday **2026-11-08** is not yet in the series and is needed for (a) the
"now" level in §4 and (b) the late-reporting cohort completion in §7. It is estimated by the day-factor
method of §3.1 as **72 cases / 33 deaths**. The absent 2026-11-02 row needs **no** interpolation: the
11-03 cumulative already contains it, and nothing in this file uses a single-day 11-02 value.

**Safety scope.** This forecast uses only population-level surveillance aggregates (counts, rates,
reporting completeness, delays) and published epidemiological summaries. No laboratory, diagnostic,
clinical-management or pathogen-handling material is used, retrieved or restated from any source.

---

## 2. Shared frame (identical in all five CSVs)

- `forecast_date` = **2026-11-10** (pipeline runtime contract); information cutoff **2026-11-10T00:00Z**.
  Date arithmetic: 2026-01-01 = Thursday; 2026 is not a leap year; cumulative days through October = 304.
  doy(11-10) = 314; (314 − 1) mod 7 = 313 − 308 = 5 → Thu + 5 = **Tuesday** ✔.
- **Week-ending day = Sunday.** doy(11-08) = 312; (312 − 1) mod 7 = 311 − 308 = 3 → Thu + 3 = **Sunday** ✔.
  doy(11-07) = 311 → (311 − 1) mod 7 = 2 → **Saturday** ✔.
- **Forecast country = DRC only.** Other countries enter only through spillover (§5).
- `anchor_date` = **2026-11-07** — the latest date on or before the cutoff carrying cumulative confirmed
  cases *and* deaths, and the last row of the series.
  **Anchor: 10920 confirmed cases, 5323 confirmed deaths.** One shared value across all five CSVs.
- Horizons = the first four Sundays strictly after 2026-11-10.

| horizon | horizon_date | days_from_anchor | interval covered | length |
|---|---|---|---|---|
| +1 | 2026-11-15 | **8** | 11-08 → 11-15 | 8 days (bridge) |
| +2 | 2026-11-22 | **15** | 11-16 → 11-22 | 7 days |
| +3 | 2026-11-29 | **22** | 11-23 → 11-29 | 7 days |
| +4 | 2026-12-06 | **29** | 11-30 → 12-06 | 7 days |

  doy: 11-15 = 319, 11-22 = 326, 11-29 = 333, 12-06 = 340; (d − 1) mod 7 = 3 in each case → all Sundays ✔.
  days_from_anchor = 319 − 311 = 8; 326 − 311 = 15; 333 − 311 = 22; 340 − 311 = 29 ✔.
  **The +1 bridge is Sunday 11-08 plus the full week to 11-15.**
- `current_week_ending` (late-reporting cohort) = **2026-11-08**, the latest Sunday on or before the
  forecast date; cohort week Mon 2026-11-02 → Sun 2026-11-08, **6 of 7 days observed** for both metrics
  (the missing 11-02 row does not reduce this: `cum(11-07) − cum(11-01)` spans all six days).
  Its horizons +1…+4 end 11-15, 11-22, 11-29, 12-06 = `horizon_date` at the same +k ✔.
- **Neighbour set (spillover), DRC's nine land-border neighbours:** Angola, Burundi, Central African
  Republic, Republic of the Congo, Rwanda, South Sudan, Tanzania, **Uganda**, Zambia, plus the
  `ANY_NEIGHBOUR` aggregate. Countries with only isolated imported or medevac cases and no DRC land
  border are **not** neighbours.
- **Intervention effects in-window.** Nothing in the repo records a BDBV vaccine or therapeutic being
  deployed, nor any efficacy estimate, so **no pharmaceutical effect is built into any median**. The
  decline from the mid-August peak, the seven-week plateau and the two-week downturn now in progress are
  attributed to non-pharmaceutical response (case finding, isolation, safe burial) and depletion of
  chains; the repo gives no quantitative measure of response intensity, so the size of any effect is
  inferred only from the observed trajectories — stated as a limitation. There is no in-repo evidence
  either way about a new intervention starting inside the forecast window; the possibility that one
  materially bends the curve further is carried in the **lower tail** (§3.3), not the median.

---

## 3. Deliverable 1 — Numbers

### 3.1 The series, reconstructed two ways

**(a) Sunday-to-Sunday weekly differences of the confirmed cumulatives** (all published except the last):

| week ending | cum cases | weekly new cases | cum deaths | weekly new deaths | deaths/cases |
|---|---|---|---|---|---|
| 2026-08-16 | 5021 | **640 ← peak** | 2378 | **367 ← peak** | 0.573 |
| 2026-08-23 | 5584 | 563 | 2680 | 302 | 0.536 |
| 2026-08-30 | 6100 | 516 | 2950 | 270 | 0.523 |
| 2026-09-06 | 6686 | 586 | 3226 | 276 | 0.471 |
| 2026-09-13 | 7258 | 572 | 3510 | 284 | 0.497 |
| 2026-09-20 | 7733 | 475 | 3732 | 222 | 0.467 |
| 2026-09-27 | 8116 | 383 | 3924 | 192 | 0.501 |
| 2026-10-04 | 8603 | 487 | 4148 | 224 | 0.460 |
| 2026-10-11 | 9066 | 463 | 4381 | 233 | 0.503 |
| 2026-10-18 | 9552 | 486 | 4602 | 221 | 0.455 |
| 2026-10-25 | 10060 | 508 | 4887 | 285 | 0.561 |
| 2026-11-01 | 10532 | **472** | 5126 | **239** | 0.506 |
| 2026-11-08 | *(10992 est.)* | **460 est.** | *(5356 est.)* | **230 est.** | 0.500 |

The w/e 11-01 row is now published: **472 / 239** against last run's estimate of 499 / 261 (−5.4% /
−8.4%). The error is entirely in the Sunday: realised 11-01 = 10532 − 10467 = **65 cases** and
5126 − 5103 = **23 deaths**, against the adopted 92 / 45.

**Sunday completion (the one estimate in this run).** Sunday / same-week-Mon–Sat-mean factors
(Sunday = cum(Sun) − cum(Sat); Mon–Sat mean = [cum(Sat) − cum(prev Sun)]/6):

| week ending | 09-13 | 09-20 | 09-27 | 10-04 | 10-11 | 10-18 | 10-25 | 11-01 | last-4 mean | all-8 mean |
|---|---|---|---|---|---|---|---|---|---|---|
| cases | 0.677 | 0.884 | 0.880 | 0.827 | 1.408 | 1.496 | 1.398 | **0.958** | **1.315** | **1.066** |
| deaths | 0.843 | 1.048 | 0.817 | 1.074 | 1.436 | 1.367 | 1.155 | **0.639** | **1.149** | **1.047** |

(e.g. cases 11-01: Sunday = 10532 − 10467 = 65; Mon–Sat = 10467 − 10060 = 407, mean 67.83; 65/67.83 =
0.958. Deaths 11-01: 23 / (216/6 = 36.00) = 0.639.)

Three defensible weighting rules, all stated so the choice is traceable:

| rule | cases | deaths |
|---|---|---|
| A: 0.5 × last + 0.3 × last-4 mean + 0.2 × all-8 mean | 0.479 + 0.395 + 0.213 = **1.087** | 0.320 + 0.345 + 0.209 = **0.874** |
| B: recency weights 0.40/0.25/0.20/0.15 on the last four, then 25% shrink to the all-8 mean | 0.75 × 1.2431 + 0.25 × 1.066 = **1.199** | 0.75 × 1.0332 + 0.25 × 1.047 = **1.037** |
| C: 0.4 × last + 0.25 × last-3 mean + 0.35 × all-8 mean | 0.383 + 0.321 + 0.373 = **1.077** | 0.256 + 0.264 + 0.366 = **0.886** |

**Adopted: cases 1.12, deaths 1.00** — the midpoints of the 1.09–1.20 and 0.87–1.04 brackets. The
structural prior is that a three-week streak of elevated Sundays which breaks once is evidence of a
*volatile* factor, not of a new low regime, so the adopted value sits above rules A and C for cases and
at the top of the bracket for deaths — but far below last run's 1.35 / 1.25, which weighted the streak.
Mon–Sat 11-02…11-07: cases **388** (mean 64.67), deaths **197** (mean 32.83).
→ Sunday 11-08 = 64.67 × 1.12 = 72.4 → **72 cases**; 32.83 × 1.00 = 32.8 → **33 deaths**.
w/e 11-08 = 388 + 72 = **460 cases**; 197 + 33 = **230 deaths**.

**(b) Truncation-free blocks, which need no Sunday estimate.**
- *Rolling 7-day case windows* (cum(d) − cum(d−7)), 10-31 → 11-07: 503, 472, —, 475, 467, 452, 464, 453.
  Mean of the five ending 11-03…11-07 = 2311/5 = **462.2**. The anchor window is **453**.
- *Rolling 7-day death windows*, 10-31 → 11-07: 262, 239, —, 238, 238, 241, 244, **220**. Mean of the
  last five = 1181/5 = **236.2**; anchor window **220**.
- *Mon–Sat 6-day blocks, cases:* 428, 375, 389, 412, 407, **388**; deaths: 190, 188, 180, 239, 216,
  **197**. Latest step −4.7% (cases) and −8.8% (deaths).
- The two reconstructions agree: the Sunday-based w/e 11-08 level (460 / 230) sits inside the rolling-7
  range (452–475 / 220–244), so the Sunday judgement is not load-bearing for the level this week —
  unlike last week, when 1.35 pushed "now" above every rolling window.

**Log-linear fits on the Sunday weekly series** (last point = the estimated 460 / 230), %/week:

| points | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|
| cases | **−4.84** | **−2.36** | −0.42 | −0.52 | +2.09 | +1.19 | −0.54 |
| deaths | **−10.17** | −0.56 | +0.53 | +1.33 | +3.17 | +2.42 | +0.26 |

(The 7- and 8-point fits are inflated by the 383 case trough and the 192 death trough at w/e 09-27; the
3-point death fit is deflated by the 285 spike at w/e 10-25. Both are discounted below.)

**Rt proxy** (R ≈ exp(2 × weekly log-growth), ~2-week EVD generation interval):
cases 0.906 / 0.953 / 0.992 / 0.990 / 1.042 / 1.024 / 0.989 → **adopted 0.91–1.04, central ≈ 0.98**;
deaths 0.807 / 0.989 / 1.011 / 1.027 / 1.064 / 1.049 / 1.005 → **adopted 0.81–1.06, central ≈ 1.00**.
Implied halving time on the 6-point case fit (−0.52%/wk) is ~132 weeks (indistinguishable from flat); on
the 4-point fit (−2.36%/wk) ~29 weeks; on the 3-point fit (−4.84%/wk) ~14 weeks. The spread between those
is the single largest source of uncertainty in this deliverable.

**Counterweights that shape the bands.**
(a) *Is the two-week decline real or Sunday arithmetic?* Partly arithmetic. On Mon–Sat blocks alone
    (which contain no Sunday) cases run 412 → 407 → **388**, −5.8% over two weeks; on Sunday-to-Sunday
    weeks they run 508 → 472 → 460, −9.4%. So roughly 40% of the apparent fall is the Sunday reverting
    from inflated to normal. The genuine signal is a **−3%/wk** two-week fall, not −4.8%/wk; this is why
    the adopted path (−1.40%/wk) sits well above the 3-point fit.
(b) *Active-case pool* (cases − deaths − recovered): 2453 (10-24), 2540 (10-31), **2657** (11-07).
    Still growing, and faster (+117 over 7 days vs +87). Recovered rose 106 over the six days to 11-07 =
    **17.7/day** (was 22.0); deaths 32.8/day (was 37.4) → the death share of resolved outcomes rose
    0.630 → **0.650**. A still-growing pool is the main argument against a steep decline and keeps the
    right tail the wider one.
(c) *Suspect pool flat while confirmations fall.* `national_suspected_cases_in_isolation` over the six
    readings 11-01…11-07 (961, 1056, 1026, 1020, 1016, 1010) means **1014.8**, against 1011.7 the week
    before (+0.3%) — but with a clear downward drift inside the week (1056 → 1010). Suspects per unit of
    weekly confirmed incidence rose 2.03 → **2.21**; days' worth at ~65.7 confirmations/day rose 14.2 →
    **15.4**. Ambiguous: either throughput is deteriorating (adverse) or true incidence is falling while
    suspect intake lags (benign, and mechanically guaranteed to raise the ratio). Priced in §6 and §7.
(d) *Investigation queue* last read 2026-08-04/05 — **~95 days stale**; unusable as a trend.
(e) *Publication reliability improved* (events 3–4): the 10-30 corruption is resolved and only one day is
    uncorroborated, which is the basis for the small narrowing of the death σ ladder in §3.3.

**Read adopted:** reported confirmed cases peaked in the week to 2026-08-16 (640), fell to a 383 trough at
w/e 09-27, held a seven-week plateau at ~463–508/week, and have now fallen two weeks running to ~460
(Rt ≈ 0.98). Reported confirmed deaths peaked at 367 in the same week, fell to 192, spiked to 285 at
w/e 10-25 and have reverted to ~230 (Rt ≈ 1.00), with the marginal CFR flat near 0.50. No pharmaceutical
effect invoked.

### 3.2 Central paths

**Cases.** Trend-fitted values at w/e 11-08 (fit intercept + slope × last x): 4-point **464.3**, 5-point
**473.5**, 6-point **472.8**, 7-point **493.7**, 8-point **485.1**, 9-point **465.8**; mean =
2855.2/6 = **475.9**.
Base = 0.5 × 460 (current-week level) + 0.25 × 475.9 (fit-mean) + 0.25 × 453 (rolling-7 at the anchor)
= 230 + 118.98 + 113.25 = 462.2 → **base 462**. The three inputs bracket the base by ±3%.
Weekly ratios **0.983, 0.985, 0.987, 0.989** — a decaying decline: the near steps follow the short-run
read (3/4-point fits, −2.4 to −4.8%, haircut by counterweight (a) to ~−3%) and the far steps revert
toward the 5/6/9-point read (−0.4 to −0.5%), because a two-week turn is not yet enough evidence to
project a sustained steepening. Net 0.983 × 0.985 × 0.987 × 0.989 = **0.945156**; ln/4 = −0.056395/4 =
−0.014099 → **−1.40%/week average**.

| week ending | weekly case level | derivation |
|---|---|---|
| 2026-11-08 | 460 (est.) | 388 observed + 72 estimated Sunday; projection base 462 |
| 2026-11-15 | **454** | 462 × 0.983 = 454.1 |
| 2026-11-22 | **447** | 454 × 0.985 = 447.2 |
| 2026-11-29 | **441** | 447 × 0.987 = 441.2 |
| 2026-12-06 | **436** | 441 × 0.989 = 436.1 |

- **+1 `new` (8 days, 11-08 → 11-15) = 72 + 454 = 526.** +2 **447**; +3 **441**; +4 **436**.
- Cumulative: 10920 + 526 = **11446**; +447 = **11893**; +441 = **12334**; +436 = **12770**.
  Σ new = 526 + 447 + 441 + 436 = **1850** = 12770 − 10920 ✔.
- Daily sanity: 1850 / 29 days = **63.8/day** against the current 462/7 = 66.0/day — −3.3%, consistent
  with a −1.40%/wk path over a ~2-week midpoint ✔.

**Deaths — two routes, weighting unchanged (0.40 A / 0.60 B).**
*Route A (marginal CFR on the case path).* Observed same-interval CFR 0.460, 0.503, 0.455, 0.561,
**0.506**, 0.500 (est.); four-week robust 975/1926 = **0.5062**; eight-week 1846/3734 = **0.4944**;
latest Mon–Sat block 197/388 = **0.5077**. Adopted CFR path **0.505, 0.503, 0.501, 0.499** — a slow glide
from just above the eight-week base toward it, reflecting (b) above.
→ 0.505 × 454 = **229.3**; 0.503 × 447 = **224.8**; 0.501 × 441 = **220.9**; 0.499 × 436 = **217.6**.
*Route B (direct death trend).* Fitted values at w/e 11-08: 4-point **240.5**, 5-point **243.2**, 6-point
**245.8**, 7-point **253.2**, 8-point **249.6**, 9-point **237.4**; mean = 1469.7/6 = **245.0**.
Base = 0.5 × 230 + 0.25 × 245.0 + 0.25 × 220 (rolling-7 at the anchor) = 115 + 61.25 + 55 = 231.25 →
**base 231**; same weekly ratios → **227.1, 223.7, 220.8, 218.4**.
*Adopted = 0.40 A + 0.60 B* (no calibration haircut this run; the base rebuild already removes more than
last run's −0.5%):
+1 91.72 + 136.26 = 227.98 → **228**; +2 89.92 + 134.22 = 224.14 → **224**;
+3 88.36 + 132.48 = 220.84 → **221**; +4 87.04 + 131.04 = 218.08 → **218**.

- **+1 `new` (8 days) = 33 + 228 = 261.** +2 **224**; +3 **221**; +4 **218**.
- Cumulative: 5323 + 261 = **5584**; +224 = **5808**; +221 = **6029**; +218 = **6247**.
  Σ new = **924** = 6247 − 5323 ✔.

**CFR coherence (all data-estimated).**
- Reported cumulative confirmed CFR at anchor **5323/10920 = 48.75%** — flat on 48.75% (10-31), against
  +0.16 pp the week before and +0.41 pp before that. The drift has stopped.
- Forecast cumulative CFR path: 5584/11446 = **48.79%** → 5808/11893 = **48.84%** → 6029/12334 =
  **48.88%** → 6247/12770 = **48.92%**; drift **+0.04 pp/week**, matching the observed stop.
- Forecast marginal CFR on the cumulative increments: 261/526 = **0.4962**; 485/973 = **0.4985**;
  706/1414 = **0.4993**; 924/1850 = **0.4995** — inside the observed same-interval range **0.455–0.561**,
  within 0.5 pp of the eight-week base (0.4944), 0.7 pp below the four-week base (0.5062), and far below
  the outcome-split ceiling 5323/8263 = **64.42%**. This is the most consequential judgement in the file:
  holding the four-week 0.5062 instead would put +4 weekly deaths at ~221 (≈ the hi10 of the adopted
  ladder); holding the 10-25 spike ratio 0.561 would put it at ~245 (≈ the hi50).
  **Last run this judgement sat at ~0.517; the move to ~0.500 follows the observed reversion.**

### 3.3 Intervals — construction and how width changes across horizons

Both `new` and `cumulative` are read off **one joint predictive distribution** on the cumulative-increment
path: quantile = median × exp(σ·z) with **σ_up > σ_dn** (mild right skew), because (i) the counting
process is bounded below by zero, (ii) ~1015 suspects stand in isolation with the 07-22 event a
demonstrated release mechanism, and (iii) the active-case pool is still growing.
z: 5th −1.645, 10th −1.282, 15th −1.036, 20th −0.842, 25th −0.674, 30th −0.524, 35th −0.385, 40th −0.253,
45th −0.126, 50th 0, mirrored above.

Empirical calibration: sd of the last eight weekly log ratios is **0.1396** (cases; mean −0.0046) and
**0.1561** (deaths; mean +0.0051); both a little tighter than last run (0.1430 / 0.1615) because the
10-25 death spike is now balanced by its reversion.

| target | +1 σ_dn/σ_up | +2 | +3 | +4 |
|---|---|---|---|---|
| cases, cumulative increment | 0.1700 / 0.1900 | 0.2050 / 0.2250 | 0.2350 / 0.2600 | 0.2600 / 0.2900 |
| cases, weekly `new` | (= +1 increment) | 0.2200 / 0.2400 | 0.2550 / 0.2800 | 0.2850 / 0.3150 |
| deaths, cumulative increment | 0.1950 / 0.2200 | 0.2350 / 0.2600 | 0.2700 / 0.3000 | 0.3000 / 0.3350 |
| deaths, weekly `new` | (= +1 increment) | 0.2550 / 0.2800 | 0.2950 / 0.3250 | 0.3300 / 0.3650 |

(Cases held unchanged — the Sunday-factor miss argues against narrowing even though the empirical sd
fell. Deaths narrowed by 0.005 at every cell on the resolved data corruption and the tighter sd.)

Worked example (cases +1, median 526): lo90 = 526 × exp(−1.645 × 0.170) = 526 × exp(−0.279650) =
526 × 0.756050 = 397.7 → **398**; hi90 = 526 × exp(1.645 × 0.190) = 526 × 1.366905 = 719.0 → **719**;
lo50 = 526 × exp(−0.674 × 0.170) = 526 × 0.891741 = 469.1 → **469**;
hi50 = 526 × exp(0.674 × 0.190) = 526 × 1.136621 = 597.9 → **598**.
Cumulative = 10920 + each, so **+1 cumulative = anchor + +1 new at every quantile** by construction ✔
(10920 + 398 = 11318 … 10920 + 719 = 11639).
Worked example (deaths +3 cumulative increment, median 706): lo90 = 706 × exp(−1.645 × 0.270) =
706 × 0.641369 = 452.8 → **453** → cumulative 5323 + 453 = **5776**; hi90 = 706 × exp(1.645 × 0.300) =
706 × 1.637983 = 1156.4 → **1156** → **6479**.

**Why the widths move the way they do.**
1. *Cumulative increments widen with horizon* (case 90% band −24.3/+36.7% at +1 → −34.8/+61.1% at +4):
   trend uncertainty compounds, and the week-to-week case ratios realised over the last eight weeks span
   0.81–1.27.
2. *Weekly `new` is relatively wider than the cumulative increment at the same horizon* (+4 new 90%:
   −37.4/+67.9% vs +4 increment −34.8/+61.1%): a single week is noisier than a four-week aggregate in
   which oscillation partly averages out. Successive four-week case sums (1930, 1956, 1926) differ by
   ≤1.6% while single weeks have moved ±27%.
3. *Deaths are wider than cases at the same horizon and type* (σ + 0.025–0.040): roughly half the counts
   (more Poisson noise), a lumpier retrospective-confirmation arrival process, and a demonstrated 29%
   single-week excursion in the sample.
4. *The +1 band is as wide as last run's* despite better corroboration, because the +1 window is again an
   **8-day bridge containing one estimated day** and because that estimate was the proven failure mode of
   the last round.

Daily-terms sanity: +4 case cumulative-increment lo90 1206 over 29 days = **41.6/day** (−37% on the
current 66.0/day, i.e. a sustained ≈−11%/week slide — the space left for an intervention or chain
depletion that the repo does not record) and hi90 2981 = **102.8/day** (+56%, the plateau resuming or a
backlog release landing). +4 weekly-new hi90 **732** is 14% above the all-time weekly peak of 640 — ~5%
mass on a frank resurgence past August, appropriate with Rt ≈ 0.98 and a growing active pool.

**Monotonicity checks (all ✔).** Case cumulative increments at every quantile: lo90 398/694/961/1206;
lo50 469/847/1207/1553; median 526/973/1414/1850; hi50 598/1132/1685/2249; hi90 719/1409/2169/2981.
Deaths: lo90 189/330/453/564; lo50 229/414/589/755; median 261/485/706/924; hi50 303/578/864/1158;
hi90 375/744/1156/1603. Cumulative levels therefore exceed the anchor (10920 / 5323) and are
non-decreasing across horizons at every one of the 19 quantile levels ✔ (verified column by column). All
values are non-negative integers ✔.

---

## 4. Deliverable 2 — Turning points

Classification is by the **net** change in the reported weekly incidence level at the end of +k versus
now (endpoint, not the extreme touched; up-then-down → plateau). Regimes are defined on the new-case and
new-death curves, never on the cumulative series, and each metric is read from its own series.

### 4.1 Current dynamics (both metrics)

| | cases | deaths |
|---|---|---|
| weekly level now (w/e 11-08) | **460** (6/7 observed + 72 est.) | **230** (6/7 + 33 est.) |
| last complete published week (11-01) | 472 | 239 |
| Mon–Sat 6-day block, last step | 407 → **388** (−4.7%) | 216 → **197** (−8.8%) |
| rolling-7 window, 11-01 → 11-07 | 472 → **453** (−4.0%) | 239 → **220** (−7.9%) |
| Mon–Sat 3/4/5/6-block log slopes | −2.9% / −1.6% / −1.7% / −0.9% per wk | −5.0% / +1.5% / +1.1% / +0.4% |
| Sunday-weekly 3/4/5/6/7/8/9-pt slopes | **−4.8 / −2.4** / −0.4 / −0.5 / +2.1 / +1.2 / −0.5% | **−10.2** / −0.6 / +0.5 / +1.3 / +3.2 / +2.4 / +0.3% |
| peak-to-now (12 wk) | 460/640 → −2.74%/wk | 230/367 → −3.86%/wk |
| trough-to-now (6 wk, from w/e 09-27) | 460/383 → **+3.1%/wk** | 230/192 → **+3.1%/wk** |
| Rt proxy = exp(2·slope) | **0.91 – 1.04**, central **0.98** | **0.81 – 1.06**, central **1.00** |
| latest-direction override | **falling (−4.0%/wk on rolling-7)** | **falling (−7.9%/wk)** |
| reporting artefact in the block? | yes — ~40% of the two-week fall is the Sunday factor reverting (§3.1 a) | yes, same mechanism, larger (Sunday factor 1.155 → 0.639) |

`continued_trend` means **"the established medium-run regime persists"** — the shallow post-peak decline
that has governed each reported series since 2026-08-16 (cases −2.74%/wk, deaths −3.86%/wk over 12
weeks), i.e. a net change per week between the `peak_decline` boundary and −0.7%/week. This convention is
held unchanged from the last seven runs so the files stay comparable. **Unlike the last three runs, the
case median path now sits squarely inside `continued_trend` at every horizon** (net ratios 0.983,
0.968, 0.956, 0.945 against CT/PL boundaries 0.993, 0.986, 0.979, 0.972): the shallow post-peak decline
has resumed after a seven-week pause, which is exactly what the CT bin was built to describe. Death net
ratios are identical by construction (the same step ratios), so deaths are inside CT at every horizon
too.

### 4.2 Bins, and the probabilities read off the Numbers distribution

Bins on the net change in the weekly level at +k versus now. **"Now" = the §3.2 projection base
(cases 462, deaths 231)**, not the raw estimate, so that the bins and the Numbers medians share one
origin.

- **`peak_decline` boundary = (steepest sustained three-week fall in this outbreak)^k.**
  Cases: w/e 09-06 (586) → 09-27 (383) = 0.653584; ln/3 = −0.141846 → **0.868**.
  Deaths: 276 → 192 = 0.695652; ln/3 = −0.120968 → **0.886**. Both unchanged — the steepest new
  three-week candidates are cases 10-18 → 11-08 (486 → 460, ratio 0.982/wk) and deaths 10-18 → 11-08
  (221 → 230, rising), neither steeper.
- **`continued_trend` / `plateau` boundary = 0.993^k** (held): a net decline shallower than
  **0.7%/week** counts as the decline having stopped.
- **`plateau` / `reacceleration` boundary = 1 + c_k, c_k = 0.05 / 0.09 / 0.12 / 0.15** (structural prior,
  unchanged): a clear net upward move, widening with horizon.

| horizon | cases: PD < | CT | PL | RA > | deaths: PD < | CT | PL | RA > |
|---|---|---|---|---|---|---|---|---|
| +1 | 401.0 | 401.0–458.8 | 458.8–485.1 | 485.1 | 204.7 | 204.7–229.4 | 229.4–242.6 | 242.6 |
| +2 | 348.1 | 348.1–455.6 | 455.6–503.6 | 503.6 | 181.3 | 181.3–227.8 | 227.8–251.8 | 251.8 |
| +3 | 302.1 | 302.1–452.4 | 452.4–517.4 | 517.4 | 160.7 | 160.7–226.2 | 226.2–258.7 | 258.7 |
| +4 | 262.3 | 262.3–449.2 | 449.2–531.3 | 531.3 | 142.3 | 142.3–224.6 | 224.6–265.7 | 265.7 |

(462 × 0.868 / 0.753424 / 0.653972 / 0.567647 = 401.0 / 348.1 / 302.1 / 262.3;
462 × 0.993^k = 458.8 / 455.6 / 452.4 / 449.2; 462 × 1.05/1.09/1.12/1.15 = 485.1/503.6/517.4/531.3.
231 × 0.886 / 0.784996 / 0.695506 / 0.616218 = 204.7 / 181.3 / 160.7 / 142.3;
231 × 0.993^k = 229.4 / 227.8 / 226.2 / 224.6; 231 × 1.05/1.09/1.12/1.15 = 242.6/251.8/258.7/265.7.)

**The probabilities are the Numbers predictive mass in each bin — not free-hand**, read by linear
interpolation along the whole 19-point ladder, never from the median alone.
At +2/+3/+4 the Numbers weekly-`new` ladder **is** the weekly level. At **+1 the Numbers ladder is an
8-day bridge**, so it is scaled to the weekly level by the median share of the forecast week in the
bridge: cases 454/526 = **0.863118**, deaths 228/261 = **0.873563**. (Scaling, rather than subtracting a
fixed Sunday, preserves relative spread; it slightly overstates the weekly level's dispersion because the
Sunday is partly pinned by the week-to-date — stated as the approximation it is.)

*Worked example — cases +1.* Scaled ladder (5th…95th): 343.5, 365.1, 380.6, 393.6, 404.8, 415.2, 425.5,
435.0, 444.5, **454.0**, 465.2, 476.4, 488.5, 501.5, 516.1, 532.5, 552.4, 579.1, 620.6.
P(level < 401.0) = 20 + 5 × (401.0 − 393.6)/(404.8 − 393.6) = 20 + 3.30 = **23.30%** → `peak_decline`.
P(< 458.8) = 50 + 5 × 4.77/11.2 = **52.13%** → `continued_trend` = 52.13 − 23.30 = **28.83%**.
P(< 485.1) = 60 + 5 × 8.7/12.1 = **63.60%** → `plateau` = **11.47%**; `reacceleration` = **36.40%**.
Sum 100.00 ✔.

*Worked example — deaths +1.* Scaled ladder: 165.1, 177.3, 186.1, 193.1, 200.0, 206.2, 211.4, 216.6,
222.8, **228.0**, 234.1, 241.1, 248.1, 255.9, 264.7, 274.3, 286.5, 302.2, 327.6.
P(< 204.7) = 25 + 5 × 4.7/6.2 = **28.79%**; P(< 229.4) = 50 + 5 × 1.4/6.1 = **51.15%**;
P(< 242.6) = 60 + 5 × 1.5/7.0 = **61.07%** → PD 0.2879, CT 0.2236, PL 0.0992, RA 0.3893.

*Worked example — cases +4.* Ladder 273, 303, 325, 343, 360, 376, 391, 406, 421, **436**, 454, 472, 492,
514, 539, 568, 604, 653, 732. P(< 262.3) = 5 − 5 × (273 − 262.3)/30 = **3.22%** (extrapolated below the
5th percentile on the lo90–lo80 gap); P(< 449.2) = 50 + 5 × 13.2/18 = **53.67%**;
P(< 531.3) = 70 + 5 × 17.3/25 = **73.46%** → PD 0.0322, CT 0.5045, PL 0.1979, RA 0.2654.

**DRC cases**

| horizon | raw (PD, CT, PL, RA) | continued_trend | reacceleration | plateau | peak_decline | any_substantial_change |
|---|---|---|---|---|---|---|
| +1 | 0.2330, 0.2883, 0.1147, 0.3640 | 0.29 | 0.36 | 0.12 | 0.23 | 0.71 |
| +2 | 0.1292, 0.4015, 0.1593, 0.3100 | 0.40 | 0.31 | 0.16 | 0.13 | 0.60 |
| +3 | 0.0716, 0.4640, 0.1789, 0.2855 | 0.46 | 0.29 | 0.18 | 0.07 | 0.54 |
| +4 | 0.0322, 0.5045, 0.1979, 0.2654 | 0.50 | 0.27 | 0.20 | 0.03 | 0.50 |

(Cut points: +2 P(<348.1) = 12.92%, P(<455.6) = 53.07%, P(<503.6) = 69.00%;
+3 P(<302.1) = 7.16%, P(<452.4) = 53.56%, P(<517.4) = 71.45%.)

**DRC deaths**

| horizon | raw (PD, CT, PL, RA) | continued_trend | reacceleration | plateau | peak_decline | any_substantial_change |
|---|---|---|---|---|---|---|
| +1 | 0.2879, 0.2236, 0.0992, 0.3893 | 0.22 | 0.39 | 0.10 | 0.29 | 0.78 |
| +2 | 0.2019, 0.3219, 0.1402, 0.3360 | 0.32 | 0.34 | 0.14 | 0.20 | 0.68 |
| +3 | 0.1404, 0.3885, 0.1574, 0.3137 | 0.39 | 0.31 | 0.16 | 0.14 | 0.61 |
| +4 | 0.0978, 0.4352, 0.1727, 0.2943 | 0.44 | 0.29 | 0.17 | 0.10 | 0.56 |

(Cut points: +2 P(<181.3) = 20.19%, P(<227.8) = 52.38%, P(<251.8) = 66.40%;
+3 P(<160.7) = 14.04%, P(<226.2) = 52.89%, P(<258.7) = 68.63%;
+4 P(<142.3) = 9.78%, P(<224.6) = 53.30%, P(<265.7) = 70.57%.)

Every row sums to 1.00; `continued_trend + any_substantial_change = 1` and
`any = plateau + peak_decline + reacceleration` at every horizon ✔. Rounding is by **largest remainder**
on the ×100 values; all adjustments are 0.01. Cases: +1 floors 23/28/11/36 = 98, top two CT (.83) and
PL (.47) → 23/29/12/36; +2 floors 12/40/15/31 = 98, top two PL (.93) and PD (.92) → 13/40/16/31; +3
floors 7/46/17/28 = 98, top two PL (.89) and RA (.55) → 7/46/18/29; +4 floors 3/50/19/26 = 98, top two
PL (.79) and RA (.54) → 3/50/20/27. Deaths: +1 floors 28/22/9/38 = 97, top three RA (.93), PL (.92),
PD (.79) → 29/22/10/39; +2 floors 20/32/14/33 = 99, top RA (.60) → 20/32/14/34; +3 floors 14/38/15/31 =
98, top two CT (.85) and PL (.74) → 14/39/16/31; +4 floors 9/43/17/29 = 98, top two PD (.78) and
CT (.52) → 10/44/17/29.

**Reading the pattern.**
- `continued_trend` **rises** with horizon for both metrics (cases 0.29 → 0.50, deaths 0.22 → 0.44) and
  `peak_decline` falls. This is arithmetic, not a change of view: at +1 the CT bin spans only 401.0–458.8
  (net −13% to −0.7%), a window a single week's ±15% oscillation overshoots easily; at +4 it spans
  262.3–449.2 and covers half the mass. Point-in-time probabilities need not be monotone ✔.
- **The biggest change from last run is that case `continued_trend` overtakes `reacceleration`** (0.29 vs
  0.36 at +1, but 0.40 vs 0.31 at +2 and 0.50 vs 0.27 at +4; last run RA led at +1, +2 and +3). The cause
  is mechanical and traceable: last run "now" (499) sat *on* the +1 median so the RA boundary was only
  5.0% above it; this run the median path declines 1.7% in the first step, so the RA boundary sits 6.8%
  above the +1 median and further above at later horizons.
- **Death `peak_decline` at +1 rises slightly, 0.28 → 0.29**, because "now" (231) sits 1.3% above the +1
  median (228) and the PD boundary (204.7) is only 10.2% below it, while the death ladder is the wider
  of the two.
- `peak_decline` for **cases** stays small far out (0.07 at +3, 0.03 at +4). A ≥13%/week fall *sustained
  for four weeks* remains remote on a series whose steepest realised three-week fall is the 09-06→09-27
  episode. If a new intervention were deployed inside the window (nothing in the repo records one), this
  bin would be the one that is too small — stated as the main model risk in this deliverable.
- **Reporting artefacts can move these regimes** — they are defined on the *reported* series, and this
  week is the clearest demonstration in the run series: the Sunday factor alone moved "now" from 499
  (last run's convention) to 462, shifting every case bin boundary down ~7%. Had 1.35 been retained,
  "now" would be ~485 and the +1 PD/CT/PL/RA split would be roughly 0.31/0.28/0.11/0.30 instead of
  0.23/0.29/0.12/0.36. A partial release from the ~1015 standing suspect pool would likewise push mass
  from PD into PL/RA at every horizon.
- **Death `any` ≥ case `any` at every horizon** (0.78/0.68/0.61/0.56 vs 0.71/0.60/0.54/0.50), because the
  death bands are wider and the death PD boundary is shallower (0.886 vs 0.868).

---

## 5. Deliverable 3 — Spillover

**Evidence used.**
1. *Realised precedent (in-repo).* 15 of Uganda's 20 cases are `imported_cases` and 5 are `local_cases` —
   cross-border spread from DRC has already happened and produced onward generations (5/15 = 0.33).
2. *Base rate (in-repo).* Across 25.29 weeks (2026-05-14 → 2026-11-07 = 177 days) in which DRC reached
   10920 confirmed cases, **exactly one** neighbour recorded a case (Uganda), all importations in the
   first ~6 weeks; Uganda's last case was 2026-06-21, i.e. **139 days** before the anchor and **142 days
   (20.29 weeks)** before the cutoff. **Eight of nine neighbours have recorded no case in ~25 weeks.**
3. *Force of infection (in-repo).* The four-week post-cutoff forecast increment is **1713** against last
   run's 1902 (ratio **0.9006**); the neighbour case-free base lengthened from 19.29 to 20.29 weeks
   (ratio **0.9507**). Product **0.8562**, rounded up to **×0.90** because the active-case pool grew
   another +117 this week (§3.1 b) — more infectious person-days in country than the incidence decline
   alone implies — and because §4 still puts ~0.27–0.31 on case reacceleration. Per-neighbour +4
   importation probabilities are therefore **cut 10%**, the largest cut in this run series.
4. *Corridor geography (partly evidenced in-repo).* `README_bdbv2026_mobility_data.md` records seven
   DRC→Uganda points of entry with **4357 mean daily passengers**, every one in **Ituri** (Ariwara, Aru,
   Mahagi, Boga) or **Nord Kivu** (Kamango, Mutwanga, Binza) — the same two provinces that supply the
   Flowminder short-trip origin zones. Direct in-repo evidence that the epicentre sits on the **Uganda**
   corridor, with Ituri also reaching toward South Sudan/CAR and Nord-Kivu toward Rwanda and Burundi.
5. *Demonstrated interruption (in-repo).* 5465 travellers screened, 594/604 alerts verified (98.3%),
   821/831 contacts completing 21-day follow-up (98.8%), 3525 persons tested.

**Drivers that could not be assessed.** The repo contains **no sub-national DRC case data**, so distance
from active transmission to each specific border is inferred only from the mobility layers, not measured.
There is **no neighbour-side surveillance data** for any of the nine, so the detection-capacity ranking
and the `f_max` onward-transmission priors are **structural priors**. The mobility mirror is frozen at
2026-07-27 and measures only the DRC→Uganda direction; the IDP layer ends 2025-12-22. Uganda's own feed
is **105 days stale**, so a Uganda event since late July would be invisible here — the single largest
unquantifiable risk in this deliverable, now three weeks larger again.

**Construction.** The event window starts at the cutoff (2026-11-10T00:00Z), spanning **5 / 12 / 19 / 26
days** to +1/+2/+3/+4. A +4 cumulative importation probability is set per neighbour, then scaled back to
+1…+3 in proportion to the cumulative forecast DRC incidence **inside** the event window. From §3.2 the
anchor→horizon case increments are 526 / 973 / 1414 / 1850, of which the two pre-cutoff days (Sun 11-08 ≈
72 and Mon 11-09 ≈ 454/7 ≈ 65, total **137**) are removed: **389 / 836 / 1277 / 1713**, giving fractions
389/1713 = **0.227087**, 836/1713 = **0.488033**, 1277/1713 = **0.745476**, **1.000000**. This makes the
spillover CSV a mechanical function of the Numbers CSV.

**Uganda is set from its own record, then cross-checked against that scaling.** Nine distinct case-arrival
days occurred in outbreak weeks 1–6, then **zero in the following 20.29 weeks**; a Jeffreys-style weekly
point estimate is 0.5/20.29 = **0.025/week**. Last run's adopted hazard 0.050/week × 0.90 = **0.045/week
adopted**. Cumulative hazard H = 0.045 × days/7 → 0.032143, 0.077143, 0.122143, 0.167143;
P(≥1) = 1 − e^(−H) = **0.032, 0.074, 0.115, 0.154**. The incidence-fraction route from a +4 of **0.155**
gives 0.035 / 0.076 / 0.116 / 0.155. The two views agree to within **0.003** at every horizon; the
incidence-scaled values are adopted for consistency with the other eight neighbours.

| neighbour | rationale (structural prior where noted) | imported +4 | f_max = P(onward \| imported) |
|---|---|---|---|
| Uganda | the only neighbour with realised importation; 7 PoEs / 4357 passengers per day from the two epicentre provinces; 20 weeks case-free with 98.8% contact-tracing completion | **0.155** | 0.30 (evidenced: 5/15 = 0.33, damped for demonstrated tracing) |
| Rwanda | direct Nord-Kivu/Sud-Kivu border, densest formal traffic; strong response capacity partly offsets | 0.064 | 0.25 |
| South Sudan | borders NE DRC (Ituri/Haut-Uele); weak surveillance, high informal movement | 0.055 | 0.45 |
| Burundi | Sud-Kivu border, dense movement | 0.041 | 0.35 |
| Tanzania | lake/land border, lower-volume corridors | 0.028 | 0.35 |
| Central African Republic | northern DRC border, remote, weak capacity | 0.020 | 0.45 |
| Republic of the Congo | western DRC / Kinshasa–Brazzaville corridor, far from the inferred epicentre | 0.020 | 0.32 |
| Zambia | southern DRC border, far from the epicentre | 0.018 | 0.30 |
| Angola | south-western DRC border, farthest | 0.014 | 0.30 |

Scaling arithmetic (example, Rwanda): +1 = 0.064 × 0.227087 = 0.014534 → **0.015**;
+2 = 0.064 × 0.488033 = 0.031234 → **0.031**; +3 = 0.064 × 0.745476 = 0.047710 → **0.048**; +4 **0.064**.

**`ANY_NEIGHBOUR` dependence assumption.** The dominant common driver — DRC incidence near the borders —
is already shared, because every neighbour's probability is scaled by the *same* Numbers path. Conditional
on that path, residual cross-border events are treated as **independent**, so ANY = 1 − ∏(1 − p_i).
Correlated shocks (one large movement event) would push ANY toward max_i p_i; the bound check confirms
the result stays well inside the admissible range.

| horizon | ∏(1 − p_i) | ANY imported | max_i p_i | Σ_i p_i | bounds hold |
|---|---|---|---|---|---|
| +1 | 0.909456 | **0.091** | 0.035 | 0.094 | ✔ |
| +2 | 0.811806 | **0.188** | 0.076 | 0.204 | ✔ |
| +3 | 0.725837 | **0.274** | 0.116 | 0.310 | ✔ |
| +4 | 0.647873 | **0.352** | 0.155 | 0.415 | ✔ |

(+4 product: 0.845 × 0.936 = 0.790920; × 0.945 = 0.747419; × 0.959 = 0.716775; × 0.972 = 0.696705;
× 0.980 = 0.682771; × 0.980 = 0.669116; × 0.982 = 0.657072; × 0.986 = **0.647873**.)

**`local_transmission` = imported × f_max × lag_k**, with lag_k = (0.40, 0.65, 0.84, 1.00) for the
5/12/19/26-day windows, reflecting the ~1–2 week delay to a detectable second generation (structural
prior). Worked examples: Uganda +3 = 0.116 × 0.30 × 0.84 = 0.029232 → **0.029**; South Sudan +4 =
0.055 × 0.45 × 1.00 = 0.02475 → **0.025**; Angola +1 = 0.003 × 0.30 × 0.40 = 0.00036 → **0.001**
(floored to stay interior). `ANY_NEIGHBOUR` local by the same product formula on the rounded
per-neighbour locals: +1 **0.014** (Σ 0.014, max 0.004 ✔), +2 **0.043** (Σ 0.044, max 0.015 ✔),
+3 **0.082** (Σ 0.085, max 0.029 ✔), +4 **0.129** (Σ 0.136, max 0.047 ✔).

`local ≤ imported` and non-decreasing across +1…+4 hold for every entity at every horizon; no probability
is 0.000 or 1.000 (minimum 0.001, maximum 0.352).

---

## 6. Deliverable 4 — Underreporting (present-state nowcast at 2026-11-07, no horizons)

The target is the share of **true** cases (by symptom onset) and deaths (by date of death) up to the
anchor that is **never** reported as confirmed. Reports still pending belong to §7.

**Signal 1 — observed-vs-expected CFR: favourable, and the drift has now stopped entirely.**
Reported confirmed CFR = 5323/10920 = **48.75%**, against 48.75% at 10-31 — **+0.00 pp**, after +0.16 and
+0.41 pp in the two weeks before. Outcome-based 5323/(5323+2824+116 recovered-since) — stated cleanly:
5323/(5323 + 2940) = **64.42%**, essentially unchanged from 64.38%. The six-day marginal ratio fell
0.531 → **0.508**. At an unchanged true CFR, a *flat* reported CFR means case ascertainment has stopped
losing ground to death ascertainment. The only in-repo counterfactual for a well-ascertained,
early-detected BDBV cohort remains Uganda: **2/20 = 10%** (3525 tests for 20 confirmed = 176 tests per
case); the DRC-vs-Uganda gap cannot plausibly be all care quality.

**Signal 2 — community deaths / retro-confirmation: unchanged, adverse.** The single-day +236 confirmed
deaths on 2026-07-22 (64% of that day's +369 cases) remains direct evidence of a standing pool of deaths
not confirmed when they occurred. `national_cumulative_suspected_deaths` was last populated 2026-07-11
(value 91) — the suspected-death channel has now been dark for **119 days (17.0 weeks)**.

**Signal 3 — testing / lab backlog: still cannot assess; ~95 days stale.**
`national_suspected_cases_under_investigation` has no reading after **2026-08-04/05**. Its ratio to
cumulative confirmations **cannot be read as ascertainment improving**, because the numerator is frozen.

**Signal 4 — care-seeking / isolation access: mildly adverse.** Weekly means of
`national_suspected_cases_in_isolation`: 917.1 (w/e 10-18) → 1052.8 (six days to 10-24) → 1011.7 (six
days to 10-31) → **1014.8** (six readings 11-01…11-07: 961, 1056, 1026, 1020, 1016, 1010 = 6089/6).
The stock is flat (+0.3%) while confirmations fell 7%, so suspects per unit of weekly confirmed incidence
rose 2.03 → **2.21** and days' worth rose 14.2 → **15.4** (against 13.2 in early October). Two readings
are possible — worsening throughput (adverse for the case reporting rate) or falling true incidence with
lagging suspect intake (neutral) — and the within-week downward drift (1056 → 1010) supports the second.
Scored as **mildly adverse**, not strongly.

**Signal 5 — contact follow-up: could not assess for DRC.** DRC reports no contact-tracing completeness
in this feed; Uganda's 98.8% figure is 105 days stale. The absence of the DRC metric is itself a
surveillance-completeness gap.

**Signal 6 — publication-pipeline stability: favourable, reversing last run's neutral.** The
demonstrably corrupt 10-30 death value (5372) has been resolved by the upstream re-sync: the series now
carries **5058** and the metadata logs the conflict with github retained. The mirror reaches 2026-11-06,
so only **one** day is INSP-only (against two last run); `outdated_INSP_reports.csv` logged **no new
supersession** (still 5 rows, newest 2026-10-05). Set against that: **no row at all for 2026-11-02**
(a one-day publication gap, harmless because cumulatives are used) and a new 1-case parser conflict at
11-06. Net: **favourable**.

**Triangulation → one reporting-rate distribution per metric.** Signals 1 and 6 moved favourable; Signal
4 moved mildly adverse; Signals 2, 3 and 5 are unchanged in substance and one week staler. The critical
caveat: the CFR signal is blind to a *uniform* fall in both case and death ascertainment, and a flat
suspect stock against falling confirmations is weakly consistent with exactly that. Net: **hold the case
median at 0.452**, **nudge deaths 0.627 → 0.628**, and **widen the case lower tail slightly**
(σ_dn 0.1110 → 0.1130) rather than narrowing the band, with a small narrowing of the case upper tail
(σ_up 0.1400 → 0.1390) for the resolved data corruption.

| metric | reporting_rate median | 50% band | 90% band | underreporting_rate median | underreporting_factor median |
|---|---|---|---|---|---|
| DRC cases | **0.452** (held) | 0.376–0.546 | 0.266–0.681 | **0.548** | **2.21** |
| DRC deaths | **0.628** (was 0.627) | 0.544–0.713 | 0.422–0.835 | **0.372** | **1.59** |

Ladders are linear in z about the median with σ_dn = 0.1130 / σ_up = 0.1390 (cases) and
σ_dn = 0.1250 / σ_up = 0.1260 (deaths); e.g. cases lo90 = 0.452 − 1.645 × 0.1130 = 0.452 − 0.185885 =
**0.266**, hi90 = 0.452 + 1.645 × 0.1390 = 0.452 + 0.228655 = **0.681**; deaths lo90 =
0.628 − 1.645 × 0.1250 = **0.422**, hi90 = 0.628 + 1.645 × 0.1260 = **0.835**.
Deaths remain better ascertained than cases (fatal cases are conspicuous and Signal 2 shows they are
eventually retro-confirmed); the 17-week blackout of the suspected-death channel argues for a deeper cut,
but it is priced in the wide 90% band rather than the median.

**Implied true CFR** = reported marginal CFR × (rr_cases / rr_deaths) = ratio 0.452/0.628 = **0.719745**.
On the eight-week marginal (0.4944): 0.4944 × 0.719745 = **0.3558 → 35.6%**. On the four-week (0.5062):
0.5062 × 0.719745 = **0.3643 → 36.4%**. Central **≈ 36.0%**. Prior runs: 36.0, 35.7, 35.7, 35.6, 34.6,
34.8, 35.7, 35.3, 35.3, 35.8, 36.3 — now **35.6–36.4%**, still **stable within ~2 pp across twelve
runs** ✔. ~36% for BDBV with saturated care sits sensibly between Uganda's well-managed 10% and the
reported confirmed-cohort 48.8% / 64.4%. This is the quantitative link to the CFR path in §3.2.

**Transforms are exact and quantile-consistent.** `underreporting_rate` quantiles are the mirrored
reporting-rate quantiles (lo90_u = 1 − hi90_r etc.); `underreporting_factor` quantiles are the
inverted-and-mirrored ones (lo90_f = 1/hi90_r, hi90_f = 1/lo90_r). Spot checks: 1 − 0.681 = 0.319 ✔;
1 − 0.452 = 0.548 ✔; 1 − 0.266 = 0.734 ✔; 1 − 0.835 = 0.165 ✔; 1 − 0.422 = 0.578 ✔;
1/0.681 = 1.4684 → 1.47 ✔; 1/0.452 = 2.2124 → 2.21 ✔; 1/0.266 = 3.7594 → 3.76 ✔;
1/0.628 = 1.5924 → 1.59 ✔; 1/0.835 = 1.1976 → 1.20 ✔; 1/0.422 = 2.3697 → 2.37 ✔.
Medians map to medians; no reporting_rate reaches 1.000 (maximum 0.835); all three quantities are monotone
transforms of the single reporting-rate distribution ✔.

---

## 7. Deliverable 5 — Late reporting (cohort week ending 2026-11-08)

This is the **recoverable** part of the shortfall; §6 is the permanent part. Together they partition the
missing reports, so `still_unreported_+4` ≥ the §6 `underreporting_rate`, the small excess being backfill
landing after +4.

**Structural note — calendar truncation again.** The cohort week is Mon 2026-11-02 → Sun 2026-11-08 and
the data end on Saturday 2026-11-07, so **6 of 7 days are observed**, exactly as the last two runs. The
missing 11-02 row does not change that, because `R_now` is a difference of cumulatives spanning all six
days.

**Prior-run validation of this deliverable.** Last run's cohort week (w/e 11-01) is now fully published,
so its calendar component can be scored directly: the adopted Sunday completion was 92 cases / 45 deaths
against realised **65 / 23** — 41% and 96% too high, the third consecutive miss in the same direction
after two consecutive misses the other way. This is the evidence behind the factor cut in §3.1, and it
is the clearest demonstration in this file that the Sunday completion is the dominant modellable error in
the +1 horizon. The occurrence-date delay component still cannot be scored, because the INSP series is
cumulative by *report* date and no restatement has been logged (`outdated_INSP_reports.csv` unchanged at
5 rows).

**DRC delay shape (from the data), and what changed this week.**
- The 07-22 event added +369 cases on a clean base of ~78/day → ≈291 retrospective cases ≈ 3.7 clean days
  ≈ **0.53 of a clean week**; and +236 deaths on a clean base of ~39/day → ≈197 retrospective deaths
  ≈ 5.1 clean days ≈ **0.72 of a clean week**. The retrospective uplift is proportionally larger for
  deaths than for cases; the asymmetry is carried below.
- **No retrospective restatement this week.** Because the INSP series is cumulative **by report date**, a
  case with onset in week W confirmed in W+1 increments W+1's cumulative rather than restating W's, so
  occurrence-date late attribution is structurally invisible and must be sized indirectly.
- Indirect sizing, and the change this week: **~1015 suspects held against ~65.7 confirmations/day ≈ 15.4
  days' worth** (last run ~14.2), ratio to weekly incidence 2.21 (was 2.03). The same linear map as prior
  runs (ratio 1.89 → ×1.24, +0.125 per unit of ratio) gives 1.24 + 0.125 × 0.32 = 1.280 for cases; this
  is **damped to ×1.27** because roughly half the ratio rise is mechanical (the denominator fell), not a
  genuine backlog increase. The death multiplier is **held at ×1.26**: the standing retrospective-death
  pool discharged into the 10-19…10-25 surge and deaths have fallen for two weeks since with no new
  surge, so there is no evidence of refill.

**DRC cases arithmetic.**
- R_now (reported so far for the cohort week) = 10920 − 10532 = **388** (6 of 7 days).
- Calendar-complete = 388 + 72 = **460** (§3.1 Sunday factor 1.12).
- R_ever (eventual reported for that occurrence week) = 460 × **1.27** = 584.2 → **584**. Counterweight
  keeping it below the 07-22 precedent of ×1.53: a monotone, double-sourced series through 11-06.
- T (true cases occurring in that week) = R_ever / permanent reporting rate = 584 / 0.452 = 1292.0 →
  **1292**.
- `unreported_this_week` = 1 − R_now/T = 1 − 388/1292 = 1 − 0.300310 = 0.699690 → **0.700**.
- Permanent shortfall = 1 − 0.452 = **0.548** (= §6's `underreporting_rate`).
  `still_unreported_+4` = **0.567** (0.019 above the floor = the post-+4 tail; raised from 0.018 because
  the suspect pool is now larger relative to incidence, so marginally more backfill lands after 4 weeks).
- Total recoverable within 4 weeks = 0.700 − 0.567 = **0.133**.
- Split **62/22/10/6%** (structural prior, held; front-loaded because the Sunday calendar gap closes
  within days and sits inside the +1 week): 0.133 × 0.62 = 0.08246; × 0.22 = 0.02926; × 0.10 = 0.01330;
  × 0.06 = 0.00798 → **0.083, 0.029, 0.013, 0.008** (the +1 entry rounded up by largest remainder so the
  four sum to 0.133 exactly).
- Recursion: 0.700 − 0.083 = 0.617 → −0.029 = 0.588 → −0.013 = 0.575 → −0.008 = **0.567** ✔ (≥ 0.548 ✔).

**DRC deaths arithmetic.**
- R_now = 5323 − 5126 = **197** (6 of 7 days).
- Calendar-complete = 197 + 33 = **230** (§3.1 Sunday factor 1.00).
- R_ever = 230 × **1.26** = 289.8 → **290**.
- T = 290 / 0.628 = 461.8 → **462**.
- `unreported_this_week` = 1 − 197/462 = 1 − 0.426407 = 0.573593 → **0.574**.
- Permanent shortfall = 1 − 0.628 = **0.372**; `still_unreported_+4` = **0.389** (tail 0.017).
- Recoverable = 0.574 − 0.389 = **0.185** — still much larger than for cases (0.133), the correct
  asymmetry: the death channel carries the bigger retrospective-confirmation component.
- Split **60/23/11/6%** → 0.11100, 0.04255, 0.02035, 0.01110 → **0.111, 0.043, 0.020, 0.011**
  (sum 0.185 exactly).
- Recursion: 0.574 − 0.111 = 0.463 → −0.043 = 0.420 → −0.020 = 0.400 → −0.011 = **0.389** ✔ (≥ 0.372 ✔).

**Signals that could not be assessed.** There is no line-list, no onset-date or death-date distribution
and no reporting-delay distribution anywhere in the repo, so the *shape* of the delay (fast lab catch-up
vs dragged backlog) is inferred only from the 07-22 batch precedent and the isolation-stock ratio — both
indirect. The ~95-day-dark investigation queue means the size of the confirmable-but-unconfirmed pool is
unknown. The split percentages are **structural priors**. New this week: because the suspect stock is
flat while confirmations fall, the data cannot distinguish "a backlog is building that will land later"
(which would raise `late_report_fraction`) from "true incidence is falling" (which would not) — the
reason the case multiplier is damped to 1.27 rather than taken at the mapped 1.28.

**Quantiles.** Derived from scenarios varying (i) the `R_ever` multiplier (cases 1.13–1.46, deaths
1.14–1.46), (ii) the permanent reporting rate across its §6 90% range, and (iii) the front-load share
(50–72%). Corner scenarios framing the case 90% range: *low* (×1.13 → 520, rr 0.681 → T 764) →
1 − 388/764 = **0.492**; *high* (×1.46 → 672, rr 0.266 → T 2526) → 1 − 388/2526 = **0.846**. Adopted 90%
band **[0.545, 0.838]** (corners are joint extremes and are not used as the 5th/95th percentiles).
Deaths: *low* (×1.14 → 262, rr 0.835 → T 314) → 1 − 197/314 = **0.373**; *high* (×1.46 → 336, rr 0.422 →
T 796) → 1 − 197/796 = **0.753**; adopted **[0.424, 0.726]**. Ladders are linear in z with
σ_dn = (median − lo90)/1.645 and σ_up = (hi90 − median)/1.645: cases **0.094225 / 0.083891**;
deaths **0.091185 / 0.092401**.

`late_report_fraction` ladders are lognormal multiples of their medians with the common multiplier set
(lo90 ×0.280, lo80 ×0.371, lo70 ×0.449, lo60 ×0.521, lo50 ×0.594, lo40 ×0.667, lo30 ×0.742, lo20 ×0.822,
lo10 ×0.907, hi10 ×1.066, hi20 ×1.137, hi30 ×1.215, hi40 ×1.304, hi50 ×1.407, hi60 ×1.532, hi70 ×1.690,
hi80 ×1.914, hi90 ×2.300) — the same wide, right-skewed shape as previous runs, reflecting that the
*timing* of backfill is far more uncertain than its total. Example (cases +1, median 0.083):
lo90 = 0.083 × 0.280 = 0.02324 → **0.023**; hi90 = 0.083 × 2.300 = 0.1909 → **0.191**.

`still_unreported_fraction` at quantile q is `unreported(q) − c_k × R_tot × f(q)`, where
R_tot = 0.133 (cases) / 0.185 (deaths); the cumulative recoverable amounts c_k × R_tot are
(0.083, 0.112, 0.125, 0.133) for cases and (0.111, 0.154, 0.174, 0.185) for deaths; and f(q) scales the
recoverable total across scenarios (larger when the permanent rate is high, i.e. at the low end of
`unreported`): cases f = 1.30, 1.22, 1.16, 1.12, 1.08, 1.05, 1.03, 1.02, 1.01, 1.00, 0.99, 0.98, 0.97,
0.95, 0.93, 0.90, 0.87, 0.80, 0.72 across lo90 → hi90; deaths f = 1.20, 1.15, 1.11, 1.08, 1.06, 1.04,
1.025, 1.015, 1.008, 1.00, 0.992, 0.984, 0.975, 0.962, 0.948, 0.928, 0.906, **0.860**, **0.795**
(the last two trimmed from 0.875 / 0.830 so that `still_unreported_+4` stays ≥ the §6
`underreporting_rate` at those quantiles: 0.692 − 0.185 × 0.860 = 0.533 ≥ 0.532 and
0.726 − 0.185 × 0.795 = 0.579 ≥ 0.578; the untrimmed values gave 0.530 < 0.532 and 0.572 < 0.578).
Worked example (cases, median column): still_+1 = 0.700 − 0.083 = **0.617**; still_+4 = 0.700 − 0.133 =
**0.567** ✔. (Deaths lo90 +1: 0.424 − 0.111 × 1.20 = 0.424 − 0.1332 = **0.291**.)
Because the quantiles come from scenarios rather than from differencing, the identities hold **exactly at
the medians** and only approximately elsewhere, as the brief allows — but at **every** quantile level
`still_unreported` is non-increasing in k and ≤ `unreported_this_week`, verified row by row (cases lo90:
0.545 ≥ 0.437 > 0.399 > 0.383 > 0.372; cases hi90: 0.838 ≥ 0.778 > 0.757 > 0.748 > 0.742; deaths lo90:
0.424 ≥ 0.291 > 0.239 > 0.215 > 0.202; deaths hi90: 0.726 ≥ 0.638 > 0.604 > 0.588 > 0.579).
All fractions lie in [0, 1] ✔. `horizon_week_ending` (11-15, 11-22, 11-29, 12-06) is identical to the
numbers/turning-points/spread `horizon_date` values at the same +k ✔, and horizon 0 carries
`current_week_ending` 2026-11-08.

Median identities: cases 0.083 + 0.029 + 0.013 + 0.008 + 0.567 = **0.700** ✔;
deaths 0.111 + 0.043 + 0.020 + 0.011 + 0.389 = **0.574** ✔.

---

## 8. Cross-deliverable coherence

1. **Numbers ↔ turning points.** The regime probabilities are computed from the **same predictive
   distribution** as Numbers, by mapping each horizon's 19-point ladder through the bin boundaries and
   interpolating — never by classifying the median alone. At +2/+3/+4 the Numbers weekly-`new` ladder *is*
   the weekly level; at +1 it is the 8-day bridge, scaled by the median forecast-week share (cases
   0.863118, deaths 0.873563), with the approximation stated in §4.2. At cases +1 the median (454) sits
   inside `continued_trend`, yet `peak_decline` still gets 0.23 because 23.3% of the ladder lies below
   401.0 and `reacceleration` gets 0.36 because 36.4% lies above 485.1. Every row sums to 1.00 and every
   `any_substantial_change` is the exact sum of its three components ✔. The shift versus last run is
   driven entirely by the Numbers shift: the case path moved from 499 → 499/497/492/485 (−2.8% net) to
   462 → 454/447/441/436 (−5.6% net), and the death path from 261 → 259/258/255/250 to
   231 → 228/224/221/218 (a 12% lower level with a slightly steeper slope). That is why case
   `continued_trend` rises at every horizon (0.28/0.38/0.43/0.48 → 0.29/0.40/0.46/0.50) while
   `reacceleration` falls (0.40/0.35/0.33/0.30 → 0.36/0.31/0.29/0.27).
2. **Numbers ↔ underreporting.** Numbers forecast *reported* counts, so ascertainment enters them only
   through **changes** in reporting over the window. **Stable ascertainment is assumed in-window**: no
   drift in the reporting rate is built into the medians, so §6's revision (deaths 0.627 → 0.628) changes
   the *interpretation* of the counts, not the counts. The joint reading is less comfortable than last
   week and is stated as such: the isolation stock was flat while confirmations fell 7%, which is
   ambiguous between constant ascertainment on falling true incidence (the reading adopted, supported by
   the within-week drift 1056 → 1010 and by the flat reported CFR) and a uniform slip in both case and
   death ascertainment (which the CFR cannot detect, and which is the reason the case *lower* tail is
   widened rather than the band narrowed). The case-vs-death ascertainment gap (0.452 vs 0.628, ratio
   0.720) is exactly what turns the reported marginal CFR of 0.494–0.506 into a true CFR of
   **35.6–36.4%** — within ~2 pp of all eleven previous runs — and §3.2's forecast marginal CFR path
   (0.4962 → 0.4995) interpolates the *observed* 0.5077 (latest six-day block) and 0.4944 (eight-week
   base), not an assumed improvement. The residual possibility that the ~1015 standing suspect pool is
   released into confirmations is priced into the **right tail** of §3.3 (+4 case hi90 2981 = 102.8/day,
   56% above today's rate), not into the median.
3. **Late reporting ↔ underreporting.** The two partition the missing reports and do not double count:
   `unreported_this_week` is the total shortfall for the cohort week, the §6 `underreporting_rate` is the
   permanent floor, the recoverable backfill is the difference. `still_unreported_+4` ≥
   `underreporting_rate` in both metrics by a deliberately small tail — cases 0.567 vs 0.548 (+0.019);
   deaths 0.389 vs 0.372 (+0.017) — and the inequality holds at **every** quantile level after the two
   f-trims (cases lo90 0.372 vs 0.319; hi90 0.742 vs 0.734; deaths lo90 0.202 vs 0.165; hi80 0.533 vs
   0.532; hi90 0.579 vs 0.578). Implied share of the cohort's true counts reported by +k (assuming the
   cohort's ascertainment matches §6):

   | +k | cases 1 − still_unrep | ÷ permanent ceiling 0.452 | deaths 1 − still_unrep | ÷ 0.628 |
   |---|---|---|---|---|
   | +1 | 0.383 | 84.7% of all reports that will ever arrive | 0.537 | 85.5% |
   | +2 | 0.412 | 91.2% | 0.580 | 92.4% |
   | +3 | 0.425 | 94.0% | 0.600 | 95.5% |
   | +4 | 0.433 | 95.8% | 0.611 | 97.3% |

   Both are plausible and essentially unchanged from last run (84.1% / 84.5% at +1) — correctly, because
   this cohort week has the same 6-of-7-day calendar structure. The brief's literal product
   `reporting_rate × (1 − still_unrep_+k)` gives 0.173/0.186/0.192/0.196 (cases) and
   0.337/0.364/0.377/0.384 (deaths); that product applies the ascertainment discount a second time to a
   fraction already expressed relative to *true* counts, so the direct column above is the coherent
   reading and is the one used for the plausibility check.
4. **Late reporting ↔ numbers.** The backlog assumption is shared and the arithmetic is the same. §7's
   `late_report_+1` of 0.083 of the true case cohort (≈ 0.083 × 1292 ≈ **107 cases**; deaths
   0.111 × 462 ≈ **51**) is the backfill from the 11-02…11-08 cohort that arrives inside the +1 window
   and is therefore part of §3.2's +1 increment of 526 / 261. Of that, the Sunday-11-08 completion
   (**72 cases / 33 deaths**) is the dominant, near-mechanical piece and is explicitly included in both —
   the same 72 and 33 appear in §3.2's +1 bridge and in §7's cohort completion, the tightest numerical
   link between the two deliverables. The recent dip is read in light of §7: **about 40% of the two-week
   case fall is the Sunday factor reverting from an inflated regime, not transmission** (§3.1 a), which
   is why the adopted path (−1.40%/wk) is less than a third as steep as the 3-point fit (−4.84%/wk); and
   because that reverting Sunday is a *reporting-split* artefact rather than a pending backlog, no part
   of it is treated as backfill waiting to land. The genuine backlog signal (suspect stock flat at ~1015
   while confirmations fall) is what raises the case `R_ever` multiplier 1.26 → 1.27 and keeps §3.3's
   right tail the wider one.
5. **Spillover ↔ the rest.** Same anchor (2026-11-07), same horizon dates (11-15, 11-22, 11-29, 12-06),
   same `days_from_anchor` (8, 15, 22, 29), same hotspot read. The +1…+3 scaling fractions (0.227087,
   0.488033, 0.745476) are the Numbers CSV's own post-cutoff cumulative case increments divided by the +4
   increment, so any change in §3.2 propagates mechanically. The **×0.90 scaling** on every +4
   importation probability — the largest cut in the series — is the direct consequence of §3.2's
   four-week post-cutoff increment falling 10% (1902 → 1713) while the neighbour case-free base
   lengthened 5.2% (19.29 → 20.29 weeks), with the growing active pool (§3.1 b) and §4's residual
   reacceleration mass (0.27–0.36 for cases) used to round the product 0.856 up to 0.90 rather than
   taking it in full. The DRC trajectory near each border enters each neighbour's number through that
   single shared incidence path: the epicentre is placed on the eastern corridor by the only in-repo
   mobility evidence (all seven DRC→Uganda PoEs, 4357 passengers/day, in **Ituri and Nord Kivu**, the
   provinces supplying the Flowminder origins), so **Uganda (0.155) ≫ Rwanda (0.064) > South Sudan
   (0.055) > Burundi (0.041)** dominate, while the western and southern neighbours (RoC, CAR, Zambia,
   Angola, 0.014–0.020) are farthest. Uganda's own hazard model (0.045/week from its 20.29 zero weeks)
   and the incidence scaling agree to within 0.003 at every horizon — one exposure parameter, two views.
   Every non-Uganda four-week probability stays below 0.07, consistent with §4's verdict that DRC case
   transmission has turned down (Rt proxy ≈ 0.98, `continued_trend` the modal regime at +2…+4) without
   collapsing. The death-side decline lowers the severity signal but not the number of exported
   *infections*, so it is not allowed to drive a further cut beyond the mechanical ×0.90.

---

## 9. Self-check

| deliverable | rows | checks |
|---|---|---|
| `forecasts/all/numbers/2026-11-10.csv` | **16** | 19-quantile header; ascending at every row; cumulative ≥ anchor (10920 / 5323) and non-decreasing across horizons at every quantile; `+1` cumulative = anchor + `+1` new at all 19 quantiles (10920 + 398 = 11318 … 10920 + 719 = 11639; 5323 + 189 = 5512 … 5323 + 375 = 5698); non-negative integers; DRC only |
| `forecasts/all/turning_points/2026-11-10.csv` | **40** | `continued_trend + any_substantial_change = 1` and `any = plateau + peak_decline + reacceleration` on all 8 metric×horizon blocks; probabilities to 2 dp; derived by interpolation from the Numbers ladder; non-monotone across horizons, as permitted |
| `forecasts/all/spread/2026-11-10.csv` | **80** | 9 neighbours + `ANY_NEIGHBOUR`; non-decreasing in k; `local ≤ imported` everywhere; `max_i p ≤ ANY ≤ min(1, Σ p)` at all four horizons for both events; 3 dp; all interior (0.001–0.352) |
| `forecasts/all/underreporting/2026-11-10.csv` | **6** | 3 quantities × 2 metrics; exact monotone transforms of one reporting-rate distribution; ascending; rates 3 dp, factor 2 dp; no horizon columns |
| `forecasts/all/future_underreporting/2026-11-10.csv` | **18** | 9 per metric; median identities exact; `still_unreported` non-increasing in k and ≤ `unreported_this_week` at every quantile level; `still_+4 ≥ §6 underreporting_rate` at every quantile; all fractions in [0,1]; 3 dp |

Shared-frame columns are identical across CSVs: `forecast_date` **2026-11-10**; `anchor_date`
**2026-11-07**; `days_from_anchor` **8 / 15 / 22 / 29**; `horizon_date` **2026-11-15 / 11-22 / 11-29 /
12-06**; `current_week_ending` **2026-11-08** with `horizon_week_ending` equal to `horizon_date` at the
same +k. Every current-outbreak figure traces to `data/processed/DRC_numerical_data_daily.csv`, its
metadata JSON, the Uganda files, `README_bdbv2026_mobility_data.md` or `outdated_INSP_reports.csv`.

**One-line story.** The seven-week plateau in reported confirmed DRC cases has broken downward —
508 → 472 → ~460 per week, Rt proxy ≈ 0.98, 3- and 4-point log-linear slopes negative for the first time
since September — but roughly 40% of that fall is the "inverted Sunday" reporting split reverting
(factor 1.398 → **0.958**), so the central path is cut only to **−1.40%/week** (≈436 cases in the week to
2026-12-06, cumulative ≈**12770**), with deaths tracking at a flat marginal CFR near **0.50**
(≈218/week, ≈**6247** cumulative) and the reported cumulative CFR drift stopping dead at 48.75%. Turning
points follow mechanically from those ladders: `continued_trend` is now the modal regime for cases at
+2…+4 (0.40/0.46/0.50) for the first time in the run series, because the median path finally sits inside
the shallow-decline bin, while `reacceleration` falls to 0.36/0.31/0.29/0.27 and death `peak_decline`
holds at 0.29 at +1. Ascertainment is held flat — cases **0.452**, deaths **0.628**, a true epidemic
~**2.21×** the reported one with a true CFR near **36%**, stable across twelve runs — with the case lower
tail widened because a flat suspect stock (≈1015, now 15.4 days' worth) against falling confirmations
cannot distinguish falling incidence from a uniform ascertainment slip; the cohort week to 2026-11-08,
one day short of complete, is ~**70%** unreported for cases and ~**57%** for deaths. The four-week chance
that at least one of the nine land-border neighbours records a newly confirmed case is cut 10% to
**~35%**, dominated by Uganda (0.155) on the Ituri/Nord-Kivu corridor.
