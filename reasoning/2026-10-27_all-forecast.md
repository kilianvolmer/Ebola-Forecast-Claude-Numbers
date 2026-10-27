# 2026 Bundibugyo (BDBV) outbreak — consolidated all-forecast, forecast_date 2026-10-27 (DRC only)

One shared frame, five reconciled deliverables. Every current-outbreak figure is derived by hand from the
in-repo files listed in §1. Judgements that cannot be traced to a repo file (neighbour corridor ranking,
relative preparedness, generation-lag factors, delay-split shares, bin widths) are flagged as
**structural priors**.

**Headline: cases are still flat — but the death channel has broken sharply upward.** The anchor is now a
**Saturday (2026-10-24)**, so the series carries six of the seven days of the current cohort week.
Mon–Sat confirmed cases run **414, 334, 428, 375, 389, 412** over the last six weeks — the current
six-day block is the highest of the six and up **5.9%** on last week. Mon–Sat confirmed deaths run
**189, 169, 190, 188, 180, 239** — the current block is up **32.8%** on last week and is the highest
since early September. The truncation-free rolling 7-day death window has risen monotonically
**221 → 236 → 246 → 249 → 247 → 267 → 280** across 10-18 → 10-24 (+26.7% in six days). There is **no
single-day batch**: daily deaths 10-19…10-24 are 44, 41, 40, 30, 46, 38 (max/mean = 1.155), so the rise
is broad-based, not a retro-confirmation spike like 2026-07-22. The case path is therefore left almost
flat (**−0.98%/week** average, against last run's −1.57%) and the **death path is raised by ~20%**.

**Prior-round score (2026-10-20 run, anchor 2026-10-18 = 9552 / 4602; +1 horizon 2026-10-25).**
The +1 target week is 6/7 observed; completing Sunday 10-25 with the day-factor method of §3.1 gives
**494 cases / 287 deaths**.

| metric | prior +1 median | realised (est. w/e 10-25) | vs median | percentile in the prior band |
|---|---|---|---|---|
| cases | 477 | **494** | **+3.6%** | **≈ 57.7th** |
| deaths | 223 | **287** | **+28.7%** | **≈ 88.5th** |

Arithmetic: cases z = ln(494/477)/σ_up(0.180) = 0.035020/0.180 = 0.1946 → Φ ≈ 0.577. Deaths
z = ln(287/223)/σ_up(0.210) = 0.252296/0.210 = 1.2014 → Φ ≈ 0.885.
**Run record: over, over, UNDER, under, UNDER, then (cases on target / deaths badly under).**
The case correction made last run (−3.75%/wk → −1.57%/wk) was essentially right. The **death** channel
was missed badly, for the first time as a *separate* failure rather than as a by-product of the case miss.

**What changed as a result of that score.**
(i) Cases: the central decline is eased only slightly, −1.57%/wk → **−0.98%/wk**, because the case
    forecast is now calibrated; the step-ratio ladder is 1.000 / 0.994 / 0.987 / 0.980.
(ii) Deaths: the median path is **decoupled** from the case path. The weight on the direct death-trend
    route is raised from 0.40 to **0.60** and the applied marginal CFR is raised from ~0.467 to ~0.552.
    The +4 weekly death median rises from 208 to **259** (+24.5%).
(iii) Death σ is widened at every horizon (+1 cumulative increment 0.190/0.210 → **0.205/0.230**;
    +4 weekly new 0.310/0.340 → **0.340/0.375**) — a 30% single-week move is outside the σ the last
    ladder carried.
(iv) The death `peak_decline` bin rises sharply (+1 0.25 → **0.38**) because "now" is an elevated level
    and the median reverts part-way down from it.
(v) Case reporting rate **cut** 0.458 → **0.448** and death reporting rate **raised** 0.620 → **0.625**
    (§6, Signals 1 and 4 both moved).
(vi) The spillover +4 ladder is held flat (×1.00) rather than scaled up again: forward incidence is only
    +3.6% while the neighbour case-free base lengthened another week (×0.945).

**Four data events this week, all traceable in-repo.**
1. **The anchor is a Saturday again.** `2026-10-24` is the last row (9964 / 4841 / 2670 / —, isolation
   1008). Sunday **2026-10-25 is absent**, so (a) the **+1 bridge is 8 days** (10-25 → 11-01) and (b) the
   late-reporting cohort week is **6 of 7 days observed** — the calendar-truncation component returns
   after last week's clean Sunday anchor.
2. **The death channel has decoupled from the case channel.** Six-day marginal reported CFR
   239/412 = **0.580**, the highest same-interval ratio in the series (previous max 0.573 at w/e 08-16;
   last five weeks 0.467, 0.501, 0.460, 0.503, 0.455). Reported *cumulative* confirmed CFR has risen for
   the first time in seven weeks: 48.22% (10-04) → 48.32% (10-11) → 48.18% (10-18) → **48.59%** (10-24).
3. **The suspect pool has resumed growing, to a new record.** `national_suspected_cases_in_isolation`
   10-19…10-24 = 1029, 1041, 1091, **1130**, 1018, 1008; six-day mean **1052.8** against last week's
   917.1 (**+14.8%**). 1130 (10-22) beats the previous single-day record of 1066 (10-06). This reverses
   last run's favourable throughput read.
4. **Publication state is good and slightly better than last week.** The GitHub mirror `latest_date` is
   **2026-10-21** for all four populated columns, so 10-17 → 10-21 are **double-sourced**; only 10-22,
   10-23 and 10-24 rest on INSP alone (SitReps n°161, n°162, n°163). `outdated_INSP_reports.csv` is
   **unchanged at 5 rows** — no new supersession. No new `github_parser_conflicts` entry. One cosmetic
   inconsistency: the 10-23 fallback carries `post_url` …sitrep-**n162**… but `pdf_url`
   …SitRep_MVEBDB_**163**_23_10_2026.pdf; the values are used as published and the one-digit document-ID
   mismatch does not touch any count.

---

## 1. Sources actually read

| File | Content used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national daily cumulative confirmed cases / confirmed deaths / recovered plus suspected-in-isolation, through **2026-10-24** (last row `DRC,2026-10-24,9964,4841,2670,,,1008,`). Monotone wherever populated; blank only on **2026-10-07** and **2026-10-08** (two and a half weeks before the window, fully absorbed by the 10-09 cumulative); the three suspected-count columns empty throughout the recent window |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance: INSP SitReps + the GitHub mirror `INRB-UMIE/BDBV2026-Data`. Mirror `latest_date` **2026-10-21** (cases / deaths / recovered / isolation). `insp_fallback` for **2026-10-24**, SitRep **n°163** (`insp.cd/sitrep-n163-mve-bdbv-24-10-2026/`). `insp_gap_fallbacks` also supply 10-20 (n°159), 10-22 (n°161), 10-23 (n°162/163). `national_cumulative_suspected_cases` stale at **2026-08-04**; `national_suspected_cases_under_investigation` stale at **2026-08-04** (14673); `national_cumulative_suspected_deaths` stale at **2026-07-11** (91). The two `insp_parser_preferred_overrides` (08-08, 08-25) are inherited unchanged |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new/cumulative confirmed cases; last non-zero day **2026-06-21** (cumulative 20); zeros every day thereafter to 2026-07-28 |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda MoH dashboard @2026-07-28: cum cases 20, cum deaths 2, recoveries 18, **imported 15, local 5**, contacts_listed 831, contacts_completed_21d 821, alerts 604 / verified 594, travellers screened 5465, persons tested 3525 |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` 2026-07-28, `dashboard_updated_relative` **"Updated 91 days ago"** (84 last run), `case_series_end` 2026-07-28 → the Uganda feed has not refreshed for **thirteen weeks** |
| `data/processed/README_bdbv2026_mobility_data.md` | `cross-border-movements`: 7 DRC health zones with points of entry into Uganda and mean daily passengers — Kamango/Busunga 1308, Mutwanga/Mpondwe 1047, Mahagi/Goli 593, Aru/Vurra 566, Ariwara/Odramacaku 448, Boga/Ntoroko Main 264, Binza/Busanza 131; total **4357/day**; provinces **Ituri (4 PoEs) and Nord Kivu (3)**. Flowminder short-trip origin zones: Bunia, Mongbwalu, Nyankunde, Rwampara (Ituri); Beni, Butembo, Katwa (Nord-Kivu). Snapshot unchanged since `checked_at` 2026-07-27; measured direction **into Uganda only** |
| `data/processed/outdated_INSP_reports.csv` | Still **5** logged SitRep supersessions; newest still 2026-10-05. **No new supersession this week** |
| `reasoning/2026-10-20_all-forecast.md`, `forecasts/all/*/2026-10-20.csv` | Prior companion round — used as a prior and scored above and in §§3–7, not copied |

**Basis for all case/death forecasts: reported CONFIRMED counts**
(`national_cumulative_confirmed_cases` / `national_cumulative_confirmed_deaths`). Suspected counts and
isolation occupancy are used only as ascertainment/capacity signals and are never added to the target.

**Authority ordering and disagreements.** INSP SitReps are primary; the mirror derives from the same
SitReps. Where both are populated (through 10-21) they agree; no new conflict is logged. After 10-21 only
INSP is available, so **10-22, 10-23 and 10-24 are uncorroborated** (three days). Their implied daily
rates (51, 60, 88 cases; 30, 46, 38 deaths) are consistent with their neighbours and with the recent
Sat-high pattern (Sat 10-24 = 88 after Sat 10-17 = 40, Sat 10-10 = 64). Values are used as published.
There are no WHO or aggregator series in the repo.

**Interpolations required: ONE.** Sunday **2026-10-25** is not in the series and is needed for (a) the
"now" level in §4 and (b) the late-reporting cohort completion in §7. It is estimated by the day-factor
method of §3.1 as **82 cases / 48 deaths**. Every other quantity used here is taken between populated
dates. Where the estimate matters it is flagged.

**Safety scope.** This forecast uses only population-level surveillance aggregates (counts, rates,
reporting completeness, delays) and published epidemiological summaries. No laboratory, diagnostic,
clinical-management or pathogen-handling material is used, retrieved or restated from any source.

---

## 2. Shared frame (identical in all five CSVs)

- `forecast_date` = **2026-10-27** (pipeline runtime contract); information cutoff **2026-10-27T00:00Z**.
  Date arithmetic: 2026-01-01 = Thursday; 2026 is not a leap year; cumulative days through September = 273.
  doy(10-27) = 300; (300 − 1) mod 7 = 299 − 294 = 5 → Thu + 5 = **Tuesday** ✔.
- **Week-ending day = Sunday.** doy(10-25) = 298; (298 − 1) mod 7 = 297 − 294 = 3 → Thu + 3 = **Sunday** ✔.
  doy(10-24) = 297 → (297 − 1) mod 7 = 2 → **Saturday** ✔.
- **Forecast country = DRC only.** Other countries enter only through spillover (§5).
- `anchor_date` = **2026-10-24** — the latest date on or before the cutoff carrying cumulative confirmed
  cases *and* deaths, and the last row of the series.
  **Anchor: 9964 confirmed cases, 4841 confirmed deaths.** One shared value across all five CSVs.
- Horizons = the first four Sundays strictly after 2026-10-27.

| horizon | horizon_date | days_from_anchor | interval covered | length |
|---|---|---|---|---|
| +1 | 2026-11-01 | **8** | 10-25 → 11-01 | 8 days (bridge) |
| +2 | 2026-11-08 | **15** | 11-02 → 11-08 | 7 days |
| +3 | 2026-11-15 | **22** | 11-09 → 11-15 | 7 days |
| +4 | 2026-11-22 | **29** | 11-16 → 11-22 | 7 days |

  doy: 11-01 = 305, 11-08 = 312, 11-15 = 319, 11-22 = 326; (d − 1) mod 7 = 3 in each case → all Sundays ✔.
  days_from_anchor = 305 − 297 = 8; 312 − 297 = 15; 319 − 297 = 22; 326 − 297 = 29 ✔.
  **The +1 bridge is Sunday 10-25 plus the full week to 11-01** — unlike last run's clean 7-day week.
- `current_week_ending` (late-reporting cohort) = **2026-10-25**, the latest Sunday on or before the
  forecast date; cohort week Mon 2026-10-19 → Sun 2026-10-25, **6 of 7 days observed** for both metrics.
  Its horizons +1…+4 end 11-01, 11-08, 11-15, 11-22 = `horizon_date` at the same +k ✔.
- **Neighbour set (spillover), DRC's nine land-border neighbours:** Angola, Burundi, Central African
  Republic, Republic of the Congo, Rwanda, South Sudan, Tanzania, **Uganda**, Zambia, plus the
  `ANY_NEIGHBOUR` aggregate. Countries with only isolated imported or medevac cases and no DRC land
  border are **not** neighbours.
- **Intervention effects in-window.** Nothing in the repo records a BDBV vaccine or therapeutic being
  deployed, nor any efficacy estimate, so **no pharmaceutical effect is built into any median**. The
  decline from the mid-August peak is attributed to non-pharmaceutical response (case finding, isolation,
  safe burial) and depletion of initial chains; its six-week absence, and this week's death-side
  deterioration with a record isolation stock, are priced into the medians rather than the tails. The repo
  gives no quantitative measure of response intensity, so the size of any effect is inferred only from the
  observed incidence and death trajectories — stated as a limitation.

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
| 2026-10-25 | *(10046 est.)* | **494 est.** | *(4889 est.)* | **287 est.** | **0.581** |

**Sunday completion (the one estimate in this run).** Sunday-to-same-week-Mon–Sat-mean factors:
cases 0.677 (09-13), 0.884, 0.880, 0.827, 1.408, **1.496** (10-18) — mean of six **1.029**, mean of last
three **1.244**; deaths 0.843, 1.048, 0.817, 1.074, 1.436, **1.367** — mean of six **1.098**, last three
**1.292**. **Adopted factor 1.20 for both**, between the all-six and last-three means (structural prior:
the day-of-week pattern inverted in October and only two inverted Sundays exist, so neither extreme is
trusted). Mon–Sat means this week: cases 412/6 = **68.67**, deaths 239/6 = **39.83**.
→ Sunday 10-25 = 68.67 × 1.20 = 82.4 → **82 cases**; 39.83 × 1.20 = 47.8 → **48 deaths**.
w/e 10-25 = 412 + 82 = **494 cases**; 239 + 48 = **287 deaths**.

**(b) Truncation-free blocks, which need no Sunday estimate.**
- *Mon–Sat 6-day blocks, cases:* 414, 334, 428, 375, 389, **412**. Log-linear slopes:
  3-point **+4.70%/wk**, 4-point **−0.78%**, 5-point **+3.24%**, 6-point **+0.86%**.
- *Mon–Sat 6-day blocks, deaths:* 189, 169, 190, 188, 180, **239**. Slopes:
  3-point **+12.00%/wk**, 4-point **+6.45%**, 5-point **+6.39%**, 6-point **+3.86%** — **all positive**.
- *Rolling 7-day case windows* (cum(d) − cum(d−7)): 501 (10-16), 477, 486, 493, 492, 488, 468, 461,
  **509** (10-24). Mean of the last seven = 3397/7 = **485.3** — flat.
- *Rolling 7-day death windows:* 221 (10-16), 225, 221 (10-18), 236, 246, 249, 247, 267, **280** (10-24).
  ln(280/221)/6 days = 0.236574/6 = 0.039429/day → **+31.8%/week** implied. Monotone-rising.

**Log-linear fits on the Sunday weekly series** (with the estimated 494 / 287 as the last point):
cases **+3.24%** (3pt), **+0.91%** (4pt), **+5.07%** (5pt), **+2.46%** (6pt), **−0.73%** (7pt),
**−2.20%** (8pt); deaths **+10.42%** (3pt), **+6.91%** (4pt), **+7.90%** (5pt), **+4.99%** (6pt),
**+0.77%** (7pt), **−0.81%** (8pt).

**Rt proxy** (R ≈ exp(2 × weekly log-growth), ~2-week EVD generation interval):
cases 1.067 / 1.018 / 1.107 / 1.050 / 0.985 / 0.957 → **adopted 0.96–1.11, central ≈ 1.02**;
deaths 1.236 / 1.150 / 1.173 / 1.106 / 1.016 / 0.984 → **adopted 0.98–1.24, central ≈ 1.10**.
**The two channels have separated for the first time in this run series.** Last run the key symmetry
check was that cases and deaths moved together; this week they do not, which is the central finding.

**Counterweights that shape the bands.**
(a) *Is the death rise a confirmation artefact?* No single-day batch (max/mean 1.155 over six days vs
    ≈5 for the demonstrated 07-22 batch), and every day except 10-22 exceeds last week's daily mean.
(b) *Structural support for a real rise.* Outcome-based CFR = 4841/(4841+2670) = 4841/7511 = **64.45%**,
    up from 64.35% (10-18) and 64.71% (10-11, i.e. the improving drift has stalled). With cases flat for
    six weeks, the lagged death stream from the accumulated active pool should pull the marginal
    death-to-case ratio up toward the cohort CFR; the 8-week marginal ratio is 1939/3946 = **0.491**, the
    current 6-day ratio **0.580**.
(c) *Active-case pool* (cases − deaths − recovered): 2296 (10-11), 2400 (10-18), **2453** (10-24).
    Still growing but more slowly (+53 in six days vs +104 the week before) because outcomes accelerated:
    recovered 2550 → 2670 = 120 over six days = **20.0/day** (was 23.0/day), deaths **39.8/day**
    (was 31.6/day) → the death share of resolved outcomes rose 0.579 → **0.665**.
(d) *Suspect pool refilling.* Isolation six-day mean **1052.8** (+14.8%), record 1130 on 10-22; suspects
    per unit of weekly confirmed incidence 1.89 → **2.13**; against ~70.6 confirmations/day that is
    **14.9 days' worth** (was 13.2). A larger releasable pool → the right tail stays the wider one.
(e) *Investigation queue* last read 2026-08-04 (14673) — **81 days stale**; 14673/9964 = 1.47:1 is an
    artefact of a frozen numerator and cannot be read as improvement.

**Read adopted:** reported confirmed cases peaked in the week to 2026-08-16 (640) and have been flat for
six weeks at ~485–495/week (Rt ≈ 1.02); reported confirmed deaths peaked at 367 in the same week, fell to
192 by w/e 09-27, and have now **re-accelerated to ~287/week** (Rt ≈ 1.10). No pharmaceutical effect
invoked.

### 3.2 Central paths

**Cases.** Trend-fitted values at w/e 10-25 (fit intercept + slope × last x):
4-point **489.0**, 5-point **509.8**, 6-point **492.3**, 7-point **466.8**, 8-point **453.3**;
mean = 2411.2/5 = **482.2**. Observed/estimated level **494**.
Blend 0.6 × 494 + 0.4 × 482.2 = 296.4 + 192.9 = 489.3 → **base 489**.
Weekly ratios **1.000, 0.994, 0.987, 0.980** (flat first, mild steepening later: the 3–6-week fits are
positive, the 7–8-week fits negative, so the near steps follow the short read and the far steps the long
read). Net 1.000 × 0.994 × 0.987 × 0.980 = **0.961456**; ln/4 = −0.039309/4 = −0.009827 →
**−0.98%/week average**.

| week ending | weekly case level | derivation |
|---|---|---|
| 2026-10-25 | 494 (est.) | 412 observed + 82 estimated Sunday; projection base 489 |
| 2026-11-01 | **489** | 489 × 1.000 |
| 2026-11-08 | **486** | 489 × 0.994 = 486.1 |
| 2026-11-15 | **480** | 486 × 0.987 = 479.7 |
| 2026-11-22 | **470** | 480 × 0.980 = 470.4 |

- **+1 `new` (8 days, 10-25 → 11-01) = 82 + 489 = 571.** +2 **486**; +3 **480**; +4 **470**.
- Cumulative: 9964 + 571 = **10535**; +486 = **11021**; +480 = **11501**; +470 = **11971**.
  Σ new = 571 + 486 + 480 + 470 = **2007** = 11971 − 9964 ✔.
- Daily sanity: 2007 / 29 days = **69.2/day** against the current 494/7 = 70.6/day — −2.0%, exactly a
  −0.98%/wk path over a ~2-week midpoint (70.6 × 0.98 = 69.2) ✔.

**Deaths — two routes, now weighted toward the direct trend.**
*Route A (marginal CFR on the case path).* Observed same-interval CFR 0.467, 0.501, 0.460, 0.503, 0.455,
**0.581**; four-week robust 965/1930 = **0.5000**; eight-week 1939/3946 = **0.4914**. Adopted CFR path
**0.520, 0.530, 0.535, 0.540** (partial reversion from 0.581 toward the ~0.50 base, with an upward drift
for lagged resolution of the active pool) → 0.520 × 489 = **254.3**; 0.530 × 486 = **257.6**;
0.535 × 480 = **256.8**; 0.540 × 470 = **253.8**.
*Route B (direct death trend).* Fitted values at w/e 10-25: 4-point **266.0**, 5-point **268.7**,
6-point **258.5**, 7-point **240.9**; mean = 1034.1/4 = **258.5**. Blend 0.6 × 287 + 0.4 × 258.5 =
172.2 + 103.4 = **275.6 → base 276**; apply the same weekly ratios → **276.0, 274.3, 270.7, 265.3**.
*Adopted = 0.40 A + 0.60 B* (B weighted up because the death-trend signal is the new information and
Route A's CFR assumption is exactly what was missed last round):
+1 101.7 + 165.6 = **267.3**; +2 103.0 + 164.6 = **267.6**; +3 102.7 + 162.4 = **265.1**;
+4 101.5 + 159.2 = **260.7**. A **+1% calibration uplift at +1** (the worst recent miss) and a smoothing
to a monotone, gently declining path give the adopted weekly levels **270, 269, 265, 259** — each within
1% of the raw blend.

- **+1 `new` (8 days) = 48 + 270 = 318.** +2 **269**; +3 **265**; +4 **259**.
- Cumulative: 4841 + 318 = **5159**; +269 = **5428**; +265 = **5693**; +259 = **5952**.
  Σ new = **1111** = 5952 − 4841 ✔.

**CFR coherence (all data-estimated).**
- Reported cumulative confirmed CFR at anchor **4841/9964 = 48.59%**, up from 48.18% (10-18).
- Forecast cumulative CFR path: 5159/10535 = **48.97%** → 5428/11021 = **49.25%** → 5693/11501 =
  **49.50%** → 5952/11971 = **49.72%**; drift **+0.28 pp/week**, slower than the +0.41 pp just observed.
- Forecast marginal CFR on the cumulative increments: 318/571 = **0.5569**; 587/1057 = **0.5553**;
  852/1537 = **0.5543**; 1111/2007 = **0.5536** — inside the observed same-interval range
  **0.455–0.581**, between the current week (0.581) and the eight-week base (0.491), and below the
  outcome-split ceiling (0.645). This is the single most consequential judgement in the file and it is
  stated as such: holding the eight-week 0.491 instead would put +4 weekly deaths at ~231 (the lo20 of
  the adopted ladder); holding 0.581 would put it at ~273 (the hi10).

### 3.3 Intervals — construction and how width changes across horizons

Both `new` and `cumulative` are read off **one joint predictive distribution** on the cumulative-increment
path: quantile = median × exp(σ·z) with **σ_up > σ_dn** (mild right skew), because (i) the counting
process is bounded below by zero, (ii) the suspect pool is refilling to a record (§3.1 d) with the 07-22
event a demonstrated release mechanism, and (iii) five of the last six rounds landed above the median.
z: 5th −1.645, 10th −1.282, 15th −1.036, 20th −0.842, 25th −0.674, 30th −0.524, 35th −0.385, 40th −0.253,
45th −0.126, 50th 0, mirrored above.

Empirical calibration: sd of the last nine weekly log ratios is **0.1441** (cases) and **0.1548**
(deaths); adding trend uncertainty gives the +1 σ used below.

| target | +1 σ_dn/σ_up | +2 | +3 | +4 |
|---|---|---|---|---|
| cases, cumulative increment | 0.1700 / 0.1900 | 0.2050 / 0.2250 | 0.2350 / 0.2600 | 0.2600 / 0.2900 |
| cases, weekly `new` | (= +1 increment) | 0.2200 / 0.2400 | 0.2550 / 0.2800 | 0.2850 / 0.3150 |
| deaths, cumulative increment | 0.2050 / 0.2300 | 0.2450 / 0.2700 | 0.2800 / 0.3100 | 0.3100 / 0.3450 |
| deaths, weekly `new` | (= +1 increment) | 0.2650 / 0.2900 | 0.3050 / 0.3350 | 0.3400 / 0.3750 |

Worked example (cases +1, median 571): lo90 = 571 × exp(−1.645 × 0.170) = 571 × exp(−0.279650) =
571 × 0.756076 = 431.7 → **432**; hi90 = 571 × exp(1.645 × 0.190) = 571 × exp(0.312550) = 571 × 1.366906
= 780.5 → **780**; lo50 = 571 × exp(−0.674 × 0.170) = 571 × 0.891741 = 509.2 → **509**;
hi50 = 571 × exp(0.674 × 0.190) = 571 × 1.136620 = 649.0 → **649**.
Cumulative = 9964 + each, so **+1 cumulative = anchor + +1 new at every quantile** by construction ✔
(9964 + 432 = 10396 … 9964 + 780 = 10744).
Worked example (deaths +3 cumulative increment, median 852): lo90 = 852 × exp(−1.645 × 0.280) =
852 × 0.630894 = 537.5 → **538** → cumulative 4841 + 538 = **5379**; hi90 = 852 × exp(1.645 × 0.310) =
852 × 1.665219 = 1418.8 → **1419** → **6260**.

**Why the widths move the way they do.**
1. *Cumulative increments widen with horizon* (case 90% band −24.3/+36.6% at +1 → −34.8/+61.1% at +4):
   trend uncertainty compounds; the realised rolling-7 case ratios over the last five weeks span
   0.75–1.21.
2. *Weekly `new` is relatively wider than the cumulative increment at the same horizon* (+4 new 90%:
   −37.4/+67.9% vs +4 increment −34.8/+61.1%): a single week is noisier than a four-week aggregate in
   which oscillation partly averages out. The record supports this — single weeks have moved ±30%, while
   successive four-week sums (1819, 1930) differ by 6%.
3. *Deaths are wider than cases at the same horizon and type* (σ + 0.030–0.045): roughly half the counts
   (more Poisson noise), a lumpier retrospective-confirmation arrival process, **and** a 30% single-week
   move that the previous σ did not cover.
4. *The +1 band is wider than last run's* (−24.3/+36.6% vs −23.1/+34.4%) despite the better
   corroboration, because the +1 window is an **8-day bridge containing one estimated day** (Sunday
   10-25) rather than last run's clean, fully-forecast week.

Daily-terms sanity: +4 case cumulative-increment lo90 1309 over 29 days = 45.1/day (−36% on the current
70.6/day, i.e. a sustained ≈−11%/week slide) and hi90 3234 = 111.5/day (+58%, the plateau breaking upward
or a backlog release landing). +4 weekly-new hi90 789 is **23% above the all-time weekly peak of 640** —
~5% mass on a frank resurgence past August, appropriate with Rt ≈ 1.02 and a growing active pool.

**Monotonicity checks (all ✔).** Case cumulative increments at every quantile: lo90 432/754/1044/1309;
lo50 509/921/1312/1684; median 571/1057/1537/2007; hi50 649/1230/1831/2440; hi90 780/1530/2357/3234.
Deaths: lo90 227/392/538/667; lo50 277/498/705/902; median 318/587/852/1111; hi50 371/704/1050/1402;
hi90 464/915/1419/1960. Cumulative levels therefore exceed the anchor (9964 / 4841) and are
non-decreasing across horizons at every quantile ✔. All values are non-negative integers ✔.

---

## 4. Deliverable 2 — Turning points

Classification is by the **net** change in the reported weekly incidence level at the end of +k versus
now (endpoint, not the extreme touched; up-then-down → plateau). Regimes are defined on the new-case and
new-death curves, never on the cumulative series, and each metric is read from its own series.

### 4.1 Current dynamics (both metrics)

| | cases | deaths |
|---|---|---|
| weekly level now (w/e 10-25) | **494** (6/7 observed + 82 est.) | **287** (6/7 + 48 est.) |
| last complete published week (10-18) | 486 | 221 |
| Mon–Sat 6-day block, last step | 389 → **412** (+5.9%) | 180 → **239** (+32.8%) |
| rolling-7 window, 10-18 → 10-24 | 486 → **509** (+4.7%) | 221 → **280** (+26.7%) |
| Mon–Sat 3/4/5/6-block log slopes | +4.7% / −0.8% / +3.2% / +0.9% per wk | **+12.0% / +6.5% / +6.4% / +3.9%** |
| Sunday-weekly 3/4/5/6/7/8-pt slopes | +3.2 / +0.9 / +5.1 / +2.5 / −0.7 / −2.2% | **+10.4 / +6.9 / +7.9 / +5.0 / +0.8 / −0.8%** |
| peak-to-now (9–10 wk) | 494/640 over 10 wk = −2.58%/wk | 287/367 over 10 wk = −2.45%/wk |
| Rt proxy = exp(2·slope) | **0.96 – 1.11**, central **1.02** | **0.98 – 1.24**, central **1.10** |
| batch artefact in the 6-day block? | no (max/mean 88/68.67 = 1.28) | no (max/mean 46/39.83 = 1.155) |

`continued_trend` means **"the established medium-run regime persists"** — for cases, a near-flat path
with a net change between roughly −0.7%/week and −13%/week; for deaths, the medium-run near-flat regime
(7-point slope +0.8%, 8-point −0.8%, 10-week peak-to-now −2.5%/wk) reasserting itself after the
10-19…10-24 excursion. This is the ninth re-basing of the term and is stated explicitly so the files stay
comparable. **The death median path (270 → 259) is a net decline of 6–10% from an elevated "now" of 287
and sits inside `continued_trend` on these boundaries** — i.e. the forecast is that the spike partially
reverses to the established level, not that a new upward regime is established.

### 4.2 Bins, and the probabilities read off the Numbers distribution

Bins on the net change in the weekly level at +k versus now (cases **494**, deaths **287**).

- **`peak_decline` boundary = (steepest sustained three-week fall in this outbreak)^k.**
  Cases: w/e 09-06 (586) → 09-27 (383) = 0.653584; ln/3 = −0.141800 → **0.868**.
  Deaths: 276 → 192 = 0.695652; ln/3 = −0.120968 → **0.886**. Unchanged — no steeper fall was added.
- **`continued_trend` / `plateau` boundary = 0.993^k** (held from last run): a net decline shallower than
  **0.7%/week** counts as the decline having stopped. Checks: case median net ratio at +1 = 489/494 =
  0.98988 < 0.993 ✔; at +4 = 470/494 = 0.95142 inside [0.868⁴ = 0.567647, 0.993⁴ = 0.972293] ✔. Death
  median net ratios 0.94077 / 0.93728 / 0.92334 / 0.90244 all inside their [0.886^k, 0.993^k] bands ✔.
- **`plateau` / `reacceleration` boundary = 1 + c_k, c_k = 0.05 / 0.09 / 0.12 / 0.15** (structural prior,
  unchanged): a clear net upward move, widening with horizon.

| horizon | cases: PD < | CT | PL | RA > | deaths: PD < | CT | PL | RA > |
|---|---|---|---|---|---|---|---|---|
| +1 | 428.8 | 428.8–490.5 | 490.5–518.7 | 518.7 | 254.3 | 254.3–285.0 | 285.0–301.4 | 301.4 |
| +2 | 372.2 | 372.2–487.1 | 487.1–538.5 | 538.5 | 225.3 | 225.3–283.0 | 283.0–312.8 | 312.8 |
| +3 | 323.1 | 323.1–483.7 | 483.7–553.3 | 553.3 | 199.6 | 199.6–281.0 | 281.0–321.4 | 321.4 |
| +4 | 280.4 | 280.4–480.3 | 480.3–568.1 | 568.1 | 176.9 | 176.9–279.0 | 279.0–330.1 | 330.1 |

(494 × 0.868 / 0.753424 / 0.653972 / 0.567647 = 428.8 / 372.2 / 323.1 / 280.4;
494 × 0.993^k = 490.5 / 487.1 / 483.7 / 480.3; 494 × 1.05/1.09/1.12/1.15 = 518.7/538.5/553.3/568.1.
287 × 0.886 / 0.784996 / 0.695506 / 0.616218 = 254.3 / 225.3 / 199.6 / 176.9;
287 × 0.993^k = 285.0 / 283.0 / 281.0 / 279.0; 287 × 1.05/1.09/1.12/1.15 = 301.4/312.8/321.4/330.1.)

**The probabilities are the Numbers predictive mass in each bin — not free-hand**, read by linear
interpolation along the whole 19-point ladder, never from the median alone.
At +2/+3/+4 the Numbers weekly-`new` ladder **is** the weekly level. At **+1 the Numbers ladder is an
8-day bridge**, so it is scaled to the weekly level by the median share of the forecast week in the
bridge: cases 489/571 = **0.85639**, deaths 270/318 = **0.84906**. (Scaling, rather than subtracting a
fixed Sunday, preserves relative spread; it slightly overstates the weekly level's dispersion because the
Sunday is partly pinned by the week-to-date — stated as the approximation it is.)

*Worked example — cases +1.* Scaled ladder (5th…95th): 370.0, 393.1, 410.2, 423.9, 435.9, 447.0, 458.2,
468.5, 478.7, **489.0**, 501.0, 513.0, 525.8, 540.4, 555.8, 573.8, 595.2, 624.3, 668.0.
P(level < 428.8) = 20 + 5 × (428.8 − 423.9)/(435.9 − 423.9) = 20 + 2.04 = **22.04%** → `peak_decline`.
P(< 490.5) = 50 + 5 × 1.5/12.0 = **50.63%** → `continued_trend` = 0.5063 − 0.2204 = **0.2859**.
P(< 518.7) = 60 + 5 × 5.7/12.8 = **62.23%** → `plateau` = 0.1160; `reacceleration` = **0.3777**.
Raw sum 1.0000 ✔.

*Worked example — deaths +1.* Scaled ladder: 192.7, 208.0, 218.2, 227.6, 235.2, 242.8, 249.6, 256.4,
263.2, **270.0**, 277.6, 286.1, 294.6, 304.8, 315.0, 327.7, 343.0, 362.6, 394.0.
P(< 254.3) = 35 + 5 × 4.7/6.8 = **38.46%**; P(< 285.0) = 55 + 5 × 7.4/8.5 = **59.35%**;
P(< 301.4) = 65 + 5 × 6.8/10.2 = **68.33%** → PD 0.3846, CT 0.2089, PL 0.0898, RA 0.3167.

*Worked example — cases +4.* Ladder 294, 326, 350, 370, 388, 405, 421, 437, 453, **470**, 489, 509, 531,
554, 581, 613, 651, 704, 789. P(< 280.4) = 5 − 5 × (294 − 280.4)/32 = **2.88%** (extrapolated below the
5th percentile on the lo90–lo80 gap); P(< 480.3) = 50 + 5 × 10.3/19 = **52.71%**;
P(< 568.1) = 70 + 5 × 14.1/27 = **72.61%** → PD 0.0288, CT 0.4983, PL 0.1990, RA 0.2739.

**DRC cases**

| horizon | raw (PD, CT, PL, RA) | continued_trend | reacceleration | plateau | peak_decline | any_substantial_change |
|---|---|---|---|---|---|---|
| +1 | 0.2204, 0.2859, 0.1160, 0.3777 | 0.28 | 0.38 | 0.12 | 0.22 | 0.72 |
| +2 | 0.1130, 0.3907, 0.1616, 0.3347 | 0.39 | 0.34 | 0.16 | 0.11 | 0.61 |
| +3 | 0.0618, 0.4491, 0.1827, 0.3064 | 0.45 | 0.31 | 0.18 | 0.06 | 0.55 |
| +4 | 0.0288, 0.4983, 0.1990, 0.2739 | 0.50 | 0.27 | 0.20 | 0.03 | 0.50 |

(Cut points: +2 P(<372.2) = 11.30%, P(<487.1) = 50.37%, P(<538.5) = 66.53%;
+3 P(<323.1) = 6.18%, P(<483.7) = 51.09%, P(<553.3) = 69.36%.)

**DRC deaths**

| horizon | raw (PD, CT, PL, RA) | continued_trend | reacceleration | plateau | peak_decline | any_substantial_change |
|---|---|---|---|---|---|---|
| +1 | 0.3846, 0.2089, 0.0898, 0.3167 | 0.21 | 0.32 | 0.09 | 0.38 | 0.79 |
| +2 | 0.2517, 0.3183, 0.1292, 0.3008 | 0.32 | 0.30 | 0.13 | 0.25 | 0.68 |
| +3 | 0.1775, 0.3933, 0.1461, 0.2831 | 0.39 | 0.28 | 0.15 | 0.18 | 0.61 |
| +4 | 0.1318, 0.4451, 0.1650, 0.2581 | 0.45 | 0.26 | 0.16 | 0.13 | 0.55 |

(Cut points: +2 P(<225.3) = 25.17%, P(<283.0) = 57.00%, P(<312.8) = 69.92%;
+3 P(<199.6) = 17.75%, P(<281.0) = 57.08%, P(<321.4) = 71.69%;
+4 P(<176.9) = 13.18%, P(<279.0) = 57.69%, P(<330.1) = 74.19%.)

Every row sums to 1.00; `continued_trend + any_substantial_change = 1` and
`any = plateau + peak_decline + reacceleration` at every horizon ✔. Rounding is by largest remainder on
the ×100 values; all adjustments are 0.01 and all are listed: cases +1 PL 0.1160→0.12 and RA 0.3777→0.38;
+2 RA 0.3347→0.34; +3 CT 0.4491→0.45 and RA 0.3064→0.31; +4 PD 0.0288→0.03, CT 0.4983→0.50,
PL 0.1990→0.20; deaths +1 CT 0.2089→0.21, PL 0.0898→0.09, RA 0.3167→0.32; +2 CT 0.3183→0.32,
PL 0.1292→0.13; +3 PD 0.1775→0.18, PL 0.1461→0.15; +4 CT 0.4451→0.45, RA 0.2581→0.26.

**Reading the pattern.**
- `continued_trend` **rises** with horizon for both metrics (cases 0.28 → 0.50) and `peak_decline` falls.
  This is arithmetic, not a change of view: at +1 the CT bin spans only 428.8–490.5 (net −13% to −0.7%),
  a window a single week's ±15% oscillation overshoots easily; at +4 it spans 280.4–480.3 and covers most
  of the mass. Point-in-time probabilities need not be monotone, and here they are strongly non-monotone ✔.
- **`peak_decline` for deaths at +1 is the largest single bin (0.38)** — the mirror image of last run,
  where `reacceleration` was the largest death bin. The driver is mechanical and should be read that way:
  "now" is an elevated 287 and the median reverts to 270, so the PD boundary (254.3, a 11.4% net fall)
  sits only 5.8% below the median and 38% of the ladder lies beneath it. It does **not** mean a 38%
  chance the death epidemic is ending; it means a 38% chance the 10-19…10-24 excursion fully reverses and
  more. The sensitivity is explicit: on Route A alone (median 254) PD would be ~0.50; on Route B alone
  (median 276) PD would be ~0.31.
- `reacceleration` for cases is slightly **raised at +1** (0.38 vs 0.36) and slightly **cut** further out
  (0.27 vs 0.29 at +4), because "now" (494) sits only 1.0% above the +1 median (489) while the four-week
  path falls 4.9%. In-repo support for the raised near bin: the Mon–Sat block up 5.9%, the rolling-7
  window at 509 (the highest since 09-11), 5-point slope +5.1%. It is not raised further because the
  7–8-point slopes remain negative and no week since 08-16 has exceeded 640.
- `reacceleration` for deaths (0.32 / 0.30 / 0.28 / 0.26) is **below** the case figure at +1 despite the
  death channel being the one that is accelerating — again mechanical: the median has already absorbed
  most of the rise, so the RA boundary (301.4) sits 11.6% above the median, whereas the case RA boundary
  sits only 6.1% above.
- **Reporting artefacts can move these regimes** — they are defined on the *reported* series. A partial
  release from the record ~1053 standing suspect pool (§3.1 d) would push mass out of PD into PL/RA at
  every horizon; a further shift in the Sat/Sun reporting split across a week boundary can move a single
  week's level by several per cent with no change in transmission.
- **Death `any` ≥ case `any` at every horizon** (0.79/0.68/0.61/0.55 vs 0.72/0.61/0.55/0.50), because the
  death bands are wider, the death PD boundary is shallower (0.886 vs 0.868), and the death median
  reverts *downward* from an elevated now while the case median sits almost on top of now.

---

## 5. Deliverable 3 — Spillover

**Evidence used.**
1. *Realised precedent (in-repo).* 15 of Uganda's 20 cases are `imported_cases` and 5 are `local_cases` —
   cross-border spread from DRC has already happened and produced onward generations (5/15 = 0.33 at
   national level).
2. *Base rate (in-repo).* Across 23.3 weeks (2026-05-14 → 2026-10-24 = 163 days) in which DRC reached
   9964 confirmed cases, **exactly one** neighbour recorded a case (Uganda), all importations in the first
   ~6 weeks; Uganda's last case was 2026-06-21, i.e. **125 days** before the anchor and **128 days
   (18.3 weeks)** before the cutoff. **Eight of nine neighbours have recorded no case in ~23 weeks.**
3. *Force of infection (in-repo).* The four-week post-cutoff forecast increment is **1855** against last
   run's 1791 (ratio **1.0357**); the neighbour case-free base lengthened from 17.3 to 18.3 weeks
   (ratio **0.9454**). Product **0.9792**, nudged to **×1.00** for the death-side deterioration (§3.1) and
   the record isolation stock. Per-neighbour +4 importation probabilities are therefore **held at last
   run's values** — the first run in five with no upward scaling.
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
2026-07-27 and measures only the DRC→Uganda direction. Uganda's own feed is **91 days stale**, so a Uganda
event since late July would be invisible here — the single largest unquantifiable risk in this
deliverable, now one week larger again.

**Construction.** The event window starts at the cutoff (2026-10-27T00:00Z), spanning **5 / 12 / 19 / 26
days** to +1/+2/+3/+4. A +4 cumulative importation probability is set per neighbour, then scaled back to
+1…+3 in proportion to the cumulative forecast DRC incidence **inside** the event window. From §3.2 the
anchor→horizon case increments are 571 / 1057 / 1537 / 2007, of which the two pre-cutoff days (Sun 10-25
≈ 82 and Mon 10-26 ≈ 489/7 ≈ 70, total **152**) are removed: **419 / 905 / 1385 / 1855**, giving fractions
419/1855 = **0.2259**, 905/1855 = **0.4879**, 1385/1855 = **0.7466**, **1.0000**. This makes the spillover
CSV a mechanical function of the Numbers CSV.

**Uganda is set from its own record, then cross-checked against that scaling.** Nine distinct case-arrival
days occurred in outbreak weeks 1–6, then **zero in the following 18.3 weeks**; a Jeffreys-style weekly
point estimate is 0.5/18.3 = **0.027/week**. Last run's adopted hazard 0.052/week × 0.9792 = 0.0509 →
**0.051/week adopted**. Cumulative hazard H = 0.051 × days/7 → 0.036429, 0.087429, 0.138429, 0.189429;
P(≥1) = 1 − e^(−H) = **0.036, 0.084, 0.129, 0.173**. The incidence-fraction route gives **0.183** at +4.
Reconciled by adopting **+4 = 0.178**, then scaling: +1 = 0.178 × 0.2259 = **0.040**;
+2 = 0.178 × 0.4879 = **0.087**; +3 = 0.178 × 0.7466 = **0.133**. The two views agree to within **0.005**
at every horizon.

| neighbour | rationale (structural prior where noted) | imported +4 | f_max = P(onward \| imported) |
|---|---|---|---|
| Uganda | the only neighbour with realised importation; 7 PoEs / 4357 passengers per day from the two epicentre provinces; 18 weeks case-free with 98.8% contact-tracing completion | **0.178** | 0.30 (evidenced: 5/15 = 0.33, damped for demonstrated tracing) |
| Rwanda | direct Nord-Kivu/Sud-Kivu border, densest formal traffic; strong response capacity partly offsets | 0.072 | 0.25 |
| South Sudan | borders NE DRC (Ituri/Haut-Uele); weak surveillance, high informal movement | 0.062 | 0.45 |
| Burundi | Sud-Kivu border, dense movement | 0.047 | 0.35 |
| Tanzania | lake/land border, lower-volume corridors | 0.032 | 0.35 |
| Central African Republic | northern DRC border, remote, weak capacity | 0.022 | 0.45 |
| Republic of the Congo | western DRC / Kinshasa–Brazzaville corridor, far from the inferred epicentre | 0.022 | 0.32 |
| Zambia | southern DRC border, far from the epicentre | 0.020 | 0.30 |
| Angola | south-western DRC border, farthest | 0.015 | 0.30 |

Scaling arithmetic (example, Rwanda): +1 = 0.072 × 0.2259 = 0.016265 → **0.016**;
+2 = 0.072 × 0.4879 = 0.035129 → **0.035**; +3 = 0.072 × 0.7466 = 0.053755 → **0.054**; +4 **0.072**.

**`ANY_NEIGHBOUR` dependence assumption.** The dominant common driver — DRC incidence near the borders —
is already shared, because every neighbour's probability is scaled by the *same* Numbers path. Conditional
on that path, residual cross-border events are treated as **independent**, so ANY = 1 − ∏(1 − p_i).
Correlated shocks (one large movement event) would push ANY toward max_i p_i; the bound check confirms
the result stays well inside the admissible range.

| horizon | ∏(1 − p_i) | ANY imported | max_i p_i | Σ_i p_i | bounds hold |
|---|---|---|---|---|---|
| +1 | 0.898365 | **0.102** | 0.040 | 0.106 | ✔ |
| +2 | 0.790018 | **0.210** | 0.087 | 0.230 | ✔ |
| +3 | 0.695119 | **0.305** | 0.133 | 0.350 | ✔ |
| +4 | 0.609438 | **0.391** | 0.178 | 0.470 | ✔ |

(+4 product: 0.822 × 0.928 = 0.762816; × 0.938 = 0.715521; × 0.953 = 0.681891; × 0.968 = 0.660070;
× 0.978 = 0.645548; × 0.978 = 0.631346; × 0.980 = 0.618719; × 0.985 = **0.609438**.)

**`local_transmission` = imported × f_max × lag_k**, with lag_k = (0.40, 0.65, 0.84, 1.00) for the
5/12/19/26-day windows, reflecting the ~1–2 week delay to a detectable second generation (structural
prior). Worked examples: Uganda +3 = 0.133 × 0.30 × 0.84 = 0.033516 → **0.034**; South Sudan +4 =
0.062 × 0.45 × 1.00 = 0.0279 → **0.028**; Angola +1 = 0.003 × 0.30 × 0.40 = 0.00036 → **0.001**
(floored to stay interior). `ANY_NEIGHBOUR` local by the same product formula on the rounded
per-neighbour locals: +1 **0.017** (Σ 0.017, max 0.005 ✔), +2 **0.048** (Σ 0.049, max 0.017 ✔),
+3 **0.092** (Σ 0.096, max 0.034 ✔), +4 **0.145** (Σ 0.154, max 0.053 ✔).

`local ≤ imported` and non-decreasing across +1…+4 hold for every entity at every horizon; no probability
is 0.000 or 1.000 (minimum 0.001, maximum 0.391).

---

## 6. Deliverable 4 — Underreporting (present-state nowcast at 2026-10-24, no horizons)

The target is the share of **true** cases (by symptom onset) and deaths (by date of death) up to the
anchor that is **never** reported as confirmed. Reports still pending belong to §7.

**Signal 1 — observed-vs-expected CFR: adverse for cases, favourable for deaths.** Reported confirmed CFR
= 4841/9964 = **48.59%**, the first clear rise after seven weeks in a 48.2–48.3% band. Outcome-based
4841/(4841 + 2670) = **64.45%**, up from 64.35% — the improving drift has stalled. Six-day marginal
239/412 = **0.580**, the highest same-interval value in the series. At an unchanged true CFR, a rising
reported CFR means **case** ascertainment falling relative to **death** ascertainment. The only in-repo
counterfactual for a well-ascertained, early-detected BDBV cohort remains Uganda: **2/20 = 10%** (3525
tests for 20 confirmed = 176 tests per case); the DRC-vs-Uganda gap cannot plausibly be all care quality.

**Signal 2 — community deaths / retro-confirmation: unchanged, adverse.** The single-day +236 confirmed
deaths on 2026-07-22 (64% of that day's +369 cases) remains direct evidence of a standing pool of deaths
not confirmed when they occurred. `national_cumulative_suspected_deaths` was last populated 2026-07-11
(value 91) — the suspected-death channel has now been dark for **105 days (15.0 weeks)**.

**Signal 3 — testing / lab backlog: still cannot assess; now 81 days stale.**
`national_suspected_cases_under_investigation` has no reading after **2026-08-04 (14673)**. The ratio to
cumulative confirmations 14673/9964 = **1.47:1** (was 1.54) is an artefact of a frozen numerator and
**cannot be read as ascertainment improving**.

**Signal 4 — care-seeking / isolation access: ADVERSE this run, reversing last run's favourable read.**
Weekly means of `national_suspected_cases_in_isolation`: 953.1 (w/e 10-11) → 917.1 (w/e 10-18) →
**1052.8** (six days 10-19…10-24: 1029, 1041, 1091, 1130, 1018, 1008 = 6317/6), i.e. **+14.8%**, with a
new record single day of **1130** (10-22). Suspects per unit of weekly confirmed incidence 1.89 →
**2.13**; against ~70.6 confirmations/day that is **14.9 days' worth** (was 13.2). The pool is refilling
while confirmations are flat: throughput has worsened. This is the direct evidence for cutting the case
reporting rate.

**Signal 5 — contact follow-up: could not assess for DRC.** DRC reports no contact-tracing completeness
in this feed; Uganda's 98.8% figure is 91 days stale. The absence of the DRC metric is itself a
surveillance-completeness gap.

**Signal 6 — publication-pipeline stability: GOOD, marginally better than last run.** The mirror reaches
**2026-10-21**, so 10-17 → 10-21 are double-sourced (five days); only 10-22/23/24 are INSP-only (three
days, against two last run but five the run before). No new parser conflict; `outdated_INSP_reports.csv`
logged **no new supersession**. Net: **neutral-to-favourable** for band width.

**Triangulation → one reporting-rate distribution per metric.** Signal 4 has flipped from favourable to
adverse and Signal 1 now points to cases losing ground relative to deaths; Signals 2, 3 and 5 are
unchanged in substance and one week more stale; Signal 6 is stable-good. Net: **cut the case median**,
**raise the death median slightly**, and **widen the case 90% band** a little (the isolation reversal is
new information, not noise).

| metric | reporting_rate median | 50% band | 90% band | underreporting_rate median | underreporting_factor median |
|---|---|---|---|---|---|
| DRC cases | **0.448** (was 0.458) | 0.372–0.544 | 0.262–0.682 | **0.552** | **2.23** |
| DRC deaths | **0.625** (was 0.620) | 0.541–0.711 | 0.421–0.834 | **0.375** | **1.60** |

Ladders are linear in z about the median with σ_dn = 0.1130 / σ_up = 0.1420 (cases) and
σ_dn = 0.1240 / σ_up = 0.1270 (deaths); e.g. cases lo90 = 0.448 − 1.645 × 0.1130 = 0.448 − 0.185885 =
**0.262**, hi90 = 0.448 + 1.645 × 0.1420 = 0.448 + 0.233590 = **0.682**; deaths lo90 =
0.625 − 1.645 × 0.1240 = **0.421**, hi90 = 0.625 + 1.645 × 0.1270 = **0.834**.
Deaths remain better ascertained than cases (fatal cases are conspicuous and Signal 2 shows they are
eventually retro-confirmed); the 15-week blackout of the suspected-death channel argues for a deeper cut,
but it is priced in the wide 90% band rather than the median, because the observed death channel is
monotone and has just *risen*, which is the opposite of a collapsing ascertainment signal.

**Implied true CFR** = reported marginal CFR × (rr_cases / rr_deaths) =
0.5000 × (0.448/0.625) = 0.5000 × 0.71680 = **0.3584 → 35.8%** (using the four-week robust 965/1930;
the published-only four-week 0.4783 would give 34.3%). Prior runs: 36.0, 35.7, 35.7, 35.6, 34.6, 34.8,
35.7, 35.3, 35.3 — now **35.8%**, **stable within 1.2 pp across ten runs** ✔. ~36% for BDBV with saturated
care sits sensibly between Uganda's well-managed 10% and the reported confirmed-cohort 48.6% / 64.5%.
This is the quantitative link to the CFR path in §3.2.

**Transforms are exact and quantile-consistent.** `underreporting_rate` quantiles are the mirrored
reporting-rate quantiles (lo90_u = 1 − hi90_r etc.); `underreporting_factor` quantiles are the
inverted-and-mirrored ones (lo90_f = 1/hi90_r, hi90_f = 1/lo90_r). Spot checks: 1 − 0.682 = 0.318 ✔;
1 − 0.448 = 0.552 ✔; 1 − 0.262 = 0.738 ✔; 1 − 0.834 = 0.166 ✔; 1 − 0.421 = 0.579 ✔;
1/0.682 = 1.4663 → 1.47 ✔; 1/0.448 = 2.2321 → 2.23 ✔; 1/0.262 = 3.8168 → 3.82 ✔;
1/0.625 = 1.6000 → 1.60 ✔; 1/0.834 = 1.1990 → 1.20 ✔; 1/0.421 = 2.3753 → 2.38 ✔.
Medians map to medians; no reporting_rate reaches 1.000 (maximum 0.834); all three quantities are monotone
transforms of the single reporting-rate distribution ✔.

---

## 7. Deliverable 5 — Late reporting (cohort week ending 2026-10-25)

This is the **recoverable** part of the shortfall; §6 is the permanent part. Together they partition the
missing reports, so `still_unreported_+4` ≥ the §6 `underreporting_rate`, the small excess being backfill
landing after +4.

**Structural note — calendar truncation returns.** The cohort week is Mon 2026-10-19 → Sun 2026-10-25 and
the data end on Saturday 2026-10-24, so **6 of 7 days are observed**. `unreported_this_week` therefore
carries a weekend-completion component again (last run, uniquely, had none). This is the dominant reason
both values rise (cases 0.631 → 0.706; deaths 0.515 → 0.593).

**Prior-run validation of this deliverable.** Last run's cohort week (w/e 10-18) was calendar-complete, so
its `unreported_this_week` of 0.631 was pure occurrence-date delay plus the permanent floor; no new
publication has yet restated it, and `outdated_INSP_reports.csv` logged no supersession, so nothing
contradicts it. The Sunday-factor error class that caused the 10-11 miss (adopted 0.90 vs realised 1.33)
**can recur this run**, since a Sunday estimate is needed again; the adopted factor is therefore 1.20
(§3.1) rather than either extreme, and the residual uncertainty is carried in the band.

**DRC delay shape (from the data), and what changed this week.**
- The 07-22 event added +369 cases on a clean base of ~78/day → ≈291 retrospective cases ≈ 3.7 clean days
  ≈ **0.53 of a clean week**; and +236 deaths on a clean base of ~39/day → ≈197 retrospective deaths
  ≈ 5.1 clean days ≈ **0.72 of a clean week**. The retrospective uplift is proportionally larger for
  deaths than for cases; the asymmetry is carried below.
- **No retrospective restatement this week** (`outdated_INSP_reports.csv` unchanged at 5 rows). Because
  the INSP series is cumulative **by report date**, a case with onset in week W confirmed in W+1
  increments W+1's cumulative rather than restating W's, so occurrence-date late attribution is
  structurally invisible and must be sized indirectly.
- Indirect sizing, and the change this week: **~1053 suspects held against ~70.6 confirmations/day ≈ 14.9
  days' worth** (last run ~13.2), ratio to weekly incidence 2.13 (was 1.89), i.e. **+13%**. That raises
  `R_ever` for cases from ×1.24 to **×1.27**. The death multiplier is **held at ×1.28**: the backlog
  pressure argues up, but part of the standing retrospective-death pool appears to have *already landed*
  in the 10-19…10-24 surge, which argues down; the two roughly cancel.

**DRC cases arithmetic.**
- R_now (reported so far for the cohort week) = 9964 − 9552 = **412** (6 of 7 days).
- Calendar-complete = 412 + 82 = **494** (§3.1 Sunday factor 1.20).
- R_ever (eventual reported for that occurrence week) = 494 × **1.27** = 627.4 → **627**. Counterweights
  keeping it below the 07-22 precedent of ×1.53: a monotone, double-sourced series through 10-21.
- T (true cases occurring in that week) = R_ever / permanent reporting rate = 627 / 0.448 = 1399.6 →
  **1400**.
- `unreported_this_week` = 1 − R_now/T = 1 − 412/1400 = 1 − 0.294286 = 0.705714 → **0.706**.
- Permanent shortfall = 1 − 0.448 = **0.552** (= §6's `underreporting_rate`).
  `still_unreported_+4` = **0.571** (0.019 above the floor = the post-+4 tail; raised from 0.017 because
  the suspect pool is refilling, so slightly more backfill lands after four weeks).
- Total recoverable within 4 weeks = 0.706 − 0.571 = **0.135**.
- Split **62/22/10/6%** (structural prior; **more** front-loaded than last run's 52/26/13/9 because the
  Sunday calendar gap closes within days and sits inside the +1 week):
  0.135 × 0.62 = 0.08370; × 0.22 = 0.02970; × 0.10 = 0.01350; × 0.06 = 0.00810 →
  **0.084, 0.030, 0.013, 0.008** (sum 0.135 exactly).
- Recursion: 0.706 − 0.084 = 0.622 → −0.030 = 0.592 → −0.013 = 0.579 → −0.008 = **0.571** ✔ (≥ 0.552 ✔).

**DRC deaths arithmetic.**
- R_now = 4841 − 4602 = **239** (6 of 7 days); calendar-complete = 239 + 48 = **287**.
- R_ever = 287 × **1.28** = 367.4 → **367**.
- T = 367 / 0.625 = 587.2 → **587**.
- `unreported_this_week` = 1 − 239/587 = 1 − 0.407155 = 0.592845 → **0.593**.
- Permanent shortfall = 1 − 0.625 = **0.375**; `still_unreported_+4` = **0.394** (tail 0.019).
- Recoverable = 0.593 − 0.394 = **0.199** — still much larger than for cases (0.135), the correct
  asymmetry: the death channel carries the bigger retrospective-confirmation component.
- Split **60/23/11/6%** → 0.11940, 0.04577, 0.02189, 0.01194 → **0.119, 0.046, 0.022, 0.012**
  (sum 0.199 exactly).
- Recursion: 0.593 − 0.119 = 0.474 → −0.046 = 0.428 → −0.022 = 0.406 → −0.012 = **0.394** ✔ (≥ 0.375 ✔).

**Signals that could not be assessed.** There is no line-list, no onset-date or death-date distribution
and no reporting-delay distribution anywhere in the repo, so the *shape* of the delay (fast lab catch-up
vs dragged backlog) is inferred only from the 07-22 batch precedent and the isolation-stock ratio — both
indirect. The 81-day-dark investigation queue means the size of the confirmable-but-unconfirmed pool is
unknown. The split percentages are **structural priors**. A new factor this week that cannot be sized:
how much of the death surge is itself delayed reporting of earlier deaths rather than current deaths —
if it is mostly the former, the death cohort's `R_ever` multiplier is too high and `unreported_this_week`
too large; this is carried in the left tail.

**Quantiles.** Derived from scenarios varying (i) the `R_ever` multiplier (cases 1.12–1.48, deaths
1.14–1.48), (ii) the permanent reporting rate across its §6 90% range, and (iii) the front-load share
(50–72%). Corner scenarios framing the case 90% range: *low* (×1.12 → 553, rr 0.682 → T 811) →
1 − 412/811 = **0.492**; *high* (×1.48 → 731, rr 0.262 → T 2790) → 1 − 412/2790 = **0.852**. Adopted 90%
band **[0.545, 0.840]** (corners are joint extremes and are not used as the 5th/95th percentiles).
Deaths: *low* (×1.14 → 327, rr 0.834 → T 392) → 1 − 239/392 = **0.390**; *high* (×1.48 → 425, rr 0.421 →
T 1010) → 1 − 239/1010 = **0.763**; adopted **[0.435, 0.745]**. Ladders are linear in z with
σ_dn = (median − lo90)/1.645 and σ_up = (hi90 − median)/1.645: cases **0.097872 / 0.081459**;
deaths **0.096049 / 0.092401**.

`late_report_fraction` ladders are lognormal multiples of their medians with the common multiplier set
(lo90 ×0.280, lo80 ×0.371, lo70 ×0.449, lo60 ×0.521, lo50 ×0.594, lo40 ×0.667, lo30 ×0.742, lo20 ×0.822,
lo10 ×0.907, hi10 ×1.066, hi20 ×1.137, hi30 ×1.215, hi40 ×1.304, hi50 ×1.407, hi60 ×1.532, hi70 ×1.690,
hi80 ×1.914, hi90 ×2.300) — the same wide, right-skewed shape as previous runs, reflecting that the
*timing* of backfill is far more uncertain than its total. Example (cases +1, median 0.084):
lo90 = 0.084 × 0.280 = 0.02352 → **0.024**; hi90 = 0.084 × 2.300 = 0.1932 → **0.193**.

`still_unreported_fraction` at quantile q is `unreported(q) − c_k × R_tot × f(q)`, where
R_tot = 0.135 (cases) / 0.199 (deaths); c_k = (0.6222, 0.8444, 0.9407, 1.0000) for cases and
(0.5980, 0.8291, 0.9397, 1.0000) for deaths are the cumulative shares of the recoverable total; and f(q)
scales the recoverable total across scenarios (larger when the permanent rate is high, i.e. at the low end
of `unreported`): cases f = 1.30, 1.22, 1.16, 1.12, 1.08, 1.05, 1.03, 1.02, 1.01, 1.00, 0.99, 0.98, 0.97,
0.95, 0.93, 0.90, 0.87, **0.80**, **0.72** across lo90 → hi90 (the top two were trimmed from 0.83/0.78 so
that `still_unreported_+4` stays ≥ the §6 `underreporting_rate` at those quantiles: 0.810 − 0.108 = 0.702
≥ 0.697 and 0.840 − 0.0972 = 0.743 ≥ 0.738); deaths f = 1.20, 1.15, 1.11, 1.08, 1.06, 1.04, 1.025, 1.015,
1.008, 1.00, 0.992, 0.984, 0.975, 0.962, 0.948, 0.928, 0.906, 0.875, 0.835.
Worked example (cases, median column): still_+1 = 0.706 − 0.6222 × 0.135 × 1.00 = 0.706 − 0.083997 =
**0.622**; still_+4 = 0.706 − 0.135 = **0.571** ✔. (Deaths lo90 +1: 0.435 − 0.5980 × 0.199 × 1.20 =
0.435 − 0.142802 = **0.292**.)
Because the quantiles come from scenarios rather than from differencing, the identities hold **exactly at
the medians** and only approximately elsewhere, as the brief allows — but at **every** quantile level
`still_unreported` is non-increasing in k and ≤ `unreported_this_week`, verified row by row (cases lo90:
0.545 ≥ 0.436 > 0.397 > 0.380 > 0.370; cases hi90: 0.840 ≥ 0.780 > 0.758 > 0.749 > 0.743; deaths lo90:
0.435 ≥ 0.292 > 0.237 > 0.211 > 0.196; deaths hi90: 0.745 ≥ 0.646 > 0.607 > 0.589 > 0.579).
All fractions lie in [0, 1] ✔. `horizon_week_ending` (11-01, 11-08, 11-15, 11-22) is identical to the
numbers/turning-points/spread `horizon_date` values at the same +k ✔.

Median identities: cases 0.084 + 0.030 + 0.013 + 0.008 + 0.571 = **0.706** ✔;
deaths 0.119 + 0.046 + 0.022 + 0.012 + 0.394 = **0.593** ✔.

---

## 8. Cross-deliverable coherence

1. **Numbers ↔ turning points.** The regime probabilities are computed from the **same predictive
   distribution** as Numbers, by mapping each horizon's 19-point ladder through the bin boundaries and
   interpolating — never by classifying the median alone. At +2/+3/+4 the Numbers weekly-`new` ladder *is*
   the weekly level; at +1 it is the 8-day bridge, scaled by the median forecast-week share (cases
   0.85639, deaths 0.84906), with the approximation stated in §4.2. At cases +1 the median (489) sits
   inside `continued_trend`, yet `peak_decline` gets 0.22 because 22.0% of the ladder lies below 428.8 and
   `reacceleration` gets 0.38 because 37.8% lies above 518.7. Every row sums to 1.00 and every
   `any_substantial_change` is the exact sum of its three components ✔. The shift versus last run is
   driven entirely by the Numbers shift: the case path moved from 486 → 477/471/462/449 (−7.6% net) to
   494 → 489/486/480/470 (−4.9% net), and the death path from 221 → 223/220/215/208 (−5.9% net) to
   287 → 270/269/265/259 (−9.8% net from a level 30% higher). That is why the death `peak_decline` bin
   jumps (0.25 → 0.38 at +1) while the death `reacceleration` bin falls (0.42 → 0.32).
2. **Numbers ↔ underreporting.** Numbers forecast *reported* counts, so ascertainment enters them only
   through **changes** in reporting over the window. **Stable ascertainment is assumed in-window**: no
   drift in the reporting rate is built into the medians, so the §6 revision (cases 0.458 → 0.448)
   changes the *interpretation* of the counts, not the counts. The judgement is defensible but is the
   weakest link this week, and it is stated: the isolation pool refilled 14.8% while confirmations stayed
   flat, which is consistent *either* with constant ascertainment on more true cases *or* with falling
   case ascertainment. The second reading would make the flat case curve an artefact — but the **death**
   curve rose 30% in the same week, and a case-side throughput constraint that suppressed confirmations
   would not lift confirmed deaths. The coherent joint reading is therefore: true incidence is at best
   flat and probably rising, case confirmation is falling slightly behind it (hence the lower case
   reporting rate), and the death channel is catching up on the accumulated active pool (hence the higher
   reported CFR and the slightly higher death reporting rate). The case-vs-death ascertainment gap
   (0.448 vs 0.625, ratio 0.717) is exactly what turns the reported marginal CFR of 0.500 into a true CFR
   of **35.8%** — within 1.2 pp of all nine previous runs — and §3.2's forecast marginal CFR path
   (0.5569 → 0.5536) interpolates the *observed* 0.581 (latest week) and 0.491 (eight-week base), not an
   assumed improvement. The residual possibility that the record ~1053 standing suspect pool is released
   into confirmations is priced into the **right tail** of §3.3 (+4 case hi90 3234, 58% above today's
   daily rate), not into the median.
3. **Late reporting ↔ underreporting.** The two partition the missing reports and do not double count:
   `unreported_this_week` is the total shortfall for the cohort week, the §6 `underreporting_rate` is the
   permanent floor, the recoverable backfill is the difference. `still_unreported_+4` ≥
   `underreporting_rate` in both metrics by a deliberately small tail — cases 0.571 vs 0.552 (+0.019);
   deaths 0.394 vs 0.375 (+0.019) — and the inequality holds at **every** quantile level (cases lo90
   0.370 vs 0.318; hi90 0.743 vs 0.738; deaths lo90 0.196 vs 0.166; hi90 0.579 vs 0.579, equal). Implied
   share of the cohort's true counts reported by +k (assuming the cohort's ascertainment matches §6):

   | +k | cases 1 − still_unrep | ÷ permanent ceiling 0.448 | deaths 1 − still_unrep | ÷ 0.625 |
   |---|---|---|---|---|
   | +1 | 0.378 | 84.4% of all reports that will ever arrive | 0.526 | 84.2% |
   | +2 | 0.408 | 91.1% | 0.572 | 91.5% |
   | +3 | 0.421 | 94.0% | 0.593 | 94.9% |
   | +4 | 0.429 | 95.8% | 0.606 | 97.0% |

   Both are plausible, and both are **lower at +1 than last run's 88.9% / 87.6%** — correctly, because
   this cohort week carries one unobserved calendar day whereas last week's carried none. The brief's
   literal product `reporting_rate × (1 − still_unrep_+k)` gives 0.169/0.183/0.189/0.192 (cases) and
   0.329/0.358/0.371/0.379 (deaths); that product applies the ascertainment discount a second time to a
   fraction already expressed relative to *true* counts, so the direct column above is the coherent
   reading and is the one used for the plausibility check.
4. **Late reporting ↔ numbers.** The backlog assumption is shared and the arithmetic is the same. §7's
   `late_report_+1` of 0.084 of the true case cohort (≈ 0.084 × 1400 ≈ **118 cases**; deaths
   0.119 × 587 ≈ **70**) is the backfill from the 10-19…10-25 cohort that arrives inside the +1 window
   and is therefore part of §3.2's +1 increment of 571 / 318. Of that, the Sunday-10-25 completion
   (82 cases / 48 deaths) is the dominant, near-mechanical piece and is explicitly included in both — the
   same 82 and 48 appear in §3.2's +1 bridge and in §7's cohort completion, which is the tightest
   numerical link between the two deliverables this run. A recent dip is read in light of §7: there is no
   dip this week, but the low Saturday 10-17 (40 cases / 25 deaths) that depressed last week's rolling
   windows was followed by Sunday 97 and this week's Saturday 88, confirming §7's reading of
   within-week redistribution rather than a genuine fall; that is why no part of the 10-17 low is carried
   forward into the medians.
5. **Spillover ↔ the rest.** Same anchor (2026-10-24), same horizon dates (11-01, 11-08, 11-15, 11-22),
   same `days_from_anchor` (8, 15, 22, 29), same hotspot read. The +1…+3 scaling fractions (0.2259,
   0.4879, 0.7466) are the Numbers CSV's own post-cutoff cumulative case increments divided by the +4
   increment, so any change in §3.2 propagates mechanically. The **×1.00 scaling** on every +4 importation
   probability — the first flat round in five — is the direct consequence of §3.2's four-week post-cutoff
   increment rising only 3.6% (1791 → 1855) against the neighbour case-free base lengthening 5.5%
   (17.3 → 18.3 weeks), with the death-side deterioration of §3.1/§4 used to round the product 0.979 back
   up to 1.00 rather than to cut. The DRC trajectory near each border enters each neighbour's number
   through that single shared incidence path: the epicentre is placed on the eastern corridor by the only
   in-repo mobility evidence (all seven DRC→Uganda PoEs, 4357 passengers/day, in **Ituri and Nord Kivu**,
   the provinces supplying the Flowminder origins), so **Uganda (0.178) ≫ Rwanda (0.072) > South Sudan
   (0.062) > Burundi (0.047)** dominate, while the western and southern neighbours (RoC, CAR, Zambia,
   Angola, 0.015–0.022) are farthest. Uganda's own hazard model (0.051/week from its 18.3 zero weeks) and
   the incidence scaling agree to within 0.005 at every horizon — one exposure parameter, two views.
   Every non-Uganda four-week probability stays below 0.08, consistent with §4's verdict that DRC case
   transmission has stopped contracting but has not resumed clear growth (no week since 2026-08-16 has
   exceeded 640, and the 7–8-point case slopes remain −0.7 to −2.2%). The death-side acceleration raises
   the severity of the DRC outbreak but not, by itself, the number of exported *infections*, so it is
   allowed to prevent a cut rather than to drive an increase.

---

## 9. Self-check

| deliverable | rows | checks |
|---|---|---|
| `forecasts/all/numbers/2026-10-27.csv` | **16** | 19-quantile header; ascending at every row; cumulative ≥ anchor (9964 / 4841) and non-decreasing across horizons at every quantile; `+1` cumulative = anchor + `+1` new at all 19 quantiles (9964 + 432 = 10396 … 9964 + 780 = 10744; 4841 + 227 = 5068 … 4841 + 464 = 5305); non-negative integers; DRC only |
| `forecasts/all/turning_points/2026-10-27.csv` | **40** | `continued_trend + any_substantial_change = 1` and `any = plateau + peak_decline + reacceleration` on all 8 metric×horizon blocks; probabilities to 2 dp; derived by interpolation from the Numbers ladder; strongly non-monotone across horizons, as permitted |
| `forecasts/all/spread/2026-10-27.csv` | **80** | 9 neighbours + `ANY_NEIGHBOUR`; non-decreasing in k; `local ≤ imported` everywhere; `max_i p ≤ ANY ≤ min(1, Σ p)` at all four horizons for both events; 3 dp; all interior (0.001–0.391) |
| `forecasts/all/underreporting/2026-10-27.csv` | **6** | 3 quantities × 2 metrics; exact monotone transforms of one reporting-rate distribution; ascending; rates 3 dp, factor 2 dp; no horizon columns |
| `forecasts/all/future_underreporting/2026-10-27.csv` | **18** | 9 per metric; median identities exact; `still_unreported` non-increasing in k and ≤ `unreported_this_week` at every quantile level; `still_+4 ≥ §6 underreporting_rate` at every quantile; all fractions in [0,1]; 3 dp |

Shared-frame columns are identical across CSVs: `forecast_date` **2026-10-27**; `anchor_date`
**2026-10-24**; `days_from_anchor` **8 / 15 / 22 / 29**; `horizon_date` **2026-11-01 / 11-08 / 11-15 /
11-22**; `current_week_ending` **2026-10-25** with `horizon_week_ending` equal to `horizon_date` at the
same +k. Every current-outbreak figure traces to `data/processed/DRC_numerical_data_daily.csv`, its
metadata JSON, the Uganda files, `README_bdbv2026_mobility_data.md` or `outdated_INSP_reports.csv`.

**One-line story.** Reported confirmed BDBV cases in DRC remain on the six-week plateau that broke the
August decline — 475 → 383 → 487 → 463 → 486 → ~494 per week, Rt proxy ≈ 1.02, so the central path is
eased only to **−0.98%/week** (≈470 cases in the week to 2026-11-22, cumulative ≈**11971**) — but
**confirmed deaths have decoupled and surged**, with Mon–Sat deaths up **32.8%** to 239, the rolling
7-day window up from 221 to **280**, a six-day marginal CFR of **0.580** (the highest in the series) and
all death log-slopes positive, so the death path is raised ~20% to ~259/week and ≈**5952** cumulative by
2026-11-22, lifting the forecast cumulative CFR from 48.59% toward 49.7%. Turning points follow
mechanically from those ladders: for cases `reacceleration` is the second-largest bin (0.38/0.34/0.31/
0.27), while for deaths `peak_decline` is the largest bin at +1 (**0.38**) purely because "now" is an
elevated 287 and the median reverts part-way to 270. The suspect pool in isolation has refilled to a
record (mean **1052.8**, +14.8%, peak 1130, ~14.9 days' worth), which cuts the case reporting rate to
**0.448** while the better-captured death channel rises to **0.625** — a true epidemic ~**2.23×** the
reported one with a true CFR near **35.8%**, stable across ten runs — and the cohort week to 2026-10-25,
one day short of complete, is ~**71%** unreported for cases and ~**59%** for deaths. The four-week chance
that at least one of the nine land-border neighbours records a newly confirmed case is held at
**~39%**, dominated by Uganda (0.178) on the Ituri/Nord-Kivu corridor.
