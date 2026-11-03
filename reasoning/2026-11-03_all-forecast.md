# 2026 Bundibugyo (BDBV) outbreak — consolidated all-forecast, forecast_date 2026-11-03 (DRC only)

One shared frame, five reconciled deliverables. Every current-outbreak figure is derived by hand from the
in-repo files listed in §1. Judgements that cannot be traced to a repo file (neighbour corridor ranking,
relative preparedness, generation-lag factors, delay-split shares, bin widths) are flagged as
**structural priors**.

**Headline: the death excursion of mid-October has partly reversed, as last week's median predicted;
cases remain on the plateau.** The anchor is a **Saturday (2026-10-31)**, so the series carries six of the
seven days of the current cohort week. Mon–Sat confirmed cases run **375, 389, 412, 407** over the last
four weeks — essentially flat, −1.2% on last week. Mon–Sat confirmed deaths run **188, 180, 239, 216** —
down **9.6%** from the spike week but still ~19% above the 180–190 band that held through early October.
The truncation-free rolling 7-day death window has fallen **285 (10-25) → 282 → 273 → 265 → 269 → 262
(10-31)**, i.e. −8.1% in six days, while the rolling 7-day case window is flat at **509 → 503**. The case
path is therefore held almost flat (**−0.68%/week** average, eased from last run's −0.98%) and the
**death path is cut back ~10%** from last run's elevated ladder, to ~250–259/week.

**Prior-round score (2026-10-27 run, anchor 2026-10-24 = 9964 / 4841; +1 horizon 2026-11-01).**
The +1 target bridge (10-25 → 11-01, 8 days) is 7/8 observed; completing Sunday 11-01 with the day-factor
method of §3.1 gives **593 cases / 306 deaths**.

| metric | prior +1 median | realised (est. bridge to 11-01) | vs median | percentile in the prior band |
|---|---|---|---|---|
| cases | 571 | **593** | **+3.9%** | **≈ 57.9th** |
| deaths | 318 | **306** | **−3.8%** | **≈ 42.6th** |

Arithmetic: cases z = ln(593/571)/σ_up(0.190) = 0.037805/0.190 = 0.1990 → Φ ≈ 0.579. Deaths
z = ln(306/318)/σ_dn(0.205) = −0.038466/0.205 = −0.1876 → Φ ≈ 0.426.
**Run record: over, over, UNDER, under, UNDER, (cases on target / deaths badly under), then BOTH ON
TARGET.** This is the best-calibrated round in the series: both metrics inside the 20–80% band, and the
large death correction made last week (median raised ~20%, to 270/wk at +1 from an elevated "now" of 287)
proved almost exactly right — realised 11-01 weekly deaths ≈ 261 against the forecast 270 (−3.3%).

**What changed as a result of that score.**
(i) *Deaths — the decoupling call is vindicated and partially unwound.* Last run's structural reading
    ("the 10-19…10-25 surge is a real but partly transient catch-up from the swollen active pool, which
    will revert part-way") is confirmed by the data. The death median path is therefore **cut** from
    270/269/265/259 to **259/258/255/250**, and the marginal-CFR assumption is pulled back from
    ~0.554 to **~0.517** — much closer to the observed four-week base (0.511).
(ii) *Cases — the mild decline is eased again*, −0.98%/wk → **−0.68%/wk**, because the +1 miss was +3.9%
    and this is the third consecutive run in which the case path has been forecast slightly low. The
    step-ratio ladder moves 1.000/0.994/0.987/0.980 → **1.000/0.996/0.991/0.986**.
(iii) *The Sunday day-factor is raised.* Last run adopted 1.20 for both metrics; realised was **1.398**
    for cases and **1.155** for deaths. The inverted Sunday pattern is now three weeks old for cases
    (1.408, 1.496, 1.398). Adopted this run: **cases 1.35, deaths 1.25** (§3.1).
(iv) *Death σ is narrowed slightly* (+1 cumulative increment 0.205/0.230 → **0.200/0.225**): the 30%
    excursion that justified last run's widening is now inside the empirical sample (weekly log-ratio
    sd 0.1615 including the spike), and the forecast no longer sits on top of an unexplained jump.
(v) *Case reporting rate partially restored* 0.448 → **0.452** and death rate nudged 0.625 → **0.627**
    (§6, Signals 1 and 4 both moved back toward favourable).
(vi) *The spillover +4 ladder is cut ×0.98* — the first cut in the series — because the neighbour
    case-free base lengthened another week (19.29 weeks) faster than forward incidence rose (+2.5%).

**Four data events this week, all traceable in-repo.**
1. **The anchor is a Saturday again.** `2026-10-31` is the last row (10467 / 5103 / 2824 / —, isolation
   980). Sunday **2026-11-01 is absent**, so (a) the **+1 bridge is 8 days** (11-01 → 11-08) and (b) the
   late-reporting cohort week is **6 of 7 days observed** for both metrics — structurally identical to
   last run.
2. **The death channel has reverted.** Six-day marginal reported CFR 216/407 = **0.531**, down from last
   week's series-record 0.580; the last six same-interval ratios are 0.460, 0.503, 0.455, 0.561, 0.531.
   Reported *cumulative* confirmed CFR continues to rise but more slowly: 48.18% (10-18) → 48.59% (10-24)
   → **48.75%** (10-31), i.e. +0.16 pp against +0.41 pp the week before. Outcome-based CFR
   5103/7927 = **64.38%**, essentially unchanged from 64.45%.
3. **The suspect pool has come off its record.** `national_suspected_cases_in_isolation` 10-26…10-31 =
   999, 936, 1052, 1101, 1002, 980; six-day mean **1011.7** against last week's 1052.8 (**−3.9%**). Still
   ~10% above the 917–953 of early-to-mid October. Suspects per unit of weekly confirmed incidence
   2.13 → **2.03**; days' worth 14.9 → **14.2**. A partial, not complete, reversal of last run's adverse
   throughput read.
4. **A published death value is demonstrably corrupt, and is excluded.** The metadata `insp_gap_fallbacks`
   entry for **2026-10-30** (SitRep n°169) carries `national_cumulative_confirmed_deaths` = **5372**,
   which is impossible against 5026 on 10-29 and 5103 on 10-31 (a cumulative series cannot fall by 269).
   `DRC_numerical_data_daily.csv` correctly leaves that cell **blank**, and this forecast treats 10-30
   deaths as **missing**: the 10-30/10-31 pair is used only as a two-day increment of +77 within the
   10-31 cumulative. Nothing else in the week is affected, and the anchor (10-31 = 5103) is untouched.
   This is logged below as a mild negative for publication reliability (§6, Signal 6).

---

## 1. Sources actually read

| File | Content used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national daily cumulative confirmed cases / confirmed deaths / recovered plus suspected-in-isolation, through **2026-10-31** (last row `DRC,2026-10-31,10467,5103,2824,,,980,`). Monotone wherever populated; blanks on **2026-10-07**, **2026-10-08** (cases/deaths, three weeks back, fully absorbed by the 10-09 cumulative), **2026-10-25** (isolation only) and **2026-10-30** (deaths only — see event 4). The three suspected-count columns are empty throughout the recent window |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance: INSP SitReps + the GitHub mirror `INRB-UMIE/BDBV2026-Data`. Mirror `latest_date` **2026-10-29** for all four populated columns (10351 / 5026 / 2788 / 1101). `insp_fallback` for **2026-10-31**, SitRep **n°170** (`insp.cd/sitrep-n170-mve-bdbv-31-10-2026/`); `insp_gap_fallbacks` also supply 10-30 (n°169, with the corrupt 5372 death cell). `national_cumulative_suspected_cases` stale at **2026-08-04** (270); `national_suspected_cases_under_investigation` stale at **2026-08-04/05** (mirror 13393; the series carries 14673 at 2026-08-05); `national_cumulative_suspected_deaths` stale at **2026-07-11** (91). `github_parser_conflicts` unchanged at the three historic August entries (08-02, 08-08, 08-25); the two `insp_parser_preferred_overrides` inherited unchanged |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new/cumulative confirmed cases; last non-zero day **2026-06-21** (cumulative 20); zeros every day thereafter to 2026-07-28 |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda MoH dashboard @2026-07-28: cum cases 20, cum deaths 2, recoveries 18, **imported 15, local 5**, contacts_listed 831, contacts_completed_21d 821, alerts 604 / verified 594, travellers screened 5465, persons tested 3525 |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` 2026-07-28, `dashboard_updated_relative` **"Updated 98 days ago"** (91 last run), `case_series_end` 2026-07-28 → the Uganda feed has not refreshed for **fourteen weeks** |
| `data/processed/README_bdbv2026_mobility_data.md` | `cross-border-movements`: 7 DRC health zones with points of entry into Uganda and mean daily passengers — Kamango/Busunga 1308, Mutwanga/Mpondwe 1047, Mahagi/Goli 593, Aru/Vurra 566, Ariwara/Odramacaku 448, Boga/Ntoroko Main 264, Binza/Busanza 131; total **4357/day**; provinces **Ituri (4 PoEs) and Nord Kivu (3)**. Flowminder short-trip origin zones: Bunia, Mongbwalu, Nyankunde, Rwampara (Ituri); Beni, Butembo, Katwa (Nord-Kivu). Snapshot unchanged since `checked_at` 2026-07-27; measured direction **into Uganda only** |
| `data/processed/outdated_INSP_reports.csv` | Still **5** logged SitRep supersessions; newest still 2026-10-05. **No new supersession this week** |
| `reasoning/2026-10-27_all-forecast.md`, `forecasts/all/*/2026-10-27.csv` | Prior companion round — used as a prior and scored above and in §§3–7, not copied |

**Basis for all case/death forecasts: reported CONFIRMED counts**
(`national_cumulative_confirmed_cases` / `national_cumulative_confirmed_deaths`). Suspected counts and
isolation occupancy are used only as ascertainment/capacity signals and are never added to the target.

**Authority ordering and disagreements.** INSP SitReps are primary; the mirror derives from the same
SitReps. Where both are populated (through 10-29) they agree; no new conflict is logged. After 10-29 only
INSP is available, so **10-30 and 10-31 are uncorroborated** (two days, down from three last run). Their
implied daily rates (63 and 53 cases; 77 deaths over the pair) are consistent with their neighbours. The
one clear disagreement with the series is the metadata's **5372** for 10-30 deaths, which the series
rejects; this file follows the series. There are no WHO or aggregator series in the repo.

**Interpolations required: ONE (plus one excluded cell).** Sunday **2026-11-01** is not in the series and
is needed for (a) the "now" level in §4 and (b) the late-reporting cohort completion in §7. It is
estimated by the day-factor method of §3.1 as **92 cases / 45 deaths**. The 10-30 death value is
*excluded*, not interpolated, because the 10-31 cumulative already contains it. Every other quantity used
here is taken between populated dates.

**Safety scope.** This forecast uses only population-level surveillance aggregates (counts, rates,
reporting completeness, delays) and published epidemiological summaries. No laboratory, diagnostic,
clinical-management or pathogen-handling material is used, retrieved or restated from any source.

---

## 2. Shared frame (identical in all five CSVs)

- `forecast_date` = **2026-11-03** (pipeline runtime contract); information cutoff **2026-11-03T00:00Z**.
  Date arithmetic: 2026-01-01 = Thursday; 2026 is not a leap year; cumulative days through October = 304.
  doy(11-03) = 307; (307 − 1) mod 7 = 306 − 301 = 5 → Thu + 5 = **Tuesday** ✔.
- **Week-ending day = Sunday.** doy(11-01) = 305; (305 − 1) mod 7 = 304 − 301 = 3 → Thu + 3 = **Sunday** ✔.
  doy(10-31) = 304 → (304 − 1) mod 7 = 2 → **Saturday** ✔.
- **Forecast country = DRC only.** Other countries enter only through spillover (§5).
- `anchor_date` = **2026-10-31** — the latest date on or before the cutoff carrying cumulative confirmed
  cases *and* deaths, and the last row of the series.
  **Anchor: 10467 confirmed cases, 5103 confirmed deaths.** One shared value across all five CSVs.
- Horizons = the first four Sundays strictly after 2026-11-03.

| horizon | horizon_date | days_from_anchor | interval covered | length |
|---|---|---|---|---|
| +1 | 2026-11-08 | **8** | 11-01 → 11-08 | 8 days (bridge) |
| +2 | 2026-11-15 | **15** | 11-09 → 11-15 | 7 days |
| +3 | 2026-11-22 | **22** | 11-16 → 11-22 | 7 days |
| +4 | 2026-11-29 | **29** | 11-23 → 11-29 | 7 days |

  doy: 11-08 = 312, 11-15 = 319, 11-22 = 326, 11-29 = 333; (d − 1) mod 7 = 3 in each case → all Sundays ✔.
  days_from_anchor = 312 − 304 = 8; 319 − 304 = 15; 326 − 304 = 22; 333 − 304 = 29 ✔.
  **The +1 bridge is Sunday 11-01 plus the full week to 11-08.**
- `current_week_ending` (late-reporting cohort) = **2026-11-01**, the latest Sunday on or before the
  forecast date; cohort week Mon 2026-10-26 → Sun 2026-11-01, **6 of 7 days observed** for both metrics.
  Its horizons +1…+4 end 11-08, 11-15, 11-22, 11-29 = `horizon_date` at the same +k ✔.
- **Neighbour set (spillover), DRC's nine land-border neighbours:** Angola, Burundi, Central African
  Republic, Republic of the Congo, Rwanda, South Sudan, Tanzania, **Uganda**, Zambia, plus the
  `ANY_NEIGHBOUR` aggregate. Countries with only isolated imported or medevac cases and no DRC land
  border are **not** neighbours.
- **Intervention effects in-window.** Nothing in the repo records a BDBV vaccine or therapeutic being
  deployed, nor any efficacy estimate, so **no pharmaceutical effect is built into any median**. The
  decline from the mid-August peak is attributed to non-pharmaceutical response (case finding, isolation,
  safe burial) and depletion of initial chains; its seven-week absence is priced into the medians rather
  than the tails. The repo gives no quantitative measure of response intensity, so the size of any effect
  is inferred only from the observed incidence and death trajectories — stated as a limitation. There is
  no in-repo evidence either way about a new intervention starting inside the forecast window; the
  possibility that one materially bends the curve is carried in the **lower tail** (§3.3), not the median.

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
| 2026-10-25 | 10060 | **508** | 4887 | **285** | 0.561 |
| 2026-11-01 | *(10559 est.)* | **499 est.** | *(5148 est.)* | **261 est.** | **0.523** |

Note the 10-25 row is now *published* (10060 / 4887), so last run's estimate of that week (494 / 287) can
be scored directly: cases 494 vs **508** (−2.8%), deaths 287 vs **285** (+0.7%). The death completion was
near-perfect; the case completion was low because the adopted Sunday factor (1.20) understated the
realised 1.398.

**Sunday completion (the one estimate in this run).** Sunday / same-week-Mon–Sat-mean factors:

| week ending | 09-13 | 09-20 | 09-27 | 10-04 | 10-11 | 10-18 | 10-25 | last-3 mean | all-7 mean |
|---|---|---|---|---|---|---|---|---|---|
| cases | 0.677 | 0.884 | 0.880 | 0.827 | 1.408 | 1.496 | **1.398** | **1.434** | **1.081** |
| deaths | 0.843 | 1.048 | 0.817 | 1.074 | 1.436 | 1.367 | **1.155** | **1.319** | **1.106** |

(e.g. cases 10-25: Sunday = 10060 − 9964 = 96; Mon–Sat = 9964 − 9552 = 412, mean 68.67; 96/68.67 = 1.398.)
**Adopted: cases 0.75 × 1.434 + 0.25 × 1.081 = 1.0755 + 0.2704 = 1.3459 → 1.35**; deaths, recency-weighted
0.5/0.3/0.2 on 1.155/1.367/1.436 = 0.5775 + 0.4101 + 0.2872 = 1.2748 → **1.25**. Structural prior: 25%
shrinkage toward the long-run mean, because the inverted pattern is only three weeks old for cases and is
already decaying for deaths (1.436 → 1.367 → 1.155).
Mon–Sat means this week: cases 407/6 = **67.83**, deaths 216/6 = **36.00**.
→ Sunday 11-01 = 67.83 × 1.35 = 91.6 → **92 cases**; 36.00 × 1.25 = 45.0 → **45 deaths**.
w/e 11-01 = 407 + 92 = **499 cases**; 216 + 45 = **261 deaths**.

**(b) Truncation-free blocks, which need no Sunday estimate.**
- *Mon–Sat 6-day blocks, cases:* 514, 414, 334, 428, 375, 389, 412, **407**. Log-linear slopes:
  3-point **+2.29%/wk**, 4-point **+3.08%**, 5-point **−0.07%**, 6-point **+2.64%**.
- *Mon–Sat 6-day blocks, deaths:* 249, 189, 169, 190, 188, 180, 239, **216**. Slopes:
  3-point **+9.54%/wk**, 4-point **+7.25%**, 5-point **+5.09%**, 6-point **+5.49%**, 7-point **+3.78%**.
  All still positive, but every one is lower than last week's equivalent (+12.0 / +6.5 / +6.4 / +3.9).
- *Rolling 7-day case windows* (cum(d) − cum(d−7)) 10-24 → 10-31: 509, 508, 504, 489, 509, 535, 538,
  **503**. Mean of the eight = 4095/8 = **511.9** — flat, with a mid-week bulge that has unwound.
- *Rolling 7-day death windows* 10-24 → 10-31: 280, 285, 282, 273, 265, 269, (10-30 missing), **262**.
  ln(262/285)/6 days = −0.084129/6 = −0.0140215/day → **−9.3%/week** implied. **Monotone-falling** — the
  exact mirror of last week's monotone-rising window, and the single most important new fact.

**Log-linear fits on the Sunday weekly series** (with the estimated 499 / 261 as the last point):
cases **+1.33%** (3pt), **+2.73%** (4pt), **+1.42%** (5pt), **+4.37%** (6pt), **+2.57%** (7pt),
**+0.05%** (8pt), **−1.26%** (9pt); deaths **+8.67%** (3pt), **+6.13%** (4pt), **+5.20%** (5pt),
**+6.50%** (6pt), **+4.61%** (7pt), **+1.34%** (8pt), **−0.05%** (9pt).
(The 6-point case fit is inflated by the 383 outlier at w/e 09-27; the short death fits are inflated by
the 285 spike at w/e 10-25 — both are discounted below.)

**Rt proxy** (R ≈ exp(2 × weekly log-growth), ~2-week EVD generation interval):
cases 1.027 / 1.056 / 1.029 / 1.091 / 1.052 / 1.001 / 0.975 → **adopted 0.98–1.09, central ≈ 1.03**;
deaths 1.189 / 1.130 / 1.110 / 1.139 / 1.097 / 1.027 / 0.999 → **adopted 1.00–1.19, central ≈ 1.09**,
but with the caveat that the *latest* death signal (rolling-7, −9.3%/wk) points the other way, which is
why the death median path declines despite positive fitted slopes.

**Counterweights that shape the bands.**
(a) *Was the death surge transient?* Largely yes. The rolling-7 window has given back 23 of the 64-death
    rise (285 → 262, against 221 before the surge), and the Mon–Sat block fell 239 → 216. But it has not
    returned to the 180–190 pre-surge block level, so the death floor is genuinely higher than in
    early October — the median is cut, not reset.
(b) *Active-case pool* (cases − deaths − recovered): 2400 (10-18), 2453 (10-24), **2540** (10-31).
    Still growing, and faster than last week (+87 over 7 days vs +53 over 6). Recovered rose 154 over
    7 days = **22.0/day** (was 20.0), deaths **37.4/day** (was 39.8) → the death share of resolved
    outcomes fell 0.665 → **0.630**. A growing pool with a falling death share of outcomes is exactly the
    configuration in which the marginal CFR drifts *down* from a spike — consistent with the cut in §3.2.
(c) *Suspect pool easing.* Isolation six-day mean **1011.7** (−3.9%), peak 1101 on 10-29 (below the
    10-22 record of 1130); suspects per unit of weekly confirmed incidence 2.13 → **2.03**; against
    ~71.3 confirmations/day that is **14.2 days' worth** (was 14.9). Throughput has improved slightly but
    is still worse than early October, so the right tail stays the wider one.
(d) *Investigation queue* last read 2026-08-04/05 — **~88 days stale**; the ratio to cumulative
    confirmations is an artefact of a frozen numerator and cannot be read as improvement.
(e) *One corrupt published death cell* (10-30 = 5372, §Headline event 4) is excluded. Its existence is a
    reminder that single-day death values can be mis-transcribed; the σ ladder is not narrowed below last
    run's level on the strength of one good week.

**Read adopted:** reported confirmed cases peaked in the week to 2026-08-16 (640), fell to a 383 trough at
w/e 09-27 and have since been on a seven-week plateau at ~463–508/week (Rt ≈ 1.03) with no decline;
reported confirmed deaths peaked at 367 in the same week, fell to 192 by w/e 09-27, spiked to 285 at
w/e 10-25 and have reverted to ~261 (Rt ≈ 1.09 on the fits, but currently falling). No pharmaceutical
effect invoked.

### 3.2 Central paths

**Cases.** Trend-fitted values at w/e 11-01 (fit intercept + slope × last x):
4-point **508.8**, 5-point **502.4**, 6-point **521.9**, 7-point **507.0**, 8-point **482.4**,
9-point **467.7**; mean = 2990.2/6 = **498.4**. Observed/estimated level **499**.
Blend 0.6 × 499 + 0.4 × 498.4 = 299.4 + 199.4 = 498.8 → **base 499**.
Weekly ratios **1.000, 0.996, 0.991, 0.986** (flat first, mild steepening later: the 3–7-week fits are
all positive, the 8–9-week fits ~0/negative, so the near steps follow the short read and the far steps the
long read). Net 1.000 × 0.996 × 0.991 × 0.986 = **0.973217**; ln/4 = −0.027147/4 = −0.006787 →
**−0.68%/week average**.

| week ending | weekly case level | derivation |
|---|---|---|
| 2026-11-01 | 499 (est.) | 407 observed + 92 estimated Sunday; projection base 499 |
| 2026-11-08 | **499** | 499 × 1.000 |
| 2026-11-15 | **497** | 499 × 0.996 = 497.0 |
| 2026-11-22 | **492** | 497 × 0.991 = 492.5 |
| 2026-11-29 | **485** | 492 × 0.986 = 485.1 |

- **+1 `new` (8 days, 11-01 → 11-08) = 92 + 499 = 591.** +2 **497**; +3 **492**; +4 **485**.
- Cumulative: 10467 + 591 = **11058**; +497 = **11555**; +492 = **12047**; +485 = **12532**.
  Σ new = 591 + 497 + 492 + 485 = **2065** = 12532 − 10467 ✔.
- Daily sanity: 2065 / 29 days = **71.2/day** against the current 499/7 = 71.3/day — −0.1%, consistent
  with a −0.68%/wk path over a ~2-week midpoint ✔.

**Deaths — two routes, weighting unchanged from last run (the weighting that worked).**
*Route A (marginal CFR on the case path).* Observed same-interval CFR 0.460, 0.503, 0.455, **0.561**,
**0.523**; four-week robust 1000/1956 = **0.5112**; eight-week 1922/3873 = **0.4963**; latest Mon–Sat
block 216/407 = **0.531**. Adopted CFR path **0.520, 0.518, 0.515, 0.512** — a slow glide from just above
the four-week base back toward it, reflecting (b) above (growing pool, falling death share of outcomes).
→ 0.520 × 499 = **259.5**; 0.518 × 497 = **257.4**; 0.515 × 492 = **253.4**; 0.512 × 485 = **248.3**.
*Route B (direct death trend).* Fitted values at w/e 11-01: 4-point **272.0**, 5-point **269.6**,
6-point **274.1**, 7-point **266.0**, 8-point **249.6**, 9-point **241.7**; mean = 1573.0/6 = **262.2**.
Blend 0.6 × 261 + 0.4 × 262.2 = 156.6 + 104.9 = 261.5 → **base 261**; apply the same weekly ratios →
**261.0, 260.0, 257.6, 254.0**.
*Adopted = 0.40 A + 0.60 B*, then a uniform **−0.5% calibration haircut** (the only free adjustment, for
the +1 death overshoot of last round):
+1 103.8 + 156.6 = 260.4 → ×0.995 = 259.1 → **259**;
+2 103.0 + 156.0 = 259.0 → 257.7 → **258**;
+3 101.4 + 154.6 = 255.9 → 254.6 → **255**;
+4 99.3 + 152.4 = 251.7 → 250.5 → **250**.

- **+1 `new` (8 days) = 45 + 259 = 304.** +2 **258**; +3 **255**; +4 **250**.
- Cumulative: 5103 + 304 = **5407**; +258 = **5665**; +255 = **5920**; +250 = **6170**.
  Σ new = **1067** = 6170 − 5103 ✔.

**CFR coherence (all data-estimated).**
- Reported cumulative confirmed CFR at anchor **5103/10467 = 48.75%**, up from 48.59% (10-24).
- Forecast cumulative CFR path: 5407/11058 = **48.90%** → 5665/11555 = **49.03%** → 5920/12047 =
  **49.14%** → 6170/12532 = **49.23%**; drift **+0.12 pp/week**, slower than the +0.16 pp just observed
  and much slower than last run's assumed +0.28 pp.
- Forecast marginal CFR on the cumulative increments: 304/591 = **0.5144**; 562/1088 = **0.5165**;
  817/1580 = **0.5171**; 1067/2065 = **0.5167** — inside the observed same-interval range
  **0.455–0.561**, within 1 pp of the four-week base (0.5112), above the eight-week base (0.4963) and far
  below the outcome-split ceiling (0.6438). This is the single most consequential judgement in the file
  and it is stated as such: holding the eight-week 0.4963 instead would put +4 weekly deaths at ~241
  (≈ the lo30 of the adopted ladder); holding last week's 0.561 would put it at ~272 (≈ the hi20).
  **Last run this judgement sat at 0.554 and was ~7% too high; the cut to ~0.517 is the correction.**

### 3.3 Intervals — construction and how width changes across horizons

Both `new` and `cumulative` are read off **one joint predictive distribution** on the cumulative-increment
path: quantile = median × exp(σ·z) with **σ_up > σ_dn** (mild right skew), because (i) the counting
process is bounded below by zero, (ii) ~1012 suspects stand in isolation with the 07-22 event a
demonstrated release mechanism, and (iii) six of the last eight rounds landed above the median.
z: 5th −1.645, 10th −1.282, 15th −1.036, 20th −0.842, 25th −0.674, 30th −0.524, 35th −0.385, 40th −0.253,
45th −0.126, 50th 0, mirrored above.

Empirical calibration: sd of the last eight weekly log ratios is **0.1430** (cases; mean −0.0201) and
**0.1615** (deaths; mean −0.0070); adding trend uncertainty gives the +1 σ used below.

| target | +1 σ_dn/σ_up | +2 | +3 | +4 |
|---|---|---|---|---|
| cases, cumulative increment | 0.1700 / 0.1900 | 0.2050 / 0.2250 | 0.2350 / 0.2600 | 0.2600 / 0.2900 |
| cases, weekly `new` | (= +1 increment) | 0.2200 / 0.2400 | 0.2550 / 0.2800 | 0.2850 / 0.3150 |
| deaths, cumulative increment | 0.2000 / 0.2250 | 0.2400 / 0.2650 | 0.2750 / 0.3050 | 0.3050 / 0.3400 |
| deaths, weekly `new` | (= +1 increment) | 0.2600 / 0.2850 | 0.3000 / 0.3300 | 0.3350 / 0.3700 |

(Cases unchanged from last run; deaths narrowed by 0.005 at every cell — see change (iv) in the headline.)

Worked example (cases +1, median 591): lo90 = 591 × exp(−1.645 × 0.170) = 591 × exp(−0.279650) =
591 × 0.756076 = 446.8 → **447**; hi90 = 591 × exp(1.645 × 0.190) = 591 × 1.366906 = 807.8 → **808**;
lo50 = 591 × exp(−0.674 × 0.170) = 591 × 0.891741 = 527.0 → **527**;
hi50 = 591 × exp(0.674 × 0.190) = 591 × 1.136620 = 671.7 → **672**.
Cumulative = 10467 + each, so **+1 cumulative = anchor + +1 new at every quantile** by construction ✔
(10467 + 447 = 10914 … 10467 + 808 = 11275).
Worked example (deaths +3 cumulative increment, median 817): lo90 = 817 × exp(−1.645 × 0.275) =
817 × 0.636130 = 519.7 → **520** → cumulative 5103 + 520 = **5623**; hi90 = 817 × exp(1.645 × 0.305) =
817 × 1.651604 = 1349.4 → **1349** → **6452**.

**Why the widths move the way they do.**
1. *Cumulative increments widen with horizon* (case 90% band −24.4/+36.7% at +1 → −34.8/+61.1% at +4):
   trend uncertainty compounds; the realised rolling-7 case ratios over the last six weeks span
   0.79–1.21.
2. *Weekly `new` is relatively wider than the cumulative increment at the same horizon* (+4 new 90%:
   −37.5/+67.8% vs +4 increment −34.8/+61.1%): a single week is noisier than a four-week aggregate in
   which oscillation partly averages out. The record supports this — single weeks have moved ±30%, while
   successive four-week sums (1819, 1930, 1956) differ by ≤6%.
3. *Deaths are wider than cases at the same horizon and type* (σ + 0.030–0.045): roughly half the counts
   (more Poisson noise), a lumpier retrospective-confirmation arrival process, and a demonstrated 30%
   single-week excursion in the sample.
4. *The +1 band is the same width as last run's* despite one fewer uncorroborated day, because the +1
   window is again an **8-day bridge containing one estimated day** (Sunday 11-01) and because a corrupt
   published death cell appeared this week (event 4).

Daily-terms sanity: +4 case cumulative-increment lo90 1346 over 29 days = 46.4/day (−35% on the current
71.3/day, i.e. a sustained ≈−10.5%/week slide — the space left for an intervention or chain-depletion
effect that the repo does not record) and hi90 3327 = 114.7/day (+61%, the plateau breaking upward or a
backlog release landing). +4 weekly-new hi90 814 is **27% above the all-time weekly peak of 640** —
~5% mass on a frank resurgence past August, appropriate with Rt ≈ 1.03 and a growing active pool.

**Monotonicity checks (all ✔).** Case cumulative increments at every quantile: lo90 447/777/1073/1346;
lo50 527/948/1349/1733; median 591/1088/1580/2065; hi50 672/1266/1883/2511; hi90 808/1575/2423/3327.
Deaths: lo90 219/379/520/646; lo50 266/478/679/869; median 304/562/817/1067; hi50 354/672/1003/1342;
hi90 440/869/1349/1867. Cumulative levels therefore exceed the anchor (10467 / 5103) and are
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
| weekly level now (w/e 11-01) | **499** (6/7 observed + 92 est.) | **261** (6/7 + 45 est.) |
| last complete published week (10-25) | 508 | 285 |
| Mon–Sat 6-day block, last step | 412 → **407** (−1.2%) | 239 → **216** (−9.6%) |
| rolling-7 window, 10-25 → 10-31 | 508 → **503** (−1.0%) | 285 → **262** (−8.1%) |
| Mon–Sat 3/4/5/6-block log slopes | +2.3% / +3.1% / −0.1% / +2.6% per wk | **+9.5% / +7.3% / +5.1% / +5.5%** |
| Sunday-weekly 3/4/5/6/7/8/9-pt slopes | +1.3 / +2.7 / +1.4 / +4.4 / +2.6 / +0.1 / −1.3% | **+8.7 / +6.1 / +5.2 / +6.5 / +4.6 / +1.3 / −0.1%** |
| peak-to-now (11 wk) | 499/640 → −2.24%/wk | 261/367 → −3.05%/wk |
| trough-to-now (5 wk, from w/e 09-27) | 499/383 → **+5.4%/wk** | 261/192 → **+6.3%/wk** |
| Rt proxy = exp(2·slope) | **0.98 – 1.09**, central **1.03** | **1.00 – 1.19**, central **1.09** |
| latest-direction override | flat (−1.0%) | **falling (−9.3%/wk)** |
| batch artefact in the 6-day block? | no (max/mean 81/67.83 = 1.19) | not assessable — 10-30 missing, 10-31 carries a 2-day +77 |

`continued_trend` means **"the established medium-run regime persists"** — the shallow post-peak decline
that has governed each reported series since 2026-08-16 (cases −2.24%/wk, deaths −3.05%/wk over 11
weeks), i.e. a net change per week between the `peak_decline` boundary and −0.7%/week. This convention is
held unchanged from the last six runs so the files stay comparable, and the tension it creates is stated
explicitly: **the last five to seven weeks of the case series are flat, not declining, so the case median
path now sits on the `plateau` side of the CT/PL boundary at +1…+3 and only just inside `continued_trend`
at +4.** That is a genuine, reportable finding — the post-peak decline in cases has stopped — not an
artefact of the bin definition, and it is why `continued_trend` for cases falls this run (0.28/0.38/0.43/
0.48 against last run's 0.28/0.39/0.45/0.50) while `plateau` rises.
Death median net ratios (0.99234 / 0.98851 / 0.97701 / 0.95785) straddle the boundary: inside CT at
+1, +3 and +4, marginally inside PL at +2. The death forecast is therefore "the spike reverses and the
established shallow decline resumes", not "a new downward regime".

### 4.2 Bins, and the probabilities read off the Numbers distribution

Bins on the net change in the weekly level at +k versus now (cases **499**, deaths **261**).

- **`peak_decline` boundary = (steepest sustained three-week fall in this outbreak)^k.**
  Cases: w/e 09-06 (586) → 09-27 (383) = 0.653584; ln/3 = −0.141800 → **0.868**.
  Deaths: 276 → 192 = 0.695652; ln/3 = −0.120968 → **0.886**. Both unchanged — no steeper three-week
  fall was added this week (the steepest new candidate, deaths 284 → 224 over 09-13 → 10-04, gives 0.924).
- **`continued_trend` / `plateau` boundary = 0.993^k** (held): a net decline shallower than
  **0.7%/week** counts as the decline having stopped.
- **`plateau` / `reacceleration` boundary = 1 + c_k, c_k = 0.05 / 0.09 / 0.12 / 0.15** (structural prior,
  unchanged): a clear net upward move, widening with horizon.

| horizon | cases: PD < | CT | PL | RA > | deaths: PD < | CT | PL | RA > |
|---|---|---|---|---|---|---|---|---|
| +1 | 433.1 | 433.1–495.5 | 495.5–524.0 | 524.0 | 231.2 | 231.2–259.2 | 259.2–274.1 | 274.1 |
| +2 | 376.0 | 376.0–492.0 | 492.0–543.9 | 543.9 | 204.9 | 204.9–257.4 | 257.4–284.5 | 284.5 |
| +3 | 326.3 | 326.3–488.6 | 488.6–558.9 | 558.9 | 181.5 | 181.5–255.6 | 255.6–292.3 | 292.3 |
| +4 | 283.3 | 283.3–485.2 | 485.2–573.9 | 573.9 | 160.8 | 160.8–253.8 | 253.8–300.2 | 300.2 |

(499 × 0.868 / 0.753424 / 0.653972 / 0.567648 = 433.1 / 376.0 / 326.3 / 283.3;
499 × 0.993^k = 495.5 / 492.0 / 488.6 / 485.2; 499 × 1.05/1.09/1.12/1.15 = 524.0/543.9/558.9/573.9.
261 × 0.886 / 0.784996 / 0.695506 / 0.616218 = 231.2 / 204.9 / 181.5 / 160.8;
261 × 0.993^k = 259.2 / 257.4 / 255.6 / 253.8; 261 × 1.05/1.09/1.12/1.15 = 274.1/284.5/292.3/300.2.)

**The probabilities are the Numbers predictive mass in each bin — not free-hand**, read by linear
interpolation along the whole 19-point ladder, never from the median alone.
At +2/+3/+4 the Numbers weekly-`new` ladder **is** the weekly level. At **+1 the Numbers ladder is an
8-day bridge**, so it is scaled to the weekly level by the median share of the forecast week in the
bridge: cases 499/591 = **0.844332**, deaths 259/304 = **0.851974**. (Scaling, rather than subtracting a
fixed Sunday, preserves relative spread; it slightly overstates the weekly level's dispersion because the
Sunday is partly pinned by the week-to-date — stated as the approximation it is.)

*Worked example — cases +1.* Scaled ladder (5th…95th): 377.4, 401.1, 418.8, 432.3, 445.0, 456.8, 467.8,
477.9, 488.0, **499.0**, 510.8, 523.5, 537.0, 551.4, 567.4, 586.0, 607.9, 636.6, 682.2.
P(level < 433.1) = 20 + 5 × (433.1 − 432.3)/(445.0 − 432.3) = 20 + 0.31 = **20.32%** → `peak_decline`.
P(< 495.5) = 45 + 5 × 7.5/11.0 = **48.41%** → `continued_trend` = 0.4841 − 0.2032 = **0.2809**.
P(< 524.0) = 60 + 5 × 0.5/13.5 = **60.19%** → `plateau` = 0.1178; `reacceleration` = **0.3982**.
Raw sum 1.0001 ✔ (rounding).

*Worked example — deaths +1.* Scaled ladder: 186.6, 200.2, 210.4, 218.9, 226.6, 233.4, 239.4, 246.2,
252.2, **259.0**, 266.7, 274.3, 282.9, 291.4, 301.6, 312.7, 327.2, 345.9, 374.9.
P(< 231.2) = 25 + 5 × 4.6/6.8 = **28.38%**; P(< 259.2) = 50 + 5 × 0.2/7.7 = **50.13%**;
P(< 274.1) = 55 + 5 × 7.4/7.6 = **59.87%** → PD 0.2838, CT 0.2175, PL 0.0974, RA 0.4013.

*Worked example — cases +4.* Ladder 303, 337, 361, 382, 400, 418, 435, 451, 468, **485**, 505, 525, 548,
572, 600, 632, 672, 726, 814. P(< 283.3) = 5 − 5 × (303 − 283.3)/34 = **2.10%** (extrapolated below the
5th percentile on the lo90–lo80 gap); P(< 485.2) = 50 + 5 × 0.2/20 = **50.05%**;
P(< 573.9) = 70 + 5 × 1.9/28 = **70.34%** → PD 0.0210, CT 0.4795, PL 0.2029, RA 0.2966.

**DRC cases**

| horizon | raw (PD, CT, PL, RA) | continued_trend | reacceleration | plateau | peak_decline | any_substantial_change |
|---|---|---|---|---|---|---|
| +1 | 0.2032, 0.2809, 0.1178, 0.3982 | 0.28 | 0.40 | 0.12 | 0.20 | 0.72 |
| +2 | 0.1024, 0.3798, 0.1646, 0.3532 | 0.38 | 0.35 | 0.17 | 0.10 | 0.62 |
| +3 | 0.0552, 0.4342, 0.1854, 0.3252 | 0.43 | 0.33 | 0.19 | 0.05 | 0.57 |
| +4 | 0.0210, 0.4795, 0.2029, 0.2966 | 0.48 | 0.30 | 0.20 | 0.02 | 0.52 |

(Cut points: +2 P(<376.0) = 10.24%, P(<492.0) = 48.21%, P(<543.9) = 64.68%;
+3 P(<326.3) = 5.52%, P(<488.6) = 48.94%, P(<558.9) = 67.48%.)

**DRC deaths**

| horizon | raw (PD, CT, PL, RA) | continued_trend | reacceleration | plateau | peak_decline | any_substantial_change |
|---|---|---|---|---|---|---|
| +1 | 0.2838, 0.2175, 0.0974, 0.4013 | 0.22 | 0.40 | 0.10 | 0.28 | 0.78 |
| +2 | 0.1895, 0.3068, 0.1378, 0.3659 | 0.31 | 0.36 | 0.14 | 0.19 | 0.69 |
| +3 | 0.1289, 0.3739, 0.1561, 0.3412 | 0.37 | 0.34 | 0.16 | 0.13 | 0.63 |
| +4 | 0.0942, 0.4216, 0.1748, 0.3093 | 0.42 | 0.31 | 0.18 | 0.09 | 0.58 |

(Cut points: +2 P(<204.9) = 18.95%, P(<257.4) = 49.63%, P(<284.5) = 63.41%;
+3 P(<181.5) = 12.89%, P(<255.6) = 50.27%, P(<292.3) = 65.89%;
+4 P(<160.8) = 9.42%, P(<253.8) = 51.58%, P(<300.2) = 69.07%.)

Every row sums to 1.00; `continued_trend + any_substantial_change = 1` and
`any = plateau + peak_decline + reacceleration` at every horizon ✔. Rounding is by **largest remainder**
on the ×100 values; all adjustments are 0.01. Cases: +1 PD 20.32→20, CT 28.09→28, PL 11.78→12,
RA 39.82→40; +2 floors 10/37/16/35 = 98, top-two remainders CT (0.976) and PL (0.462) rounded up →
10/38/17/35; +3 floors 5/43/18/32 = 98, top two PL (0.539) and RA (0.523) → 5/43/19/33 (note PD 5.52
stays at 0.05 under largest remainder); +4 floors 2/47/20/29 = 98, top two CT (0.95) and RA (0.661) →
2/48/20/30. Deaths: +1 floors 28/21/9/40 = 98, top two CT (0.748) and PL (0.738) → 28/22/10/40;
+2 floors 18/30/13/36 = 97, top three PD (0.95), PL (0.784), CT (0.675) → 19/31/14/36; +3 floors
12/37/15/34 = 98, top two PD (0.885) and PL (0.612) → 13/37/16/34; +4 floors 9/42/17/30 = 98, top two
RA (0.933) and PL (0.484) → 9/42/18/31.

**Reading the pattern.**
- `continued_trend` **rises** with horizon for both metrics (cases 0.28 → 0.48) and `peak_decline` falls.
  This is arithmetic, not a change of view: at +1 the CT bin spans only 433.1–495.5 (net −13% to −0.7%),
  a window a single week's ±15% oscillation overshoots easily; at +4 it spans 283.3–485.2 and covers
  nearly half the mass. Point-in-time probabilities need not be monotone, and here they are strongly
  non-monotone ✔.
- **`reacceleration` is the largest single bin at +1 for *both* metrics (0.40 each)**, and for cases it is
  the largest bin at every horizon except +4. For cases the mechanism is that "now" (499) sits exactly on
  the +1 median, so the RA boundary is only 5.0% above the median and ~40% of the ladder clears it; the
  in-repo support is seven flat weeks, positive 3–7-point slopes, +5.4%/wk from the 09-27 trough, and a
  growing active pool. For deaths the RA boundary (274.1) sits 5.8% above the median (259), much closer
  than last run's 11.6%, because the median has been *cut* while "now" fell with it.
- **`peak_decline` for deaths at +1 falls sharply, 0.38 → 0.28** — the mirror of last run. The driver is
  mechanical: last week "now" was an elevated 287 against a median of 270 (a 6% gap below), so a large
  slice of the ladder sat below the PD boundary; this week "now" is 261 against a median of 259 (a 0.8%
  gap), so the PD boundary sits 10.7% below the median and much less mass clears it. It does **not** mean
  a lower chance the death epidemic is ending; it means the reversion the PD bin was pricing has already
  happened.
- `peak_decline` for **cases** is now very small far out (0.05 at +3, 0.02 at +4). With the case curve
  flat for seven weeks and the median path declining only 0.68%/wk, a sustained ≥13%/wk fall sustained for
  four weeks is a genuinely remote scenario on this evidence. If a new intervention were deployed inside
  the window (nothing in the repo records one), this bin would be the one that is too small — stated as
  the main model risk in this deliverable.
- **Reporting artefacts can move these regimes** — they are defined on the *reported* series. A partial
  release from the ~1012 standing suspect pool (§3.1 c) would push mass out of PD into PL/RA at every
  horizon; a further shift in the Sat/Sun reporting split across a week boundary can move a single week's
  level by several per cent with no change in transmission. The Sunday factor adopted in §3.1 (1.35/1.25)
  is itself a judgement that directly sets "now" and therefore every bin boundary: had 1.20 been kept,
  "now" would be 489 cases / 259 deaths and all case boundaries would shift down ~2%.
- **Death `any` ≥ case `any` at every horizon** (0.78/0.69/0.63/0.58 vs 0.72/0.62/0.57/0.52), because the
  death bands are wider and the death PD boundary is shallower (0.886 vs 0.868).

---

## 5. Deliverable 3 — Spillover

**Evidence used.**
1. *Realised precedent (in-repo).* 15 of Uganda's 20 cases are `imported_cases` and 5 are `local_cases` —
   cross-border spread from DRC has already happened and produced onward generations (5/15 = 0.33 at
   national level).
2. *Base rate (in-repo).* Across 24.3 weeks (2026-05-14 → 2026-10-31 = 170 days) in which DRC reached
   10467 confirmed cases, **exactly one** neighbour recorded a case (Uganda), all importations in the
   first ~6 weeks; Uganda's last case was 2026-06-21, i.e. **132 days** before the anchor and **135 days
   (19.29 weeks)** before the cutoff. **Eight of nine neighbours have recorded no case in ~24 weeks.**
3. *Force of infection (in-repo).* The four-week post-cutoff forecast increment is **1902** against last
   run's 1855 (ratio **1.0253**); the neighbour case-free base lengthened from 18.3 to 19.29 weeks
   (ratio **0.9487**). Product **0.9727**, rounded up to **×0.98** (the growing active pool, §3.1 b,
   argues against a full cut). Per-neighbour +4 importation probabilities are therefore **cut 2%** —
   the first downward scaling in this run series.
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
2026-07-27 and measures only the DRC→Uganda direction. Uganda's own feed is **98 days stale**, so a Uganda
event since late July would be invisible here — the single largest unquantifiable risk in this
deliverable, now two weeks larger again.

**Construction.** The event window starts at the cutoff (2026-11-03T00:00Z), spanning **5 / 12 / 19 / 26
days** to +1/+2/+3/+4. A +4 cumulative importation probability is set per neighbour, then scaled back to
+1…+3 in proportion to the cumulative forecast DRC incidence **inside** the event window. From §3.2 the
anchor→horizon case increments are 591 / 1088 / 1580 / 2065, of which the two pre-cutoff days (Sun 11-01
≈ 92 and Mon 11-02 ≈ 499/7 ≈ 71, total **163**) are removed: **428 / 925 / 1417 / 1902**, giving fractions
428/1902 = **0.22503**, 925/1902 = **0.48633**, 1417/1902 = **0.74500**, **1.00000**. This makes the
spillover CSV a mechanical function of the Numbers CSV.

**Uganda is set from its own record, then cross-checked against that scaling.** Nine distinct case-arrival
days occurred in outbreak weeks 1–6, then **zero in the following 19.29 weeks**; a Jeffreys-style weekly
point estimate is 0.5/19.29 = **0.026/week**. Last run's adopted hazard 0.051/week × 0.9727 = 0.0496 →
**0.050/week adopted**. Cumulative hazard H = 0.050 × days/7 → 0.035714, 0.085714, 0.135714, 0.185714;
P(≥1) = 1 − e^(−H) = **0.035, 0.082, 0.127, 0.169**. The incidence-fraction route gives 0.178 × 0.98 =
**0.174** at +4. Reconciled by adopting **+4 = 0.172**, then scaling: +1 = 0.172 × 0.22503 = **0.039**;
+2 = 0.172 × 0.48633 = **0.084**; +3 = 0.172 × 0.74500 = **0.128**. The two views agree to within **0.004**
at every horizon.

| neighbour | rationale (structural prior where noted) | imported +4 | f_max = P(onward \| imported) |
|---|---|---|---|
| Uganda | the only neighbour with realised importation; 7 PoEs / 4357 passengers per day from the two epicentre provinces; 19 weeks case-free with 98.8% contact-tracing completion | **0.172** | 0.30 (evidenced: 5/15 = 0.33, damped for demonstrated tracing) |
| Rwanda | direct Nord-Kivu/Sud-Kivu border, densest formal traffic; strong response capacity partly offsets | 0.071 | 0.25 |
| South Sudan | borders NE DRC (Ituri/Haut-Uele); weak surveillance, high informal movement | 0.061 | 0.45 |
| Burundi | Sud-Kivu border, dense movement | 0.046 | 0.35 |
| Tanzania | lake/land border, lower-volume corridors | 0.031 | 0.35 |
| Central African Republic | northern DRC border, remote, weak capacity | 0.022 | 0.45 |
| Republic of the Congo | western DRC / Kinshasa–Brazzaville corridor, far from the inferred epicentre | 0.022 | 0.32 |
| Zambia | southern DRC border, far from the epicentre | 0.020 | 0.30 |
| Angola | south-western DRC border, farthest | 0.015 | 0.30 |

Scaling arithmetic (example, Rwanda): +1 = 0.071 × 0.22503 = 0.015977 → **0.016**;
+2 = 0.071 × 0.48633 = 0.034529 → **0.035**; +3 = 0.071 × 0.74500 = 0.052895 → **0.053**; +4 **0.071**.

**`ANY_NEIGHBOUR` dependence assumption.** The dominant common driver — DRC incidence near the borders —
is already shared, because every neighbour's probability is scaled by the *same* Numbers path. Conditional
on that path, residual cross-border events are treated as **independent**, so ANY = 1 − ∏(1 − p_i).
Correlated shocks (one large movement event) would push ANY toward max_i p_i; the bound check confirms
the result stays well inside the admissible range.

| horizon | ∏(1 − p_i) | ANY imported | max_i p_i | Σ_i p_i | bounds hold |
|---|---|---|---|---|---|
| +1 | 0.900211 | **0.100** | 0.039 | 0.104 | ✔ |
| +2 | 0.794231 | **0.206** | 0.084 | 0.225 | ✔ |
| +3 | 0.702044 | **0.298** | 0.128 | 0.341 | ✔ |
| +4 | 0.615543 | **0.384** | 0.172 | 0.460 | ✔ |

(+4 product: 0.828 × 0.929 = 0.769212; × 0.939 = 0.722290; × 0.954 = 0.689065; × 0.969 = 0.667704;
× 0.978 = 0.652014; × 0.978 = 0.637670; × 0.980 = 0.624917; × 0.985 = **0.615543**.)

**`local_transmission` = imported × f_max × lag_k**, with lag_k = (0.40, 0.65, 0.84, 1.00) for the
5/12/19/26-day windows, reflecting the ~1–2 week delay to a detectable second generation (structural
prior). Worked examples: Uganda +3 = 0.128 × 0.30 × 0.84 = 0.032256 → **0.032**; South Sudan +4 =
0.061 × 0.45 × 1.00 = 0.02745 → **0.027**; Angola +1 = 0.003 × 0.30 × 0.40 = 0.00036 → **0.001**
(floored to stay interior). `ANY_NEIGHBOUR` local by the same product formula on the rounded
per-neighbour locals: +1 **0.016** (Σ 0.016, max 0.005 ✔), +2 **0.046** (Σ 0.047, max 0.016 ✔),
+3 **0.090** (Σ 0.094, max 0.032 ✔), +4 **0.143** (Σ 0.152, max 0.052 ✔).

`local ≤ imported` and non-decreasing across +1…+4 hold for every entity at every horizon; no probability
is 0.000 or 1.000 (minimum 0.001, maximum 0.384).

---

## 6. Deliverable 4 — Underreporting (present-state nowcast at 2026-10-31, no horizons)

The target is the share of **true** cases (by symptom onset) and deaths (by date of death) up to the
anchor that is **never** reported as confirmed. Reports still pending belong to §7.

**Signal 1 — observed-vs-expected CFR: mildly favourable this run, reversing last run's adverse read.**
Reported confirmed CFR = 5103/10467 = **48.75%**, still rising but at +0.16 pp against +0.41 pp last week.
Outcome-based 5103/(5103 + 2824) = **64.38%**, down a touch from 64.45%. The six-day marginal ratio fell
from the series record **0.580** to **0.531**. At an unchanged true CFR, a *decelerating* reported CFR
means case ascertainment has stopped losing ground to death ascertainment. The only in-repo
counterfactual for a well-ascertained, early-detected BDBV cohort remains Uganda: **2/20 = 10%**
(3525 tests for 20 confirmed = 176 tests per case); the DRC-vs-Uganda gap cannot plausibly be all care
quality.

**Signal 2 — community deaths / retro-confirmation: unchanged, adverse.** The single-day +236 confirmed
deaths on 2026-07-22 (64% of that day's +369 cases) remains direct evidence of a standing pool of deaths
not confirmed when they occurred. `national_cumulative_suspected_deaths` was last populated 2026-07-11
(value 91) — the suspected-death channel has now been dark for **112 days (16.0 weeks)**.

**Signal 3 — testing / lab backlog: still cannot assess; ~88 days stale.**
`national_suspected_cases_under_investigation` has no reading after **2026-08-04/05**. Its ratio to
cumulative confirmations **cannot be read as ascertainment improving**, because the numerator is frozen.

**Signal 4 — care-seeking / isolation access: partially recovering, after last run's deterioration.**
Weekly means of `national_suspected_cases_in_isolation`: 953.1 (w/e 10-11) → 917.1 (w/e 10-18) →
1052.8 (six days to 10-24) → **1011.7** (six days 10-26…10-31: 999, 936, 1052, 1101, 1002, 980 = 6070/6),
i.e. **−3.9%**, with the week's peak (1101) below the 10-22 record (1130). Suspects per unit of weekly
confirmed incidence 2.13 → **2.03**; against ~71.3 confirmations/day that is **14.2 days' worth** (was
14.9, but 13.2 in early October). Throughput improved but has not returned to its early-October level —
so the case reporting rate is restored only **partly**.

**Signal 5 — contact follow-up: could not assess for DRC.** DRC reports no contact-tracing completeness
in this feed; Uganda's 98.8% figure is 98 days stale. The absence of the DRC metric is itself a
surveillance-completeness gap.

**Signal 6 — publication-pipeline stability: mixed.** Favourable: the mirror reaches **2026-10-29**, so
only **two** days (10-30, 10-31) are INSP-only, against three last run; no new parser conflict;
`outdated_INSP_reports.csv` logged **no new supersession** (still 5 rows). Adverse: a **demonstrably
corrupt published death value** for 10-30 (5372, impossible against 5026/5103; see Headline event 4).
Net: **neutral** — the band is not narrowed.

**Triangulation → one reporting-rate distribution per metric.** Signal 4 has moved back toward favourable
and Signal 1 no longer shows cases losing ground; Signals 2, 3 and 5 are unchanged in substance and one
week staler; Signal 6 is neutral. Separately, the reversion of the death surge is weak evidence that the
10-19…10-25 excursion was retro-confirmation of previously-unconfirmed deaths *landing*, which slightly
shrinks the standing never-confirmed death pool. Net: **restore part of last run's case cut**, **nudge
the death median up**, and **narrow the case 90% band slightly** (last week's isolation reversal has
partly unwound, which is mild evidence it was noise).

| metric | reporting_rate median | 50% band | 90% band | underreporting_rate median | underreporting_factor median |
|---|---|---|---|---|---|
| DRC cases | **0.452** (was 0.448) | 0.377–0.546 | 0.269–0.682 | **0.548** | **2.21** |
| DRC deaths | **0.627** (was 0.625) | 0.543–0.713 | 0.423–0.836 | **0.373** | **1.59** |

Ladders are linear in z about the median with σ_dn = 0.1110 / σ_up = 0.1400 (cases; was 0.1130/0.1420)
and σ_dn = 0.1240 / σ_up = 0.1270 (deaths; unchanged); e.g. cases lo90 = 0.452 − 1.645 × 0.1110 =
0.452 − 0.182595 = **0.269**, hi90 = 0.452 + 1.645 × 0.1400 = 0.452 + 0.230300 = **0.682**; deaths lo90 =
0.627 − 1.645 × 0.1240 = **0.423**, hi90 = 0.627 + 1.645 × 0.1270 = **0.836**.
Deaths remain better ascertained than cases (fatal cases are conspicuous and Signal 2 shows they are
eventually retro-confirmed); the 16-week blackout of the suspected-death channel argues for a deeper cut,
but it is priced in the wide 90% band rather than the median.

**Implied true CFR** = reported marginal CFR × (rr_cases / rr_deaths) = ratio 0.452/0.627 = **0.720893**.
On the eight-week marginal (0.4963): 0.4963 × 0.720893 = **0.3578 → 35.8%**. On the four-week (0.5112):
0.5112 × 0.720893 = **0.3685 → 36.9%**. Central **≈ 36.3%**. Prior runs: 36.0, 35.7, 35.7, 35.6, 34.6,
34.8, 35.7, 35.3, 35.3, 35.8 — now **35.8–36.9%**, still **stable within ~2 pp across eleven runs** ✔.
~36% for BDBV with saturated care sits sensibly between Uganda's well-managed 10% and the reported
confirmed-cohort 48.8% / 64.4%. This is the quantitative link to the CFR path in §3.2.

**Transforms are exact and quantile-consistent.** `underreporting_rate` quantiles are the mirrored
reporting-rate quantiles (lo90_u = 1 − hi90_r etc.); `underreporting_factor` quantiles are the
inverted-and-mirrored ones (lo90_f = 1/hi90_r, hi90_f = 1/lo90_r). Spot checks: 1 − 0.682 = 0.318 ✔;
1 − 0.452 = 0.548 ✔; 1 − 0.269 = 0.731 ✔; 1 − 0.836 = 0.164 ✔; 1 − 0.423 = 0.577 ✔;
1/0.682 = 1.4663 → 1.47 ✔; 1/0.452 = 2.2124 → 2.21 ✔; 1/0.269 = 3.7175 → 3.72 ✔;
1/0.627 = 1.5949 → 1.59 ✔; 1/0.836 = 1.1962 → 1.20 ✔; 1/0.423 = 2.3641 → 2.36 ✔.
Medians map to medians; no reporting_rate reaches 1.000 (maximum 0.836); all three quantities are monotone
transforms of the single reporting-rate distribution ✔.

---

## 7. Deliverable 5 — Late reporting (cohort week ending 2026-11-01)

This is the **recoverable** part of the shortfall; §6 is the permanent part. Together they partition the
missing reports, so `still_unreported_+4` ≥ the §6 `underreporting_rate`, the small excess being backfill
landing after +4.

**Structural note — calendar truncation again.** The cohort week is Mon 2026-10-26 → Sun 2026-11-01 and
the data end on Saturday 2026-10-31, so **6 of 7 days are observed**, exactly as last run. Both
`unreported_this_week` values therefore carry the same weekend-completion component as last week and move
only slightly (cases 0.706 → 0.708; deaths 0.593 → 0.589).

**Prior-run validation of this deliverable.** Last run's cohort week (w/e 10-25) is now fully published,
so its calendar component can be scored directly: the adopted Sunday completion was 82 cases / 48 deaths
against realised **96 / 46**. The case completion was 15% low (the third consecutive run in which the
Sunday factor was understated), the death completion 4% high. The factor is raised accordingly (§3.1:
1.35 / 1.25). The occurrence-date delay component cannot be scored, because the INSP series is cumulative
by *report* date and no restatement has been logged (`outdated_INSP_reports.csv` unchanged at 5 rows).

**DRC delay shape (from the data), and what changed this week.**
- The 07-22 event added +369 cases on a clean base of ~78/day → ≈291 retrospective cases ≈ 3.7 clean days
  ≈ **0.53 of a clean week**; and +236 deaths on a clean base of ~39/day → ≈197 retrospective deaths
  ≈ 5.1 clean days ≈ **0.72 of a clean week**. The retrospective uplift is proportionally larger for
  deaths than for cases; the asymmetry is carried below.
- **No retrospective restatement this week.** Because the INSP series is cumulative **by report date**, a
  case with onset in week W confirmed in W+1 increments W+1's cumulative rather than restating W's, so
  occurrence-date late attribution is structurally invisible and must be sized indirectly.
- Indirect sizing, and the change this week: **~1012 suspects held against ~71.3 confirmations/day ≈ 14.2
  days' worth** (last run ~14.9), ratio to weekly incidence 2.03 (was 2.13). Using the same linear map as
  last run (ratio 1.89 → ×1.24; 2.13 → ×1.27, i.e. +0.125 per unit of ratio), ratio 2.03 gives
  1.24 + 0.125 × 0.14 = 1.2575 → `R_ever` multiplier **×1.26** for cases (was ×1.27). The death
  multiplier is **cut from ×1.28 to ×1.26**: the standing retrospective-death pool visibly *discharged*
  into the 10-19…10-25 surge and the channel has since reverted, so less is left to arrive.

**DRC cases arithmetic.**
- R_now (reported so far for the cohort week) = 10467 − 10060 = **407** (6 of 7 days).
- Calendar-complete = 407 + 92 = **499** (§3.1 Sunday factor 1.35).
- R_ever (eventual reported for that occurrence week) = 499 × **1.26** = 628.7 → **629**. Counterweight
  keeping it below the 07-22 precedent of ×1.53: a monotone, double-sourced series through 10-29.
- T (true cases occurring in that week) = R_ever / permanent reporting rate = 629 / 0.452 = 1391.6 →
  **1392**.
- `unreported_this_week` = 1 − R_now/T = 1 − 407/1392 = 1 − 0.292385 = 0.707615 → **0.708**.
- Permanent shortfall = 1 − 0.452 = **0.548** (= §6's `underreporting_rate`).
  `still_unreported_+4` = **0.566** (0.018 above the floor = the post-+4 tail; trimmed from 0.019 because
  the suspect pool eased, so slightly less backfill lands after four weeks).
- Total recoverable within 4 weeks = 0.708 − 0.566 = **0.142**.
- Split **62/22/10/6%** (structural prior, held from last run; front-loaded because the Sunday calendar
  gap closes within days and sits inside the +1 week):
  0.142 × 0.62 = 0.08804; × 0.22 = 0.03124; × 0.10 = 0.01420; × 0.06 = 0.00852 →
  **0.088, 0.031, 0.014, 0.009** (sum 0.142 exactly).
- Recursion: 0.708 − 0.088 = 0.620 → −0.031 = 0.589 → −0.014 = 0.575 → −0.009 = **0.566** ✔ (≥ 0.548 ✔).

**DRC deaths arithmetic.**
- R_now = 5103 − 4887 = **216** (6 of 7 days; the missing 10-30 cell does not affect this, because the
  10-31 cumulative contains both days).
- Calendar-complete = 216 + 45 = **261** (§3.1 Sunday factor 1.25).
- R_ever = 261 × **1.26** = 328.9 → **329**.
- T = 329 / 0.627 = 524.7 → **525**.
- `unreported_this_week` = 1 − 216/525 = 1 − 0.411429 = 0.588571 → **0.589**.
- Permanent shortfall = 1 − 0.627 = **0.373**; `still_unreported_+4` = **0.390** (tail 0.017).
- Recoverable = 0.589 − 0.390 = **0.199** — still much larger than for cases (0.142), the correct
  asymmetry: the death channel carries the bigger retrospective-confirmation component, even after the
  multiplier cut.
- Split **60/23/11/6%** → 0.11940, 0.04577, 0.02189, 0.01194 → **0.119, 0.046, 0.022, 0.012**
  (sum 0.199 exactly).
- Recursion: 0.589 − 0.119 = 0.470 → −0.046 = 0.424 → −0.022 = 0.402 → −0.012 = **0.390** ✔ (≥ 0.373 ✔).

**Signals that could not be assessed.** There is no line-list, no onset-date or death-date distribution
and no reporting-delay distribution anywhere in the repo, so the *shape* of the delay (fast lab catch-up
vs dragged backlog) is inferred only from the 07-22 batch precedent and the isolation-stock ratio — both
indirect. The ~88-day-dark investigation queue means the size of the confirmable-but-unconfirmed pool is
unknown. The split percentages are **structural priors**. The factor that could not be sized last week —
how much of the death surge was delayed reporting of earlier deaths — is now *partly* resolved by its
reversion (the surge-and-revert pattern is what a discharged backlog looks like), which is the evidence
behind the death multiplier cut; the residual uncertainty is still carried in the left tail.

**Quantiles.** Derived from scenarios varying (i) the `R_ever` multiplier (cases 1.12–1.46, deaths
1.14–1.46), (ii) the permanent reporting rate across its §6 90% range, and (iii) the front-load share
(50–72%). Corner scenarios framing the case 90% range: *low* (×1.12 → 559, rr 0.682 → T 820) →
1 − 407/820 = **0.504**; *high* (×1.46 → 729, rr 0.269 → T 2710) → 1 − 407/2710 = **0.850**. Adopted 90%
band **[0.550, 0.842]** (corners are joint extremes and are not used as the 5th/95th percentiles).
Deaths: *low* (×1.14 → 298, rr 0.836 → T 357) → 1 − 216/357 = **0.395**; *high* (×1.46 → 381, rr 0.423 →
T 901) → 1 − 216/901 = **0.760**; adopted **[0.436, 0.742]**. Ladders are linear in z with
σ_dn = (median − lo90)/1.645 and σ_up = (hi90 − median)/1.645: cases **0.096049 / 0.081459**;
deaths **0.093009 / 0.093009** (symmetric this run, because the death corner scenarios came out
symmetric about the median).

`late_report_fraction` ladders are lognormal multiples of their medians with the common multiplier set
(lo90 ×0.280, lo80 ×0.371, lo70 ×0.449, lo60 ×0.521, lo50 ×0.594, lo40 ×0.667, lo30 ×0.742, lo20 ×0.822,
lo10 ×0.907, hi10 ×1.066, hi20 ×1.137, hi30 ×1.215, hi40 ×1.304, hi50 ×1.407, hi60 ×1.532, hi70 ×1.690,
hi80 ×1.914, hi90 ×2.300) — the same wide, right-skewed shape as previous runs, reflecting that the
*timing* of backfill is far more uncertain than its total. Example (cases +1, median 0.088):
lo90 = 0.088 × 0.280 = 0.02464 → **0.025**; hi90 = 0.088 × 2.300 = 0.2024 → **0.202**.

`still_unreported_fraction` at quantile q is `unreported(q) − c_k × R_tot × f(q)`, where
R_tot = 0.142 (cases) / 0.199 (deaths); the cumulative recoverable amounts c_k × R_tot are
(0.088, 0.119, 0.133, 0.142) for cases and (0.119, 0.165, 0.187, 0.199) for deaths; and f(q) scales the
recoverable total across scenarios (larger when the permanent rate is high, i.e. at the low end of
`unreported`): cases f = 1.30, 1.22, 1.16, 1.12, 1.08, 1.05, 1.03, 1.02, 1.01, 1.00, 0.99, 0.98, 0.97,
0.95, 0.93, 0.90, 0.87, 0.80, 0.72 across lo90 → hi90; deaths f = 1.20, 1.15, 1.11, 1.08, 1.06, 1.04,
1.025, 1.015, 1.008, 1.00, 0.992, 0.984, 0.975, 0.962, 0.948, 0.928, 0.906, 0.875, **0.830**
(the hi90 entry trimmed from 0.835 so that `still_unreported_+4` stays ≥ the §6 `underreporting_rate` at
that quantile: 0.742 − 0.199 × 0.830 = 0.577 ≥ 0.577; with 0.835 it would have been 0.576 < 0.577).
Worked example (cases, median column): still_+1 = 0.708 − 0.088 = **0.620**; still_+4 = 0.708 − 0.142 =
**0.566** ✔. (Deaths lo90 +1: 0.436 − 0.119 × 1.20 = 0.436 − 0.1428 = **0.293**.)
Because the quantiles come from scenarios rather than from differencing, the identities hold **exactly at
the medians** and only approximately elsewhere, as the brief allows — but at **every** quantile level
`still_unreported` is non-increasing in k and ≤ `unreported_this_week`, verified row by row (cases lo90:
0.550 ≥ 0.436 > 0.395 > 0.377 > 0.365; cases hi90: 0.842 ≥ 0.779 > 0.756 > 0.746 > 0.740; deaths lo90:
0.436 ≥ 0.293 > 0.238 > 0.212 > 0.197; deaths hi90: 0.742 ≥ 0.643 > 0.605 > 0.587 > 0.577).
All fractions lie in [0, 1] ✔. `horizon_week_ending` (11-08, 11-15, 11-22, 11-29) is identical to the
numbers/turning-points/spread `horizon_date` values at the same +k ✔, and horizon 0 carries
`current_week_ending` 2026-11-01.

Median identities: cases 0.088 + 0.031 + 0.014 + 0.009 + 0.566 = **0.708** ✔;
deaths 0.119 + 0.046 + 0.022 + 0.012 + 0.390 = **0.589** ✔.

---

## 8. Cross-deliverable coherence

1. **Numbers ↔ turning points.** The regime probabilities are computed from the **same predictive
   distribution** as Numbers, by mapping each horizon's 19-point ladder through the bin boundaries and
   interpolating — never by classifying the median alone. At +2/+3/+4 the Numbers weekly-`new` ladder *is*
   the weekly level; at +1 it is the 8-day bridge, scaled by the median forecast-week share (cases
   0.844332, deaths 0.851974), with the approximation stated in §4.2. At cases +1 the median (499) sits
   just inside `plateau`, yet `peak_decline` still gets 0.20 because 20.3% of the ladder lies below 433.1
   and `reacceleration` gets 0.40 because 39.8% lies above 524.0. Every row sums to 1.00 and every
   `any_substantial_change` is the exact sum of its three components ✔. The shift versus last run is
   driven entirely by the Numbers shift: the case path moved from 494 → 489/486/480/470 (−4.9% net) to
   499 → 499/497/492/485 (−2.8% net), and the death path from 287 → 270/269/265/259 to
   261 → 259/258/255/250 (a 9% lower level with a similar −4% net slope). That is why the death
   `peak_decline` bin falls (0.38 → 0.28 at +1) while `reacceleration` rises (0.32 → 0.40).
2. **Numbers ↔ underreporting.** Numbers forecast *reported* counts, so ascertainment enters them only
   through **changes** in reporting over the window. **Stable ascertainment is assumed in-window**: no
   drift in the reporting rate is built into the medians, so the §6 revision (cases 0.448 → 0.452)
   changes the *interpretation* of the counts, not the counts. The joint reading is now more comfortable
   than last week: the isolation stock fell 3.9% *and* confirmations stayed flat, which is what constant
   ascertainment on flat true incidence looks like — whereas last week's pattern (pool up 14.8%,
   confirmations flat) was ambiguous between constant ascertainment on rising incidence and falling
   ascertainment. The case-vs-death ascertainment gap (0.452 vs 0.627, ratio 0.721) is exactly what turns
   the reported marginal CFR of 0.496–0.511 into a true CFR of **35.8–36.9%** — within ~2 pp of all ten
   previous runs — and §3.2's forecast marginal CFR path (0.5144 → 0.5167) interpolates the *observed*
   0.531 (latest six-day block) and 0.4963 (eight-week base), not an assumed improvement. The residual
   possibility that the ~1012 standing suspect pool is released into confirmations is priced into the
   **right tail** of §3.3 (+4 case hi90 3327, 61% above today's daily rate), not into the median.
3. **Late reporting ↔ underreporting.** The two partition the missing reports and do not double count:
   `unreported_this_week` is the total shortfall for the cohort week, the §6 `underreporting_rate` is the
   permanent floor, the recoverable backfill is the difference. `still_unreported_+4` ≥
   `underreporting_rate` in both metrics by a deliberately small tail — cases 0.566 vs 0.548 (+0.018);
   deaths 0.390 vs 0.373 (+0.017) — and the inequality holds at **every** quantile level (cases lo90
   0.365 vs 0.318; hi90 0.740 vs 0.731; deaths lo90 0.197 vs 0.164; hi90 0.577 vs 0.577, equal by
   construction after the f-trim). Implied share of the cohort's true counts reported by +k (assuming the
   cohort's ascertainment matches §6):

   | +k | cases 1 − still_unrep | ÷ permanent ceiling 0.452 | deaths 1 − still_unrep | ÷ 0.627 |
   |---|---|---|---|---|
   | +1 | 0.380 | 84.1% of all reports that will ever arrive | 0.530 | 84.5% |
   | +2 | 0.411 | 90.9% | 0.576 | 91.9% |
   | +3 | 0.425 | 94.0% | 0.598 | 95.4% |
   | +4 | 0.434 | 96.0% | 0.610 | 97.3% |

   Both are plausible and essentially unchanged from last run (84.4% / 84.2% at +1) — correctly, because
   this cohort week has the same 6-of-7-day calendar structure. The brief's literal product
   `reporting_rate × (1 − still_unrep_+k)` gives 0.172/0.186/0.192/0.196 (cases) and
   0.332/0.361/0.375/0.382 (deaths); that product applies the ascertainment discount a second time to a
   fraction already expressed relative to *true* counts, so the direct column above is the coherent
   reading and is the one used for the plausibility check.
4. **Late reporting ↔ numbers.** The backlog assumption is shared and the arithmetic is the same. §7's
   `late_report_+1` of 0.088 of the true case cohort (≈ 0.088 × 1392 ≈ **122 cases**; deaths
   0.119 × 525 ≈ **62**) is the backfill from the 10-26…11-01 cohort that arrives inside the +1 window
   and is therefore part of §3.2's +1 increment of 591 / 304. Of that, the Sunday-11-01 completion
   (92 cases / 45 deaths) is the dominant, near-mechanical piece and is explicitly included in both — the
   same 92 and 45 appear in §3.2's +1 bridge and in §7's cohort completion, which is the tightest
   numerical link between the two deliverables. A recent dip is read in light of §7: the only candidate
   dip is the death Mon–Sat fall 239 → 216, and §7 reads it as a **genuine discharge of the retrospective
   pool** (hence the multiplier cut from 1.28 to 1.26) rather than a reporting pause — the rolling-7
   window fell on five of six days, which a reporting pause would not produce. Consistently, no part of
   that fall is treated as pending backlog in §3.2, which is why the death median (259) sits just below
   "now" (261) rather than rebounding.
5. **Spillover ↔ the rest.** Same anchor (2026-10-31), same horizon dates (11-08, 11-15, 11-22, 11-29),
   same `days_from_anchor` (8, 15, 22, 29), same hotspot read. The +1…+3 scaling fractions (0.22503,
   0.48633, 0.74500) are the Numbers CSV's own post-cutoff cumulative case increments divided by the +4
   increment, so any change in §3.2 propagates mechanically. The **×0.98 scaling** on every +4
   importation probability — the first cut in the series — is the direct consequence of §3.2's four-week
   post-cutoff increment rising only 2.5% (1855 → 1902) against the neighbour case-free base lengthening
   5.4% (18.3 → 19.29 weeks), with the growing active pool (§3.1 b) used to round the product 0.973 up to
   0.98 rather than down. The DRC trajectory near each border enters each neighbour's number through that
   single shared incidence path: the epicentre is placed on the eastern corridor by the only in-repo
   mobility evidence (all seven DRC→Uganda PoEs, 4357 passengers/day, in **Ituri and Nord Kivu**, the
   provinces supplying the Flowminder origins), so **Uganda (0.172) ≫ Rwanda (0.071) > South Sudan
   (0.061) > Burundi (0.046)** dominate, while the western and southern neighbours (RoC, CAR, Zambia,
   Angola, 0.015–0.022) are farthest. Uganda's own hazard model (0.050/week from its 19.29 zero weeks) and
   the incidence scaling agree to within 0.004 at every horizon — one exposure parameter, two views.
   Every non-Uganda four-week probability stays below 0.08, consistent with §4's verdict that DRC case
   transmission has stopped contracting but has not resumed clear growth (no week since 2026-08-16 has
   exceeded 640, and the 8–9-point case slopes are +0.1% and −1.3%). The death-side *reversion* lowers the
   severity signal but not the number of exported *infections*, so it is not allowed to drive a further
   cut beyond the mechanical ×0.98.

---

## 9. Self-check

| deliverable | rows | checks |
|---|---|---|
| `forecasts/all/numbers/2026-11-03.csv` | **16** | 19-quantile header; ascending at every row; cumulative ≥ anchor (10467 / 5103) and non-decreasing across horizons at every quantile; `+1` cumulative = anchor + `+1` new at all 19 quantiles (10467 + 447 = 10914 … 10467 + 808 = 11275; 5103 + 219 = 5322 … 5103 + 440 = 5543); non-negative integers; DRC only |
| `forecasts/all/turning_points/2026-11-03.csv` | **40** | `continued_trend + any_substantial_change = 1` and `any = plateau + peak_decline + reacceleration` on all 8 metric×horizon blocks; probabilities to 2 dp; derived by interpolation from the Numbers ladder; strongly non-monotone across horizons, as permitted |
| `forecasts/all/spread/2026-11-03.csv` | **80** | 9 neighbours + `ANY_NEIGHBOUR`; non-decreasing in k; `local ≤ imported` everywhere; `max_i p ≤ ANY ≤ min(1, Σ p)` at all four horizons for both events; 3 dp; all interior (0.001–0.384) |
| `forecasts/all/underreporting/2026-11-03.csv` | **6** | 3 quantities × 2 metrics; exact monotone transforms of one reporting-rate distribution; ascending; rates 3 dp, factor 2 dp; no horizon columns |
| `forecasts/all/future_underreporting/2026-11-03.csv` | **18** | 9 per metric; median identities exact; `still_unreported` non-increasing in k and ≤ `unreported_this_week` at every quantile level; `still_+4 ≥ §6 underreporting_rate` at every quantile; all fractions in [0,1]; 3 dp |

Shared-frame columns are identical across CSVs: `forecast_date` **2026-11-03**; `anchor_date`
**2026-10-31**; `days_from_anchor` **8 / 15 / 22 / 29**; `horizon_date` **2026-11-08 / 11-15 / 11-22 /
11-29**; `current_week_ending` **2026-11-01** with `horizon_week_ending` equal to `horizon_date` at the
same +k. Every current-outbreak figure traces to `data/processed/DRC_numerical_data_daily.csv`, its
metadata JSON, the Uganda files, `README_bdbv2026_mobility_data.md` or `outdated_INSP_reports.csv`.

**One-line story.** Reported confirmed BDBV cases in DRC are now on a seven-week plateau that has fully
erased the August decline — 475 → 383 → 487 → 463 → 486 → 508 → ~499 per week, Rt proxy ≈ 1.03, +5.4%/wk
from the 09-27 trough — so the central path is eased again to **−0.68%/week** (≈485 cases in the week to
2026-11-29, cumulative ≈**12532**), while **the mid-October death surge has reverted roughly as last
week's forecast predicted**: the rolling 7-day death window has fallen 285 → **262**, the Mon–Sat block
239 → **216**, and the six-day marginal CFR 0.580 → **0.531**, so the death path is cut ~10% to ~250/week
and ≈**6170** cumulative by 2026-11-29, with the forecast cumulative CFR drifting only from 48.75% to
49.2%. Turning points follow mechanically from those ladders: `reacceleration` is now the largest bin at
+1 for **both** metrics (0.40 / 0.40) because each median sits essentially on top of "now", while death
`peak_decline` falls from 0.38 to **0.28** since the reversion it was pricing has already happened. The
suspect pool in isolation has eased off its record (mean **1011.7**, −3.9%, ~14.2 days' worth), which
restores part of last week's cut to the case reporting rate (**0.452**) alongside a better-captured death
channel (**0.627**) — a true epidemic ~**2.21×** the reported one with a true CFR near **36%**, stable
across eleven runs — and the cohort week to 2026-11-01, one day short of complete, is ~**71%** unreported
for cases and ~**59%** for deaths. The four-week chance that at least one of the nine land-border
neighbours records a newly confirmed case is cut slightly to **~38%**, dominated by Uganda (0.172) on the
Ituri/Nord-Kivu corridor.
