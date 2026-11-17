# 2026 Bundibugyo (BDBV) outbreak — consolidated all-forecast, forecast_date 2026-11-17 (DRC only)

One shared frame, five reconciled deliverables. Every current-outbreak figure is derived by hand from the
in-repo files listed in §1. Judgements that cannot be traced to a repo file (neighbour corridor ranking,
relative preparedness, generation-lag factors, delay-split shares, bin widths) are flagged as
**structural priors**.

**Headline: cases have gone flat, deaths have turned up, and the suspect stock has jumped ~20%.**
Reported confirmed cases: w/e 11-01 **472** → w/e 11-08 **458** (now published) → w/e 11-15 **≈457**
(6 of 7 days observed) — a two-week fall of 3.2% that has stalled to essentially nil in the last step.
Reported confirmed deaths moved the other way: **239 → 228 → ≈248**, the first weekly rise since the
10-25 spike, and every truncation-free read agrees (Mon–Sat block 197 → **214**, +8.6%; rolling-7 at the
anchor 220 → **245**, +11.4%). The marginal CFR therefore jumped from ~0.50 to **~0.54**, and the
cumulative reported CFR resumed drifting (+0.20 pp this week after +0.00 pp last week). The case path is
flattened from last run's −1.40%/week to **−0.85%/week**; the death path is *raised* in level by ~7% and
flattened to the same −0.85%/week step ratios with a marginal-CFR glide of **0.527 → 0.510**.

**Prior-round score (2026-11-10 run, anchor 2026-11-07 = 10920 / 5323; +1 horizon 2026-11-15).**
The +1 bridge (11-08 → 11-15, 8 days) is 7/8 observed; completing Sunday 11-15 with this run's factors
(§3.1) gives **527 cases / 279 deaths**.

| metric | prior +1 median | realised (est. bridge to 11-15) | vs median | percentile in the prior band |
|---|---|---|---|---|
| cases | 526 | **527** | **+0.2%** | **≈ 50.4th** |
| deaths | 261 | **279** | **+6.9%** | **≈ 63.1st** |

Arithmetic: cases z = ln(527/526)/σ_up(0.190) = 0.001900/0.190 = 0.0100 → Φ ≈ 0.504. Deaths
z = ln(279/261)/σ_up(0.200) = 0.066691/0.200 = 0.3335 → Φ ≈ 0.631.
**Run record: over, over, UNDER, under, UNDER, (cases on / deaths badly under), BOTH ON TARGET, both
under, now CASES DEAD-ON / deaths mildly over.** Two secondary scores, both good:
(i) last run's estimate of the w/e 11-08 level, **460 / 230**, came in at **458 / 228** (−0.4% / −0.9%);
(ii) last run's Sunday completion factor, adopted **1.12 / 1.00**, realised **1.082 / 0.944** — only 3.5%
and 5.9% high, against 41% / 96% high the run before. The hard cut to the Sunday factor worked.

**What changed as a result of that score.**
(i) *The Sunday-factor rule is kept but shaded down 3%.* Rules A/B/C on the now-nine-week factor history
    bracket **1.110–1.161** (cases) and **0.977–0.995** (deaths); the midpoints are 1.135 / 0.986, and the
    adopted values are **1.10 / 0.96** — a 3% shade because the adopted factor has now overshot the
    realised one in each of the last two rounds and the elevated 10-11…10-25 streak is receding.
(ii) *The case path is flattened,* −1.40%/wk → **−0.85%/wk**, because the realised w/e 11-15 level (≈457)
    came in **above** last run's projected 454 and the 6/7-point log-linear fits now read −0.90/−0.86%/wk.
(iii) *The death path is raised and re-based.* Route-B base 231 → **247** (+6.9%) and the marginal-CFR
    assumption is lifted from ~0.500 to **0.527 → 0.510**, interpolating the four-week base (0.5277) and
    the eight-week base (0.5035). This is the largest single change in the file.
(iv) *Spillover is cut only ×0.96* (last run ×0.90): the four-week post-cutoff case increment is
    essentially flat (1713 → **1728**, ×1.0088) while the neighbour case-free base lengthened another week
    (20.29 → **21.29**, ×0.9530); product **0.9614**.
(v) *Case underreporting worsens:* reporting-rate median **0.452 → 0.445**, driven by the resumed CFR
    drift (case ascertainment losing ground to death ascertainment) and by a 20% jump in the standing
    suspect stock against flat confirmations. Deaths nudged **0.628 → 0.630**.
(vi) *Late reporting: the case backlog multiplier rises* 1.27 → **1.31** (suspect stock up, denominator
    flat, so the ratio rise is *not* mechanical this week), while the **death** multiplier is cut
    1.26 → **1.24** because the death rise is itself evidence that the retrospective-death pool is
    discharging into current reports.

**Five data events this week, all traceable in-repo.**
1. **Anchor 2026-11-14 (Saturday), SitRep n°184.** Series last row
   `DRC,2026-11-14,11376,5568,3083,,,1681,`. Three-day lag to the forecast date, same structure as the
   last three runs → the **+1 bridge is again 8 days** and the late-reporting cohort week is again
   **6 of 7 days observed**.
2. **Upstream has caught up and 2026-11-07 was NOT revised.** The mirror `latest_date` is **2026-11-14**
   for all four live columns (11376 / 5568 / 3083 / 1681), so **no day is INSP-only this week** (one was
   last week). The 11-07 row still reads 10920 / 5323 / 2940 / 1010 — identical to last week's INSP
   "fallback" patch, which therefore validates post hoc. No new `github_parser_conflicts` entry (newest
   still 2026-11-06); `outdated_INSP_reports.csv` unchanged at **5** rows, newest 2026-10-05.
3. **Still no row at all for 2026-11-02.** The series jumps 11-01 → 11-03; the 11-03 cumulative carries
   both days (+136 over two days = 68/day, in line with its neighbours 73, 62, 75). No count is lost,
   because every quantity used here is a difference of cumulatives. A publication gap, not a data gap.
4. **`national_suspected_cases_in_isolation` has moved sharply and become volatile.** 11-08…11-14:
   966, 651, 981, 1676, 1538, 1055, 1681 → mean **1221.1** against **1014.8** the week before (+20.3%),
   with a within-week range of 1030 against ~95 before. The three highest readings are all in the last
   four days, so the level shift looks real even though the series is noisy. This is the single largest
   new signal in the file and it drives §6(iv) and §7.
5. **The case/death divergence.** Cases flat (Mon–Sat 388 → 386, −0.5%), deaths up (197 → 214, +8.6%) on
   *the same* six-day truncation-free window, with no single-day batch spike in the daily death
   increments (33, 46, 38, 34, 27, 36). The rise is broad, not a batch release.

---

## 1. Sources actually read

| File | Content used |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC national daily cumulative confirmed cases / confirmed deaths / recovered plus suspected-in-isolation, through **2026-11-14**. Monotone wherever populated. Gaps in the recent window: **no row** for 2026-11-02; blanks for 2026-10-07 / 10-08 (cases/deaths, absorbed by the 10-09 cumulative) and 2026-10-25 (isolation only). Every date 2026-11-01 → 2026-11-14 except 11-02 carries non-blank cases, deaths and recovered. The three suspected-count columns are empty throughout the recent window |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance: INSP SitReps + the GitHub mirror `INRB-UMIE/BDBV2026-Data`. Mirror `latest_date` **2026-11-14** for all four live columns (11376 / 5568 / 3083 / 1681). `insp_fallback` for **2026-11-14**, SitRep **n°184** (`insp.cd/sitrep-n184-mve-bdbv-14-11-2026/`), `values: {}` with `missing_columns` = the three stale suspected columns, i.e. the fallback supplied nothing the mirror did not already carry. `national_cumulative_suspected_cases` stale at **2026-08-04** (270); `national_suspected_cases_under_investigation` stale at **2026-08-04/05** (13393/14673); `national_cumulative_suspected_deaths` stale at **2026-07-11** (91). `github_parser_conflicts` newest entry **2026-11-06** (cases 10878 vs 10879; recovered 2919 vs 2935, github retained) — **no new conflict this week** |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Uganda daily new/cumulative confirmed cases; last non-zero day **2026-06-21** (cumulative 20); zeros every day thereafter to 2026-07-28 |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Uganda MoH dashboard @2026-07-28: cum cases 20, cum deaths 2, recoveries 18, **imported 15, local 5**, contacts_listed 831, contacts_completed_21d 821, alerts 604 / verified 594, travellers screened 5465, persons tested 3525 |
| `data/processed/uganda/numerical_data_uganda_metadata.json` | `dashboard_as_of_date` 2026-07-28, `dashboard_updated_relative` **"Updated 112 days ago"** (105 last run), `case_series_end` 2026-07-28 → the Uganda feed has not refreshed for **sixteen weeks** |
| `data/processed/README_bdbv2026_mobility_data.md` | `cross-border-movements`: 7 DRC health zones with points of entry into Uganda and mean daily passengers — Kamango/Busunga 1308, Mutwanga/Mpondwe 1047, Mahagi/Goli 593, Aru/Vurra 566, Ariwara/Odramacaku 448, Boga/Ntoroko Main 264, Binza/Busanza 131; total **4357/day**; provinces **Ituri (4 PoEs) and Nord Kivu (3)**. Flowminder short-trip origin zones: Bunia, Mongbwalu, Nyankunde, Rwampara (Ituri); Beni, Butembo, Katwa (Nord-Kivu). Snapshot unchanged since `checked_at` 2026-07-27; measured direction **into Uganda only**; IDP coverage ends 2025-12-22 |
| `data/processed/outdated_INSP_reports.csv` | Still **5** logged SitRep supersessions; newest still 2026-10-05. **No new supersession this week** |
| `reasoning/2026-11-10_all-forecast.md`, `forecasts/all/*/2026-11-10.csv` | Prior companion round — used as a prior and scored above and in §§3–7, **not copied**. Earlier weeks consulted for the run record only |

**Basis for all case/death forecasts: reported CONFIRMED counts**
(`national_cumulative_confirmed_cases` / `national_cumulative_confirmed_deaths`). Suspected counts and
isolation occupancy are used only as ascertainment/capacity signals and are never added to the target.

**Authority ordering and disagreements.** INSP SitReps are primary; the mirror derives from the same
SitReps. This week both are populated through **2026-11-14**, so every day used here is double-sourced —
the first time in several runs. The only logged disagreements in the recent window are the 11-06 pair
(1 case; 16 recovered) and the 10-30 deaths conflict (github 5058 retained over the impossible parser
5372), both resolved against the series and both immaterial to the anchor. There are no WHO or
aggregator series in the repo.

**Interpolations required: ONE.** Sunday **2026-11-15** is not yet in the series and is needed for (a) the
"now" level in §4, (b) the +1 bridge in §3.2 and (c) the late-reporting cohort completion in §7. It is
estimated by the day-factor method of §3.1 as **71 cases / 34 deaths**. The absent 2026-11-02 row needs
**no** interpolation: the 11-03 cumulative already contains it, and nothing here uses a single-day 11-02
value.

**Safety scope.** This forecast uses only population-level surveillance aggregates (counts, rates,
reporting completeness, delays) and published epidemiological summaries. No laboratory, diagnostic,
clinical-management or pathogen-handling material is used, retrieved or restated from any source.

---

## 2. Shared frame (identical in all five CSVs)

- `forecast_date` = **2026-11-17** (pipeline runtime contract); information cutoff **2026-11-17T00:00Z**.
  Date arithmetic: 2026-01-01 = Thursday; 2026 is not a leap year; cumulative days through October = 304.
  doy(11-17) = 321; (321 − 1) mod 7 = 320 − 315 = 5 → Thu + 5 = **Tuesday** ✔.
- **Week-ending day = Sunday.** doy(11-15) = 319; (319 − 1) mod 7 = 318 − 315 = 3 → Thu + 3 = **Sunday** ✔.
  doy(11-14) = 318 → (318 − 1) mod 7 = 2 → **Saturday** ✔.
- **Forecast country = DRC only.** Other countries enter only through spillover (§5).
- `anchor_date` = **2026-11-14** — the latest date on or before the cutoff carrying cumulative confirmed
  cases *and* deaths, and the last row of the series.
  **Anchor: 11376 confirmed cases, 5568 confirmed deaths.** One shared value across all five CSVs.
- Horizons = the first four Sundays strictly after 2026-11-17.

| horizon | horizon_date | days_from_anchor | interval covered | length |
|---|---|---|---|---|
| +1 | 2026-11-22 | **8** | 11-15 → 11-22 | 8 days (bridge) |
| +2 | 2026-11-29 | **15** | 11-23 → 11-29 | 7 days |
| +3 | 2026-12-06 | **22** | 11-30 → 12-06 | 7 days |
| +4 | 2026-12-13 | **29** | 12-07 → 12-13 | 7 days |

  doy: 11-22 = 326, 11-29 = 333, 12-06 = 340, 12-13 = 347; (d − 1) mod 7 = 3 in each case → all Sundays ✔.
  days_from_anchor = 326 − 318 = 8; 333 − 318 = 15; 340 − 318 = 22; 347 − 318 = 29 ✔.
  **The +1 bridge is Sunday 11-15 plus the full week to 11-22.**
- `current_week_ending` (late-reporting cohort) = **2026-11-15**, the latest Sunday on or before the
  forecast date; cohort week Mon 2026-11-09 → Sun 2026-11-15, **6 of 7 days observed** for both metrics.
  Its horizons +1…+4 end 11-22, 11-29, 12-06, 12-13 = `horizon_date` at the same +k ✔.
- **Neighbour set (spillover), DRC's nine land-border neighbours:** Angola, Burundi, Central African
  Republic, Republic of the Congo, Rwanda, South Sudan, Tanzania, **Uganda**, Zambia, plus the
  `ANY_NEIGHBOUR` aggregate. Countries with only isolated imported or medevac cases and no DRC land
  border are **not** neighbours.
- **Intervention effects in-window.** Nothing in the repo records a BDBV vaccine or therapeutic being
  deployed, nor any efficacy estimate, so **no pharmaceutical effect is built into any median**. The
  decline from the mid-August peak, the seven-week plateau, the two-week downturn and the current
  flattening are attributed to non-pharmaceutical response (case finding, isolation, safe burial) and
  depletion of chains; the repo gives no quantitative measure of response intensity, so the size of any
  effect is inferred only from the observed trajectories — stated as a limitation. There is no in-repo
  evidence either way about a new intervention starting inside the forecast window; the possibility that
  one materially bends the curve is carried in the **lower tail** (§3.3), not the median.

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
| 2026-11-01 | 10532 | 472 | 5126 | 239 | 0.506 |
| 2026-11-08 | 10990 | **458** | 5354 | **228** | 0.498 |
| 2026-11-15 | *(11447 est.)* | **457 est.** | *(5602 est.)* | **248 est.** | 0.543 |

The w/e 11-08 row is now published: **458 / 228** against last run's estimate of 460 / 230 — a 0.4% /
0.9% miss, the best calendar completion in this run series.

**Sunday completion (the one estimate in this run).** Sunday / same-week-Mon–Sat-mean factors
(Sunday = cum(Sun) − cum(Sat); Mon–Sat mean = [cum(Sat) − cum(prev Sun)]/6):

| week ending | 09-20 | 09-27 | 10-04 | 10-11 | 10-18 | 10-25 | 11-01 | 11-08 | last-4 mean | all-8 mean |
|---|---|---|---|---|---|---|---|---|---|---|
| cases | 0.884 | 0.880 | 0.827 | 1.408 | 1.496 | 1.398 | 0.958 | **1.082** | **1.2335** | **1.1166** |
| deaths | 1.048 | 0.817 | 1.074 | 1.436 | 1.367 | 1.155 | 0.639 | **0.944** | **1.0263** | **1.0600** |

(e.g. cases 11-08: Sunday = 10990 − 10920 = 70; Mon–Sat = 10920 − 10532 = 388, mean 64.67; 70/64.67 =
**1.082**. Deaths 11-08: 5354 − 5323 = 31; 197/6 = 32.83; 31/32.83 = **0.944**.)

Three defensible weighting rules, all stated so the choice is traceable:

| rule | cases | deaths |
|---|---|---|
| A: 0.5 × last + 0.3 × last-4 mean + 0.2 × all-8 mean | 0.541 + 0.3701 + 0.2233 = **1.134** | 0.472 + 0.3079 + 0.2120 = **0.992** |
| B: recency weights 0.40/0.25/0.20/0.15 on the last four, then 25% shrink to the all-8 mean | 0.75 × 1.1763 + 0.25 × 1.1166 = **1.161** | 0.75 × 0.9734 + 0.25 × 1.0600 = **0.995** |
| C: 0.4 × last + 0.25 × last-3 mean + 0.35 × all-8 mean | 0.4328 + 0.2865 + 0.3908 = **1.110** | 0.3776 + 0.2282 + 0.3710 = **0.977** |

Bracket midpoints **1.135 / 0.986**. **Adopted: cases 1.10, deaths 0.96** — the midpoints shaded down
~3%. Justification: the adopted factor has now exceeded the realised one in each of the last two rounds
(1.35 vs 0.958; 1.12 vs 1.082 / 1.00 vs 0.944), and the elevated 10-11…10-25 streak (1.41/1.50/1.40) is
now three weeks in the past and still carries weight in all three rules. The shade is deliberately small
because the factor is demonstrably volatile and a hard cut to the last-two mean (1.020 / 0.792) would
over-fit a two-observation window.
Mon–Sat 11-09…11-14: cases **386** (mean 64.333), deaths **214** (mean 35.667).
→ Sunday 11-15 = 64.333 × 1.10 = 70.77 → **71 cases**; 35.667 × 0.96 = 34.24 → **34 deaths**.
w/e 11-15 = 386 + 71 = **457 cases**; 214 + 34 = **248 deaths**.

**(b) Truncation-free blocks, which need no Sunday estimate.**
- *Rolling 7-day case windows* (cum(d) − cum(d−7)), skipping windows that would need the absent 11-02:
  11-08 **458**, 11-10 **446**, 11-11 **456**, 11-12 **451**, 11-13 **438**, 11-14 **456**. Mean of the
  five ending 11-10…11-14 = 2247/5 = **449.4**. The anchor window is **456** (was 453 last week).
- *Rolling 7-day death windows*: 11-08 **228**, 11-10 **235**, 11-11 **241**, 11-12 **238**, 11-13 **230**,
  11-14 **245**. Mean of the last five = 1189/5 = **237.8**; anchor window **245** (was 220).
- *Mon–Sat 6-day blocks, cases:* 412, 407, 388, **386** (latest step −0.5%); *deaths:* 239, 216, 197,
  **214** (latest step **+8.6%**).
- The two reconstructions agree for cases (Sunday-based 457 sits inside the rolling-7 range 438–456,
  just above it) and for deaths (248 vs rolling-7 range 228–245). Neither level is load-bearing on the
  Sunday judgement: moving the case factor across the whole 1.08–1.16 bracket moves w/e 11-15 only
  between 456 and 461.

**Log-linear fits on the Sunday weekly series** (last point = the estimated 457 / 248), %/week:

| points | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|
| cases | −1.60 | **−3.42** | −2.24 | −0.90 | −0.86 | +1.24 | +0.69 |
| deaths | +1.86 | **−4.54** | +0.07 | +0.66 | +1.22 | +2.67 | +2.17 |

(The 4-point fits are dominated by the 10-25 spike at the left end and are discounted; the 8/9-point case
fits are inflated by the 383 trough at w/e 09-27.) Worked slope, cases 6-point: Σxy = −0.158366 over
Σx² = 17.5 → −0.0090495 → exp − 1 = **−0.90%/wk**. Deaths 3-point: (ln248 − ln239)/2 = 0.036961/2 =
+0.0184805 → **+1.86%/wk**.

**Rt proxy** (R ≈ exp(2 × weekly log-growth), ~2-week EVD generation interval):
cases 0.968 / 0.933 / 0.956 / 0.982 / 0.983 / 1.025 / 1.014 → **adopted 0.93–1.03, central ≈ 0.98**;
deaths 1.038 / 0.911 / 1.002 / 1.013 / 1.025 / 1.054 / 1.044 → **adopted 0.91–1.05, central ≈ 1.02**.
Implied halving time on the 6-point case fit (−0.90%/wk) is ~77 weeks; on the 4-point fit (−3.42%/wk)
~20 weeks; the 8-point fit implies *doubling* in ~56 weeks. That spread — and the fact that the case and
death series now point in **opposite** short-run directions — is the single largest source of uncertainty
in this deliverable.

**Counterweights that shape the bands.**
(a) *Is the death rise real or an artefact?* Real in the reported series: it shows up on the Mon–Sat
    block (+8.6%), on the rolling-7 at the anchor (+11.4%) and in the daily increments (33, 46, 38, 34,
    27, 36 — no batch spike). It is **not** a single retrospective release like 07-22. But it is one week
    on a series whose week-to-week log-ratio sd is 0.148, so ~±15% moves are routine; hence the level is
    raised but the slope is **not** turned positive.
(b) *Active-case pool* (cases − deaths − recovered): 2540 (10-31), 2657 (11-07), **2725** (11-14).
    Still growing but more slowly (+68 vs +117). Recovered rose 143 in the seven days to 11-14 =
    **20.4/day** (was 16.6); deaths 35.0/day (was 31.4) → the death share of resolved outcomes
    245/(245+143) = **0.631**, down from 0.655. A still-growing pool is the main argument against a steep
    decline and keeps the right tail the wider one.
(c) *Suspect pool jumped while confirmations stayed flat.* Weekly mean of
    `national_suspected_cases_in_isolation` 1014.8 → **1221.1** (+20.3%), range 651–1681. Suspects per
    unit of weekly confirmed incidence rose 2.21 → **2.672**; days' worth at ~65.3 confirmations/day rose
    15.4 → **18.7**. Unlike last week this rise is **not** mechanical — the denominator barely moved
    (460 → 457). Two readings remain: a genuine intake surge whose confirmations are still pending
    (raises the right tail of §3.3 and the backlog multiplier in §7) or deteriorating throughput
    (adverse for §6). Both are priced; the indicator's own volatility caps how far either is taken.
(d) *Investigation queue* last read 2026-08-04/05 — **~102 days stale**; unusable as a trend.
(e) *Publication reliability is at its best of the run series* (event 2): zero INSP-only days, no new
    parser conflict, no new supersession, and last week's fallback patch validated by the catch-up.

**Read adopted:** reported confirmed cases peaked in the week to 2026-08-16 (640), fell to a 383 trough at
w/e 09-27, held a seven-week plateau at ~463–508/week, fell for two weeks to ~458 and have now **gone
flat** at ~457 (Rt ≈ 0.98). Reported confirmed deaths peaked at 367 in the same week, fell to 192, spiked
to 285 at w/e 10-25, reverted to 228 and have **risen to ~248** (Rt ≈ 1.02), lifting the marginal CFR from
~0.50 to ~0.54. No pharmaceutical effect invoked.

### 3.2 Central paths

**Cases.** Trend-fitted values at w/e 11-15 (fit intercept + slope × last x): 4-point **449.3**, 5-point
**454.7**, 6-point **463.1**, 7-point **463.4**, 8-point **483.2**, 9-point **477.1**; mean =
2790.8/6 = **465.1**.
Base = 0.5 × 457 (current-week level) + 0.25 × 465.1 (fit-mean) + 0.25 × 456 (rolling-7 at the anchor)
= 228.5 + 116.275 + 114.0 = 458.775 → **base 459**. The three inputs bracket the base within ±1.5%.
Weekly ratios **0.990, 0.991, 0.992, 0.993** — a decaying shallow decline. Net
0.990 × 0.991 × 0.992 × 0.993 = **0.966428**; ln/4 = −0.034147/4 = −0.0085368 → **−0.85%/week average**,
which is the 6/7-point fit read (−0.90 / −0.86%/wk). The short-run 4-point fit (−3.42%/wk) is discounted
because it is anchored on the 10-25 spike; the 8/9-point positive fits are discounted because they are
anchored on the 09-27 trough.

| week ending | weekly case level | derivation |
|---|---|---|
| 2026-11-15 | 457 (est.) | 386 observed + 71 estimated Sunday; projection base 459 |
| 2026-11-22 | **454** | 459 × 0.990 = 454.4 |
| 2026-11-29 | **450** | 454 × 0.991 = 449.9 |
| 2026-12-06 | **446** | 450 × 0.992 = 446.4 |
| 2026-12-13 | **443** | 446 × 0.993 = 442.9 |

- **+1 `new` (8 days, 11-15 → 11-22) = 71 + 454 = 525.** +2 **450**; +3 **446**; +4 **443**.
- Cumulative: 11376 + 525 = **11901**; +450 = **12351**; +446 = **12797**; +443 = **13240**.
  Σ new = 525 + 450 + 446 + 443 = **1864** = 13240 − 11376 ✔.
- Daily sanity: 1864 / 29 days = **64.3/day** against the current 459/7 = 65.6/day — −2.0%, consistent
  with a −0.85%/wk path over a ~2-week midpoint ✔.

**Deaths — two routes, weighting unchanged (0.40 A / 0.60 B).**
*Route A (marginal CFR on the case path).* Observed same-interval CFR 0.455, 0.561, 0.506, 0.498,
**0.543** (est.); four-week robust 1000/1895 = **0.5277**; eight-week 1870/3714 = **0.5035**; latest
Mon–Sat block 214/386 = **0.5544**; rolling-7 at the anchor 245/456 = **0.5373**. Adopted CFR path
**0.527, 0.521, 0.515, 0.510** — a glide from the four-week base toward (but not all the way to) the
eight-week base, damping the latest block (0.554) as partly noise.
→ 0.527 × 454 = **239.3**; 0.521 × 450 = **234.5**; 0.515 × 446 = **229.7**; 0.510 × 443 = **225.9**.
*Route B (direct death trend).* Fitted values at w/e 11-15: 4-point **232.4**, 5-point **243.6**, 6-point
**245.5**, 7-point **247.8**, 8-point **254.9**, 9-point **252.0**; mean = 1476.2/6 = **246.0**.
Base = 0.5 × 248 + 0.25 × 246.0 + 0.25 × 245 (rolling-7 at the anchor) = 124 + 61.5 + 61.25 = 246.75 →
**base 247**; same weekly ratios → **244.5, 242.3, 240.3, 238.6**.
*Adopted = 0.40 A + 0.60 B* (no calibration haircut: the prior +1 was only +6.9% over, well inside band,
and the base is already pulled down by Route A):
+1 95.72 + 146.70 = 242.42 → **242**; +2 93.80 + 145.38 = 239.18 → **239**;
+3 91.88 + 144.18 = 236.06 → **236**; +4 90.36 + 143.16 = 233.52 → **234**.

- **+1 `new` (8 days) = 34 + 242 = 276.** +2 **239**; +3 **236**; +4 **234**.
- Cumulative: 5568 + 276 = **5844**; +239 = **6083**; +236 = **6319**; +234 = **6553**.
  Σ new = **985** = 6553 − 5568 ✔.

**CFR coherence (all data-estimated).**
- Reported cumulative confirmed CFR at anchor **5568/11376 = 48.95%** — **+0.20 pp** on 48.75% (11-07),
  after +0.00 pp the week before. The drift has resumed.
- Forecast cumulative CFR path: 5844/11901 = **49.11%** → 6083/12351 = **49.25%** → 6319/12797 =
  **49.38%** → 6553/13240 = **49.49%**; drift **+0.135 pp/week**, between this week's +0.20 and last
  week's +0.00.
- Forecast marginal CFR on the cumulative increments: 276/525 = **0.5257**; 515/975 = **0.5282**;
  751/1421 = **0.5285**; 985/1864 = **0.5284** — inside the observed same-interval range **0.455–0.561**,
  at the four-week base (0.5277), 2.5 pp above the eight-week base (0.5035), and far below the
  outcome-split ceiling 5568/(5568+3083) = **64.36%**. This is the most consequential judgement in the
  file: holding the eight-week 0.5035 instead would put +4 weekly deaths at ~223 (≈ the lo20 of the
  adopted ladder); holding the latest Mon–Sat 0.5544 would put it at ~246 (≈ the hi10).
  **Last run this judgement sat at ~0.500; the move to ~0.528 follows the observed death uptick.**

### 3.3 Intervals — construction and how width changes across horizons

Both `new` and `cumulative` are read off **one joint predictive distribution** on the cumulative-increment
path: quantile = median × exp(σ·z) with **σ_up > σ_dn** (mild right skew), because (i) the counting
process is bounded below by zero, (ii) ~1221 suspects stand in isolation with the 07-22 event a
demonstrated release mechanism, and (iii) the active-case pool is still growing.
z: 5th −1.645, 10th −1.282, 15th −1.036, 20th −0.842, 25th −0.674, 30th −0.524, 35th −0.385, 40th −0.253,
45th −0.126, 50th 0, mirrored above.

Empirical calibration: sd of the last eight weekly log ratios is **0.1293** (cases; mean −0.0048) and
**0.1477** (deaths; mean +0.0138); both tighter than last run (0.1396 / 0.1561) as the 10-25 death spike
and its reversion fall further into the window.

| target | +1 σ_dn/σ_up | +2 | +3 | +4 |
|---|---|---|---|---|
| cases, cumulative increment | 0.1650 / 0.1900 | 0.2000 / 0.2250 | 0.2300 / 0.2600 | 0.2550 / 0.2900 |
| cases, weekly `new` | (= +1 increment) | 0.2150 / 0.2400 | 0.2500 / 0.2800 | 0.2800 / 0.3150 |
| deaths, cumulative increment | 0.1900 / 0.2200 | 0.2300 / 0.2600 | 0.2650 / 0.3000 | 0.2950 / 0.3350 |
| deaths, weekly `new` | (= +1 increment) | 0.2500 / 0.2800 | 0.2900 / 0.3250 | 0.3250 / 0.3650 |

(σ_dn narrowed by 0.005 at every cell for both metrics on the tighter empirical sd, the dead-on +1 case
score and the zero INSP-only days; **σ_up held unchanged** for both, because the 20% jump in the standing
suspect stock is a genuine new upside risk. The band is therefore slightly *more* right-skewed than last
run.)

Worked example (cases +1, median 525): lo90 = 525 × exp(−1.645 × 0.165) = 525 × exp(−0.271425) =
525 × 0.762292 = 400.2 → **400**; hi90 = 525 × exp(1.645 × 0.190) = 525 × 1.366906 = 717.6 → **718**;
lo50 = 525 × exp(−0.674 × 0.165) = 525 × 0.894751 = 469.7 → **470**;
hi50 = 525 × exp(0.674 × 0.190) = 525 × 1.136621 = 596.7 → **597**.
Cumulative = 11376 + each, so **+1 cumulative = anchor + +1 new at every quantile** by construction ✔
(11376 + 400 = 11776 … 11376 + 718 = 12094).
Worked example (deaths +3 cumulative increment, median 751): lo90 = 751 × exp(−1.645 × 0.265) =
751 × 0.646666 = 485.6 → **486** → cumulative 5568 + 486 = **6054**; hi90 = 751 × exp(1.645 × 0.300) =
751 × 1.638039 = 1230.2 → **1230** → **6798**.

**Why the widths move the way they do.**
1. *Cumulative increments widen with horizon* (case 90% band −23.8/+36.8% at +1 → −34.3/+61.1% at +4):
   trend uncertainty compounds, and the week-to-week case ratios realised over the last eight weeks span
   0.81–1.27.
2. *Weekly `new` is relatively wider than the cumulative increment at the same horizon* (+4 new 90%:
   −36.8/+68.0% vs +4 increment −34.3/+61.1%): a single week is noisier than a four-week aggregate in
   which oscillation partly averages out. Successive four-week case sums (1930, 1956, 1926, 1895) differ
   by ≤3% while single weeks have moved ±27%.
3. *Deaths are wider than cases at the same horizon and type* (σ + 0.025–0.045): roughly half the counts
   (more Poisson noise), a lumpier retrospective-confirmation arrival process, a demonstrated 29%
   single-week excursion in the sample — and, new this week, a short-run slope that disagrees in sign
   with the case series.
4. *The +1 band is barely narrower than last run's* despite the perfect +1 case score, because the +1
   window is again an **8-day bridge containing one estimated day**, and because the one-week death
   excursion has not yet been confirmed or reverted.

Daily-terms sanity: +4 case cumulative-increment lo90 1225 over 29 days = **42.2/day** (−36% on the
current 65.6/day, i.e. a sustained ≈−10%/week slide — the space left for an intervention or chain
depletion that the repo does not record) and hi90 3003 = **103.6/day** (+58%, the plateau resuming or a
backlog release from the enlarged suspect stock landing). +4 weekly-new hi90 **744** is 16% above the
all-time weekly peak of 640 — ~5% mass on a frank resurgence past August, appropriate with Rt ≈ 0.98 and
a growing active pool.

**Monotonicity checks (all ✔).** Case cumulative increments at every quantile: lo90 400/702/973/1225;
lo50 470/852/1217/1570; median 525/975/1421/1864; hi50 597/1135/1693/2266; hi90 718/1412/2179/3003.
Deaths: lo90 202/353/486/606; lo50 243/441/628/807; median 276/515/751/985; hi50 320/614/919/1235;
hi90 396/790/1230/1709. Cumulative levels therefore exceed the anchor (11376 / 5568) and are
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
| weekly level now (w/e 11-15) | **457** (6/7 observed + 71 est.) | **248** (6/7 + 34 est.) |
| last complete published week (11-08) | 458 | 228 |
| Mon–Sat 6-day block, last step | 388 → **386** (−0.5%) | 197 → **214** (**+8.6%**) |
| rolling-7 window, 11-07 → 11-14 | 453 → **456** (+0.7%) | 220 → **245** (**+11.4%**) |
| Mon–Sat 3/4/5/6-block log slopes | −2.6% / −2.2% / −1.6% / −1.1% per wk | **+3.9%** / −3.6% / −1.0% / −0.1% |
| Sunday-weekly 3/4/5/6/7/8/9-pt slopes | −1.6 / **−3.4** / −2.2 / −0.9 / −0.9 / +1.2 / +0.7% | +1.9 / **−4.5** / +0.1 / +0.7 / +1.2 / +2.7 / +2.2% |
| peak-to-now (13 wk) | 457/640 → −2.57%/wk | 248/367 → −2.99%/wk |
| trough-to-now (7 wk, from w/e 09-27) | 457/383 → **+2.55%/wk** | 248/192 → **+3.71%/wk** |
| Rt proxy = exp(2·slope) | **0.93 – 1.03**, central **0.98** | **0.91 – 1.05**, central **1.02** |
| latest-direction override | **flat (+0.7%/wk on rolling-7)** | **rising (+11.4%/wk)** |
| reporting artefact in the block? | small — the Sunday factor is back near 1 (1.082) | small — factor 0.944; no batch spike in the daily increments |

`continued_trend` means **"the established medium-run regime persists"** — the shallow post-peak decline
that has governed each reported series since 2026-08-16 (cases −2.57%/wk, deaths −2.99%/wk over 13
weeks), i.e. a net change per week between the `peak_decline` boundary and −0.7%/week. This convention is
held unchanged from the last eight runs so the files stay comparable. The case median path sits squarely
inside `continued_trend` at every horizon (net ratios 0.990, 0.981, 0.973, 0.966 against CT/PL boundaries
0.993, 0.986, 0.979, 0.972) — but only just, by 0.3–0.6 pp, so the CT bin is narrow at the top and much of
the ladder spills into `plateau`/`reacceleration`. Death net ratios are identical by construction (the
same step ratios), so deaths are also inside CT at every horizon — but the death *level* has just risen
7% week-on-week, so the death ladder straddles its boundaries much more widely.

### 4.2 Bins, and the probabilities read off the Numbers distribution

Bins on the net change in the weekly level at +k versus now. **"Now" = the §3.2 projection base
(cases 459, deaths 247)**, not the raw estimate, so that the bins and the Numbers medians share one
origin.

- **`peak_decline` boundary = (steepest sustained three-week fall in this outbreak)^k.**
  Cases: w/e 09-06 (586) → 09-27 (383) = 0.653584; ln/3 = −0.141846 → **0.868**.
  Deaths: 276 → 192 = 0.695652; ln/3 = −0.120968 → **0.886**. Both unchanged — the steepest new
  three-week candidates are cases 10-25 → 11-15 (508 → 457, 0.965/wk) and deaths 10-25 → 11-15
  (285 → 248, 0.955/wk), neither close.
- **`continued_trend` / `plateau` boundary = 0.993^k** (held): a net decline shallower than
  **0.7%/week** counts as the decline having stopped.
- **`plateau` / `reacceleration` boundary = 1 + c_k, c_k = 0.05 / 0.09 / 0.12 / 0.15** (structural prior,
  unchanged): a clear net upward move, widening with horizon.

| horizon | cases: PD < | CT | PL | RA > | deaths: PD < | CT | PL | RA > |
|---|---|---|---|---|---|---|---|---|
| +1 | 398.4 | 398.4–455.8 | 455.8–482.0 | 482.0 | 218.8 | 218.8–245.3 | 245.3–259.4 | 259.4 |
| +2 | 345.8 | 345.8–452.6 | 452.6–500.3 | 500.3 | 193.9 | 193.9–243.6 | 243.6–269.2 | 269.2 |
| +3 | 300.2 | 300.2–449.3 | 449.3–514.1 | 514.1 | 171.8 | 171.8–241.8 | 241.8–276.6 | 276.6 |
| +4 | 260.5 | 260.5–446.3 | 446.3–527.9 | 527.9 | 152.2 | 152.2–240.1 | 240.1–284.1 | 284.1 |

(459 × 0.868 / 0.753424 / 0.653972 / 0.567647 = 398.4 / 345.8 / 300.2 / 260.5;
459 × 0.993^k = 455.8 / 452.6 / 449.3 / 446.3; 459 × 1.05/1.09/1.12/1.15 = 482.0/500.3/514.1/527.9.
247 × 0.886 / 0.784996 / 0.695506 / 0.616218 = 218.8 / 193.9 / 171.8 / 152.2;
247 × 0.993^k = 245.3 / 243.6 / 241.8 / 240.1; 247 × 1.05/1.09/1.12/1.15 = 259.4/269.2/276.6/284.1.)

**The probabilities are the Numbers predictive mass in each bin — not free-hand**, read by linear
interpolation along the whole 19-point ladder, never from the median alone.
At +2/+3/+4 the Numbers weekly-`new` ladder **is** the weekly level. At **+1 the Numbers ladder is an
8-day bridge**, so it is scaled to the weekly level by the median share of the forecast week in the
bridge: cases 454/525 = **0.864762**, deaths 242/276 = **0.876812**. (Scaling, rather than subtracting a
fixed Sunday, preserves relative spread; it slightly overstates the weekly level's dispersion because the
Sunday is partly pinned by the week-to-date — stated as the approximation it is.)

*Worked example — cases +1.* Scaled ladder (5th…95th): 345.9, 367.5, 383.1, 395.2, 406.4, 416.8, 426.3,
435.8, 444.5, **454.0**, 465.2, 476.5, 488.6, 501.6, 516.3, 532.7, 552.6, 579.4, 620.9.
P(level < 398.4) = 20 + 5 × (398.4 − 395.2)/(406.4 − 395.2) = 20 + 1.43 = **21.43%** → `peak_decline`.
P(< 455.8) = 50 + 5 × 1.8/11.2 = **50.80%** → `continued_trend` = 50.80 − 21.43 = **29.37%**.
P(< 482.0) = 60 + 5 × 5.45/12.1 = **62.25%** → `plateau` = **11.45%**; `reacceleration` = **37.75%**.
Sum 100.00 ✔.

*Worked example — deaths +1.* Scaled ladder: 177.1, 189.4, 199.0, 206.1, 213.1, 219.2, 225.3, 230.6,
235.9, **242.0**, 249.0, 256.0, 263.0, 271.8, 280.6, 291.1, 304.3, 320.9, 347.2.
P(< 218.8) = 25 + 5 × 5.7/6.1 = **29.67%**; P(< 245.3) = 50 + 5 × 3.3/7.0 = **52.36%**;
P(< 259.4) = 60 + 5 × 3.35/7.0 = **62.39%** → PD 0.2967, CT 0.2269, PL 0.1003, RA 0.3761.

*Worked example — cases +4.* Ladder 280, 309, 331, 350, 367, 383, 398, 413, 428, **443**, 461, 480, 500,
523, 548, 578, 614, 663, 744. P(< 260.5) = 5 − 5 × (280 − 260.5)/29 = **1.64%** (extrapolated below the
5th percentile on the lo90–lo80 gap); P(< 446.3) = 50 + 5 × 3.3/18 = **50.92%**;
P(< 527.9) = 70 + 5 × 4.85/25 = **70.97%** → PD 0.0164, CT 0.4928, PL 0.2005, RA 0.2903.

**DRC cases**

| horizon | raw (PD, CT, PL, RA) | continued_trend | reacceleration | plateau | peak_decline | any_substantial_change |
|---|---|---|---|---|---|---|
| +1 | 0.2143, 0.2937, 0.1145, 0.3775 | 0.29 | 0.38 | 0.12 | 0.21 | 0.71 |
| +2 | 0.1106, 0.3987, 0.1604, 0.3303 | 0.40 | 0.33 | 0.16 | 0.11 | 0.60 |
| +3 | 0.0575, 0.4528, 0.1847, 0.3050 | 0.45 | 0.31 | 0.18 | 0.06 | 0.55 |
| +4 | 0.0164, 0.4928, 0.2005, 0.2903 | 0.49 | 0.29 | 0.20 | 0.02 | 0.51 |

(Cut points: +2 P(<345.8) = 11.06%, P(<452.6) = 50.93%, P(<500.3) = 66.97%;
+3 P(<300.2) = 5.75%, P(<449.3) = 51.03%, P(<514.1) = 69.50%.)

**DRC deaths**

| horizon | raw (PD, CT, PL, RA) | continued_trend | reacceleration | plateau | peak_decline | any_substantial_change |
|---|---|---|---|---|---|---|
| +1 | 0.2967, 0.2269, 0.1003, 0.3761 | 0.23 | 0.37 | 0.10 | 0.30 | 0.77 |
| +2 | 0.1995, 0.3261, 0.1389, 0.3355 | 0.33 | 0.33 | 0.14 | 0.20 | 0.67 |
| +3 | 0.1367, 0.3923, 0.1579, 0.3131 | 0.39 | 0.31 | 0.16 | 0.14 | 0.61 |
| +4 | 0.0947, 0.4330, 0.1756, 0.2967 | 0.43 | 0.30 | 0.18 | 0.09 | 0.57 |

(Cut points: +2 P(<193.9) = 19.95%, P(<243.6) = 52.56%, P(<269.2) = 66.45%;
+3 P(<171.8) = 13.67%, P(<241.8) = 52.90%, P(<276.6) = 68.69%;
+4 P(<152.2) = 9.47%, P(<240.1) = 52.77%, P(<284.1) = 70.33%.)

Every row sums to 1.00; `continued_trend + any_substantial_change = 1` and
`any = plateau + peak_decline + reacceleration` at every horizon ✔. Rounding is by **largest remainder**
on the ×100 values; all adjustments are 0.01. Cases: +1 floors 21/29/11/37 = 98, top two RA (.75) and
PL (.45) → 21/29/12/38; +2 floors 11/39/16/33 = 99, top CT (.87) → 11/40/16/33; +3 floors 5/45/18/30 =
98, top two PD (.75) and RA (.50) → 6/45/18/31; +4 floors 1/49/20/29 = 99, top PD (.64) → 2/49/20/29.
Deaths: +1 floors 29/22/10/37 = 98, top two CT (.69) and PD (.67) → 30/23/10/37; +2 floors 19/32/13/33 =
97, top three PD (.95), PL (.89), CT (.61) → 20/33/14/33; +3 floors 13/39/15/31 = 98, top two PL (.79)
and PD (.67) → 14/39/16/31; +4 floors 9/43/17/29 = 98, top two RA (.67) and PL (.56) → 9/43/18/30.

**Reading the pattern.**
- `continued_trend` **rises** with horizon for both metrics (cases 0.29 → 0.49, deaths 0.23 → 0.43) and
  `peak_decline` falls. This is arithmetic, not a change of view: at +1 the CT bin spans only 398.4–455.8
  (net −13% to −0.7%), a window a single week's ±13% oscillation overshoots easily; at +4 it spans
  260.5–446.3 and covers half the mass. Point-in-time probabilities need not be monotone ✔.
- **Case `reacceleration` rises slightly versus last run at +1 and +2** (0.36 → 0.38, 0.31 → 0.33) and
  `peak_decline` falls (0.23 → 0.21, 0.13 → 0.11). Both follow mechanically from the flatter median
  path: with a −1.0% first step instead of −1.7%, the RA boundary now sits only 6.2% above the +1 median
  (was 6.8%) and the PD boundary 12.2% below it.
- **Death `peak_decline` at +1 rises 0.29 → 0.30 and `continued_trend` 0.22 → 0.23** even though the
  death *level* was raised 6%: "now" (247) sits 2.1% above the +1 median (242), so the whole ladder is
  shifted left relative to boundaries that scale with "now". Death `any` falls at +3/+4 (0.61 held,
  0.56 → 0.57) as the wider death bands offset the shallower PD boundary.
- `peak_decline` for **cases** is now very small far out (0.06 at +3, **0.02** at +4), lower than last
  run (0.07 / 0.03), because the median path is flatter. A ≥13%/week fall *sustained for four weeks*
  remains remote on a series whose steepest realised three-week fall is the 09-06→09-27 episode. If a new
  intervention were deployed inside the window (nothing in the repo records one), this bin would be the
  one that is too small — stated as the main model risk in this deliverable.
- **Reporting artefacts can move these regimes** — they are defined on the *reported* series. This week
  the Sunday factor is nearly neutral (1.082 / 0.944), so unlike last run it is not moving the bins; the
  live artefact risk is instead the **suspect stock**: a partial release from the ~1221 standing pool
  would push mass from PD into PL/RA at every horizon. Had the factor been left at last run's 1.12/1.00
  "now" would be 460/248 and the +1 case split would be ~0.22/0.29/0.11/0.38 — a ≤0.01 move, i.e. the
  Sunday judgement is **not** load-bearing for turning points this week.
- **Death `any` ≥ case `any` at every horizon** (0.77/0.67/0.61/0.57 vs 0.71/0.60/0.55/0.51), because the
  death bands are wider and the death PD boundary is shallower (0.886 vs 0.868).

---

## 5. Deliverable 3 — Spillover

**Evidence used.**
1. *Realised precedent (in-repo).* 15 of Uganda's 20 cases are `imported_cases` and 5 are `local_cases` —
   cross-border spread from DRC has already happened and produced onward generations (5/15 = 0.33).
2. *Base rate (in-repo).* Across 26.29 weeks (2026-05-14 → 2026-11-14 = 184 days) in which DRC reached
   11376 confirmed cases, **exactly one** neighbour recorded a case (Uganda), all importations in the
   first ~6 weeks; Uganda's last case was 2026-06-21, i.e. **146 days** before the anchor and **149 days
   (21.29 weeks)** before the cutoff. **Eight of nine neighbours have recorded no case in ~26 weeks.**
3. *Force of infection (in-repo).* The four-week post-cutoff forecast increment is **1728** against last
   run's 1713 (ratio **1.0088**); the neighbour case-free base lengthened from 20.29 to 21.29 weeks
   (ratio **0.9530**). Product **0.9614** → per-neighbour +4 importation probabilities are **cut 4%**
   (against 10% last run). The much smaller cut is the direct consequence of §3.2: DRC incidence has
   stopped falling, so the only thing still pushing the numbers down is the lengthening case-free record.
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
is **112 days stale**, so a Uganda event since late July would be invisible here — the single largest
unquantifiable risk in this deliverable, now four weeks larger again.

**Construction.** The event window starts at the cutoff (2026-11-17T00:00Z), spanning **5 / 12 / 19 / 26
days** to +1/+2/+3/+4. A +4 cumulative importation probability is set per neighbour, then scaled back to
+1…+3 in proportion to the cumulative forecast DRC incidence **inside** the event window. From §3.2 the
anchor→horizon case increments are 525 / 975 / 1421 / 1864, of which the two pre-cutoff days (Sun 11-15 ≈
71 and Mon 11-16 ≈ 454/7 ≈ 65, total **136**) are removed: **389 / 839 / 1285 / 1728**, giving fractions
389/1728 = **0.225116**, 839/1728 = **0.485532**, 1285/1728 = **0.743634**, **1.000000**. This makes the
spillover CSV a mechanical function of the Numbers CSV.

**Uganda is set from its own record, then cross-checked against that scaling.** Nine distinct case-arrival
days occurred in outbreak weeks 1–6, then **zero in the following 21.29 weeks**; a Jeffreys-style weekly
point estimate is 0.5/21.29 = **0.0235/week**. Last run's adopted hazard 0.050/week × 0.96 = **0.0432/week
adopted**. Cumulative hazard H = 0.0432 × days/7 → 0.030857, 0.074057, 0.117257, 0.160457;
P(≥1) = 1 − e^(−H) = **0.030, 0.071, 0.111, 0.148**. The incidence-fraction route from a +4 of **0.149**
gives 0.034 / 0.072 / 0.111 / 0.149. The two views agree to within **0.004** at every horizon; the
incidence-scaled values are adopted for consistency with the other eight neighbours.

| neighbour | rationale (structural prior where noted) | imported +4 | f_max = P(onward \| imported) |
|---|---|---|---|
| Uganda | the only neighbour with realised importation; 7 PoEs / 4357 passengers per day from the two epicentre provinces; 21 weeks case-free with 98.8% contact-tracing completion | **0.149** | 0.30 (evidenced: 5/15 = 0.33, damped for demonstrated tracing) |
| Rwanda | direct Nord-Kivu/Sud-Kivu border, densest formal traffic; strong response capacity partly offsets | 0.061 | 0.25 |
| South Sudan | borders NE DRC (Ituri/Haut-Uele); weak surveillance, high informal movement | 0.053 | 0.45 |
| Burundi | Sud-Kivu border, dense movement | 0.039 | 0.35 |
| Tanzania | lake/land border, lower-volume corridors | 0.027 | 0.35 |
| Central African Republic | northern DRC border, remote, weak capacity | 0.019 | 0.45 |
| Republic of the Congo | western DRC / Kinshasa–Brazzaville corridor, far from the inferred epicentre | 0.019 | 0.32 |
| Zambia | southern DRC border, far from the epicentre | 0.017 | 0.30 |
| Angola | south-western DRC border, farthest | 0.013 | 0.30 |

Scaling arithmetic (example, Rwanda): +1 = 0.061 × 0.225116 = 0.013732 → **0.014**;
+2 = 0.061 × 0.485532 = 0.029617 → **0.030**; +3 = 0.061 × 0.743634 = 0.045362 → **0.045**; +4 **0.061**.

**`ANY_NEIGHBOUR` dependence assumption.** The dominant common driver — DRC incidence near the borders —
is already shared, because every neighbour's probability is scaled by the *same* Numbers path. Conditional
on that path, residual cross-border events are treated as **independent**, so ANY = 1 − ∏(1 − p_i).
Correlated shocks (one large movement event) would push ANY toward max_i p_i; the bound check confirms
the result stays well inside the admissible range.

| horizon | ∏(1 − p_i) | ANY imported | max_i p_i | Σ_i p_i | bounds hold |
|---|---|---|---|---|---|
| +1 | 0.913155 | **0.087** | 0.034 | 0.090 | ✔ |
| +2 | 0.822074 | **0.178** | 0.072 | 0.192 | ✔ |
| +3 | 0.737531 | **0.262** | 0.111 | 0.295 | ✔ |
| +4 | 0.660678 | **0.339** | 0.149 | 0.397 | ✔ |

(+4 product: 0.851 × 0.939 = 0.799089; × 0.947 = 0.756737; × 0.961 = 0.727224; × 0.973 = 0.707589;
× 0.981 = 0.694145; × 0.981 = 0.680956; × 0.983 = 0.669380; × 0.987 = **0.660678**.)

**`local_transmission` = imported × f_max × lag_k**, with lag_k = (0.40, 0.65, 0.84, 1.00) for the
5/12/19/26-day windows, reflecting the ~1–2 week delay to a detectable second generation (structural
prior). Worked examples: Uganda +3 = 0.111 × 0.30 × 0.84 = 0.027972 → **0.028**; South Sudan +4 =
0.053 × 0.45 × 1.00 = 0.023850 → **0.024**; Angola +1 = 0.003 × 0.30 × 0.40 = 0.00036 → **0.001**
(floored to stay interior). `ANY_NEIGHBOUR` local by the same product formula on the rounded
per-neighbour locals: +1 **0.013** (Σ 0.013, max 0.004 ✔), +2 **0.041** (Σ 0.042, max 0.014 ✔),
+3 **0.079** (Σ 0.082, max 0.028 ✔), +4 **0.124** (Σ 0.131, max 0.045 ✔).

`local ≤ imported` and non-decreasing across +1…+4 hold for every entity at every horizon; no probability
is 0.000 or 1.000 (minimum 0.001, maximum 0.339).

---

## 6. Deliverable 4 — Underreporting (present-state nowcast at 2026-11-14, no horizons)

The target is the share of **true** cases (by symptom onset) and deaths (by date of death) up to the
anchor that is **never** reported as confirmed. Reports still pending belong to §7.

**Signal 1 — observed-vs-expected CFR: adverse, the drift has resumed.**
Reported confirmed CFR = 5568/11376 = **48.95%**, against 48.75% at 11-07 — **+0.20 pp**, after +0.00 pp
last week and +0.16 / +0.41 pp before that. The marginal (weekly) CFR rose 0.498 → **0.543**; the latest
Mon–Sat block is 214/386 = **0.554**, near the top of the observed range 0.455–0.561. At an unchanged
true CFR, a *rising* reported CFR means case ascertainment is again losing ground to death ascertainment
(milder and surviving cases are the ones missed first). Partly offsetting: the outcome-based figure
5568/(5568 + 3083) = **64.36%** edged *down* from 64.42%, because recoveries accelerated (143 vs 116 in
the week). The only in-repo counterfactual for a well-ascertained, early-detected BDBV cohort remains
Uganda: **2/20 = 10%** (3525 tests for 20 confirmed = 176 tests per case); the DRC-vs-Uganda gap cannot
plausibly be all care quality. **Net: adverse for cases, neutral-to-favourable for deaths.**

**Signal 2 — community deaths / retro-confirmation: unchanged, adverse.** The single-day +236 confirmed
deaths on 2026-07-22 (64% of that day's +369 cases) remains direct evidence of a standing pool of deaths
not confirmed when they occurred. `national_cumulative_suspected_deaths` was last populated 2026-07-11
(value 91) — the suspected-death channel has now been dark for **126 days (18.0 weeks)**.

**Signal 3 — testing / lab backlog: still cannot assess; ~102 days stale.**
`national_suspected_cases_under_investigation` has no reading after **2026-08-04/05**. Its ratio to
cumulative confirmations **cannot be read as ascertainment improving**, because the numerator is frozen.

**Signal 4 — care-seeking / isolation access: clearly adverse, and the biggest move of the week.** Weekly
means of `national_suspected_cases_in_isolation`: 917.1 (w/e 10-18) → 1052.8 → 1011.7 → 1014.8 →
**1221.1** (11-08…11-14: 966, 651, 981, 1676, 1538, 1055, 1681 = 8548/7). The stock is up **20.3%** while
confirmations are flat (460 → 457), so suspects per unit of weekly confirmed incidence rose 2.21 →
**2.672** and days' worth at ~65.3 confirmations/day rose 15.4 → **18.7** (13.2 in early October).
**Unlike last week, the rise is not mechanical**: the denominator did not fall. Two readings remain —
deteriorating confirmation throughput (adverse for the case reporting rate) or a genuine intake surge
whose confirmations are merely pending (which belongs to §7, not here). The indicator's own volatility
(651 → 1681 inside one week) means neither can be isolated, so the signal is taken as **adverse but
damped**: it moves the case median down 0.007 and widens the band rather than forcing a large cut.

**Signal 5 — contact follow-up: could not assess for DRC.** DRC reports no contact-tracing completeness
in this feed; Uganda's 98.8% figure is 112 days stale. The absence of the DRC metric is itself a
surveillance-completeness gap.

**Signal 6 — publication-pipeline stability: favourable, best of the run series.** The mirror now reaches
**2026-11-14** for all four live columns, so **no day is INSP-only**; 2026-11-07 was **not revised** by
the catch-up (still 10920 / 5323), which validates last week's fallback patch; there is **no new**
`github_parser_conflicts` entry and **no new** supersession in `outdated_INSP_reports.csv`. Set against
that: still no row at all for 2026-11-02 (harmless, cumulatives are used) and the three suspected columns
remain dark.

**Triangulation → one reporting-rate distribution per metric.** Signal 1 moved adverse for cases and
mildly favourable for deaths; Signal 4 moved clearly adverse and is the first non-mechanical adverse
ascertainment signal in several runs; Signal 6 moved favourable; Signals 2, 3 and 5 are unchanged in
substance and one week staler. Net: **cut the case median 0.452 → 0.445** and **nudge deaths
0.628 → 0.630** — the asymmetry is exactly what a rising reported CFR implies if death ascertainment is
holding. The case band is **widened on both sides** (σ_dn 0.1130 → 0.1150, σ_up 0.1390 → 0.1400) because
the suspect-stock jump genuinely increases uncertainty in both directions; the death band is nudged
tighter (σ_dn 0.1250 → 0.1240, σ_up 0.1260 → 0.1250) on Signal 6.

| metric | reporting_rate median | 50% band | 90% band | underreporting_rate median | underreporting_factor median |
|---|---|---|---|---|---|
| DRC cases | **0.445** (was 0.452) | 0.367–0.539 | 0.256–0.675 | **0.555** | **2.25** |
| DRC deaths | **0.630** (was 0.628) | 0.546–0.714 | 0.426–0.836 | **0.370** | **1.59** |

Ladders are linear in z about the median with σ_dn = 0.1150 / σ_up = 0.1400 (cases) and
σ_dn = 0.1240 / σ_up = 0.1250 (deaths); e.g. cases lo90 = 0.445 − 1.645 × 0.1150 = 0.445 − 0.189175 =
**0.256**, hi90 = 0.445 + 1.645 × 0.1400 = 0.445 + 0.230300 = **0.675**; deaths lo90 =
0.630 − 1.645 × 0.1240 = **0.426**, hi90 = 0.630 + 1.645 × 0.1250 = **0.836**.
Deaths remain better ascertained than cases (fatal cases are conspicuous and Signal 2 shows they are
eventually retro-confirmed); the 18-week blackout of the suspected-death channel argues for a deeper cut,
but it is priced in the wide 90% band rather than the median.

**Implied true CFR** = reported marginal CFR × (rr_cases / rr_deaths) = ratio 0.445/0.630 = **0.706349**.
On the eight-week marginal (0.5035): 0.5035 × 0.706349 = **0.3556 → 35.6%**. On the four-week (0.5277):
0.5277 × 0.706349 = **0.3727 → 37.3%**. Central **≈ 36.5%**. Prior runs: 36.0, 35.7, 35.7, 35.6, 34.6,
34.8, 35.7, 35.3, 35.3, 35.8, 36.3, 36.0 — now **35.6–37.3%**, still **within ~2.7 pp across thirteen
runs** ✔, though the upper end is the highest yet and is driven entirely by this week's death uptick
through the four-week marginal. ~36–37% for BDBV with saturated care sits sensibly between Uganda's
well-managed 10% and the reported confirmed-cohort 49.0% / 64.4%. This is the quantitative link to the
CFR path in §3.2.

**Transforms are exact and quantile-consistent.** `underreporting_rate` quantiles are the mirrored
reporting-rate quantiles (lo90_u = 1 − hi90_r etc.); `underreporting_factor` quantiles are the
inverted-and-mirrored ones (lo90_f = 1/hi90_r, hi90_f = 1/lo90_r). Spot checks: 1 − 0.675 = 0.325 ✔;
1 − 0.445 = 0.555 ✔; 1 − 0.256 = 0.744 ✔; 1 − 0.836 = 0.164 ✔; 1 − 0.426 = 0.574 ✔;
1/0.675 = 1.4815 → 1.48 ✔; 1/0.445 = 2.2472 → 2.25 ✔; 1/0.256 = 3.9063 → 3.91 ✔;
1/0.630 = 1.5873 → 1.59 ✔; 1/0.836 = 1.1962 → 1.20 ✔; 1/0.426 = 2.3474 → 2.35 ✔.
Medians map to medians; no reporting_rate reaches 1.000 (maximum 0.836); all three quantities are monotone
transforms of the single reporting-rate distribution ✔.

---

## 7. Deliverable 5 — Late reporting (cohort week ending 2026-11-15)

This is the **recoverable** part of the shortfall; §6 is the permanent part. Together they partition the
missing reports, so `still_unreported_+4` ≥ the §6 `underreporting_rate`, the small excess being backfill
landing after +4.

**Structural note — calendar truncation again.** The cohort week is Mon 2026-11-09 → Sun 2026-11-15 and
the data end on Saturday 2026-11-14, so **6 of 7 days are observed**, exactly as the last three runs.

**Prior-run validation of this deliverable.** Last run's cohort week (w/e 11-08) is now fully published,
so its calendar component can be scored directly: the adopted Sunday completion was 72 cases / 33 deaths
against realised **70 / 31** — 2.9% and 6.5% too high, against 41% / 96% the run before. The calendar
component is now well controlled. The occurrence-date delay component still cannot be scored, because the
INSP series is cumulative by *report* date and no restatement has been logged
(`outdated_INSP_reports.csv` unchanged at 5 rows).

**DRC delay shape (from the data), and what changed this week.**
- The 07-22 event added +369 cases on a clean base of ~78/day → ≈291 retrospective cases ≈ 3.7 clean days
  ≈ **0.53 of a clean week**; and +236 deaths on a clean base of ~39/day → ≈197 retrospective deaths
  ≈ 5.1 clean days ≈ **0.72 of a clean week**. The retrospective uplift is proportionally larger for
  deaths than for cases; the asymmetry is carried below.
- **No retrospective restatement this week.** Because the INSP series is cumulative **by report date**, a
  case with onset in week W confirmed in W+1 increments W+1's cumulative rather than restating W's, so
  occurrence-date late attribution is structurally invisible and must be sized indirectly.
- Indirect sizing, cases: **~1221 suspects held against ~65.3 confirmations/day ≈ 18.7 days' worth**
  (last run ~15.4), ratio to weekly incidence **2.672** (was 2.21). The same linear map as prior runs
  (ratio 1.89 → ×1.24, +0.125 per unit of ratio) gives 1.24 + 0.125 × 0.782 = **1.338**; it is damped to
  **×1.31** for the indicator's own volatility (651 → 1681 inside one week), but **not** damped for a
  mechanical denominator effect as last week, because the denominator is flat. Still well below the
  07-22 precedent of ×1.53.
- Indirect sizing, deaths: the multiplier is **cut 1.26 → ×1.24**. The reported death series *rose* ~9%
  this week on every truncation-free window with no batch spike, which is most simply read as the
  standing retrospective-death pool discharging steadily into current reports — i.e. less of that pool
  remains to arrive late for *this* cohort. The suspect-stock jump is an indicator of suspected **cases**
  and is not transferred to the death channel.

**DRC cases arithmetic.**
- R_now (reported so far for the cohort week) = 11376 − 10990 = **386** (6 of 7 days).
- Calendar-complete = 386 + 71 = **457** (§3.1 Sunday factor 1.10).
- R_ever (eventual reported for that occurrence week) = 457 × **1.31** = 598.7 → **599**.
- T (true cases occurring in that week) = R_ever / permanent reporting rate = 599 / 0.445 = 1346.1 →
  **1346**.
- `unreported_this_week` = 1 − R_now/T = 1 − 386/1346 = 1 − 0.286776 = 0.713224 → **0.713**.
- Permanent shortfall = 1 − 0.445 = **0.555** (= §6's `underreporting_rate`).
  `still_unreported_+4` = **0.576** (0.021 above the floor = the post-+4 tail; raised from 0.019 because
  the suspect pool is now 20% larger relative to incidence, so marginally more backfill lands after four
  weeks).
- Total recoverable within 4 weeks = 0.713 − 0.576 = **0.137**.
- Split **62/22/10/6%** (structural prior, held; front-loaded because the Sunday calendar gap closes
  within days and sits inside the +1 week): 0.137 × 0.62 = 0.08494; × 0.22 = 0.03014; × 0.10 = 0.01370;
  × 0.06 = 0.00822 → **0.085, 0.030, 0.014, 0.008** (sum 0.137 exactly).
- Recursion: 0.713 − 0.085 = 0.628 → −0.030 = 0.598 → −0.014 = 0.584 → −0.008 = **0.576** ✔ (≥ 0.555 ✔).

**DRC deaths arithmetic.**
- R_now = 5568 − 5354 = **214** (6 of 7 days).
- Calendar-complete = 214 + 34 = **248** (§3.1 Sunday factor 0.96).
- R_ever = 248 × **1.24** = 307.5 → **308**.
- T = 308 / 0.630 = 488.9 → **489**.
- `unreported_this_week` = 1 − 214/489 = 1 − 0.437628 = 0.562372 → **0.562**.
- Permanent shortfall = 1 − 0.630 = **0.370**; `still_unreported_+4` = **0.386** (tail 0.016).
- Recoverable = 0.562 − 0.386 = **0.176** — still larger than for cases (0.137), the correct asymmetry:
  the death channel carries the bigger retrospective-confirmation component. The gap narrowed
  (0.185 → 0.176 for deaths, 0.133 → 0.137 for cases) because this week's evidence is of the death pool
  discharging and the case pool building.
- Split **60/23/11/6%** → 0.10560, 0.04048, 0.01936, 0.01056 → **0.106, 0.040, 0.019, 0.011**
  (sum 0.176 exactly).
- Recursion: 0.562 − 0.106 = 0.456 → −0.040 = 0.416 → −0.019 = 0.397 → −0.011 = **0.386** ✔ (≥ 0.370 ✔).

**Signals that could not be assessed.** There is no line-list, no onset-date or death-date distribution
and no reporting-delay distribution anywhere in the repo, so the *shape* of the delay (fast lab catch-up
vs dragged backlog) is inferred only from the 07-22 batch precedent and the isolation-stock ratio — both
indirect. The ~102-day-dark investigation queue means the size of the confirmable-but-unconfirmed pool is
unknown. The split percentages are **structural priors**. New this week: the isolation series' own
within-week range (651 → 1681) means the data cannot distinguish a genuine 20% intake surge from an
indicator-reporting artefact — the reason the case multiplier is damped to 1.31 rather than taken at the
mapped 1.338.

**Quantiles.** Derived from scenarios varying (i) the `R_ever` multiplier (cases 1.16–1.50, deaths
1.14–1.44), (ii) the permanent reporting rate across its §6 90% range, and (iii) the front-load share
(50–72%). Corner scenarios framing the case 90% range: *low* (×1.16 → 530, rr 0.675 → T 785) →
1 − 386/785 = **0.508**; *high* (×1.50 → 686, rr 0.256 → T 2680) → 1 − 386/2680 = **0.856**. Adopted 90%
band **[0.562, 0.850]** (corners are joint extremes and are not used as the 5th/95th percentiles).
Deaths: *low* (×1.14 → 283, rr 0.836 → T 339) → 1 − 214/339 = **0.369**; *high* (×1.44 → 357, rr 0.426 →
T 838) → 1 − 214/838 = **0.745**; adopted **[0.414, 0.714]**. Ladders are linear in z with
σ_dn = (median − lo90)/1.645 and σ_up = (hi90 − median)/1.645: cases **0.091793 / 0.083283**;
deaths **0.089970 / 0.092401**.

`late_report_fraction` ladders are lognormal multiples of their medians with the common multiplier set
(lo90 ×0.280, lo80 ×0.371, lo70 ×0.449, lo60 ×0.521, lo50 ×0.594, lo40 ×0.667, lo30 ×0.742, lo20 ×0.822,
lo10 ×0.907, hi10 ×1.066, hi20 ×1.137, hi30 ×1.215, hi40 ×1.304, hi50 ×1.407, hi60 ×1.532, hi70 ×1.690,
hi80 ×1.914, hi90 ×2.300) — the same wide, right-skewed shape as previous runs, reflecting that the
*timing* of backfill is far more uncertain than its total. Example (cases +1, median 0.085):
lo90 = 0.085 × 0.280 = 0.0238 → **0.024**; hi90 = 0.085 × 2.300 = 0.1955 → **0.196**.

`still_unreported_fraction` at quantile q is `unreported(q) − c_k × R_tot × f(q)`, where
R_tot = 0.137 (cases) / 0.176 (deaths); the cumulative recoverable amounts c_k × R_tot are
(0.085, 0.115, 0.129, 0.137) for cases and (0.106, 0.146, 0.165, 0.176) for deaths; and f(q) scales the
recoverable total across scenarios (larger when the permanent rate is high, i.e. at the low end of
`unreported`): cases f = 1.30, 1.22, 1.16, 1.12, 1.08, 1.05, 1.03, 1.02, 1.01, 1.00, 0.99, 0.98, 0.97,
0.95, 0.93, 0.90, 0.87, 0.80, 0.72 across lo90 → hi90; deaths f = 1.20, 1.15, 1.11, 1.08, 1.06, 1.04,
1.025, 1.015, 1.008, 1.00, 0.992, 0.984, 0.975, 0.962, 0.948, 0.928, 0.906, **0.860**, **0.795**
(the last two carried over from last run, where they were trimmed so that `still_unreported_+4` stays ≥
the §6 `underreporting_rate` at those quantiles: 0.680 − 0.176 × 0.860 = 0.529 ≥ 0.529 and
0.714 − 0.176 × 0.795 = 0.574 ≥ 0.574 — both now exactly binding).
Worked example (cases, median column): still_+1 = 0.713 − 0.085 = **0.628**; still_+4 = 0.713 − 0.137 =
**0.576** ✔. (Deaths lo90 +1: 0.414 − 0.106 × 1.20 = 0.414 − 0.1272 = **0.287**.)
Because the quantiles come from scenarios rather than from differencing, the identities hold **exactly at
the medians** and only approximately elsewhere, as the brief allows — but at **every** quantile level
`still_unreported` is non-increasing in k and ≤ `unreported_this_week`, verified row by row (cases lo90:
0.562 ≥ 0.452 > 0.413 > 0.394 > 0.384; cases hi90: 0.850 ≥ 0.789 > 0.767 > 0.757 > 0.751; deaths lo90:
0.414 ≥ 0.287 > 0.239 > 0.216 > 0.203; deaths hi90: 0.714 ≥ 0.630 > 0.598 > 0.583 > 0.574).
All fractions lie in [0, 1] ✔. `horizon_week_ending` (11-22, 11-29, 12-06, 12-13) is identical to the
numbers/turning-points/spread `horizon_date` values at the same +k ✔, and horizon 0 carries
`current_week_ending` 2026-11-15.

Median identities: cases 0.085 + 0.030 + 0.014 + 0.008 + 0.576 = **0.713** ✔;
deaths 0.106 + 0.040 + 0.019 + 0.011 + 0.386 = **0.562** ✔.

---

## 8. Cross-deliverable coherence

1. **Numbers ↔ turning points.** The regime probabilities are computed from the **same predictive
   distribution** as Numbers, by mapping each horizon's 19-point ladder through the bin boundaries and
   interpolating — never by classifying the median alone. At +2/+3/+4 the Numbers weekly-`new` ladder *is*
   the weekly level; at +1 it is the 8-day bridge, scaled by the median forecast-week share (cases
   0.864762, deaths 0.876812), with the approximation stated in §4.2. At cases +1 the median (454) sits
   inside `continued_trend`, yet `peak_decline` still gets 0.21 because 21.4% of the ladder lies below
   398.4 and `reacceleration` gets 0.38 because 37.8% lies above 482.0. Every row sums to 1.00 and every
   `any_substantial_change` is the exact sum of its three components ✔. The shift versus last run is
   driven entirely by the Numbers shift: the case path moved from 462 → 454/447/441/436 (−5.6% net) to
   459 → 454/450/446/443 (−3.5% net), and the death path from 231 → 228/224/221/218 to
   247 → 242/239/236/234 (a 7% higher level with the same step ratios). That is why case
   `reacceleration` rises at the near horizons (0.36 → 0.38 at +1) while case `peak_decline` falls
   (0.23 → 0.21, and 0.03 → 0.02 at +4), and why death `peak_decline` at +1 edges up (0.29 → 0.30)
   despite the higher death level — the bins scale with "now" (247), which sits 2.1% above the +1 median.
2. **Numbers ↔ underreporting.** Numbers forecast *reported* counts, so ascertainment enters them only
   through **changes** in reporting over the window. **Stable ascertainment is assumed in-window**: no
   drift in the reporting rate is built into the medians, so §6's revision (cases 0.452 → 0.445) changes
   the *interpretation* of the counts, not the counts. The joint reading this week is the tightest link
   in the file: the *same* two observations — the reported CFR drifting up 0.20 pp and the weekly
   marginal CFR moving 0.498 → 0.543 — simultaneously (a) raise §3.2's forecast marginal-CFR path to
   0.526–0.528 and (b) cut §6's case reporting rate relative to the death reporting rate, because a
   rising *reported* CFR at an unchanged *true* CFR is exactly what differential ascertainment looks
   like. The case-vs-death ascertainment gap (0.445 vs 0.630, ratio 0.706) turns the reported marginal
   CFR of 0.5035–0.5277 into a true CFR of **35.6–37.3%** — within ~2.7 pp of all twelve previous runs.
   The residual possibility that the ~1221 standing suspect pool is released into confirmations is priced
   into the **right tail** of §3.3 (+4 case hi90 3003 = 103.6/day, 58% above today's rate) and into the
   held-unchanged σ_up ladder, not into the median.
3. **Late reporting ↔ underreporting.** The two partition the missing reports and do not double count:
   `unreported_this_week` is the total shortfall for the cohort week, the §6 `underreporting_rate` is the
   permanent floor, the recoverable backfill is the difference. `still_unreported_+4` ≥
   `underreporting_rate` in both metrics by a deliberately small tail — cases 0.576 vs 0.555 (+0.021);
   deaths 0.386 vs 0.370 (+0.016) — and the inequality holds at **every** quantile level (cases lo90
   0.384 vs 0.325; hi90 0.751 vs 0.744; deaths lo90 0.203 vs 0.164; hi80 0.529 vs 0.529 and hi90 0.574 vs
   0.574, both exactly binding after the f-trims carried over from last run). Implied share of the
   cohort's true counts reported by +k (assuming the cohort's ascertainment matches §6):

   | +k | cases 1 − still_unrep | ÷ permanent ceiling 0.445 | deaths 1 − still_unrep | ÷ 0.630 |
   |---|---|---|---|---|
   | +1 | 0.372 | 83.6% of all reports that will ever arrive | 0.544 | 86.3% |
   | +2 | 0.402 | 90.3% | 0.584 | 92.7% |
   | +3 | 0.416 | 93.5% | 0.603 | 95.7% |
   | +4 | 0.424 | 95.3% | 0.614 | 97.5% |

   Both are plausible and close to last run (84.7% / 85.5% at +1) — correctly, because this cohort week
   has the same 6-of-7-day calendar structure; the small case drop reflects the larger pending-suspect
   pool. The brief's literal product `reporting_rate × (1 − still_unrep_+k)` gives 0.166/0.179/0.185/0.189
   (cases) and 0.343/0.368/0.380/0.387 (deaths); that product applies the ascertainment discount a second
   time to a fraction already expressed relative to *true* counts, so the direct column above is the
   coherent reading and is the one used for the plausibility check.
4. **Late reporting ↔ numbers.** The backlog assumption is shared and the arithmetic is the same. §7's
   `late_report_+1` of 0.085 of the true case cohort (≈ 0.085 × 1346 ≈ **114 cases**; deaths
   0.106 × 489 ≈ **52**) is the backfill from the 11-09…11-15 cohort that arrives inside the +1 window
   and is therefore part of §3.2's +1 increment of 525 / 276. Of that, the Sunday-11-15 completion
   (**71 cases / 34 deaths**) is the dominant, near-mechanical piece and is explicitly included in both —
   the same 71 and 34 appear in §3.2's +1 bridge and in §7's cohort completion, the tightest numerical
   link between the two deliverables. The recent *dip* is read in light of §7 and is now almost spent:
   with the Sunday factor back near 1 (1.082), only ~0.5 pp of the case series' two-week fall is a
   reporting-split artefact this week, against ~40% last week — which is precisely why the adopted case
   path flattens from −1.40%/wk to −0.85%/wk rather than steepening. In the other direction, the 20%
   jump in the suspect stock is a *pending-backlog* signal, so it raises §7's case `R_ever` multiplier
   (1.27 → 1.31) and keeps §3.3's right tail the wider one, but it is deliberately **not** added to
   §3.2's median, because the data cannot say when or whether those suspects convert.
5. **Spillover ↔ the rest.** Same anchor (2026-11-14), same horizon dates (11-22, 11-29, 12-06, 12-13),
   same `days_from_anchor` (8, 15, 22, 29), same hotspot read. The +1…+3 scaling fractions (0.225116,
   0.485532, 0.743634) are the Numbers CSV's own post-cutoff cumulative case increments divided by the +4
   increment, so any change in §3.2 propagates mechanically. The **×0.96 scaling** on every +4
   importation probability is the direct consequence of §3.2's four-week post-cutoff increment being
   essentially flat (1713 → 1728, +0.9%) while the neighbour case-free base lengthened 4.9% (20.29 →
   21.29 weeks) — a much smaller cut than last run's ×0.90, and the reason is exactly the Numbers story:
   DRC case incidence has **stopped declining**. The DRC trajectory near each border enters each
   neighbour's number through that single shared incidence path: the epicentre is placed on the eastern
   corridor by the only in-repo mobility evidence (all seven DRC→Uganda PoEs, 4357 passengers/day, in
   **Ituri and Nord Kivu**, the provinces supplying the Flowminder origins), so **Uganda (0.149) ≫
   Rwanda (0.061) > South Sudan (0.053) > Burundi (0.039)** dominate, while the western and southern
   neighbours (RoC, CAR, Zambia, Angola, 0.013–0.019) are farthest. Uganda's own hazard model
   (0.0432/week from its 21.29 zero weeks) and the incidence scaling agree to within 0.004 at every
   horizon — one exposure parameter, two views. Every non-Uganda four-week probability stays below 0.07,
   consistent with §4's verdict that DRC case transmission is flat-to-slightly-declining (Rt proxy ≈
   0.98, `continued_trend` the modal regime at +2…+4) without either collapsing or rebounding. The
   death-side *rise* lifts the severity signal but not the number of exported *infections*, so it is not
   allowed to raise the spillover numbers; it is reflected instead in the fact that the cut is only 4%
   rather than the 10% of last run.

---

## 9. Self-check

| deliverable | rows | checks |
|---|---|---|
| `forecasts/all/numbers/2026-11-17.csv` | **16** | 19-quantile header; ascending at every row; cumulative ≥ anchor (11376 / 5568) and non-decreasing across horizons at every quantile; `+1` cumulative = anchor + `+1` new at all 19 quantiles (11376 + 400 = 11776 … 11376 + 718 = 12094; 5568 + 202 = 5770 … 5568 + 396 = 5964); non-negative integers; DRC only |
| `forecasts/all/turning_points/2026-11-17.csv` | **40** | `continued_trend + any_substantial_change = 1` and `any = plateau + peak_decline + reacceleration` on all 8 metric×horizon blocks; probabilities to 2 dp; derived by interpolation from the Numbers ladder; non-monotone across horizons, as permitted |
| `forecasts/all/spread/2026-11-17.csv` | **80** | 9 neighbours + `ANY_NEIGHBOUR`; non-decreasing in k; `local ≤ imported` everywhere; `max_i p ≤ ANY ≤ min(1, Σ p)` at all four horizons for both events; 3 dp; all interior (0.001–0.339) |
| `forecasts/all/underreporting/2026-11-17.csv` | **6** | 3 quantities × 2 metrics; exact monotone transforms of one reporting-rate distribution; ascending; rates 3 dp, factor 2 dp; no horizon columns |
| `forecasts/all/future_underreporting/2026-11-17.csv` | **18** | 9 per metric; median identities exact; `still_unreported` non-increasing in k and ≤ `unreported_this_week` at every quantile level; `still_+4 ≥ §6 underreporting_rate` at every quantile; all fractions in [0,1]; 3 dp |

Shared-frame columns are identical across CSVs: `forecast_date` **2026-11-17**; `anchor_date`
**2026-11-14**; `days_from_anchor` **8 / 15 / 22 / 29**; `horizon_date` **2026-11-22 / 11-29 / 12-06 /
12-13**; `current_week_ending` **2026-11-15** with `horizon_week_ending` equal to `horizon_date` at the
same +k. Every current-outbreak figure traces to `data/processed/DRC_numerical_data_daily.csv`, its
metadata JSON, the Uganda files, `README_bdbv2026_mobility_data.md` or `outdated_INSP_reports.csv`.
