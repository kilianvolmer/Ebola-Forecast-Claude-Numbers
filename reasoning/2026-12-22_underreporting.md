# Current-underreporting nowcast — 2026 Bundibugyo Ebola outbreak, **DRC only**

**forecast_date:** 2026-12-22 (pipeline runtime contract)
**Information cutoff:** 2026-12-22T05:59Z — nothing published after this is used.
**Type:** present-state nowcast of the **permanent** undercount — true cases (by symptom onset) and true
deaths (by date of death) occurring up to `anchor_date` that are **never** reported as confirmed, *including*
reports that arrive after the anchor. Reports still pending are **not** underreporting here; those belong to
the late-reporting task. This is **not** a +1..+4 forecast of counts, regime or spillover.
**Country scope:** `country` = **DRC** only. Uganda enters solely as an in-repo *benchmark* for the
true-infection CFR (§4.2); no Uganda row is written.
**Output CSV:** `forecasts/underreporting/2026-12-22.csv` (6 data rows = 1 country × 2 metrics × 3
quantities, full 19-column quantile grid). No `_v2` suffix: `forecasts/underreporting/` previously held only
2026-07-28 … 2026-12-15 (glob verified); no 2026-12-22 file existed.
**Prior:** no `prior_forecasts/` mount this run. Per the runtime contract the in-repo prior round is
`forecasts/underreporting/2026-12-15.csv` + `reasoning/2026-12-15_underreporting.md` (r_c 0.576 / r_d 0.805).
It is a **prior, not a template**: every number below is re-derived from the data files. §7 scores it,
including its ten explicit pre-registered tests.

---

## 1. Sources actually read (all in-repo; no internet, no code execution; all arithmetic by hand)

| File (path under repo root) | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily national cumulative **confirmed** cases / deaths / recovered, plus `national_suspected_cases_in_isolation` and the (stale) suspected-case / suspected-death / under-investigation columns; 2026-05-14 → **2026-12-19**. **Seven** new dated rows since last week (12-13 … 12-19), but **the last row, 2026-12-19, is blank on BOTH confirmed cases and confirmed deaths** (it carries only `recovered` 3849 and `isolation` 909) — verified directly, and the reason is identified in §1.1. So only **six** rows (12-13 … 12-18) are complete on the primary metrics. **2026-11-02 still has no row at all** (series jumps 11-01 → 11-03); **2026-10-07 and 2026-10-08 remain blank** on cases and deaths; 10-25 still carries no isolation value. Rows re-read directly this run: all of 2026-10-01 … 10-31, 2026-11-01 … 12-19, plus 06-29/06-30 and the July suspected-death rows 07-01 … 07-11. **Last week's anchor row 12-12 still reads 13210 / 6598 / 3721 / 1082, unrevised; 12-05 still reads 12758 / 6332 / 3596 / 1019.** |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance = INSP (Institut National de Santé Publique, RDC) sitreps via the `INRB-UMIE/BDBV2026-Data` mirror plus a direct parse of the INSP sitrep PDF grid. **Mirror advanced 2026-12-12 → `latest_date` 2026-12-18** on all four live indicators: cases **13566**, deaths **6800**, recovered **3815**, isolation **1036** — the anchor is mirror-sourced for a **sixth** consecutive week. `github_parser_conflicts` **jumped 18 → 24 entries** (12-13 … 12-18). `insp_fallback` names **2026-12-19 / sitrep N°219** with `needed: true` and, for the first time in this run series, **non-empty `values`: cases `"71"`, deaths `"43"`, recovered `"3849"`, isolation `"909"`** — the 71/43 are daily increments, not cumulative totals, and the combined series shows them **rejected** (12-19 blank on both primary metrics) while the two cumulative/stock reads were accepted. `insp_gap_fallbacks` in the recent window now lists 10-07, 10-08, 10-15, 10-20, 10-22, 10-23 **and the new 12-19** entry. Suspected cases / under-investigation still `latest_date` **2026-08-04** (270 / 13393); `national_cumulative_suspected_deaths` still **2026-07-11**, value **91**. |
| `data/processed/outdated_INSP_reports.csv` | **Unchanged — still 5 rows**, newest `moved_at` 2026-10-05T00:19Z (N°140 → N°141), now **74 days** old at the anchor (10-05 → 12-18 = 26 + 30 + 18). **Eleventh consecutive week with no republication/correction event.** |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Benchmark only: the fully-resolved cohort **20 confirmed cases / 2 deaths / 18 recoveries**, `total_persons_tested` 3525, `contacts_completed_21_day_follow_up` 821 of `contacts_listed_all_time` 831, as-of **2026-07-28** (byte-identical for a seventeenth week; **143** days stale at the anchor, 147 at `forecast_date`). Used **solely** as the in-repo floor for DRC's true-infection CFR (§4.2); the contact-follow-up figure is **Uganda's** and is not transferred to DRC. |
| `data/processed/uganda/numerical_data_uganda_cases.csv`, `.../numerical_data_uganda_metadata.json` | Listed, not used (Uganda line-level roster / provenance; outside DRC scope). |
| `data/processed/README_bdbv2026_mobility_data.md` | Listed at the inventory level, **not used**: the mobility mirror is OD travel-time / displacement / CDR relocation data only. No case-ascertainment, burial, alert-outcome or testing-coverage measurement. |
| `reasoning/2026-12-15_underreporting.md`, `forecasts/underreporting/2026-12-15.csv` | Prior (r_c 0.576 / r_d 0.805), its `CFR_obs` 0.517, L=7 cohort mean 0.518116, `p_true` 0.369655, ratio 0.715, r_A 0.968, r_B 0.807, its method, and its **ten** pre-registered tests (§8 item 15 a–j), all scored in §7. |

### 1.1 Data-quality events this week

**The week's dominant event: the parser–mirror increment audit FAILED, and the parse regime produced three
distinct defects.** Last week's audit (14 of 14 exact) was the single largest favourable item in the prior.
This week it does not hold. Re-derived by hand, 12 of 12 case/death reconciliations:

| date | mirror cases | Δ cases | parser cases | mirror deaths | Δ deaths | parser deaths |
|---|---|---|---|---|---|---|
| 12-13 | 13278 | 13278 − 13210 = **68** | **67** ✗ | 6635 | 6635 − 6598 = **37** | **36** ✗ |
| 12-14 | 13346 | **68** | **68** ✓ | 6678 | **43** | **43** ✓ |
| 12-15 | 13392 | **46** | **46** ✓ | 6710 | **32** | **32** ✓ |
| 12-16 | 13445 | **53** | **53** ✓ | 6741 | **31** | **31** ✓ |
| 12-17 | 13493 | **48** | **48** ✓ | 6767 | **26** | **26** ✓ |
| 12-18 | 13566 | **73** | **73** ✓ | 6800 | **33** | **33** ✓ |

**10 of 12 reconcile exactly; 12-13 fails on both metrics, each off by exactly −1.** The anchor itself is
unaffected (12-18 reconciles, and the anchor value is mirror-sourced), and the mismatch is 1 in 13278 cases
(0.008%) and 1 in 6635 deaths (0.015%). But it is a failure, and the prior pre-registered what to do.

Two further parse-regime defects, both new:
- **12-15 wrong-cell read.** `github_parser_conflicts` for 12-15 also lists `national_cumulative_recovered_cases`:
  github **3782**, parser **1135**. The mirror's recovered increment that day is 3782 − 3760 = 22, so 1135 is
  not an increment either — **1135 is the isolation stock at 12-15** (series row verified). The parser read a
  different indicator's cell entirely.
- **12-19 fallback supplied increments as cumulative values.** `insp_fallback` fired for 12-19 (sitrep N°219)
  with `national_cumulative_confirmed_cases: "71"` and `national_cumulative_confirmed_deaths: "43"`. These are
  "new today" cells (13566 + 71 = 13637; 6800 + 43 = 6843 would be the cumulative levels). The pipeline's
  monotonicity guard **rejected both**, so the 12-19 row carries only `recovered` 3849 and `isolation` 909 and
  is **blank on both primary metrics**. The guard working is reassuring; the fact that the only channel able
  to extend the series past the mirror now emits unusable primary values is not.

> **Reading.** All three defects have one cause — parser cell-selection instability, the same regime change
> first seen on 12-06. Last week it was benign in content; this week it is not. It is debited once, in
> item 12, rather than spread across several items (no double-counting).

**Sixth consecutive mirror-sourced anchor, and the previous anchor held again.** `latest_date` moved
2026-12-12 → **2026-12-18** on all four published indicators. Last week's anchor **12-12 (13210/6598) is
still carried unchanged**, with no conflict entry disputing its *cumulative* value — the **tenth**
consecutive confirmation of a previously-published anchor. The prior's test (a) fires in its favourable
branch.

**Six complete dated rows, plus one blank-primaries row.** 12-13 … 12-18 each carry non-blank cases, deaths,
recovered and isolation; 12-19 does not. Six calendar days and **six report dates** in the measurement
window, so per-calendar-day and per-report-date normalisations coincide exactly again.

**The anchor is 4 days old** (12-18 → 12-22), one day older than last week (prior rounds: 4, 2, 3, 3, 3).

> **Disagreement with the series.** `data/processed/DRC_numerical_data_daily.csv` is the reference for all
> counts. The only in-repo figures that disagree with it are the **parser values retained in
> `github_parser_conflicts`** and the **rejected `insp_fallback` values for 12-19**: the six new
> daily-increment reads above (67/36, 68/43, 46/32, 53/31, 48/26, 73/33 — increments, not cumulative totals,
> used nowhere as levels), the 12-15 recovered mis-read (1135), the 12-19 fallback's 71/43, plus the standing
> earlier ones (12-06 … 12-12 increment reads; 10-30 deaths 5372 vs series 5058; 11-06 cases 10879 vs 10878
> and recovered 2935 vs 2919; 10-27 isolation 36 vs 936; 10-11 cases 9065 vs 9066; 08-02 under-investigation
> 14466 vs 14050; the 10-01/10-04/10-05/10-06 "4"/"2" fragments). In every case the series value is adopted,
> except the two standing `parser_preferred_override` dates (2026-08-08 cases 4209→**4294**, deaths
> 1916→**1960**; 2026-08-25 deaths 2755→**2744**).

**What did not improve.**
- **2026-11-02 was NOT backfilled.** The series still jumps 11-01 → 11-03.
- **10-07 and 10-08 still carry no cases or deaths**, now 72 and 71 days on. Permanently absent.
- **10-15, 10-20, 10-22 and 10-23 remain parser-only** (`insp_gap_fallbacks`).
- **No correction/republication event for an eleventh week** (`outdated_INSP_reports.csv` unchanged at 5 rows,
  newest 2026-10-05, **74 days** old).
- **Dark channels, darker still.** `national_cumulative_suspected_cases` / `..._under_investigation` stop at
  **2026-08-04** (270 / 13393): 08-04 → 12-18 = 27 + 30 + 31 + 30 + 18 = **136 days** stale (was 130).
  `national_cumulative_suspected_deaths` stops at **2026-07-11**, value 91: 20 + 31 + 30 + 31 + 30 + 18 =
  **160 days** stale (was 154). Twenty-first consecutive dark week.

**What turned favourable this week.**
- **The cohort CFR L-scan FELL at every lag, for the first time after five consecutive rises** (§3.2). L=7
  0.518116 → **0.517035**. The prior's decisive test (c) fires on its middle branch.
- **Death booking is no longer running ahead of the lagged case cohort** (§3.4): 202 booked against ~206
  expected, i.e. the five-week catch-up run has ended. This removes the main confound on the CFR level.
- **The r_B extrapolation stretch narrowed again**, 1.583× → **1.403×** (§3.5).
- **Isolation stock and per-case ratio remain inside both benign thresholds for a fourth consecutive week**
  (§3.6); within-week max/min **1.1033×**, the calmest of the record.
- **Tenth consecutive confirmed anchor; sixth consecutive mirror-sourced anchor.**

**What turned adverse this week.**
- **The parser–mirror audit failed on 12-13, plus two further parse defects** (§1.1 above). Prior test (j)
  fires on its adverse branch.
- **Anchor one day older (4 d) and one fewer complete dated row** (six, was seven).
- **Register momentum negative for a second consecutive week** (§3.4): outcome booking **−11.7%** with both
  legs negative (deaths −11.4%, recoveries −12.3%); no-outcome stock **rose** 2891 → **2951** (+2.08%); the
  vanishing window lengthened 44.42 → **45.78 d**; the direct stock/rate ratio 44.77 → **49.74 d**.
- **The flow-vs-cohort bracket blew out** from 0.011529 to **0.093434** — the widest of the record — and the
  de-lagged flow CFR (0.482092) fell **below** the cohort level for the first time (§3.1).
- **Case and death booking both fell hard** (3-point: cases −15.8%, deaths −17.4%), while the isolation
  per-case ratio rose **+22.3%** and throughput fell **−18.1%** — directionally the signature of a
  confirmation bottleneck beginning to form, though neither threshold is breached.
- **Dark clocks +6 days each** (suspected deaths **160 d**, queue **136 d**, sweep **149 d**, corrections
  **74 d**).

### 1.2 Source-agreement / authority check

DRC has one authoritative provenance chain (INSP, the national MoH institute) reaching the repo two ways: the
per-indicator mirror CSVs and a direct parse of the INSP sitrep PDF grid. The "conflicts" are
parser-vs-mirror *rendering/cell-selection* disputes on the **same national source**, not WHO/MoH-vs-
aggregator authority disputes. Standing resolutions re-checked and undisturbed (§1.1). **The DRC series in
`data/processed/` is the reference for all counts in this file.**

### 1.3 Benchmark availability — stated plainly

`Grep` across `data/` for `burial|community.?death|abscond|refus|turnaround|distrust|vaccin|insecur|
probable|case.?fatality|contact.?trac` (case-insensitive) returns **0 matches across 0 files**, re-run this
week. **There is no external expected-BDBV-CFR band anywhere in this repository.** The only CFR benchmark
applied below is derived **inside the repo** — the fully-resolved 20-case / 2-death Uganda cohort (§4.2) —
and it is labelled and treated as highly uncertain (n = 20). **No remembered or outside outbreak number is
used anywhere in this file.**

### 1.4 Safety boundary

Only population-level surveillance aggregates and high-level epidemiological summaries were read and used.
No laboratory, diagnostic, sample-collection or -processing, pathogen-handling, clinical-treatment, dosing or
experimental-protocol content was sought, retrieved, restated, transformed or reconstructed, and none was
inferred from memory or analogy. The one file that could plausibly have contained operational detail
(`README_bdbv2026_mobility_data.md`) was treated at the dataset-inventory level only and not used.

---

## 2. Frame and anchor

`anchor_date` = the latest date on or before the 2026-12-22T05:59Z cutoff on which the DRC series reports
either cumulative confirmed cases or deaths = **2026-12-18**.

*Why 12-18 and not 12-19.* The series' last row **is** 2026-12-19, but it carries **no** value for either
`national_cumulative_confirmed_cases` or `national_cumulative_confirmed_deaths` (verified directly; the row
holds only `recovered` 3849 and `isolation` 909, because the fallback's primary-metric values were increments
and were rejected — §1.1). The anchor definition requires a reported cumulative confirmed **case or death**
value, so 12-19 cannot anchor. 12-18 is the latest date that does, on both metrics.

> **Anchor: 2026-12-18 — confirmed cases C = 13566, confirmed deaths D = 6800.** Four days before
> `forecast_date`. Auxiliary indicators current at the same date: `recovered` **3815**, `isolation`
> **1036**. All of cases/deaths/recovered monotone; no reconstruction or quarantine needed. Source channel:
> **the mirror** (`latest_date` 2026-12-18 on all four indicator files), corroborated by INSP sitrep N°218
> and by the parser's exact-increment read for that date (+73/+33).

Older auxiliaries, used only where labelled: suspected cases / under-investigation at 2026-08-04; suspected
deaths at 2026-07-11.

*Target-definition note.* The series is indexed by report date, not by onset or death date. The quantity
nowcast is keyed to onset/death date up to the anchor, and includes reports that arrive later. The bridge
between the two is handled by (i) the lag-invariant de-lagged cohort CFR (§3.2) and (ii) the explicit
pending-vs-lost guard (§3.4), which prevents right-censoring from being read as underreporting.

---

## 3. Signals: value, arithmetic, direction, magnitude

### 3.0 Base quantities and the new window

**At the anchor (2026-12-18):**
- Crude cumulative CFR = 6800 / 13566 = **0.501253**
  [13566 × 0.5 = 6783; 6800 − 6783 = 17; 17/13566 = 0.001253 → 0.501253 ✓]
  (Prior anchor 12-12: 6598/13210 = 0.499470, so crude **rose** by 0.001783 in six days =
  **+0.000297/day**, against +0.000451/day last week — the slowest crude drift of the recent run.)

**Increments since the prior anchor (12-12 → 12-18, 6 calendar days, 6 report dates):** cases **+356**
(59.333/day), deaths **+202** (33.667/day), recoveries **+94** (15.667/day). Incremental CFR = 202/356 =
**0.567416** [356 × 0.5 = 178; 356 × 0.067416 = 24.0; sum 202.0 ✓]. Against the prior window (12-05 → 12-12,
7 d) at 64.571 cases/day, 38.000 deaths/day, 17.857 recoveries/day → cases **−8.1%**
(59.333/64.571 = 0.91888), deaths **−11.4%** (33.667/38.000 = 0.88597), recoveries **−12.3%**
(15.667/17.857 = 0.87736) [64.571 × 0.91888 = 59.333 ✓; 38.000 × 0.88597 = 33.667 ✓;
17.857 × 0.87736 = 15.667 ✓]. **All three legs fell, and by similar amounts — unlike last week, when the
recovery leg collapsed alone.**

**Published increments in the new window** (all values as published; none reconstructed):

| date | cases | Δ cases | deaths | Δ deaths | recovered | Δ rec | isolation |
|---|---|---|---|---|---|---|---|
| 12-12 (prior anchor) | 13210 | — | 6598 | — | 3721 | — | 1082 |
| 12-13 | 13278 | +68 | 6635 | +37 | 3729 | +8 | 1102 |
| 12-14 | 13346 | +68 | 6678 | +43 | 3760 | +31 | 1104 |
| 12-15 | 13392 | +46 | 6710 | +32 | 3782 | +22 | 1135 |
| 12-16 | 13445 | +53 | 6741 | +31 | 3790 | +8 | 1135 |
| 12-17 | 13493 | +48 | 6767 | +26 | 3805 | +15 | 1143 |
| **12-18 (anchor)** | **13566** | **+73** | **6800** | **+33** | **3815** | **+10** | **1036** |
| 12-19 (post-anchor, primaries blank) | — | — | — | — | 3849 | +34 | 909 |

[Case increments 68+68+46+53+48+73 = **356** = 13566 − 13210 ✓ (68+68=136; +46=182; +53=235; +48=283;
+73=356). Death increments 37+43+32+31+26+33 = **202** = 6800 − 6598 ✓ (37+43=80; +32=112; +31=143; +26=169;
+33=202). Recovered 8+31+22+8+15+10 = **94** = 3815 − 3721 ✓ (8+31=39; +22=61; +8=69; +15=84; +10=94).]

**Is there a reconciliation dump in this window?** No. The largest daily case booking is 73 (12-18) against
the window mean 59.333 = **1.230×**, with internal batch lethality 33/73 = **0.452**, *below* the running
incremental CFR 0.567. The largest daily death booking is 43 (12-14) against 33.667 = **1.277×**. Compare the
07-22 sweep's **4.59×** case multiple (§3.3): nothing here is a retrospective sweep. Cases and deaths carry an
unbroken run of dated rows from 11-03 to 12-18 (**46 of 46 dates**); the only absent date in the recent
record remains 11-02, and the newest row (12-19) is blank on primaries.

### 3.1 Signal A — the flow CFR, and the de-lagged estimator

Trailing 7-day increments, cases(T) − cases(T−7) and deaths(T) − deaths(T−7). **No interpolation is used**;
only published date pairs enter. Every T−7 needed this week (12-06 … 12-11) exists.

| 7-day window ending | T−7 | new confirmed cases | new confirmed deaths | incremental CFR |
|---|---|---|---|---|
| 12-13 | 12-06 | 13278 − 12840 = **438** | 6635 − 6384 = **251** | 251/438 = **0.573059** |
| 12-14 | 12-07 | 13346 − 12888 = **458** | 6678 − 6416 = **262** | 262/458 = **0.572052** |
| 12-15 | 12-08 | 13392 − 12956 = **436** | 6710 − 6445 = **265** | 265/436 = **0.607798** |
| 12-16 | 12-09 | 13445 − 13037 = **408** | 6741 − 6495 = **246** | 246/408 = **0.602941** |
| 12-17 | 12-10 | 13493 − 13105 = **388** | 6767 − 6545 = **222** | 222/388 = **0.572165** |
| **12-18 (anchor)** | 12-11 | 13566 − 13158 = **408** | 6800 − 6575 = **225** | 225/408 = **0.551471** |

[Checks: 438 × 0.573059 = 251.0 ✓; 458 × 0.572052 = 262.0 ✓; 436 × 0.607798 = 265.0 ✓;
408 × 0.602941 = 246.0 ✓; 388 × 0.572165 = 222.0 ✓; 408 × 0.551471 = 225.0 ✓.]

Three-point means, anchor end (12-16, 12-17, 12-18) vs the prior anchor's triple (12-10, 12-11, 12-12):
- **Cases:** (408 + 388 + 408)/3 = 1204/3 = **401.333/week = 57.333/day**, vs 1430/3 = **476.667** →
  **−15.8%** (401.333/476.667 = 0.84196) [476.667 × 0.84196 = 401.33 ✓].
- **Deaths:** (246 + 222 + 225)/3 = 693/3 = **231.000/week = 33.000/day**, vs 839/3 = **279.667** →
  **−17.4%** (231.000/279.667 = 0.82598) [279.667 × 0.82598 = 231.00 ✓].
- **Incremental CFR:** (0.602941 + 0.572165 + 0.551471)/3 = 1.726577/3 = **0.575526**, vs 0.586761 →
  **−1.9%**.

**Direction-of-bias check (de-lagged flow: deaths in a window vs cases in a same-length window shifted back
7 days), published dates only:**
- deaths 12-11…12-18 (7 d, 6800 − 6575 = **225**) vs cases 12-04…12-11 (7 d, 13158 − 12668 = **490**) →
  225/490 = **0.459184** [490 × 0.459184 = 225.0 ✓]
- deaths 12-12…12-18 (6 d, **202**) vs cases 12-05…12-11 (6 d, 13158 − 12758 = **400**) → 202/400 =
  **0.505000** [400 × 0.505 = 202.0 ✓]

Mean **0.482092** [(0.459184 + 0.505000)/2 = 0.964184/2 ✓]. Contemporaneous 3-point **0.575526**; de-lagged
**0.482092**; **bracket width 0.093434** (0.011529 last week, 0.066274 before that). **The bracket blew out to
eight times last week's — the widest of the record — and the de-lagged reading has fallen BELOW the cohort
level (0.517035) for the first time.** The mechanism is arithmetic: the de-lagged numerator is this week's
sharply reduced death booking (−17.4%) while its denominator is the *previous* week's high case booking
(490, 400).

Two-week check: deaths 12-04…12-18 = 6800 − 6289 = **511** against lagged cases 11-27…12-11 =
13158 − 12254 = **904** → 511/904 = **0.565265** [904 × 0.5 = 452; 904 × 0.065265 = 59.0; sum 511.0 ✓], i.e.
**0.048 above** the cohort level (0.517035, §3.2), against 0.060 above a week ago. The gap narrowed for the
first time, though it is still ≥0.035 — which is the trigger the prior's **re-specified** test (i) was
written to *stop* keying on (§7).

14-day smoothed 12-04 → 12-18: cases 13566 − 12668 = **898**, deaths **511**, ratio 511/898 = **0.568976**
[898 × 0.568976 = 510.9 ≈ 511 ✓]. Preceding 14 days (11-20 → 12-04): cases 12668 − 11762 = **906**, deaths
6289 − 5775 = **514**, ratio 514/906 = **0.567329** [906 × 0.567329 = 514.0 ✓] → **+0.3%**. **The 14-day
family is flat**, after last week's +17.3% — and its level fell from 0.607623 to 0.568976.

Consequence here: no separate median move on this account (§4.1 item 11 = 0.000, to avoid double-counting
with item 5 and with the `CFR_obs` pass-through). The `CFR_obs` **range is held** at ±6.6%: the prior's
narrowing clause required the bracket below ~0.010 **and** the de-lagged CFR in [0.49, 0.53]; the bracket is
**0.0934** and the de-lagged reading **0.4821** is just outside [0.49, 0.53], so it fails on both counts. The
blow-out is instead handled where it belongs — as **estimator dispersion**, widening the cases interval
symmetrically by 0.004 on each side (§4.2).

### 3.2 Signal B — the de-lagged cohort CFR (the level estimator)

De-lagged cohort CFR = cumulative deaths by T+L ÷ cumulative cases by T. Under a pure lag-L model this
identity holds independently of the growth rate, which is why every prior run used it for the *level*.
Computed at three lags on the newest data, using only published date pairs. The construction holds the four
**numerators** fixed (D at 12-15, 12-16, 12-17, 12-18) and shifts the **denominators**.

| lag | cohorts used (T → T+L) | values | mean |
|---|---|---|---|
| L = 6 | 12-09→12-15, 12-10→12-16, 12-11→12-17, 12-12→12-18 | 6710/13037 = 0.514689; 6741/13105 = 0.514384; 6767/13158 = 0.514288; 6800/13210 = 0.514762 | **0.514531** |
| **L = 7** | 12-08→12-15, 12-09→12-16, 12-10→12-17, 12-11→12-18 | 6710/12956 = 0.517907; 6741/13037 = 0.517067; 6767/13105 = 0.516368; 6800/13158 = 0.516796 | **0.517035** |
| L = 8 | 12-07→12-15, 12-08→12-16, 12-09→12-17, 12-10→12-18 | 6710/12888 = 0.520639; 6741/12956 = 0.520299; 6767/13037 = 0.519061; 6800/13105 = 0.518886 | **0.519721** |

[L=6: 13037 × 0.51 = 6648.87, 61.13/13037 = 0.004689 → 0.514689 ✓. 13105 × 0.51 = 6683.55, 57.45/13105 =
0.004384 → 0.514384 ✓. 13158 × 0.51 = 6710.58, 56.42/13158 = 0.004288 → 0.514288 ✓. 13210 × 0.51 = 6737.10,
62.90/13210 = 0.004762 → 0.514762 ✓. Sum 0.514689+0.514384 = 1.029073; +0.514288 = 1.543361;
+0.514762 = 2.058123; /4 = **0.514531** ✓.
L=7: 12956 × 0.51 = 6607.56, 102.44/12956 = 0.007907 → 0.517907 ✓. 13037 × 0.51 = 6648.87, 92.13/13037 =
0.007067 → 0.517067 ✓. 13105 × 0.51 = 6683.55, 83.45/13105 = 0.006368 → 0.516368 ✓. 13158 × 0.51 = 6710.58,
89.42/13158 = 0.006796 → 0.516796 ✓. Sum 0.517907+0.517067 = 1.034974; +0.516368 = 1.551342;
+0.516796 = 2.068138; /4 = **0.517035** ✓ (2.068138/4 = 0.5170345).
L=8: 12888 × 0.52 = 6701.76, 8.24/12888 = 0.000639 → 0.520639 ✓. 12956 × 0.52 = 6737.12, 3.88/12956 =
0.000299 → 0.520299 ✓. 13037 × 0.52 = 6779.24, −12.24/13037 = −0.000939 → 0.519061 ✓. 13105 × 0.52 =
6814.60, −14.60/13105 = −0.001114 → 0.518886 ✓. Sum 0.520639+0.520299 = 1.040938; +0.519061 = 1.559999;
+0.518886 = 2.078885; /4 = **0.519721** ✓.]

> **Week-over-week the L-scan FELL at every lag — the first fall after five consecutive rises:**
> L=6 0.515166 → **0.514531** (−0.000635); L=7 0.518116 → **0.517035** (−0.001081); L=8 0.520936 →
> **0.519721** (−0.001215). The upward drift has stopped and partially reversed.
> The **L=6→L=8 spread is 0.519721 − 0.514531 = 0.005190**. Because this scan holds numerators fixed and
> shifts denominators, the mechanically exact prediction is CFR × (mean denominator shift)/(mean L=6
> denominator). Mean denominator shift per pair: C(12-09)−C(12-07) = 13037 − 12888 = 149;
> C(12-10)−C(12-08) = 13105 − 12956 = 149; C(12-11)−C(12-09) = 13158 − 13037 = 121; C(12-12)−C(12-10) =
> 13210 − 13105 = 105 → (149+149+121+105)/4 = 524/4 = **131.0** (= 2 days at 65.5 cases/day). Mean L=6
> denominator = (13037+13105+13158+13210)/4 = 52510/4 = **13127.5**.
> Prediction = 0.514531 × 131.0/13127.5 = 0.514531 × 0.0099790 = **0.005134**
> [13127.5 × 0.00998 = 131.012, so 131.0/13127.5 = 0.0099790 ✓; 0.5 × 0.0099790 = 0.0049895;
> 0.014531 × 0.0099790 = 0.0001450; sum 0.0051345].
> **Residual = 0.005190 − 0.005134 = +0.000056**, i.e. essentially zero for a second consecutive week.
> **The lag model fits the spread; the scan geometry carries no lag-length information. No lag debit**
> (§4.1 item 7 = 0.000). This is also the second consecutive failure of condition (1) of the prior's
> re-specified test (i), which under its own terms means the test is **retired** (§7).
> Internal scatter: L=6 span **0.000474 (tightest this week)**, L=7 span 0.001539, L=8 span 0.001753. L=7 is
> retained as the primary family, as in all twenty-one prior runs.

**Other CFR readings at the anchor, for triangulation:**
- Crude at anchor **0.501253**; drift since 12-12 = **+0.000297/day**.
- 7-day incremental **0.551471**; contemporaneous 3-point flow **0.575526**; de-lagged flow **0.482092**;
  two-week de-lagged **0.565265**; 14-day **0.568976**.
- Flow resolved-outcome CFR 12-12 → 12-18 (6 d): deaths **202**, recoveries **94** → 202/296 =
  **0.682432** [296 × 0.682432 = 202.0 ✓], essentially unchanged from 0.680307, because both legs fell
  together.
- Pooled resolved-outcome CFR at 12-18 (known biased **up**) = 6800/(6800 + 3815) = 6800/10615 =
  **0.640603** [10615 × 0.64 = 6793.6; 6.4/10615 = 0.000603 → 0.640603 ✓]. Track: 0.6437 → 0.6442 → 0.6436 →
  0.6406 → 0.6400 → 0.6378 → 0.6394 → **0.6406** — a second consecutive uptick, driven by slow recovery
  booking.

> **Adopted `CFR_obs` (confirmed-case CFR, DRC, current) = 0.516**, plausible range **[0.482, 0.550]**.
> Placed by the standing rule used in all twenty-one prior runs — at/just below the L=7 cohort mean, between
> L=6 and L=7: 0.517035 − 0.0009 = 0.516135 → **0.516** at 3 dp, the same 0.0009 offset every prior run
> used. This is a **−0.001 fall** from 0.517, the mechanical consequence of the L-scan's first fall.
> 0.516 lies strictly between L=6 (0.514531) and L=7 (0.517035) ✓.
> **The range is held at ±6.6%** (0.516 × 0.066 = 0.034056 → [0.481944, 0.550056] → **[0.482, 0.550]**).
>
> *Why the cohort estimator remains the level.* D(T+L)/C(T) is growth-rate-invariant by construction, is
> computed on the full cumulative stock, its internal scatter is 0.0005–0.0018, and its spread across L
> matches the exact denominator-shift mechanics to 6 parts in 100,000. Critically, it **does not use
> recoveries at all**, so neither the recovery-booking slowdown nor the general booking slowdown can drive it
> directly.
>
> *The mechanism, named, and how it has changed.* For five weeks the cumulative cohort ratio (0.510 → 0.518)
> was converging upward toward a much higher current-cohort lethality (0.55–0.60), and the prior passed that
> convergence through undamped. **This week the current-cohort readings collapsed** — de-lagged flow 0.482
> (below the cohort level), 7-day incremental 0.551, 14-day flat at 0.569 — so the target the cumulative
> ratio was converging toward has moved down, and the cumulative ratio turned with it. That is a coherent
> single story, and it is why the fall is passed through rather than damped.
>
> *Named caveat.* One week does not establish a reversal, and the fall (−0.0011) is a quarter of last week's
> rise (+0.0044). The L-scan is still 0.0033 above where it stood two weeks ago. §8.15(c) registers the
> symmetric follow-up test.

### 3.3 Signal C — count-harmonisation sweeps: direction and metric-ordering only; clock at 149 days

The 2026-07-22 event, **re-derived from the CSV this run** (rows 06-29, 06-30 and 07-17 … 07-27 read
directly). Baseline from the nine non-dump flanking days 07-18…07-21 and 07-23…07-27:
- cases: 77 + 79 + 50 + 63 + 68 + 102 + 125 + 62 + 98 = **724**; 724/9 = **80.44/day**
- deaths: 37 + 37 + 32 + 34 + 40 + 45 + 51 + 32 + 50 = **358**; 358/9 = **39.78/day**

Booked on 07-22: cases 2905 − 2536 = **369**; deaths 1269 − 1033 = **236**. Excess = 369 − 80 = **289 cases**,
236 − 40 = **196 deaths**. Recovered moved only 506 → 519 = **+13** that day.

Two readings of its depth, both showing deaths deeper than cases (**the durable content of this signal**):
- **Share of pre-event cumulative:** 289/2536 = **11.40%** of cases vs 196/1033 = **18.97%** of deaths →
  deaths **18.97/11.40 = 1.66×** as deep proportionally [2536 × 0.1140 = 289.1 ✓; 1033 × 0.1897 = 195.96 ✓].
- **Batch lethality** 196/289 = **0.678** against the contemporaneous non-dump incremental CFR
  358/724 = **0.4945** → the sweep was **1.37×** more death-heavy than the running series.

**Sweep clock: 07-22 → 12-18 = 149 days** (9 d to 07-31 + 31 Aug + 30 Sep + 31 Oct + 30 Nov + 18 Dec) against
a visible inter-sweep cadence of 32 / 7 / 16 days. Linear pro-rating of the last full interval would imply
149/16 × 11.40% = **106.2%** of cases and 149/16 × 18.97% = **176.6%** held-but-unprinted
[9.3125 × 11.40 = 106.16; 9.3125 × 18.97 = 176.66 ✓]. **Both remain impossible (>100%)**, against a window
whose largest death-booking multiple is 1.277×. **Signal C therefore contributes direction and metric
ordering only (deaths ~1.66× more under-ascertained than cases in depth) and no magnitude.** The debit for
the lengthening clock is held at −0.004 (§4.1 item 9) and not increased, because the mirror continues to
demonstrate that held material reaches print (six consecutive mirror-sourced anchors; ten consecutive
confirmed anchors), which bounds the *permanent* share of the gap — and permanence is what this file
measures.

### 3.4 Signal D — within-register death recording (r_A): second adverse week on momentum

Computed **at the anchor**: C = 13566, D = 6800, R = 3815.
- Resolved outcomes = 6800 + 3815 = **10615**; cases with no recorded outcome = 13566 − 10615 = **2951**;
  share = 2951/13566 = **21.753%** [13566 × 0.217 = 2943.8; 7.2/13566 = 0.000531 → 0.217531 ✓].
- **Sixth consecutive fall, and the smallest of the run:** 24.619% → 24.267% → 24.331% → 23.954% → 23.355% →
  23.152% → 22.182% → 21.885% (12-12) → **21.753% (12-18)**, i.e. **−0.132 pp in 6 days (−0.0220 pp/day)**,
  against −0.0424 pp/day last week.
- **The no-outcome stock rose again in absolute terms:** 2891 → **2951** (**+2.08%**), while cumulative cases
  rose 13210 → 13566 (**+2.695%**, 356/13210 = 0.026949) and resolved outcomes rose 10319 → 10615
  (**+2.869%**, 296/10319 = 0.028685) [2891 × 1.02076 = 2951.0 ✓]. **The register is clearing only 0.17 pp
  faster than new work arrives, against 0.40 pp last week and 5.6 pp two weeks ago.**

Under perfect outcome recording the no-outcome stock should equal the cases confirmed within the last
~(mean confirmation→outcome-recording lag) days. Cases confirmed in trailing windows to 12-18:

| trailing window (to 12-18) | cases confirmed | share of 13566 | excess over the observed 21.753% |
|---|---|---|---|
| 21 d (11-27 → 12-18) | 13566 − 12254 = 1312 | **9.672%** | **12.08 pp** |
| 28 d (11-20 → 12-18) | 13566 − 11762 = 1804 | **13.298%** | **8.46 pp** |
| 35 d (11-13 → 12-18) | 13566 − 11316 = 2250 | **16.586%** | **5.17 pp** |
| 42 d (11-06 → 12-18) | 13566 − 10878 = 2688 | **19.814%** | **1.94 pp** |
| 45 d (11-03 → 12-18) | 13566 − 10668 = 2898 | **21.362%** | **0.39 pp** |
| **~45.78 d** | **≈ 2951** | **≈ 21.753%** | **0 (vanishes)** |
| 47 d (11-01 → 12-18) | 13566 − 10532 = 3034 | **22.364%** | −0.61 pp (none) |

[13566 × 0.09672 = 1312.0 ✓; × 0.13298 = 1804.0 ✓; × 0.16586 = 2250.0 ✓; × 0.19814 = 2688.0 ✓;
× 0.21362 = 2898.0 ✓; × 0.22364 = 3034.0 ✓. Interpolation between 45 d and 47 d (11-02 has no row, so 46 d
cannot be read): (21.753 − 21.362)/(22.364 − 21.362) = 0.391/1.002 = 0.3902 → 45 + 0.3902 × 2 = **45.78 d**.]

**The vanishing window moved 40.58 → 42.50 → 42.41 → 44.42 → 45.78 days**, i.e. it **lengthened by 1.36 d
while the anchor moved +6 d (+0.227 d/d)**, against +0.287 d/d last week. The direct ratio check agrees in
sign but not in size: 2951/59.333 = **49.74 days** of confirmations held without outcome
[59.333 × 49.74 = 2951.2 ✓], against 2891/64.571 = 44.77 last week — i.e. **+4.97 d**. *Named caveat:* the
direct ratio is inflated this week because its denominator (the case-booking rate) fell 8.1%; the
vanishing-window measure, which uses the actual cumulative trajectory rather than a current rate, is the more
robust of the two and says **+1.36 d**. Both are adverse; I weight the smaller.

**Supporting quality signals, this week adverse but less so than last week:**
- Total outcome booking 12-12 → 12-18 (6 calendar days, **6 report dates**): deaths 202 (**33.667/day**) +
  recoveries 94 (**15.667/day**) = 296 = **49.333/day**, against 12-05 → 12-12's 391 = 55.857/day →
  **−11.7%** (49.333/55.857 = 0.88321) [55.857 × 0.88321 = 49.33 ✓], against **−8.1%** on confirmations.
  *Normalisation note:* both windows have report dates = calendar days (7/7 last week, 6/6 this week), so
  **per-calendar-day and per-report-date normalisations coincide exactly** and both are adverse.
- Composition: **both legs negative but balanced** — deaths 38.000 → **33.667/day** (**−11.4%**), recoveries
  17.857 → **15.667/day** (**−12.3%**). Last week's isolated recovery collapse (−38.8%) did not repeat.
- Pooled resolved-outcome CFR rose 0.639403 → **0.640603**, a second small uptick.

*The decisive change this week: the death-booking catch-up has ended.* Deaths booked 12-12…12-18 = **202**
against the lagged-cohort expectation 400 × 0.516 = **206.4** — a deficit of ~4, after five consecutive weeks
of excess (~5, ~18, ~28, ~28, ~38). On the 7-day alignment the same comparison is 225 booked against
490 × 0.516 = 252.8, a deficit of ~28. Either way, **deaths are no longer being booked ahead of the lagged
case cohort.** That removes the main confound that had been inflating the cohort CFR, and is consistent with
the L-scan turning down (§3.2).

I therefore **widen the unaccounted bracket to 0–8.5%** (tracking the 28-day reading, 8.00 → 8.46 pp; the
35-day and 42-day readings also worsened, 4.55 → 5.17 pp and 1.12 → 1.94 pp) and **hold the working centre at
3.2%**. Named judgement: the *level* measure (no-outcome share) improved for a sixth week and argues for a
lower centre; the *window-excess and lag* measures worsened and argue for a higher one. They offset as they
did last week; the centre holds and the bracket widens by 0.5 pp on the pessimistic side only.

Converting to missed deaths (at 12-18, C = 13566, D = 6800), with the share of the truly-lost who died set
at 25/33/45%:

| unaccounted share | count (of 13566) | died share | missed deaths | implied r_A |
|---|---|---|---|---|
| 1.8% | 244 | 25% | 61 | 6800/6861 = **0.991** [6861 × 0.99111 = 6800.0 ✓] |
| 3.2% | 434 | 33% | 143 | 6800/6943 = **0.979** [6943 × 0.97940 = 6800.0 ✓] |
| 8.5% | 1153 | 45% | 519 | 6800/7319 = **0.929** [7319 × 0.92910 = 6800.0 ✓] |

[13566 × 0.018 = 244.2 → 244; 244 × 0.25 = 61.0. 13566 × 0.032 = 434.1 → 434; 434 × 0.33 = 143.2 → 143.
13566 × 0.085 = 1153.1 → 1153; 1153 × 0.45 = 518.85 → 519.]

*Cross-check that the register does not force a loss (the formal pending-vs-lost guard).* At
`CFR_obs` = 0.516, expected eventual deaths among the 13566 confirmed by 12-18 = 13566 × 0.516 = **7000**
[13566 × 0.5 = 6783; × 0.016 = 217.06; sum = 7000.06 ✓] (recorded 6800 = 97.14%
[7000 × 0.97143 = 6800.0 ✓]), and expected eventual recoveries = 13566 − 7000 = **6566** (recorded 3815 =
58.10% [6566 × 0.58102 = 3815.0 ✓]); pending = (7000 − 6800) + (6566 − 3815) = 200 + 2751 = **2951** =
exactly the observed no-outcome stock ✓. **Deaths booked this week (202) sit just below the lagged-cohort
expectation (~206), comfortably inside the 200-death pending allowance** rather than drawing it down. This is
the guard the task requires against reading *delay* as underreporting, and it passes exactly at the anchor
for the twenty-second consecutive run.

> **r_A ("within-register death recording") bracket 0.929–0.991, adopted centre 0.967** (prior 0.968,
> bracket 0.933–0.991; span 0.058 → **0.062**). Standing placement rule: ~0.011 below the working point
> (0.979 − 0.011 = **0.968**) and ~0.006 above the bracket midpoint ((0.929 + 0.991)/2 = 0.960;
> 0.960 + 0.006 = **0.966**). **The two legs no longer agree** (they agreed exactly at 0.968 last week),
> because the bracket widened on the pessimistic side only; I take their mean, (0.968 + 0.966)/2 = **0.967**,
> and name that as the judgement. The prior's pre-registered test (d) specified ~0.971 if the share fell
> below 21.0% with booking positive on both normalisations and the death leg positive, and ~0.964 if the
> share rose back above 22.3% with booking negative on both normalisations for a second consecutive week.
> **Neither branch fires**: the share fell but only to 21.753% (not < 21.0%), and booking was negative on both
> normalisations for a second week but the share did **not** rise above 22.3%. In that explicitly
> intermediate case the placement rule governs, and it gives **0.967**.

### 3.5 Signal E — the suspected-death channel (deaths only), now dark for **160 days**

`national_cumulative_suspected_deaths` stops at **2026-07-11, value 91** (row re-read this run). Because the
reported metric is **confirmed** deaths only, probable Ebola deaths are structurally excluded from the
numerator forever unless a swab is obtained. The column is **non-monotone** (131, 148, 160, 176, 220, 223,
238, 246, 223, 236, … then 64, 49, 54, 35, …), so despite its name it is a periodic count and admits two
readings. Both re-computed from the CSV this run (July rows 07-01 … 07-11 and 06-30 read directly):

*Stock reading* — value ≈ a standing pool of unclassified suspected deaths, as a share of same-day confirmed
deaths, all 11 July dates: 41/452 = 0.090708; 63/473 = 0.133192; 67/492 = 0.136179; 110/506 = 0.217391;
23/521 = 0.044146; 70/580 = 0.120690; 92/600 = 0.153333; 60/625 = 0.096000; 81/648 = 0.125000;
91/672 = 0.135417; 91/702 = 0.129630. Sum = **1.381686**; mean = 1.381686/11 = **0.125608**. If roughly half
that pool is truly Ebola and never confirmed, missed deaths ≈ 6.28% of confirmed → r ≈ 1/1.0628 = **0.941**.

*Flow reading* — value ≈ newly reported suspected deaths per report. July sum
= 41+63+67+110+23+70+92+60+81+91+91 = **789**; mean **71.727 per report**. New confirmed deaths 07-01…07-11
= (702 − 438)/11 = 264/11 = **24.0/day** (06-30 = 438 re-verified from the CSV this run), so the flagged-death
flow was **2.989×** the confirmed-death flow. If only 8–15% of that flow is true Ebola never confirmed:
0.08 × 71.727 = 5.738/day and 0.15 × 71.727 = 10.759/day missed → r ≈ 24/29.738 = **0.807** down to
24/34.759 = **0.690**.

The two readings straddle **0.690–0.941**; arithmetic midpoint (0.690 + 0.941)/2 = **0.8155**. Two changes
this week, in opposite directions:
- The channel is 6 days darker still (**160 days**) — un-narrowable. *Adverse.*
- The extrapolation stretch from the frozen July calibration **narrowed again** to 33.667/24.0 = **1.403×**
  (1.583× last week). Track: …, 1.421, 1.736, 1.583, **1.403**. On the smoother 3-point death flow
  (33.000/day) the stretch is 1.375×. *Favourable; the closest the calibration has been to current flow since
  early November.* The prior's test (g) adverse clause (stretch > ~1.9×) does **not** fire.

> **r_B held at 0.807** (prior 0.807, held for an eighth week). Named judgement: a channel that published
> nothing new should not move the level in either direction; staleness and extrapolation stretch are
> arguments about **uncertainty**, not level. The bracket is **not narrowed** — 160 days of darkness is the
> binding reason. r_B remains the **widest single input** to the deaths interval (0.690–0.941, span
> **0.251**) and the single largest reason the deaths low tail is long.

### 3.6 Signal F — capacity / isolation: inside both thresholds, but momentum turned

`national_suspected_cases_in_isolation`, at and around the anchor (all mirror-sourced; every T−7 needed
exists this week):

| date | isolation stock | cases in prior 7 d | suspects isolated per weekly confirmed case | check |
|---|---|---|---|---|
| 12-13 | 1102 | 438 | 2.5160 | 438 × 2.5160 = 1102.0 ✓ |
| 12-14 | 1104 | 458 | 2.4105 | 458 × 2.4105 = 1104.0 ✓ |
| 12-15 | 1135 | 436 | 2.6032 | 436 × 2.6032 = 1135.0 ✓ |
| 12-16 | 1135 | 408 | **2.7819** | 408 × 2.7819 = 1135.0 ✓ |
| 12-17 | 1143 | 388 | **2.9459** | 388 × 2.9459 = 1143.0 ✓ |
| **12-18 (anchor)** | **1036** | **408** | **2.5392** | 408 × 2.5392 = 1036.0 ✓ |

Three-point mean at the anchor (12-16, 12-17, 12-18) = (2.7819 + 2.9459 + 2.5392)/3 = 8.2670/3 =
**2.7557**, against last week's **2.2539** → **+22.3%** (2.7557/2.2539 = 1.22264) — still **below the 3.0
threshold**, but rising, and the rise is mostly denominator-driven (weekly confirmations −15.8%). Absolute
stock, three-point = (1135 + 1143 + 1036)/3 = 3314/3 = **1104.67**, against 1072.67 → **+3.0%**, far below
the 1400 threshold.

**Throughput signal (confirmations per unit of isolation stock), 7-day cases ÷ same-day stock:** 12-16,
408/1135 = **0.359471**; 12-17, 388/1143 = **0.339458**; 12-18, 408/1036 = **0.393822**
[1135 × 0.359471 = 408.0 ✓; 1143 × 0.339458 = 388.0 ✓; 1036 × 0.393822 = 408.0 ✓]. Three-point mean
(0.359471 + 0.339458 + 0.393822)/3 = 1.092751/3 = **0.364250**, against 0.444543 last week → **−18.1%** —
now only just above the 0.36 watch level, though far above the 0.25 re-open threshold and above the
pre-escalation 0.3266.

**Level flat, volatility at its lowest of the record.** Weekly mean stock 12-13…12-18 (6 d) =
(1102+1104+1135+1135+1143+1036)/6 = 6655/6 = **1109.17**, against 1050.86 → **+5.5%**. Within-week
**max/min = 1143/1036 = 1.1033×**, against 1.116× last week — **the calmest of the whole record.**
(Post-anchor, 12-19 shows 909, a further sharp fall; it lies beyond the anchor and is not used.)

**Reading.** Fourth consecutive week inside both benign thresholds on level — stock 1104.67 three-point
(pre-escalation 1425), per-case ratio 2.7557 (threshold 3.0; pre-escalation 3.17) — but the first week in
which **both** momentum readings turned the wrong way (+22.3% on the ratio, −18.1% on throughput). The
prior's test (b) fourth-week benign branch fires on the letter: "shorten the cases low tail a further 0.003
to ~0.197"; its re-open clause (ratio > ~4.0 **and** throughput < ~0.25) does not fire. Response: **take the
0.003 shortening**, **hold item 6 at −0.004**, and register a sharper momentum test in §8.15(b).

**The investigation-queue channel is dark for 136 days** (13393 at 08-04). Computing it against the anchor
gives 13393/13566 = 0.987, an **artefact** of a frozen numerator over a growing denominator, not evidence.
Last measured queue growth: 12010 (07-25) → 14673 (08-05) = +2663/11 d = **+242.1/day**; extrapolated 136
days from 08-04 gives 13393 + 136 × 242.1 = 13393 + 32926 = **46319** [242.1 × 136 = 32925.6 ✓] (used only
for the feasibility check in §4.4, flagged as extrapolation, not observation).

### 3.7 Signal G — reporting-system state, net

Positives: the mirror advanced **12-12 → 12-18** and **supplies the anchor for a sixth consecutive week**;
**12-12's 13210/6598 is carried unchanged**, the tenth consecutive confirmation of a published anchor; the
series extended **six** complete dated rows; no published value was withdrawn or revised; the pipeline's
monotonicity guard **correctly rejected** the 12-19 fallback's increment values rather than publishing them
as levels; the isolation column is at its calmest of the record on volatility; the cohort CFR level turned
down; the death-booking catch-up ended; and the r_B stretch narrowed to 1.403×.

Negatives: **the parser–mirror increment audit failed on 12-13 (both metrics, −1 each)**; **two further parse
defects** (12-15 recovered read as the isolation stock; 12-19 fallback primaries unusable); the anchor is
**4 days** old; the newest series row (**12-19**) is **blank on both primary metrics**; **11-02 was not
backfilled**; **10-07 and 10-08 remain blank** on cases and deaths (72/71 days); **10-15, 10-20, 10-22 and
10-23 remain permanently parser-only**; **no republication/correction event for an eleventh week** (74 days);
`suspected deaths` **160 days** dark; `suspected cases` / investigation queue **136 days** dark; the
harmonisation clock is at **149 days**; **register momentum negative for a second consecutive week** (outcome
booking −11.7%, both legs negative, stock up, vanishing window +1.36 d); and the flow-vs-cohort bracket blew
out to **0.0934**, the widest of the record.

Net: **the substantive epidemiological signals improved (CFR level down, catch-up ended, stretch narrowed),
while provenance deteriorated for the first time in several weeks (failed audit, three parse defects, an
older anchor, a blank-primaries newest row).** Last week's provenance credit is withdrawn and a debit taken
in its place; the substantive improvement flows through the `CFR_obs` pass-through rather than through the
directional items.

### 3.8 Signal H — what this repository cannot measure (widen only, never shift)

`Grep` across `data/` for `burial|community.?death|abscond|refus|turnaround|distrust|vaccin|insecur|
probable|case.?fatality|contact.?trac` (case-insensitive) returns **0 matches in 0 files**, re-run this week.
The task lists community-death share and unsafe burials, contact-follow-up gaps, suspected cases never
tested, and care-seeking/access barriers (distrust, mild presentation, abscondments, insecurity/access gaps)
among the signals to triangulate. For DRC **this repository contains no measurement of any of them**:

| task signal | in-repo measurement for DRC? | handled how |
|---|---|---|
| observed vs expected CFR | **yes** — §3.1, §3.2, §4.2 | drives both medians |
| deaths among recent cases not yet occurred/reported (delay guard) | **yes** — §3.4 cross-check; this week deaths booked ~4 *below* the lagged-cohort expectation, inside a 200-death pending allowance | prevents delay being read as underreporting |
| community-death share / unsafe burials | **no** | widen; deaths low tail |
| contact-follow-up gaps | **no for DRC** (Uganda's 821/831 = 98.8% is a *Uganda* figure and is not transferred) | widen |
| suspected cases never tested | **partial only** — queue 136 days stale; isolation stock live but is a queue, not an outcome, and has held inside both thresholds for four weeks though its momentum turned | §3.6 direction (median), §4.4 feasibility (caps the case low tail) |
| care-seeking / access barriers, abscondments, insecurity | **no** | widen; both low tails |
| count harmonisation | **yes** — §3.3, but direction/ordering only | sets r_d > r_c ordering |
| lab turnaround | **no** — still the single most-missed field; §3.6's throughput reading is the closest proxy and is indirect | widen |

Because the unmeasured channels all point the same way (more loss), the deaths distribution keeps a **longer
low tail than high tail**, and the cases distribution keeps a modest low-side tilt.

---

## 4. Combining into ONE distribution per metric

### 4.1 Deaths

| # | channel / signal | in-repo basis | implied factor or push |
|---|---|---|---|
| **A** | deaths of confirmed cases never recorded | no-outcome-share test at the anchor, bracket 0–8.5% of cases, working centre 3.2%, × 25–45% dying (§3.4) | r_A ≈ 0.929–0.991, centre **0.967** (was 0.968) |
| **B** | deaths of people never confirmed as cases | suspected-death pool, stock and flow readings (§3.5); July-calibration stretch now **1.403×** | r_B ≈ 0.690–0.941, centre **0.807** (held) |
| 1 | anchor **4 days** old (was 3); series extended **6** complete dated rows (was 7) plus one blank-primaries row; **anchor row mirror-sourced for a sixth consecutive week** (§1.1, §2) | timeliness one notch worse, volume one notch worse, provenance channel unchanged | **+0.003** (was +0.005; the prior's own scale had 3 d + 6 rows = +0.004) |
| 2 | **mirror reached 12-18 and still carries 12-12's 13210/6598 unchanged**; tenth consecutive confirmation (§1.1) | the prior's pre-registered test (a), which specified **~+0.001** for exactly this outcome | **+0.001** (honouring the pre-registration) |
| 3 | the mirror carried the week cleanly, but **the parser's increment audit FAILED on 12-13 (both metrics, −1 each)**; 10 of 12 still reconcile exactly (§1.1) | the prior's test (j) adverse branch, which specified item 3 → **+0.001** | **+0.001** (was +0.003) |
| 4 | **10-07/10-08 still blank** (72/71 days); **10-15, 10-20, 10-22, 10-23 still parser-only**; **11-02 still absent and NOT backfilled** (§1.1) | the prior's test (e) fires on no branch — these are the *permanent* gaps and none changed | **−0.005** (held; the new 12-19 blank is debited in item 12, not here, because its cause is the parse regime) |
| 5 | no-outcome share fell a sixth week to **21.753%** (−0.132 pp) but the **stock rose absolutely** (+2.08%); outcome booking **−11.7%** on both normalisations with both legs negative for a second week; vanishing window +1.36 d (§3.4) | the prior's test (d) fires on neither branch | **0.000** (held) — the adverse window/lag measures are **already** absorbed by widening the r_A bracket to 8.5%; debiting them again here would double-count |
| 6 | isolation 3-point stock **1104.67** (+3.0%), per-case ratio **2.7557** (+22.3%, still <3.0), throughput **0.3643** (−18.1%, still >0.25), max/min **1.1033×** (§3.6) | the prior's test (b) fourth-week benign branch: cases low-tail shortening only, no further return | **−0.004** (held) |
| 7 | L=6→L=8 spread **0.005190** vs the exact denominator-shift prediction **0.005134**, residual **+0.000056** (§3.2) | lag model fits; no lag-length signal from the scan geometry | **0.000** (held) |
| 8 | suspected-death indicator dark **160 days** (was 154); stretch **1.583× → 1.403×** (§3.5) | staleness adverse, stretch favourable; they offset | **−0.004** (held) |
| 9 | harmonisation sweeps: **149 days** since 07-22 (was 143); linear model implies impossible >100% held stock on **both** metrics; no sweep in the window (§3.3) | direction and metric ordering only | **−0.004** (held) |
| 10 | **no new correction event for an eleventh week** (`outdated_INSP_reports.csv` unchanged, newest **74 days** old) (§1.1) | too stale to earn credit; the prior's test (f) did not fire | **0.000** (held) |
| 11 | flow-vs-cohort bracket **blew out to 0.0934** and the de-lagged flow fell **below** the cohort level; deaths booked 202 vs lagged expectation ~206 (§3.1, §3.4) | estimator dispersion, handled as interval width on the cases row (§4.2), not as a median move; the level move is handled by the `CFR_obs` pass-through | **0.000**; `CFR_obs` range **held** at ±6.6% |
| 12 | **parse-regime instability, three distinct defects**: the 12-13 audit failure, the 12-15 wrong-cell recovered read (1135 = that day's isolation stock), and the 12-19 fallback emitting increments as cumulative values, which the guard rejected, leaving the newest row blank on both primaries (§1.1) | the prior's test (j) adverse branch specified item 12 → **−0.003**; all three defects share one cause and are debited once | **−0.003** (was −0.001) |
| — | community-death share, unsafe burials, insecurity, lab turnaround, DRC contact follow-up, care-seeking barriers, suspected-never-tested (§3.8) | **not in repo** | widen only |

**The oscillation-damping rule (carried over).** I credit at **half weight** any directional item whose sign
flipped relative to the previous run *and* which rests on a single weekly diagnostic that has demonstrably
oscillated. **No item flipped sign this week** (item 5 stays 0.000; items 3 and 12 move within sign or from
zero on a pre-registered trigger), so the rule does not bite. Items 1, 2, 3, 4, 10, 12 rest on directly
observed provenance facts or on pre-registered tests scored explicitly in §7.

**Arithmetic.** Naive independent product of the two measurable channels:
0.967 × 0.807 = **0.780369** [0.967 × 0.8 = 0.773600; 0.967 × 0.007 = 0.006769; sum = 0.780369 ✓].
That double-counts, because part of the suspected-death pool consists of already-confirmed cases' deaths
(channel A material). The standing overlap credit is **+0.041 at a channel-A loss centre of 4.0%**, scaled
proportionally to this week's loss centre 1 − 0.967 = **3.3%**: 0.041 × (3.3/4.0) = 0.041 × 0.825 =
**0.033825 → +0.034**.
0.780369 + 0.034 = **0.814369**.
Net the directional items:
+0.003 + 0.001 + 0.001 − 0.005 + 0.000 − 0.004 + 0.000 − 0.004 − 0.004 + 0.000 + 0.000 − 0.003 = **−0.015**
[running: 0.003; +0.001 = 0.004; +0.001 = 0.005; −0.005 = 0.000; +0.000 = 0.000; −0.004 = −0.004;
+0.000 = −0.004; −0.004 = −0.008; −0.004 = −0.012; +0.000 = −0.012; +0.000 = −0.012; −0.003 = **−0.015** ✓].
0.814369 − 0.015 = **0.799369** → **0.799** at 3 dp.

**Rounding judgement (named).** The computed value 0.799369 rounds naturally to **0.799**. Adopted
**r_d = 0.799**, six notches below the prior's 0.805.

*Reconciliation with last week:* the two measurable channels barely moved (0.814176 → 0.814369, +0.000193:
r_A −0.001 offset by the overlap credit +0.001), so **the whole −0.006 move is in the directional net**,
−0.009 → −0.015: item 1 −0.002 (older anchor, one fewer row), item 3 −0.002 (failed audit, per test (j)),
item 12 −0.002 (three parse defects, per test (j)). **Every component of the move is a provenance fact
observed this week, and two of the three were prescribed in advance by the prior's own test (j).**

> **DRC deaths: reporting rate r_d median 0.799; 90% [0.642, 0.909].** Factor median **1.25**, 90%
> [1.10, 1.56]. (Prior 0.805 / 1.24, 90% [0.654, 0.912].) **The interval widens by 0.009 to 0.267.**
> Arithmetic of the width, as the explicit net of two fired pre-registrations: start 0.258; test (j)'s
> adverse branch prescribes widening "back to ~0.270", i.e. **+0.012**; test (a)'s favourable branch
> prescribes narrowing to ~0.255, i.e. **−0.003**; 0.258 + 0.012 − 0.003 = **0.267**. The r_A bracket also
> widened independently (0.058 → 0.062), which supports the same direction. Tails at the standing 0.587/0.413
> split: 0.267 × 0.587 = 0.156729 → **0.157** low; 0.267 × 0.413 = 0.110271 → **0.110** high;
> 0.157 + 0.110 = 0.267 ✓. The low tail stays longer than the high tail for the unmeasurable channels of
> §3.8. The high tail is checked against the joint-accounting floor in §4.4, where it remains
> **non-binding** (binding point ≈ 0.933 against hi90 = 0.909, 0.024 inside).

### 4.2 Cases, via the CFR-gap identity

Every confirmed death is also a confirmed case, so with D_rep = r_d·D_true and C_rep = r_c·C_true,

> CFR_obs = D_rep/C_rep = p_true · (r_d / r_c)  ⇒  **r_c = r_d · p_true / CFR_obs**

with `CFR_obs` = **0.516** (§3.2) and `p_true` = the true CFR among *all* true DRC infections. Two in-repo
anchors bracket `p_true`:
- **Lower anchor (in-repo, small-n, labelled uncertain):** the fully-resolved Uganda cohort, 2/20 = **0.100**
  (`data/processed/uganda/numerical_data_uganda_numerical_values.csv`; 20 confirmed, 2 deaths, 18
  recoveries, all outcomes resolved, 3525 persons tested, as-of 2026-07-28). Same virus, same outbreak,
  near-complete ascertainment — but n = 20 and 15/20 imported/screen-detected. Used **only as a floor**.
- **Upper anchor (in-repo):** DRC's own confirmed-case CFR **0.516**, which is what `p_true` would equal if
  cases and deaths were ascertained equally well (r_c = r_d).

The operative judgement is the **ratio** p_true/CFR_obs = r_c/r_d. Prior runs: 0.727, 0.727, 0.726, 0.728,
0.725, 0.725, 0.726, 0.724, 0.720, 0.721, 0.721, 0.715.

| direction | evidence this week | strength |
|---|---|---|
| **up** (cases better relative to deaths) | the cohort L-scan **fell at every lag** for the first time in six weeks (L=7 0.518116 → **0.517035**), pulling `CFR_obs` 0.517 → **0.516**; the current-cohort readings it was converging toward also fell hard (de-lagged flow 0.575 → **0.482**, below the cohort level; 14-day 0.608 → **0.569**) (§3.1, §3.2). A lower confirmed-case CFR with `p_true` broadly unmoved means relatively fewer missed mild cases | **moderate**: a genuine first reversal, but one week, and only a quarter the size of last week's rise |
| **up** | the isolation stock and per-case ratio held inside both benign thresholds for a **fourth** consecutive week (§3.6) | **weak**: the pre-registration prescribes a low-tail shortening only, no ratio return — and the ratio's momentum turned +22.3% |
| **down** (cases worse) | the joint-accounting coherence check puts p_m at the medians **above the pre-registered 0.145 ceiling** before correction (§4.4) | **decisive within the method**: test (h) fires and prescribes a −0.002 ratio move |
| **down** | provenance deteriorated (failed audit, three parse defects, blank-primaries newest row) | **already credited to r_d** via items 3 and 12; not double-counted here |
| **neutral / discounted** | crude 0.5013, 7-day incremental 0.5515, 3-point flow 0.5755, two-week de-lagged 0.5653, de-lagged flow 0.4821 | **weak for the level, strong for dispersion**: the family has fanned out to a record 0.0934 bracket, which widens the cases interval (below) rather than moving it |

> **Judgement: ratio 0.715 → 0.714 — a +0.001 undamped pass-through of the `CFR_obs` fall, then a −0.002
> test-(h) correction.**
> *Step 1, test (c) fires on its middle branch.* The prior pre-registered: "If L=7 falls back to ~0.515 or
> below, pass the whole fall into the ratio undamped … and shorten the cases low tail by 0.005. If L=7 rises
> a sixth consecutive week to ~0.522 or above … If L=7 lands between ~0.516 and ~0.521, **pass the move
> through undamped but make no tail change**." L=7 = **0.517035**, inside [0.516, 0.521]. So: full
> pass-through, no tail change on this account. Full pass-through means holding `p_true` fixed at last week's
> **0.369655** and letting the ratio absorb the whole `CFR_obs` move:
> ratio = 0.369655/0.516 = **0.716386** [0.516 × 0.7 = 0.361200; 0.516 × 0.016386 = 0.008455; sum
> 0.369655 ✓] → **0.716** at 3 dp, i.e. **+0.001** from 0.715.
> *Step 2, Signal F.* Test (b)'s fourth-week benign branch prescribes **no ratio return**, only a 0.003
> shortening of the cases low tail. So nothing is added back here.
> *Step 3, test (h) fires.* At ratio 0.716 (r_c = 0.799 × 0.716 = 0.572084 → 0.572) the joint-accounting
> fatality among never-detected cases is p_m = **0.1457** (worked in §4.4), above the pre-registered ceiling
> of ~0.145. The prior specified: "If p_m at the medians exceeds ~0.145, **lower the ratio by 0.002** rather
> than raising r_d." Applied: **ratio 0.716 − 0.002 = 0.714**. Re-computing with r_c = 0.570 gives p_m =
> **0.1445**, back under the ceiling — the prescribed action resolves its own trigger, which is the check
> that it was correctly sized.
> *Test (i) — retired, as pre-registered.* The re-specified test required the L-scan residual against the
> exact denominator-shift prediction to exceed ±0.0008. It is **+0.000056** — a second consecutive failure of
> condition (1). The prior's own terms: "If either fails for a second consecutive week, **retire the test**
> rather than re-register it." It is retired and does not appear in §8.15.

p_true = CFR_obs × ratio = 0.516 × 0.714 = **0.368424**
[0.5 × 0.714 = 0.357000; 0.016 × 0.714 = 0.011424; sum = 0.368424 ✓]. (Prior 0.369655 → **−0.001231**, a
0.33% move.)

r_c = r_d × ratio = 0.799 × 0.714 = **0.570486**
[0.8 × 0.714 = 0.571200; less 0.001 × 0.714 = 0.000714; = 0.570486 ✓].
Equivalently via the identity: r_c = 0.799 × 0.368424 / 0.516 = 0.2951953/0.516 = **0.570484**
[0.8 × 0.368424 = 0.2947392; less 0.000369 → 0.2951953 after adding back … explicitly:
0.799 × 0.368424 = 0.368424 × 0.8 − 0.368424 × 0.001 = 0.2947392 − 0.0003684 = 0.2943708. Hmm — recompute:
0.368424 × 0.8 = 0.2947392; 0.368424 × 0.001 = 0.0003684; 0.799 = 0.8 − 0.001 so the product is
0.2947392 − 0.0003684 = **0.2943708**; 0.2943708/0.516 = **0.570486** because 0.516 × 0.570486 = 0.2943708 ✓
(0.5 × 0.570486 = 0.285243; 0.016 × 0.570486 = 0.0091278; sum 0.2943708)]. Exact agreement.
Adopted **r_c = 0.570** (prior 0.576).

Sensitivity to `p_true`, holding r_d = 0.799 and CFR_obs = 0.516:

| p_true | r_c = 0.799·p_true/0.516 | factor |
|---|---|---|
| 0.30 | 0.239700/0.516 = **0.465** | 2.15 |
| 0.35 | 0.279650/0.516 = **0.542** | 1.85 |
| **0.368424** | **0.570** | **1.75** |
| 0.45 | 0.359550/0.516 = **0.697** | 1.43 |
| 0.516 | **0.799** | 1.25 |

[0.516 × 0.464535 = 0.239700 ✓; 0.516 × 0.541957 = 0.279650 ✓; 0.516 × 0.696802 = 0.359550 ✓]

Sensitivity to `CFR_obs`, holding r_d = 0.799 and p_true = 0.368424 (numerator 0.2943708):
CFR_obs = 0.482 → r_c = 0.2943708/0.482 = **0.611** (factor 1.64); CFR_obs = 0.550 → r_c = **0.535**
(factor 1.87). [0.482 × 0.610728 = 0.294371 ✓; 0.550 × 0.535220 = 0.294371 ✓] Span **0.076**, unchanged,
because the `CFR_obs` range is still ±6.6%.

Adopted median **r_c = 0.570** — a care/access multiplier of 0.368424/0.100 = **3.68×** over the Uganda
benchmark CFR (3.70× last week), and 0.368424/0.516 = **0.714** of DRC's own confirmed-case CFR. Both sit
strictly inside the bracket set by the two in-repo anchors.

> **DRC cases: reporting rate r_c median 0.570; 90% [0.370, 0.762].** Factor median **1.75**, 90%
> [1.31, 2.70]. (Prior 0.576 / 1.74, 90% [0.376, 0.764].) **90% width 0.388 → 0.392, tails 0.200 low /
> 0.192 high** (was 0.200/0.188). Reasoning, named, as the net of three terms:
> - **+0.004 on each side — estimator dispersion.** The flow-vs-cohort bracket blew out from 0.0115 to
>   **0.0934**, the widest of the record, and the de-lagged flow crossed below the cohort level. The *level*
>   of `CFR_obs` is therefore less well determined this week in **both** directions, so this term is
>   symmetric. (The record-wide parse-regime instability points the same way but is debited on r_d, not
>   re-used here.)
> - **−0.003 on the low tail — test (b)'s fourth-week benign branch**, fired as pre-registered.
> - **−0.001 on the low tail — queue feasibility.** At lo90 the implied missed-case count is ~50% of the
>   extrapolated investigation queue (§4.4), which the prior already identified as "a real stretch"; trimming
>   by 0.001 keeps lo90 just under that line.
> Net low tail 0.200 + 0.004 − 0.003 − 0.001 = **0.200** (unchanged); high tail 0.188 + 0.004 = **0.192**.
> lo90 = 0.570 − 0.200 = **0.370**; hi90 = 0.570 + 0.192 = **0.762**. The dominant uncertainty — `p_true`
> between two bracketing in-repo anchors — remains roughly symmetric in r_c space, which is why the
> asymmetry is now very small (0.200 vs 0.192).

### 4.3 Why cases and deaths differ, justified from the evidence

The missing cases are overwhelmingly **mild-to-moderate infections that never seek care, never generate an
alert, and survive** — invisible by construction, and entirely outside any channel this repository measures.
A death produces a body and a burial, and in this response is actively hunted: the **direct in-repo proof**
is the 07-22 sweep, which recovered material **1.66× deeper in deaths than in cases** proportionally (18.97%
vs 11.40% of pre-event cumulative) with an internal batch CFR of **0.678** against a running 0.4945
(**1.37×** more death-heavy): a retrospective sweep of fatal/community material. The system retrospectively
recovers missed deaths and publication gaps — it has recovered a blank **death** cell (10-30 = 5058),
absorbed an eight-day backlog, has now confirmed ten consecutive published anchors, and booked deaths ahead
of the lagged case cohort for five consecutive weeks (ending this week) — and it does **not** retrospectively
recover missed mild cases. Hence r_d > r_c by a wide margin throughout. This week's largest booking day
(12-18, +73 cases/+33 deaths, batch lethality 0.452, *below* the running 0.567) is the opposite of a
fatal-material sweep, which leaves the 07-22 ordering as the only sweep evidence in the repo.

**The case-side mechanism stayed closed on level but wobbled on momentum**: the isolation/throughput
signature (§3.6) is inside both thresholds for a fourth week, but the per-case ratio rose 22.3% and
throughput fell 18.1%. What has **not** changed is the structural asymmetry: ~1036–1143 suspects held against
~388–458 weekly confirmations is still a reservoir of potentially unconfirmed infection with **no death-side
counterpart** — there is no queue of bodies awaiting classification in this repository, and the one
death-side queue there ever was (suspected deaths) has been dark for 160 days and is handled separately as
r_B.

This week: **r_d − r_c = 0.799 − 0.570 = 0.229** (prior 0.229 — unchanged), and r_d/r_c = 0.799/0.570486 =
**1.400560** ≈ CFR_obs/p_true = 0.516/0.368424 = **1.400560** [0.368424 × 1.400560 = 0.516000 ✓]. **The gap
is flat**: the `CFR_obs` fall (which would narrow it) was almost exactly offset by the test-(h) ratio
correction (which widens it).

Second, independent reason the two differ in *interval shape*: the deaths distribution has two separately
estimable channels (r_A, r_B) whose pessimistic combination is bounded below by in-repo arithmetic and whose
optimistic combination is bounded above by the p_m floor (§4.4), so it is left-skewed (tails 0.157/0.110);
the cases distribution rests on a single unmeasurable parameter (`p_true`) that is nearly symmetric between
its two in-repo anchors, so it is near-symmetric (tails 0.200/0.192) and much wider.

### 4.4 Joint-accounting check — does the pair hang together mechanistically?

Write true deaths = confirmed deaths + (unrecorded deaths of confirmed cases, U) + (deaths among
never-confirmed cases, p_m × M_c), where M_c = C_rep(1/r_c − 1). At the anchor C_rep = 13566, D_rep = 6800.

- **Test (h) trigger check, at the uncorrected ratio 0.716 (r_c = 0.572):** C_true = 13566/0.572 = **23717**
  [0.572 × 23717 = 13566.1 ✓]; M_c = 10151. D_true = 6800/0.799 = **8511** [0.799 × 8511 = 6800.3 ✓];
  missed deaths 1711. U = 6800(1/0.967 − 1) = 6800 × 0.0341262 = **232** [6800/0.967 = 7032.1;
  7032 − 6800 = 232 ✓], leaving 1711 − 232 = 1479 deaths among 10151 missed cases →
  **p_m = 1479/10151 = 0.1457** [10151 × 0.1457 = 1479.0 ✓]. **Above the pre-registered ceiling 0.145 →
  test (h) fires** (§4.2 step 3).
- **At the adopted medians (ratio 0.714, r_c 0.570, r_d 0.799):** C_true = 13566/0.570 = **23800**
  [0.570 × 23800 = 13566.0 ✓ exactly]; M_c = 23800 − 13566 = **10234**. D_true = **8511**, missed deaths
  **1711**, U = **232**, leaving 1479 deaths among 10234 missed cases →
  **p_m = 1479/10234 = 0.1445** [10234 × 0.1445 = 1478.8 ✓]. Below the ceiling ✓. A ~14.5% fatality among a
  never-detected stratum (mostly mild survivors plus a minority of unswabbed community deaths) is coherent
  and sits above the Uganda treated-cohort 0.100. Prior runs: 0.137, 0.130, 0.128, 0.128, 0.1235, 0.1345,
  0.1274, 0.1362, 0.1386, 0.1405, 0.1394, 0.1394, 0.1402, 0.1429, 0.1419 — **0.1445 is at the top of the
  family**, which is why the ceiling bound this week.
- **At the pessimistic tail** (r_c 0.370, r_d 0.642, r_A 0.929): C_true = 13566/0.370 = **36665**
  [0.370 × 36665 = 13566.1 ✓], M_c = **23099**; D_true = 6800/0.642 = **10592**
  [0.642 × 10592 = 6800.1 ✓], missed deaths 3792; U = 6800 × (0.071/0.929) = 6800 × 0.0764263 = **520**
  [6800/0.929 = 7319.7; 7319.7 − 6800 = 519.7 ✓], leaving 3272/23099 → p_m = **0.1417**
  [23099 × 0.1417 = 3273.1 ≈ 3272 ✓].
  *Named note:* as in prior runs this sits **below** the median p_m (0.1445), which is coherent: a scenario
  in which case ascertainment is much worse implies a larger, milder missed stratum, hence a lower fatality
  within it.
- **At the optimistic tail** (r_c 0.762, r_d 0.909, r_A 0.991): C_true = 13566/0.762 = **17803**
  [0.762 × 17803 = 13565.9 ✓], M_c = **4237**; D_true = 6800/0.909 = **7481** [0.909 × 7481 = 6800.2 ✓],
  missed deaths 681; U = 6800 × (0.009/0.991) = 6800 × 0.0090817 = **62**, leaving 619/4237 → p_m =
  **0.1461** [4237 × 0.1461 = 619.0 ✓]. Comfortably above the in-repo floor 0.100.
  *Where would the floor bind?* Set p_m = 0.100 → deaths among missed cases = 0.100 × 4237 = **424**;
  plus U = 62 → missed deaths 486 → D_true = 6800 + 486 = 7286 → r_d = 6800/7286 = **0.9334**
  [7286 × 0.9334 = 6800.0 ✓]. The binding point is r_d hi90 ≈ **0.933**, and this week's **0.909 sits 0.024
  inside it** (0.022 last week). The floor is **not** binding this run.
- **Consistency of `p_true` with the corrected totals:** D_true/C_true = 8511/23800 = **0.357605**
  [23800 × 0.357605 = 8511.0 ✓]; multiplied by the censoring ratio CFR_obs/crude = 0.516/0.501253 =
  **1.029420** [0.501253 × 1.029420 = 0.501253 + 0.014747 = 0.516000 ✓] gives
  0.357605 × 1.029420 = 0.357605 + 0.010521 = **0.368126** ≈ the adopted p_true **0.368424** (to 0.0003, the
  integer-rounding of C_true and D_true) ✓. The corrected totals and the CFR-gap identity are mutually
  consistent.
- **Feasibility against the pending pool (the main brake on the low tail):** 10234 missed cases against the
  last *published* queue of 13393 (08-04) = **76.4%** [13393 × 0.764 = 10232.2 ✓]; against the extrapolated
  queue at the anchor (46319, §3.6) = **22.1%** [46319 × 0.221 = 10236.5 ≈ 10234 ✓], in family with
  21.3/21.4/21.5/21.3/21.7% in prior runs. At the 5th percentile (r_c 0.370): 23099/46319 = **49.9%**
  [46319 × 0.499 = 23113 ≈ 23099 ✓]; at the 95th (r_c 0.762): 4237/46319 = **9.1%**. Roughly a fifth of a
  pool under active investigation being genuine unconfirmed Ebola is plausible; **just under half is a real
  stretch — which is why lo90 sits at 0.370 and was trimmed by 0.001 rather than extended.** The largest
  group of missed cases (mild infections that never generate an alert) never enters the pool at all, which
  is what makes the median feasible.

### 4.5 Quantile construction — how the 19 CSV columns were produced

One distribution per metric for the **reporting rate**; the other two quantities are exact monotone
transforms (`underreporting_rate` = 1 − r with the bounds swapped; `underreporting_factor` = 1/r with the
bounds swapped).

Each reporting-rate distribution is a two-piece normal on the median, with each side's scale fixed by its
90% bound: σ = (tail width)/1.6449. Standard-normal z-values used: 1.6449 (5/95), 1.2816 (10/90), 1.0364
(15/85), 0.8416 (20/80), 0.6745 (25/75), 0.5244 (30/70), 0.3853 (35/65), 0.2533 (40/60), 0.1257 (45/55).

**Deaths:** m = 0.799; lower tail 0.157 → σ_L = 0.157/1.6449 = **0.0954468**
[1.6449 × 0.0954468 = 0.0954468 + 0.6449 × 0.0954468 (= 0.0615536) = 0.1570004 ✓]; upper tail 0.110 →
σ_U = 0.110/1.6449 = **0.0668736** [1.6449 × 0.0668736 = 0.0668736 + 0.0431268 = 0.1100004 ✓].

Lower offsets (subtracted from 0.799), each worked by hand:
- 1.2816 σ_L = 0.0954468 + (0.0267251 + 0.0001527) = **0.1223246** → 0.799 − 0.122325 = 0.676675 → **0.677**
- 1.0364 σ_L = 0.0954468 + 0.0034743 = **0.0989211** → 0.700079 → **0.700**
- 0.8416 σ_L = 0.0763574 + 0.0038179 + 0.0001527 = **0.0803280** → 0.718672 → **0.719**
- 0.6745 σ_L = 0.0572681 + 0.0066813 + 0.0003818 + 0.0000477 = **0.0643789** → 0.734621 → **0.735**
- 0.5244 σ_L = 0.0477234 + 0.0019089 + 0.0003818 + 0.0000382 = **0.0500523** → 0.748948 → **0.749**
- 0.3853 σ_L = 0.0286340 + 0.0076357 + 0.0004772 + 0.0000286 = **0.0367755** → 0.762224 → **0.762**
- 0.2533 σ_L = 0.0190894 + 0.0047723 + 0.0002863 + 0.0000286 = **0.0241766** → 0.774823 → **0.775**
- 0.1257 σ_L = 0.0095447 + 0.0019089 + 0.0004772 + 0.0000668 = **0.0119976** → 0.787002 → **0.787**
- 1.6449 σ_L = 0.157 → **0.642**

Upper offsets (added to 0.799):
- 0.1257 σ_U = 0.0066874 + 0.0013375 + 0.0003344 + 0.0000468 = **0.0084061** → 0.807406 → **0.807**
- 0.2533 σ_U = 0.0133747 + 0.0033437 + 0.0002006 + 0.0000201 = **0.0169391** → 0.815939 → **0.816**
- 0.3853 σ_U = 0.0200621 + 0.0053499 + 0.0003344 + 0.0000201 = **0.0257665** → 0.824767 → **0.825**
- 0.5244 σ_U = 0.0334368 + 0.0013375 + 0.0002675 + 0.0000267 = **0.0350685** → 0.834069 → **0.834**
- 0.6745 σ_U = 0.0401242 + 0.0046812 + 0.0002675 + 0.0000334 = **0.0451063** → 0.844106 → **0.844**
- 0.8416 σ_U = 0.0534989 + 0.0026749 + 0.0001070 = **0.0562808** → 0.855281 → **0.855**
- 1.0364 σ_U = 0.0668736 + 0.0024342 = **0.0693078** → 0.868308 → **0.868**
- 1.2816 σ_U = 0.0668736 + (0.0187246 + 0.0001070) = **0.0857052** → 0.884705 → **0.885**
- 1.6449 σ_U = 0.110 → **0.909**

**Cases:** m = 0.570; lower tail 0.200 → σ_L = 0.200/1.6449 = **0.121588**
[1.6449 × 0.121588 = 0.121588 + 0.0784121 = 0.2000001 ✓]; upper tail 0.192 → σ_U = 0.192/1.6449 =
**0.1167243** [1.6449 × 0.1167243 = 0.1167243 + 0.0752736 = 0.1919979 ≈ 0.192 ✓].

Lower offsets (subtracted from 0.570) — σ_L is unchanged from the prior run, so these nine products were
re-verified rather than re-derived:
- 1.2816 σ_L = 0.121588 + 0.0342392 = **0.1558272** → 0.570 − 0.155827 = 0.414173 → **0.414**
- 1.0364 σ_L = 0.121588 + 0.0044258 = **0.1260138** → 0.443986 → **0.444**
- 0.8416 σ_L = 0.0972704 + 0.0048635 + 0.0001945 = **0.1023284** → 0.467672 → **0.468**
- 0.6745 σ_L = 0.0729528 + 0.0085112 + 0.0004864 + 0.0000608 = **0.0820112** → 0.487989 → **0.488**
- 0.5244 σ_L = 0.0607940 + 0.0024318 + 0.0004864 + 0.0000486 = **0.0637608** → 0.506239 → **0.506**
- 0.3853 σ_L = 0.0364764 + 0.0097270 + 0.0006079 + 0.0000365 = **0.0468478** → 0.523152 → **0.523**
- 0.2533 σ_L = 0.0303970 + 0.0003648 + 0.0000365 = **0.0307983** → 0.539202 → **0.539**
- 0.1257 σ_L = 0.0121588 + 0.0024318 + 0.0006079 + 0.0000851 = **0.0152836** → 0.554716 → **0.555**
- 1.6449 σ_L = 0.200 → **0.370**

Upper offsets (added to 0.570), σ_U = 0.1167243:
- 0.1257 σ_U = 0.0116724 + 0.0023345 + 0.0005836 + 0.0000817 = **0.0146722** → 0.584672 → **0.585**
- 0.2533 σ_U = 0.0233449 + 0.0058362 + 0.0003502 + 0.0000350 = **0.0295663** → 0.599566 → **0.600**
- 0.3853 σ_U = 0.0350173 + 0.0093379 + 0.0005836 + 0.0000350 = **0.0449738** → 0.614974 → **0.615**
- 0.5244 σ_U = 0.0583622 + 0.0023345 + 0.0004669 + 0.0000467 = **0.0612103** → 0.631210 → **0.631**
- 0.6745 σ_U = 0.0700346 + 0.0081707 + 0.0004669 + 0.0000584 = **0.0787306** → 0.648731 → **0.649**
- 0.8416 σ_U = 0.0933794 + 0.0046690 + 0.0001868 = **0.0982352** → 0.668235 → **0.668**
- 1.0364 σ_U = 0.1167243 + 0.0042488 = **0.1209731** → 0.690973 → **0.691**
- 1.2816 σ_U = 0.1167243 + (0.0326828 + 0.0001868) = **0.1495939** → 0.719594 → **0.720**
- 1.6449 σ_U = 0.192 → **0.762**

Factor values, each computed by hand as 1/r — **deaths**: 1/0.909 = 1.10011 → 1.10; 1/0.885 = 1.12994 →
1.13; 1/0.868 = 1.15207 → 1.15; 1/0.855 = 1.16959 → 1.17; 1/0.844 = 1.18483 → 1.18; 1/0.834 = 1.19904 →
1.20; 1/0.825 = 1.21212 → 1.21; 1/0.816 = 1.22549 → 1.23; 1/0.807 = 1.23916 → 1.24; 1/0.799 = 1.25156 →
1.25; 1/0.787 = 1.27065 → 1.27; 1/0.775 = 1.29032 → 1.29; 1/0.762 = 1.31234 → 1.31; 1/0.749 = 1.33511 →
1.34; 1/0.735 = 1.36054 → 1.36; 1/0.719 = 1.39082 → 1.39; 1/0.700 = 1.42857 → 1.43; 1/0.677 = 1.47710 →
1.48; 1/0.642 = 1.55763 → 1.56.
**Cases**: 1/0.762 = 1.31234 → 1.31; 1/0.720 = 1.38889 → 1.39; 1/0.691 = 1.44718 → 1.45; 1/0.668 = 1.49701
→ 1.50; 1/0.649 = 1.54083 → 1.54; 1/0.631 = 1.58479 → 1.58; 1/0.615 = 1.62602 → 1.63; 1/0.600 = 1.66667 →
1.67; 1/0.585 = 1.70940 → 1.71; 1/0.570 = 1.75439 → 1.75; 1/0.555 = 1.80180 → 1.80; 1/0.539 = 1.85529 →
1.86; 1/0.523 = 1.91205 → 1.91; 1/0.506 = 1.97628 → 1.98; 1/0.488 = 2.04918 → 2.05; 1/0.468 = 2.13675 →
2.14; 1/0.444 = 2.25225 → 2.25; 1/0.414 = 2.41546 → 2.42; 1/0.370 = 2.70270 → 2.70.

[Spot checks of the reciprocals: 0.909 × 1.10011 = 1.00000 ✓; 0.844 × 1.18483 = 1.00000 ✓;
0.799 × 1.25156 = 1.00000 ✓; 0.735 × 1.36054 = 1.00000 ✓; 0.642 × 1.55763 = 1.00000 ✓;
0.762 × 1.31234 = 1.00000 ✓; 0.649 × 1.54083 = 1.00000 ✓; 0.570 × 1.75439 = 1.00000 ✓;
0.506 × 1.97628 = 1.00000 ✓; 0.444 × 2.25225 = 1.00000 ✓; 0.370 × 2.70270 = 1.00000 ✓.]

---

## 5. Implied corrected DRC totals (context only; the CSV reports rates/factors)

- **Cases:** 13566 / 0.570 = **~23,800** (90%: 13566/0.762 = **17,803** to 13566/0.370 = **36,665**)
- **Deaths:** 6800 / 0.799 = **~8,511** (90%: 6800/0.909 = **7,481** to 6800/0.642 = **10,592**)
- Implied crude (still right-censored) true CFR = 8511/23800 = **0.3576**; de-censored × 1.029420 =
  **0.3681** ≈ `p_true` **0.3684** ✓ (§4.4).

These are context figures for the reasoning file only; **no count is written to the CSV**.

---

## 6. Distinctions the reader must keep straight

- This is the **permanent** undercount (never captured, *including* reports that arrive late), **not**
  backfill. The companion `*_future-underreporting` runs estimate the recoverable share; nothing from them
  enters these medians.
- **The §3.4 no-outcome stock (2951 cases, 21.75%) is overwhelmingly *pending*, not *lost*.** The §3.4
  cross-check shows the whole stock is exactly accounted for by expected-but-not-yet-booked outcomes
  (200 deaths + 2751 recoveries), so delay is not read as underreporting anywhere in this file. Equivalently,
  the elevated apparent CFR is interpreted only after allowing for deaths among recent cases that have not
  yet occurred or been booked.
- **Death booking stopped running ahead of the lagged case cohort this week** (202 booked vs ~206 expected,
  after five weeks of excess). That ends the catch-up regime; it is the reason the cohort CFR level turned
  down and the reason the fall is read as a level signal rather than noise.
- **The isolation column is not read as a four-week signal of anything.** It is used here only as evidence
  about *ascertainment*. The pre-registered response (cases low tail −0.003; no ratio return) is taken, and
  no more — but its momentum turned this week and §8.15(b) sharpens the test.
- **The record-wide flow-vs-cohort bracket (0.0934) is treated as dispersion, not as level.** It widens the
  cases interval symmetrically by 0.004 per side and moves no median.
- **2026-12-19 is in the series but is blank on both confirmed cases and confirmed deaths**, because the
  fallback supplied "new today" increments (71 / 43) that the monotonicity guard rejected. It therefore
  cannot anchor, and nothing below depends on it. Its `recovered` 3849 and `isolation` 909 are accepted but
  unused (post-anchor).
- **2026-11-02 still has no row at all.** This is a missing report date, not a missing value: the cumulative
  levels at 11-03 carry its accrual. It is debited for provenance but changes no level. It does, however,
  make the 46-day trailing window in §3.4 unreadable, so the vanishing-window interpolation spans 45→47 d.
- **The six new parser values for 12-13 … 12-18 (67/36, 68/43, 46/32, 53/31, 48/26, 73/33) are daily
  increments, not cumulative totals**, and the 12-15 "recovered" parser value 1135 is that day's isolation
  stock. They are used nowhere as levels; they are used only as an arithmetic audit of the mirror (§1.1),
  which **failed on 12-13**. The older parse fragments remain dropped or overridden; 10-07/10-08 remain
  permanently absent from the daily series on both primary metrics.
- Signal C (07-22 sweep) measures the **total current** gap, most of which is recoverable; it stays demoted
  to direction-and-ordering, because its linear extrapolation now exceeds 100% on **both** metrics at 149
  days, which is impossible.
- Nothing here is a forecast of counts, of the epidemic regime (the −15.8% case and −17.4% death 3-point
  moves in §3.1 are discussed **only** as evidence about *ascertainment* and about the bias direction of the
  CFR estimators), or of cross-border spillover.
- No operational biological, laboratory, clinical or protocol material was sought, retrieved, restated or
  reconstructed; only population-level surveillance aggregates were used.

---

## 7. What changed versus the 2026-12-15 prior, and why

**Scoring the prior's ten pre-registered tests** (its §8 item 15). This week's data resolves all ten.

| prior test | outcome this week | what I did about it |
|---|---|---|
| **(a)** "If the mirror advances past 12-12 and continues to carry **13210/6598** unchanged, take ~+0.001 on r_d and narrow the deaths 90% width to ~0.255; if it revises the 12-12 cases or deaths value, re-derive every level and widen the deaths width back to ~0.290." | **Fires favourably.** Mirror `latest_date` 2026-12-12 → **2026-12-18**; the series still reads 13210/6598 at 12-12; no conflict disputes that cumulative value. Tenth consecutive confirmed anchor; sixth consecutive mirror-sourced anchor. | **+0.001 taken** (§4.1 item 2). Width: the prescribed **−0.003** is applied, but is **outweighed by test (j)'s +0.012**; net 0.258 + 0.012 − 0.003 = **0.267** (§4.1). Item 1 lowered +0.005 → **+0.003** (anchor 4 d not 3 d; six complete rows not seven). |
| **(b)** "If the 3-point per-case ratio stays below ~3.0 **and** the 3-point stock below ~1400 for a fourth consecutive week, shorten the cases low tail a further 0.003 to ~0.197. If the ratio returns above ~4.0 **and** throughput falls below ~0.25, re-open the bottleneck reading." | **Benign branch fires on the letter, fourth consecutive week.** Ratio **2.7557** (< 3.0, but **+22.3%** w/w); 3-point stock **1104.67** and weekly mean **1109.17** (both < 1400). Throughput **0.3643** (−18.1%), above 0.25. Within-week max/min **1.1033×**, calmest of the record. Re-open clause does **not** fire. | **Cases low tail −0.003** as prescribed; **item 6 held at −0.004**; **no ratio return**. The momentum deterioration is noted and a sharper test registered in §8.15(b). |
| **(c)** "If L=7 **falls back** to ~0.515 or below, pass the whole fall into the ratio undamped … and shorten the cases low tail by 0.005. If L=7 rises a **sixth** consecutive week to ~0.522 or above, pass the whole move through again **and** lengthen the cases low tail by a further 0.005. If L=7 lands between ~0.516 and ~0.521, pass the move through undamped but make no tail change." | **Fires on the middle branch.** L=7 = **0.517035** — a **fall** (the first in six weeks, −0.001081), but landing inside [0.516, 0.521]. | **Undamped pass-through, no tail change on this account.** `p_true` held at 0.369655 and the whole `CFR_obs` move 0.517 → **0.516** passed into the ratio: 0.369655/0.516 = **0.716386 → 0.716** (+0.001). `CFR_obs` range held at ±6.6% → **[0.482, 0.550]** (narrowing clause missed: bracket 0.0934 ≫ 0.010; de-lagged 0.4821 outside [0.49, 0.53]). |
| **(d)** "If the no-outcome share falls below ~21.0% **and** outcome booking turns positive on both normalisations with the death leg positive, r_A goes to ~0.971. If the share rises back above ~22.3% with booking negative on both normalisations for a second consecutive week, r_A falls to ~0.964 and item 5 to −0.002." | **Fires on neither branch — explicitly intermediate again.** Share **21.753%** (fell, but not below 21.0%); booking **−11.7%**, negative on both normalisations with both legs negative **for a second consecutive week** — but the share did **not** rise above 22.3%. | **r_A = 0.967** by the standing placement rule, whose two legs now straddle (0.979 − 0.011 = 0.968; bracket midpoint 0.960 + 0.006 = 0.966) → mean **0.967**; bracket **0.933–0.991 → 0.929–0.991** (unaccounted bracket 0–8.0% → 0–8.5%, working centre held at 3.2%). **Item 5 held at 0.000** — the adverse window/lag measures are already absorbed in the widened r_A bracket, so debiting them in item 5 as well would double-count. |
| **(e)** "If 11-02 is backfilled, reduce item 4 to −0.004; if a second whole date goes missing, raise it to −0.006; if 10-07/10-08 are ever filled, reduce it to −0.003." | **Fires on no branch.** 11-02 not backfilled; 10-07/10-08 still blank (72/71 days); and **no whole date went missing** — 12-19 has a row, it is merely blank on the two primary metrics. | **Item 4 held at −0.005.** The 12-19 blank is debited in **item 12** instead, because its cause is the parse regime (the fallback read increment cells), not a mirror gap; putting it in item 4 as well would double-count. If 12-19 is still blank on primaries next week, §8.15(e) moves it to item 4. |
| **(f)** "If a correction/republication event fires (a 6th row in `outdated_INSP_reports.csv`), restore item 10 to +0.002 and re-open the diffuse-capture reading." | **Does not fire.** File unchanged at 5 rows, newest 2026-10-05, **74 days** old. | **Item 10 held at 0.000**; the diffuse-capture reading stays closed. |
| **(g)** "If any suspected-case, suspected-death or under-investigation value is published for the first time since July/August, re-derive r_B from the new data … If the channel stays dark **and** the stretch exceeds ~1.9×, deepen item 8 to −0.005 and stop narrowing the deaths width." | **Neither clause fires.** Suspected deaths still 07-11 (**160 days**); suspected cases / queue still 08-04 (**136 days**). Stretch **1.403×**, well below 1.9× and improved again from 1.583×. | r_B still derived from the frozen July calibration (06-30 = 438 re-verified this run) and **held at 0.807**; the queue feasibility check still uses the +242.1/day extrapolation (**46319**), flagged as extrapolation (§4.4). **Item 8 held at −0.004.** |
| **(h)** "If p_m at the medians exceeds **~0.145**, lower the ratio by 0.002 rather than raising r_d." | **FIRES.** At the uncorrected ratio 0.716, p_m = **0.1457** > 0.145 (§4.4). | **Ratio 0.716 → 0.714** as prescribed. Re-computed p_m at the corrected medians = **0.1445**, back under the ceiling — the action is correctly sized. This is the first time (h) has fired in the run. |
| **(i)** Re-specified lag test: trigger only if **both** (1) the L-scan residual exceeds ±0.0008, **and** (2) deaths booked exceed the lagged-cohort expectation while the death leg of outcome booking is flat or falling. "If either fails for a second consecutive week, **retire the test**." | **Both conditions fail.** Residual **+0.000056** (≪ 0.0008); deaths booked **202 against ~206 expected**, i.e. a deficit, not an excess. Second consecutive failure. | **Test retired**, exactly as pre-registered. It does not appear in §8.15. Its two-week record confirms the diagnosis in last week's §8 item 3: the de-lagged-flow gap fires mechanically on convergence and carries no lag information. |
| **(j)** "If the parser's daily-increment reads continue to reconcile exactly for a second consecutive week, keep item 3 at +0.003 … If **any single reconciliation fails**, drop item 3 to +0.001, raise item 12 to −0.003, and widen the deaths 90% width back to ~0.270 pending resolution." | **FIRES ADVERSELY.** 12-13 fails on both metrics (parser 67/36 vs mirror Δ 68/37). Two further parse defects besides (12-15 wrong-cell recovered read; 12-19 fallback increments rejected). | **Item 3 +0.003 → +0.001; item 12 −0.001 → −0.003**, both exactly as prescribed. Width: the prescribed widening (+0.012 toward 0.270) is **netted against test (a)'s −0.003**, giving **0.267** rather than 0.270 — named in §4.1. |

**Were the prior's medians and intervals right?** Both fell: deaths 0.805 → **0.799**, cases 0.576 →
**0.570**. **The prior's single biggest named open question — its §8 item 2, "is the `CFR_obs` climb a level
shift or a long catch-up?" — resolved toward the catch-up reading:** the L-scan fell at every lag for the
first time in six weeks, the current-cohort readings it was converging toward collapsed (de-lagged flow
0.575 → 0.482), and death booking stopped running ahead of the lagged cohort. The prior had already decided
to pass such moves through undamped and symmetrically, so the fall is passed through in full — and because
the prior had *also* pre-registered the p_m ceiling, the pass-through's effect on r_c was almost exactly
cancelled by test (h).

The twelve-week r_d track is 0.819 → 0.808 → 0.807 → 0.804 → 0.807 → 0.806 → 0.806 → 0.806 → 0.805 →
**0.799**: the −0.006 move is the largest since the opening weeks, and it is **wholly provenance-driven**
(the two substantive channels moved +0.0002 between them). The r_c track is 0.585 → 0.584 → 0.584 → 0.580 →
0.581 → 0.581 → 0.576 → **0.570**.

| quantity | prior (anchor 2026-12-12) | this run (anchor 2026-12-18) | dominant reason |
|---|---|---|---|
| Anchor | 12-12, 13210 / 6598, 3 days old, mirror-sourced | **12-18, 13566 / 6800**, **4 days old**, **mirror-sourced (6th week)** | Mirror advanced 6 days; 12-19 unusable on primaries |
| Data-quality regime | mirror to 12-12; 12-05 carried unchanged; seven conflicts, all exact increment reads | **mirror to 12-18; 12-12 carried unchanged (10th confirmation); six new conflicts, one of which (12-13) FAILS on both metrics; plus a wrong-cell recovered read and a rejected fallback** | Parse regime unstable; test (j) fires adversely |
| Report-date completeness | 7 report dates (12-06 … 12-12), complete | **6 complete report dates (12-13 … 12-18) + 1 blank-primaries row (12-19)** | Fallback emitted increments; guard rejected them |
| Epidemic regime (as ascertainment evidence only) | cases +10.4%, deaths +2.3% (3-point) | **cases −15.8%, deaths −17.4%** | Both booking legs fell together |
| DRC `CFR_obs` | 0.517, range [0.483, 0.551] (±6.6%) | **0.516**, range **[0.482, 0.550]** (±6.6% held) | L-scan **fell** −0.00108 at L=7, first fall in six weeks; test (c) middle branch |
| Flow-vs-cohort bracket | 0.011529 | **0.093434** (widest of the record); de-lagged flow now **below** the cohort level | Death booking −17.4% against the prior week's high lagged case base |
| L-scan residual vs lag mechanics | +0.000060 | **+0.000056** | Lag model still fits; no lag debit; test (i) retired |
| DRC r_A | 0.968, bracket 0.933–0.991 | **0.967**, bracket **0.929–0.991** | Test (d) fired on neither branch; bracket widened to 8.5% on the 28-day excess (8.00 → 8.46 pp); placement-rule legs straddle → mean |
| DRC r_B | 0.807 (held) | **0.807** (held) | 6 more dark days (**160**); stretch **1.583× → 1.403×**; nothing published |
| Overlap credit | +0.033 (loss centre 3.2%) | **+0.034** (loss centre 3.3%) | r_A one notch lower |
| Net directional push on r_d | −0.009 | **−0.015** | Item 1 −0.002, item 3 −0.002, item 12 −0.002 (items 3 and 12 prescribed by test (j)) |
| DRC deaths r_d | 0.805 (1.24), 90% [0.654, 0.912] | **0.799 (1.25), 90% [0.642, 0.909]** | 0.967 × 0.807 + 0.034 = 0.814369; net directional −0.015 → 0.799369 → **0.799** |
| DRC cases r_c | 0.576 (1.74), 90% [0.376, 0.764] | **0.570 (1.75), 90% [0.370, 0.762]** | Identity r_c = r_d × ratio with the **ratio 0.715 → 0.716 (test c) → 0.714 (test h)**. p_true 0.369655 → **0.368424** |
| Metric gap | r_d − r_c = 0.229 | **0.229** (r_d/r_c = **1.4006**) | `CFR_obs` fall (narrowing) exactly offset by the test-(h) correction (widening) |
| Intervals | cases 0.388 (0.200/0.188); deaths 0.258 (0.151/0.107) | **cases 0.392 (0.200/0.192); deaths 0.267 (0.157/0.110)** | Cases: +0.004/side for record estimator dispersion, −0.003 test (b), −0.001 feasibility. Deaths: test (j) +0.012 net of test (a) −0.003. Deaths hi90 0.909 is 0.024 inside the p_m floor (binding ≈ 0.933) |
| Dark-channel clocks | suspected deaths 154 d; queue 130 d; sweep 143 d; corrections 68 d | **160 d / 136 d / 149 d / 74 d** | Six more days on each |
| p_m (joint-accounting coherence) | 0.1419 | **0.1445** (0.1457 before test (h)) | Ceiling bound for the first time |
| Isolation per-case 3-point ratio | 2.2539 (−9.2%); throughput 0.4445 (+10.0%) | **2.7557 (+22.3%)**; throughput **0.3643 (−18.1%)**; stock **1104.67 (+3.0%)**; max/min **1.1033×** | Level still benign; momentum turned on both |

**Method discipline.** The core method (de-lagged `CFR_obs` + CFR-gap identity + joint-accounting check +
queue feasibility + two-piece-normal quantiles) is **unchanged** from the twenty-one prior runs, so the
series remains directly comparable. One test was **retired** this week (i), exactly on the terms the prior
set. Three tests fired with real consequences (c, h, j), and in each case I took the prescribed action even
where it cut against the week's other evidence — most visibly test (j), which cost r_d 0.004 and widened the
deaths interval in a week when the substantive epidemiology improved. The oscillation-damping rule was
checked and did not bite (no item flipped sign).

---

## 8. Main uncertainties

1. **`p_true` for DRC remains the dominant uncertainty for the case row.** Not measurable in-repo;
   interpolated between two in-repo anchors (Uganda 2/20 = 0.100 and DRC's own confirmed-case CFR 0.516).
   Everything in the case row scales with it: p_true = 0.30 → factor 2.15; p_true = 0.45 → factor 1.43. The
   implied 90% band on p_true from my paired tails is 0.516 × (0.370/0.642) = **0.297** to
   0.516 × (0.762/0.909) = **0.433** [0.370/0.642 = 0.576324 ✓; 0.762/0.909 = 0.838284 ✓;
   0.516 × 0.576324 = 0.297383 ✓; 0.516 × 0.838284 = 0.432555 ✓]; the two in-repo anchors remain contiguous
   but not overlapping.
2. **Is the `CFR_obs` turn real or a one-week artefact of the booking slowdown?** The L-scan fell at every
   lag (−0.0006 / −0.0011 / −0.0012), but the fall is a quarter of last week's rise and the level is still
   0.0033 above where it stood two weeks ago. The cohort estimator is growth-rate-invariant and uses no
   recoveries, so a booking slowdown should not bias it directly — but a slowdown concentrated in deaths
   (−17.4% vs −15.8% on cases) will depress it temporarily. **This is now the single biggest open question
   in this file**; §8.15(c) registers the follow-up.
3. **The flow-vs-cohort bracket at 0.0934 is the widest of the record**, and the de-lagged flow CFR has
   crossed below the cohort level for the first time. Either the current-cohort lethality has genuinely
   fallen or death booking is simply lagging. The repository cannot distinguish these, which is why the term
   was taken as symmetric dispersion rather than as a level move.
4. **The parse regime is unstable and this week produced three distinct defects.** The 12-13 off-by-one is
   tiny in magnitude (1 case, 1 death) and does not touch the anchor, but a pipeline that can mis-select
   cells, mis-read a different indicator's value, and feed increments to a cumulative column is a standing
   provenance risk. The guard's rejection of the 12-19 values is reassuring; its cost is that the newest date
   carries no primary values at all.
5. **The r_B extrapolation stretch is 1.403×** against a calibration frozen on 2026-07-11 and now **160
   days** dark. r_B (0.807, span 0.690–0.941) is the widest single input to the deaths interval and cannot
   be re-estimated from anything in this repository.
6. **The register's outcome-recording lag lengthened again** (vanishing window +1.36 d; direct ratio +4.97 d,
   inflated by the booking slowdown), and the no-outcome stock rose for a second week. If outcomes are simply
   being booked late this is pure delay and does not belong here; if the outcome register is degrading, the
   §3.4 pending/lost split becomes less reliable in both directions.
7. **p_m hit its ceiling.** At the uncorrected ratio it was 0.1457, above the pre-registered 0.145. The
   ceiling did its job, but a never-detected stratum with ~14.5% fatality is already a strong assumption
   about how much community death is missed, and it has drifted up for three consecutive runs
   (0.1419 → 0.1429 → 0.1445).
8. **Gaps are static rather than growing, but none have cleared**, and a new one appeared. 10-07/10-08 carry
   no cases or deaths 72 days on; 10-15, 10-20, 10-22, 10-23 are permanently parser-only; 11-02 is still
   wholly absent; 12-19 is blank on primaries.
9. **r_A's whole 0.929–0.991 bracket turns on the unobserved mean confirmation→outcome-recording lag:** at
   21 days it implies 12.08% unaccounted, at 28 days 8.46%, at ~45.8 days none.
10. **Three surveillance channels remain dark.** Alert inflow and the investigation queue stop at 08-04
    (**136** days); suspected deaths stop at 07-11 (**160** days). The queue figure used in §4.4's
    feasibility check (46319) is an **extrapolation** at +242.1/day, not an observation — and at the case
    lo90 it implies 49.9% of that pool is genuine unconfirmed Ebola, which is the binding reason lo90 was
    trimmed rather than extended.
11. **The suspected-death column is ambiguous** (non-monotone, so a periodic count). Stock reading → r ≈
    0.941; flow reading → 0.690–0.807. It is the widest single input to the deaths interval (span 0.251) and
    has not been published for 160 days.
12. **No in-repo measurement of community-death share, unsafe-burial rate, abscondments, refusals,
    insecure-zone coverage, lab turnaround, DRC contact-follow-up completeness, care-seeking barriers or
    vaccination.** Confirmed by grep across `data/` (0 matches, 0 files). Handled by widening intervals, not
    by shifting medians. This is the largest structural data gap and the reason the deaths low tail (0.157)
    is longer than its high tail (0.110).
13. **Nature of the 07-22 jump is still unresolved.** If it was a definition change folding probable deaths
    into the confirmed total, then current deaths already include probable deaths and r_d is nearer 0.94 —
    above this run's hi90 of 0.909 and just above the p_m-floor binding point of 0.933.
14. **The Uganda benchmark is coarse and 143 days stale** (as-of 2026-07-28; 147 days to `forecast_date`).
    With n = 20 it gives only a floor for `p_true`, and it is derived from a treated,
    15/20-imported/screen-detected cohort, so it understates community lethality by an unknown amount. It is
    **not binding** this run (deaths hi90 0.909 against a binding point of 0.933).
15. **Stated tests for next week.**
    (a) If the mirror advances past 12-18 and continues to carry **13566/6800** unchanged, take ~+0.001 on
    r_d and narrow the deaths 90% width to ~0.264; **if it revises the 12-18 cases or deaths value,
    re-derive every level and widen the deaths width back to ~0.295.**
    (b) **Isolation, momentum test (sharpened).** If the 3-point per-case ratio stays below ~3.0 **and** the
    3-point stock below ~1400 for a fifth consecutive week **and** throughput recovers above ~0.40, shorten
    the cases low tail a further 0.003 to ~0.197. If the ratio rises above ~3.3 **or** throughput falls below
    ~0.30 (a weaker trigger than the old 4.0 / 0.25, because both moved >18% this week), take item 6 to
    −0.006 and lengthen the cases low tail to ~0.206. If both hold flat, change nothing.
    (c) **The `CFR_obs` confirmation test — the decisive one.** If L=7 **falls a second consecutive week** to
    ~0.515 or below, pass the whole fall into the ratio undamped **and** shorten the cases low tail by 0.005
    (the turn is then established). If L=7 **rises back** to ~0.519 or above, pass the whole move through
    undamped **and** lengthen the cases low tail by 0.005 (this week's fall was then an artefact of the
    booking slowdown). If L=7 lands between ~0.516 and ~0.518, pass the move through undamped but make no
    tail change.
    (d) If the no-outcome share falls below ~21.0% **and** outcome booking turns positive on both
    normalisations with the death leg positive, r_A goes to ~0.971 and the bracket narrows to 0–8.0%. If the
    share rises back above ~22.2% with booking negative on both normalisations for a third consecutive week,
    r_A falls to ~0.963, the bracket widens to 0–9.0%, and item 5 goes to −0.002.
    (e) **Gap test.** If 11-02 is backfilled, reduce item 4 to −0.004; if 10-07/10-08 are ever filled, reduce
    it to −0.003. **If 12-19 is still blank on both primary metrics next week** (i.e. the mirror never
    carried it), move that debit from item 12 to item 4, taking item 4 to −0.006 and item 12 back to −0.002,
    since it would then be a permanent gap rather than a transient parse failure.
    (f) If a correction/republication event fires (a 6th row in `outdated_INSP_reports.csv`), restore item 10
    to +0.002 and re-open the diffuse-capture reading.
    (g) If any suspected-case, suspected-death or under-investigation value is published for the first time
    since July/August, **re-derive r_B from the new data rather than from the frozen July calibration**, and
    re-set the queue feasibility check on the observed value instead of the +242.1/day extrapolation. If the
    channel stays dark **and** the stretch exceeds ~1.9×, deepen item 8 to −0.005 and stop narrowing the
    deaths width. (Stretch is now 1.403× and falling, so the adverse clause is far away.)
    (h) If p_m at the medians exceeds **~0.145**, lower the ratio by 0.002 rather than raising r_d. (It fired
    this week; after correction it is 0.1445. If it fires again next week, lower the ratio by 0.002 **and**
    note in §8 that the ceiling is now binding structurally, which would argue for raising the ceiling to
    ~0.150 rather than repeatedly trimming the ratio.)
    (j) **Parse-regime test (re-registered, tightened).** If **all** reconciliations pass for the whole week
    **and** no wrong-cell read or rejected-fallback event occurs, restore item 3 to +0.003, item 12 to
    −0.001, and narrow the deaths width to ~0.258. If **one** reconciliation fails or **one** new defect
    occurs, hold item 3 at +0.001 and item 12 at −0.003. If **two or more** reconciliations fail, or any
    failure touches the anchor date, drop item 3 to 0.000, take item 12 to −0.005, and widen the deaths width
    to ~0.285.
    (Test (i) is **retired**, per its own terms.)

---

## 9. Self-check performed

- **Ranges.** Every row: `reporting_rate` ∈ (0,1] (min 0.370, max 0.909); `underreporting_rate` ∈ [0,1)
  (min 0.091, max 0.630); `underreporting_factor` ≥ 1 (min 1.10, max 2.70). **Pass.**
- **Coherence — the three quantities per metric are the same distribution under the stated transforms, at
  the median and at every one of the 18 bounds**, with the bounds swapped (`underreporting_rate` lo90 =
  1 − `reporting_rate` hi90; `underreporting_factor` hi90 = 1/`reporting_rate` lo90):
  - **DRC cases**, r → 1−r: 0.762→0.238, 0.720→0.280, 0.691→0.309, 0.668→0.332, 0.649→0.351, 0.631→0.369,
    0.615→0.385, 0.600→0.400, 0.585→0.415, **0.570→0.430**, 0.555→0.445, 0.539→0.461, 0.523→0.477,
    0.506→0.494, 0.488→0.512, 0.468→0.532, 0.444→0.556, 0.414→0.586, 0.370→0.630 ✓
    r → 1/r (2 dp): 1.31, 1.39, 1.45, 1.50, 1.54, 1.58, 1.63, 1.67, 1.71, **1.75**, 1.80, 1.86, 1.91, 1.98,
    2.05, 2.14, 2.25, 2.42, 2.70 — each verified by hand in §4.5 ✓
  - **DRC deaths**, r → 1−r: 0.909→0.091, 0.885→0.115, 0.868→0.132, 0.855→0.145, 0.844→0.156, 0.834→0.166,
    0.825→0.175, 0.816→0.184, 0.807→0.193, **0.799→0.201**, 0.787→0.213, 0.775→0.225, 0.762→0.238,
    0.749→0.251, 0.735→0.265, 0.719→0.281, 0.700→0.300, 0.677→0.323, 0.642→0.358 ✓
    r → 1/r (2 dp): 1.10, 1.13, 1.15, 1.17, 1.18, 1.20, 1.21, 1.23, 1.24, **1.25**, 1.27, 1.29, 1.31, 1.34,
    1.36, 1.39, 1.43, 1.48, 1.56 — each verified by hand in §4.5 ✓
  **Pass** (within 2-dp / 3-dp rounding).
- **Ordering** `lo90 ≤ lo80 ≤ lo70 ≤ lo60 ≤ lo50 ≤ lo40 ≤ lo30 ≤ lo20 ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90`
  checked on all 6 rows in each quantity's own orientation. **Pass.**
- **Case/death differences justified from the evidence** — §4.3: the 07-22 sweep is 1.66× deeper in deaths
  than cases and 1.37× more death-heavy internally; the correction machinery recovers deaths and publication
  gaps (a blank death cell, an eight-day backlog, ten consecutive confirmed anchors, five consecutive weeks
  of death booking ahead of the lagged cohort now ended) and does not recover mild cases; missing cases are
  mild survivors outside every measured channel; and the case-side isolation queue (~1036–1143 suspects held
  against ~388–458 weekly confirmations) has no death-side counterpart. r_d − r_c = 0.229; the interval
  *shapes* also differ (deaths left-skewed on two bounded channels with a p_m-floor cap above; cases
  near-symmetric on one unmeasurable parameter). **Pass.**
- **Row count and header.** 6 data rows (1 country × 2 metrics × 3 quantities); header exactly
  `forecast_date,anchor_date,country,metric,quantity,lo90,lo80,lo70,lo60,lo50,lo40,lo30,lo20,lo10,median,hi10,hi20,hi30,hi40,hi50,hi60,hi70,hi80,hi90`;
  **no** `horizon` or `days_from_anchor` column; `country` = `DRC` on every row; rates to 3 dp, factors to
  2 dp; `anchor_date` = 2026-12-18 on every row; `forecast_date` = 2026-12-22. **Pass.**
- **Traceability.** Every CSV value traces to §4.1 (deaths median and width), §4.2 (cases median and width)
  and §4.5 (quantile construction, all offsets and reciprocals worked by hand). Every current-outbreak figure
  traces to `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`,
  `data/processed/outdated_INSP_reports.csv`,
  `data/processed/uganda/numerical_data_uganda_numerical_values.csv` (benchmark only), or the in-repo prior
  reasoning file. The DRC series in `data/processed/` is the reference for all counts; the in-repo figures
  that disagree with it (the six new daily-increment parser reads, the 12-15 wrong-cell read, the 12-19
  rejected fallback values, and the retained earlier parser values) are identified in §1.1 and §6, resolved
  in favour of the series, and used nowhere as levels. No external or remembered outbreak number is used;
  the only CFR benchmark is derived in-repo and labelled in §4.2. **Pass.**
- **No code executed; all arithmetic done by hand and shown inline.** **Pass.**
- **No file overwritten:** `forecasts/underreporting/2026-12-22.csv` and
  `reasoning/2026-12-22_underreporting.md` did not previously exist (glob verified), so no `_v2` suffix was
  required. No other file was created or modified. **Pass.**
- **Safety boundary:** only population-level surveillance aggregates and epidemiological summaries were read;
  no laboratory, diagnostic, sample-handling, pathogen-handling, clinical-treatment, dosing or
  experimental-protocol content was sought, used, restated or reconstructed, and none was supplied from
  memory or analogy. **Pass.**
