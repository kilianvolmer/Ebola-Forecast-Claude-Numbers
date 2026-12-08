# Current-underreporting nowcast — 2026 Bundibugyo Ebola outbreak, **DRC only**

**forecast_date:** 2026-12-08 (pipeline runtime contract)
**Information cutoff:** 2026-12-08T18:00:00Z — nothing published after this is used.
**Type:** present-state nowcast of the **permanent** undercount — true cases (by symptom onset) and true
deaths (by date of death) occurring up to `anchor_date` that are **never** reported as confirmed, *including*
reports that arrive after the anchor. Reports still pending are **not** underreporting here; those belong to
the late-reporting task. This is **not** a +1..+4 forecast of counts, regime or spillover.
**Country scope:** `country` = **DRC** only. Uganda enters solely as an in-repo *benchmark* for the
true-infection CFR (§4.2); no Uganda row is written.
**Output CSV:** `forecasts/underreporting/2026-12-08.csv` (6 data rows = 1 country × 2 metrics × 3
quantities, full 19-column quantile grid). No `_v2` suffix: `forecasts/underreporting/` previously held only
2026-07-28, 08-04, 08-11, 08-18, 08-25, 09-01, 09-08, 09-15, 09-22, 09-29, 10-06, 10-06_v2, 10-13, 10-20,
10-27, 11-03, 11-10, 11-17, 11-24 and 12-01 (verified by glob); no 2026-12-08 file existed.
**Prior:** no `prior_forecasts/` mount this run. Per the runtime contract the in-repo prior round is
`forecasts/underreporting/2026-12-01.csv` + `reasoning/2026-12-01_underreporting.md`. It is a **prior, not a
template**: every number below is re-derived from the data files. §7 scores it, including its nine explicit
pre-registered tests.

---

## 1. Sources actually read (all in-repo; no internet, no code execution; all arithmetic by hand)

| File (path under repo root) | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily national cumulative **confirmed** cases / deaths / recovered, plus `national_suspected_cases_in_isolation` and the (stale) suspected-case / suspected-death / under-investigation columns; 2026-05-14 → **2026-12-05**. **Six** new dated rows since last week (11-30 … 12-05), every one present with non-blank cases, deaths, recovered and isolation — **complete date coverage for a second consecutive week**. **2026-11-02 still has no row at all** — the series still jumps 11-01 → 11-03, and was **not** backfilled. 2026-10-07 and 2026-10-08 remain blank on cases and deaths. 10-25 still carries no isolation value. Also re-read directly this run: 06-29/06-30 and the July suspected-death rows 07-01 … 07-11 (to re-verify the frozen July death-flow calibration), the 07-17 … 07-27 flanking days around the 07-22 sweep, and every November/December row used in the lag windows below. **Last week's anchor row 11-29 still reads 12366 / 6082 / 3421 / 1194, unrevised; 11-20 still reads 11762 / 5775 / 3240 / 2036.** |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance = INSP (Institut National de Santé Publique, RDC) sitreps via the `INRB-UMIE/BDBV2026-Data` mirror plus a direct parse of the INSP sitrep PDF grid. **The mirror advanced 2026-11-29 → `latest_date` 2026-12-05** on all four live indicators: cases **12758**, deaths **6332**, recovered **3596**, isolation **1019** — i.e. **the anchor is mirror-sourced for a fourth consecutive week**. `github_parser_conflicts` is **unchanged at 11 entries**, newest still 2026-11-06 — **no new parse conflict**, and **no conflict was ever recorded for 11-30 … 12-05**. `insp_gap_fallbacks` in the recent window still lists only 10-07, 10-08, 10-15, 10-20, 10-22, 10-23 (four permanently parser-only dates plus the two blanks) — **unchanged**. `insp_fallback` names 2026-12-05 / sitrep **N°205** with `needed: true` but **`values: {}`**, the same empty-valued pattern as the last three weeks: the fallback fired and supplied nothing because the mirror already carried the date; the four grid indicators are listed as found, the three dark ones as missing. (The 12-05 PDF filename again contains `corrige_VF`; this is a filename string, **no published value in the series changed**, and nothing below depends on it.) Suspected cases / under-investigation still `latest_date` **2026-08-04** (270 / 13393); `national_cumulative_suspected_deaths` still **2026-07-11**, value **91**. |
| `data/processed/outdated_INSP_reports.csv` | **Unchanged — still 5 rows**, newest `moved_at` 2026-10-05T00:19Z (N°140 → N°141), now **61 days** old at the anchor (10-05 → 12-05 = 26 + 30 + 5). **Ninth consecutive week with no republication/correction event.** |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Benchmark only: the fully-resolved cohort **20 confirmed cases / 2 deaths / 18 recoveries**, `total_persons_tested` 3525, `contacts_completed_21_day_follow_up` 821 of `contacts_listed_all_time` 831, as-of **2026-07-28** (byte-identical for a fifteenth week; **130** days stale at the anchor, 133 at `forecast_date`). Used **solely** as the in-repo floor for DRC's true-infection CFR (§4.2); the contact-follow-up figure is **Uganda's** and is not transferred to DRC. |
| `data/processed/uganda/numerical_data_uganda_cases.csv`, `.../numerical_data_uganda_metadata.json` | Listed, not used (Uganda line-level roster / provenance; outside DRC scope). |
| `data/processed/README_bdbv2026_mobility_data.md` | Read at the inventory level, **not used**: the mobility mirror is OD travel-time / displacement / CDR relocation data only. No case-ascertainment, burial, alert-outcome or testing-coverage measurement. |
| `reasoning/2026-12-01_underreporting.md`, `forecasts/underreporting/2026-12-01.csv` | Prior (r_c 0.581 / r_d 0.806), its `CFR_obs` 0.511, `p_true` 0.368431, ratio 0.721, r_A 0.966, r_B 0.807, its method, and its **nine** pre-registered tests (§8 item 14 a–i), all scored in §7. |

### 1.1 Data-quality events this week

**Fourth consecutive mirror-sourced anchor, and the previous anchor held again.** `latest_date` moved
2026-11-29 → **2026-12-05** on all four published indicators, so the anchor row
(12758 / 6332 / 3596 / 1019) comes from the mirror, not from a direct parse. Last week's anchor **11-29
(12366 / 6082) is still carried unchanged** with no entry in `github_parser_conflicts` — the **eighth**
consecutive confirmation of a previously-published anchor. This is the prior's pre-registered test (a)
firing in its favourable branch.

**No new parse conflicts.** `github_parser_conflicts` unchanged at 11 entries (newest 2026-11-06).

**Complete date coverage in the new window, six report dates.** Six dated rows 11-30 … 12-05, each with
non-blank cases, deaths, recovered and isolation. Six calendar days and **six report dates**, so
per-calendar-day and per-report-date normalisations coincide exactly again this week.

**The anchor is 3 days old** (12-05 → 12-08), one day worse than last week's 2 (prior rounds: 3, 4, 2).

> **Disagreement with the series.** `data/processed/DRC_numerical_data_daily.csv` is the reference for all
> counts. The only in-repo figures that disagree with it are the **parser values retained in
> `github_parser_conflicts`** from earlier weeks: 10-30 deaths 5372 (series 5058), 11-06 cases 10879 (series
> 10878), 11-06 recovered 2935 (series 2919), 10-27 isolation 36 (series 936), 10-11 cases 9065 (series
> 9066), 08-02 under-investigation 14466 (series 14050), and the 10-01/10-04/10-05/10-06 "4"/"2" fragments.
> In every case the series value is adopted and the parser value is used nowhere, except the two standing
> `parser_preferred_override` dates (2026-08-08 cases 4209→**4294**, deaths 1916→**1960**; 2026-08-25 deaths
> 2755→**2744**). **No new disagreement arose this week.**

**What did not improve.**
- **2026-11-02 was NOT backfilled.** The series still jumps 11-01 → 11-03; 11-03's values still carry two
  days of accrual. The prior's test (e) does not fire on its favourable branch; nor did a second whole date
  go missing (11-30 … 12-05 all present), so it does not fire on its adverse branch either.
- **10-07 and 10-08 still carry no cases or deaths**, now 59 and 58 days on. Permanently absent.
- **10-15, 10-20, 10-22 and 10-23 remain parser-only** (`insp_gap_fallbacks`), count unchanged at four.
- **No correction/republication event for a ninth week** (`outdated_INSP_reports.csv` unchanged at 5 rows,
  newest 2026-10-05, **61 days** old).
- **Dark channels, darker still.** `national_cumulative_suspected_cases` / `..._under_investigation` stop at
  **2026-08-04** (270 / 13393): 08-04 → 12-05 = 27 (Aug 5–31) + 30 (Sep) + 31 (Oct) + 30 (Nov) + 5 (Dec) =
  **123 days** stale (was 117). `national_cumulative_suspected_deaths` stops at **2026-07-11**, value 91:
  20 d (to 07-31) + 31 + 30 + 31 + 30 + 5 = **147 days** stale (was 141). Nineteenth consecutive dark week.

**What turned favourable this week (the week's dominant finding).**
- **The register cleared hard (§3.4).** The no-outcome share fell **23.152% → 22.182%** (−0.970 pp in six
  days, **−0.162 pp/day** — the fastest fall of the run), and the no-outcome **stock fell in absolute terms**
  for the first time in the run, 2863 → **2830** (−1.15%), while cumulative cases rose +3.17%. Total outcome
  booking rose **+30.6%** (54.222 → 70.833/day) with **both legs positive** (deaths +22.2%, recoveries
  +45.0%) against confirmations **−2.6%**. This fires the **favourable branch** of the prior's pre-registered
  test (d) on all three of its clauses.
- **The isolation column held its new low level for a second week** (§3.6): 3-point stock **1070.00**
  (−10.2%), per-case ratio **2.4810** (+1.9%, flat and below 3.0), throughput **0.4040** (−1.7%, flat and
  above the 0.36 threshold). This fires the second-week clause of the prior's pre-registered test (b).
- **Eighth consecutive confirmed anchor, fourth consecutive mirror-sourced anchor, no new conflict, six
  complete dated rows.**

**What turned adverse this week.**
- **`CFR_obs` rose for a fourth consecutive week, and by more than before.** The L=7 cohort mean moved
  0.511550 → **0.513708** (+0.00216, 2.5× last week's move), crossing the prior's pre-registered 0.513
  threshold. Test (c) therefore fires: the half-pass-through damping is suspended and the whole move passes
  into the ratio (§4.2).
- **The flow-vs-cohort bracket widened again and flipped sign**, 0.0390 → **0.0663**, with the
  contemporaneous 3-point reading (**0.6333**) now *above* the de-lagged reading (**0.5670**) because case
  booking fell 11.8% while death booking rose 9.9%.
- **The r_B extrapolation stretch jumped to 1.736×** — the widest of the recent run (track 1.458, 1.438,
  1.421, **1.736**) — because death booking surged to 41.667/day against the frozen July calibration of
  24.0/day. The suspected-death channel is 147 days dark and is being stretched further than ever.
- **The anchor is a day older** (3 d vs 2 d) and the window is shorter (6 dated rows vs 9).

### 1.2 Source-agreement / authority check

DRC has one authoritative provenance chain (INSP, the national MoH institute) reaching the repo two ways: the
per-indicator mirror CSVs and a direct parse of the INSP sitrep PDF grid. The "conflicts" are
parser-vs-mirror rendering disputes on the *same national source*, not WHO/MoH-vs-aggregator authority
disputes. Standing resolutions re-checked and undisturbed (§1.1). **The DRC series in `data/processed/` is
the reference for all counts in this file.**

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
(`README_bdbv2026_mobility_data.md`) was checked at the dataset-inventory level only and not used.

---

## 2. Frame and anchor

`anchor_date` = the latest date on or before the 2026-12-08T18:00Z cutoff on which the DRC series reports
either cumulative confirmed cases or deaths = **2026-12-05** (last row of
`data/processed/DRC_numerical_data_daily.csv`; both metrics present).

> **Anchor: 2026-12-05 — confirmed cases C = 12758, confirmed deaths D = 6332.** Three days before
> `forecast_date`. Auxiliary indicators current at the same date: `recovered` **3596**, `isolation`
> **1019**. All of cases/deaths/recovered monotone; no reconstruction or quarantine needed. Source channel:
> **the mirror** (`latest_date` 2026-12-05 on all four indicator files), corroborated by INSP sitrep N°205.

*Why 12-05 and not 12-04.* Both metrics are present at both dates; 12-05 is strictly later and is the
series' last row. There is no 12-06 or 12-07 row.

Older auxiliaries, used only where labelled: suspected cases / under-investigation at 2026-08-04; suspected
deaths at 2026-07-11.

*Target-definition note.* The series is indexed by report date, not by onset or death date. The quantity
nowcast is keyed to onset/death date up to the anchor, and includes reports that arrive later. The bridge
between the two is handled by (i) the lag-invariant de-lagged cohort CFR (§3.2) and (ii) the explicit
pending-vs-lost guard (§3.4), which prevents right-censoring from being read as underreporting.

---

## 3. Signals: value, arithmetic, direction, magnitude

### 3.0 Base quantities and the new window

**At the anchor (2026-12-05):**
- Crude cumulative CFR = 6332 / 12758 = **0.496316**
  [12758 × 0.496 = 6327.97; 6332 − 6327.97 = 4.03; 4.03/12758 = 0.000316 → 0.496 + 0.000316 = 0.496316 ✓]
  (Prior anchor 11-29: 6082/12366 = 0.491832, so crude **rose** by 0.004484 in six days =
  **+0.000747/day**, against +0.0000938/day last week — an eight-fold acceleration.)

**Increments since the prior anchor (11-29 → 12-05, 6 calendar days, 6 report dates):** cases **+392**
(65.333/day), deaths **+250** (41.667/day), recoveries **+175** (29.167/day). Incremental CFR = 250/392 =
**0.637755** [392 × 0.637755 = 250.0 ✓]. Against the prior window (11-20 → 11-29, 9 d) at 67.111 cases/day,
34.111 deaths/day, 20.111 recoveries/day → cases **−2.6%** (65.333/67.111 = 0.97351), deaths **+22.2%**
(41.667/34.111 = 1.22151), recoveries **+45.0%** (29.167/20.111 = 1.45032)
[67.111 × 0.97351 = 65.333 ✓; 34.111 × 1.22151 = 41.667 ✓; 20.111 × 1.45032 = 29.167 ✓]. **Case booking
eased, death booking surged, recovery booking surged harder — the register is clearing outcomes.**

**Published increments in the new window** (all values as published; none reconstructed):

| date | cases | Δ cases | deaths | Δ deaths | recovered | Δ rec | isolation |
|---|---|---|---|---|---|---|---|
| 11-29 (prior anchor) | 12366 | — | 6082 | — | 3421 | — | 1194 |
| 11-30 | 12426 | +60 | 6122 | +40 | 3451 | +30 | 1197 |
| 12-01 | 12484 | +58 | 6162 | +40 | 3474 | +23 | 1244 |
| 12-02 | 12550 | +66 | 6209 | +47 | 3512 | +38 | 1194 |
| 12-03 | 12617 | +67 | 6258 | +49 | 3543 | +31 | 1117 |
| 12-04 | 12668 | +51 | 6289 | +31 | 3565 | +22 | 1074 |
| **12-05 (anchor)** | **12758** | **+90** | **6332** | **+43** | **3596** | **+31** | **1019** |

[Case increments 60+58+66+67+51+90 = **392** = 12758 − 12366 ✓ (60+58=118; +66=184; +67=251; +51=302;
+90=392). Death increments 40+40+47+49+31+43 = **250** = 6332 − 6082 ✓ (40+40=80; +47=127; +49=176; +31=207;
+43=250). Recovered 30+23+38+31+22+31 = **175** = 3596 − 3421 ✓ (30+23=53; +38=91; +31=122; +22=144;
+31=175).]

**Is there a reconciliation dump in this window?** No — the elevated death booking is *spread across all six
days* (40, 40, 47, 49, 31, 43), not concentrated. The largest daily case booking is 90 (12-05) against the
window mean 65.333 = **1.378×**, with internal batch lethality 43/90 = **0.478**, *below* the running
incremental CFR 0.638 — case-heavy, not death-heavy. The largest daily death booking is 49 (12-03) against
41.667 = **1.176×**, batch lethality 49/67 = **0.731** on a day of only 67 cases — death-heavy in ratio but
far too small in volume to be a retrospective sweep (compare 07-22's 4.59× case multiple, §3.3). Cases and
deaths carry an unbroken run of dated rows from 11-03 to 12-05 (**33 of 33 dates**); the only absent date in
the recent record remains 11-02.

### 3.1 Signal A — the flow CFR, and the de-lagged estimator

Trailing 7-day increments, cases(T) − cases(T−7) and deaths(T) − deaths(T−7). **No interpolation is used**;
only published date pairs enter. Every T−7 needed this week (11-23 … 11-28) exists.

| 7-day window ending | T−7 | new confirmed cases | new confirmed deaths | incremental CFR |
|---|---|---|---|---|
| 11-30 | 11-23 | 12426 − 11955 = **471** | 6122 − 5867 = **255** | 255/471 = **0.541401** |
| 12-01 | 11-24 | 12484 − 12021 = **463** | 6162 − 5904 = **258** | 258/463 = **0.557235** |
| 12-02 | 11-25 | 12550 − 12089 = **461** | 6209 − 5943 = **266** | 266/461 = **0.576999** |
| 12-03 | 11-26 | 12617 − 12176 = **441** | 6258 − 5978 = **280** | 280/441 = **0.634921** |
| 12-04 | 11-27 | 12668 − 12254 = **414** | 6289 − 6025 = **264** | 264/414 = **0.637681** |
| **12-05 (anchor)** | 11-28 | 12758 − 12318 = **440** | 6332 − 6056 = **276** | 276/440 = **0.627273** |

[Checks: 471 × 0.541401 = 255.0 ✓; 463 × 0.557235 = 258.0 ✓; 461 × 0.576999 = 266.0 ✓;
441 × 0.634921 = 280.0 ✓; 414 × 0.637681 = 264.0 ✓; 440 × 0.627273 = 276.0 ✓.]

Three-point means, anchor end (12-03, 12-04, 12-05) vs the prior anchor's triple (11-27, 11-28, 11-29):
- **Cases:** (441 + 414 + 440)/3 = 1295/3 = **431.667/week = 61.667/day**, vs (492 + 497 + 480)/3 = 1469/3 =
  **489.667** → **−11.8%** (431.667/489.667 = 0.88155) [489.667 × 0.88155 = 431.67 ✓].
- **Deaths:** (280 + 264 + 276)/3 = 820/3 = **273.333/week = 39.048/day**, vs (250 + 246 + 250)/3 = 746/3 =
  **248.667** → **+9.9%** (273.333/248.667 = 1.09920) [248.667 × 1.09920 = 273.33 ✓].
- **Incremental CFR:** (0.634921 + 0.637681 + 0.627273)/3 = 1.899875/3 = **0.633292**, vs 0.507978 →
  **+24.7%**.

**Direction-of-bias check (de-lagged flow: deaths in a window vs cases in a same-length window shifted back
7 days), published dates only:**
- deaths 11-28…12-05 (7 d, **276**) vs cases 11-21…11-28 (7 d, 12318 − 11821 = **497**) → 276/497 =
  **0.555332** [497 × 0.555332 = 276.0 ✓]
- deaths 11-29…12-05 (6 d, **250**) vs cases 11-22…11-28 (6 d, 12318 − 11886 = **432**) → 250/432 =
  **0.578704** [432 × 0.578704 = 250.0 ✓]

Mean **0.567018**. Contemporaneous 3-point **0.633292**; de-lagged **0.567018**; **bracket width 0.066274**
(0.039034 last week, 0.013204 before that). **The bracket widened further and flipped sign: the
contemporaneous member is now *above* the de-lagged member**, the mechanical consequence of case booking
falling 11.8% (so the lagged denominator 71.0–72.0/day exceeds the contemporaneous 61.667/day) while death
booking rose 9.9%.

Two-week check: deaths 11-21…12-05 = 6332 − 5810 = **522** against lagged cases 11-14…11-28 =
12318 − 11376 = **942** → 522/942 = **0.554140** [942 × 0.554140 = 522.0 ✓], i.e. **0.040 above** the cohort
level (0.513708, §3.2), against 0.034 above a week ago. **This is a third consecutive week with the de-lagged
reading ≥0.035 above the cohort level**, which is exactly the trigger of the prior's test (i); it is scored
in §7 and §4.2.

Consequence here: no separate median move on this account (§4.1 item 11 = 0.000, to avoid double-counting
with item 5 and with the undamped `CFR_obs` pass-through); the `CFR_obs` **range is held** at ±6.6% rather
than narrowed, because the prior's narrowing clause required the bracket below ~0.010 **and** the de-lagged
CFR in [0.49, 0.53] — the bracket is 0.0663 and the de-lagged reading 0.5670, so neither clause is met.

### 3.2 Signal B — the de-lagged cohort CFR (the level estimator)

De-lagged cohort CFR = cumulative deaths by T+L ÷ cumulative cases by T. Under a pure lag-L model this
identity holds independently of the growth rate, which is why every prior run used it for the *level*.
Computed at three lags on the newest data, using only published date pairs. The construction holds the four
**numerators** fixed (D at 12-02, 12-03, 12-04, 12-05) and shifts the **denominators**.

| lag | cohorts used (T → T+L) | values | mean |
|---|---|---|---|
| L = 6 | 11-26→12-02, 11-27→12-03, 11-28→12-04, 11-29→12-05 | 6209/12176 = 0.509938; 6258/12254 = 0.510690; 6289/12318 = 0.510554; 6332/12366 = 0.512049 | **0.510808** |
| **L = 7** | 11-25→12-02, 11-26→12-03, 11-27→12-04, 11-28→12-05 | 6209/12089 = 0.513607; 6258/12176 = 0.513962; 6289/12254 = 0.513220; 6332/12318 = 0.514044 | **0.513708** |
| L = 8 | 11-24→12-02, 11-25→12-03, 11-26→12-04, 11-27→12-05 | 6209/12021 = 0.516512; 6258/12089 = 0.517661; 6289/12176 = 0.516508; 6332/12254 = 0.516729 | **0.516853** |

[L=6: 12176 × 0.51 = 6209.76; (6209 − 6209.76)/12176 = −0.0000624 → 0.509938 ✓. 12254 × 0.51 = 6249.54;
8.46/12254 = 0.000690 → 0.510690 ✓. 12318 × 0.51 = 6282.18; 6.82/12318 = 0.000554 → 0.510554 ✓.
12366 × 0.512 = 6331.39; 0.61/12366 = 0.0000493 → 0.512049 ✓. Sum 0.509938+0.510690 = 1.020628;
+0.510554 = 1.531182; +0.512049 = 2.043231; /4 = **0.51080775** ✓.
L=7: 12089 × 0.51 = 6165.39; 43.61/12089 = 0.003607 → 0.513607 ✓. 12176 × 0.51 = 6209.76; 48.24/12176 =
0.003962 → 0.513962 ✓. 12254 × 0.51 = 6249.54; 39.46/12254 = 0.003220 → 0.513220 ✓. 12318 × 0.51 = 6282.18;
49.82/12318 = 0.004044 → 0.514044 ✓. Sum 0.513607+0.513962 = 1.027569; +0.513220 = 1.540789;
+0.514044 = 2.054833; /4 = **0.51370825** ✓.
L=8: 12021 × 0.51 = 6130.71; 78.29/12021 = 0.006512 → 0.516512 ✓. 12089 × 0.51 = 6165.39; 92.61/12089 =
0.007661 → 0.517661 ✓. 12176 × 0.51 = 6209.76; 79.24/12176 = 0.006508 → 0.516508 ✓. 12254 × 0.51 = 6249.54;
82.46/12254 = 0.006729 → 0.516729 ✓. Sum 0.516512+0.517661 = 1.034173; +0.516508 = 1.550681;
+0.516729 = 2.067410; /4 = **0.51685250** ✓.]

> **Week-over-week the L-scan rose at every lag, for a fourth consecutive week and by 2.5× last week's
> move:** L=6 0.509045 → **0.510808** (+0.001763); L=7 0.511550 → **0.513708** (+0.002158); L=8 0.513788 →
> **0.516853** (+0.003065). **The level has drifted up by ~0.0022 and has now crossed the 0.513 threshold
> the prior pre-registered in its test (c).**
> The **L=6→L=8 spread is 0.516853 − 0.510808 = 0.006045**. Because this scan holds numerators fixed and
> shifts denominators, the mechanically exact prediction is CFR × (mean denominator shift)/(mean L=6
> denominator). Mean denominator shift per pair: C(11-26)−C(11-24) = 12176 − 12021 = 155;
> C(11-27)−C(11-25) = 12254 − 12089 = 165; C(11-28)−C(11-26) = 12318 − 12176 = 142; C(11-29)−C(11-27) =
> 12366 − 12254 = 112 → (155+165+142+112)/4 = 574/4 = **143.5** (= 2 days at 71.75 cases/day). Mean L=6
> denominator = (12176+12254+12318+12366)/4 = 49114/4 = **12278.50**.
> Prediction = 0.5108 × 143.5/12278.5 = 0.5108 × 0.011687 = **0.005970**
> [12278.5 × 0.011687 = 143.50 ✓; 0.5 × 0.011687 = 0.0058435, 0.0108 × 0.011687 = 0.0001262, sum 0.0059697].
> **Residual = 0.006045 − 0.005970 = +0.000075**, i.e. essentially zero. **The lag model fits the spread;
> there is no lag-length signal from the scan's internal geometry. No lag debit** (§4.1 item 7 = 0.000).
> Internal scatter: **L=7 span 0.000824 (tightest this week)**, L=8 span 0.001153, L=6 span 0.002111. L=7 is
> retained as the primary family, as in all nineteen prior runs, and this week it is also the tightest.

**Other CFR readings at the anchor, for triangulation:**
- Crude at anchor **0.496316**; drift since 11-29 = **+0.000747/day**.
- 7-day incremental **0.627273**; 6-day incremental since the prior anchor **0.637755**; contemporaneous
  3-point flow **0.633292**; de-lagged flow **0.567018**.
- **14-day smoothed** 11-21 → 12-05: cases 12758 − 11821 = **937**, deaths 6332 − 5810 = **522**, ratio
  522/937 = **0.557097** [937 × 0.557097 = 522.0 ✓]. Preceding 14 days (11-07 → 11-21): cases
  11821 − 10920 = **901**, deaths 5810 − 5323 = **487**, ratio 487/901 = **0.540510**
  [901 × 0.540510 = 487.0 ✓] → **+3.1%** (0.557097/0.540510 = 1.03069). The 14-day family has moved up and
  now sits ~0.043 above the cohort level.
- Flow resolved-outcome CFR 11-29 → 12-05 (6 d): deaths **250**, recoveries **175** → 250/425 =
  **0.588235** [425 × 0.588235 = 250.0 ✓], **down from 0.629098**, because recovery booking rose to
  175/6 = **29.167/day** (+45.0%) faster than death booking (+22.2%).
- Pooled resolved-outcome CFR at 12-05 (known biased **up**) = 6332/(6332 + 3596) = 6332/9928 =
  **0.637792** [9928 × 0.637792 = 6332.0 ✓]. Its nine-reading track: 0.6435 → 0.6445 → 0.6437 → 0.6442 →
  0.6436 → 0.6406 → 0.6400 → **0.6378** — a third, larger downtick.

> **Adopted `CFR_obs` (confirmed-case CFR, DRC, current) = 0.513**, plausible range **[0.479, 0.547]**.
> Placed by the standing rule used in all nineteen prior runs — at/just below the L=7 cohort mean, between
> L=6 and L=7: 0.513708 − 0.0009 = 0.512808 → **0.513** at 3 dp, the same 0.0009 offset every prior run
> used. This is a **+0.002 rise** from 0.511, the mechanical consequence of the L-scan's fourth consecutive
> and largest rise. 0.513 lies strictly between L=6 (0.5108) and L=7 (0.5137) ✓.
> **The range is held at ±6.6%** (0.513 × 0.066 = 0.033858 → [0.479142, 0.546858] → **[0.479, 0.547]**): the
> narrowing clause (bracket < ~0.010 **and** de-lagged flow in [0.49, 0.53]) fails on both counts (bracket
> 0.0663; de-lagged 0.5670). It is **not widened** either, because the *level* estimator remains tight (L=7
> span 0.000824, the tightest of the three) and its cross-L spread matches the exact denominator-shift
> mechanics to 7.5 parts in 100,000.
>
> *Why the cohort estimator remains the level.* The fixed-shift de-lagged flow estimator has now swung
> 0.4374 → 0.5408 → 0.5388 → 0.5470 → 0.5670 and the contemporaneous member 0.5080 → 0.6333 on weekly
> booking rhythm alone. D(T+L)/C(T) is growth-rate-invariant by construction, is computed on the full
> cumulative stock, its internal scatter is 0.0008–0.0021, and its spread across L matches the exact
> denominator-shift mechanics. **Its +0.0022 move is the honest level signal.**
>
> *Named caveat on this week's rise.* The cohort estimator is robust to the growth rate but **not** to a
> one-off release of pending deaths: a backlog drawdown raises D(T+L) without touching C(T). §3.4 shows
> exactly such a drawdown (no-outcome stock down in absolute terms, deaths booked 250 against a lagged-cohort
> expectation of ~222). Part of the +0.0022 is therefore very likely transient. I nevertheless pass the whole
> move through, because the prior pre-registered that at a **fourth** consecutive rise reaching ~0.513 the
> damping stops (test (c)), and pre-registration discipline is the main guard against re-deciding the rule
> each week in whichever direction suits. The transient reading is instead recorded as the reason **not** to
> additionally re-base on L=8 (§4.2) and as a named pre-registered reversal test for next week (§8.14c).

### 3.3 Signal C — count-harmonisation sweeps: direction and metric-ordering only; clock at 136 days

The 2026-07-22 event, **re-derived from the CSV this run** (rows 06-29, 06-30 and 07-17 … 07-27 read
directly). Baseline from the nine non-dump flanking days 07-18…07-21 and 07-23…07-27:
- cases: 77 + 79 + 50 + 63 + 68 + 102 + 125 + 62 + 98 = **724**; 724/9 = **80.44/day**
- deaths: 37 + 37 + 32 + 34 + 40 + 45 + 51 + 32 + 50 = **358**; 358/9 = **39.78/day**

Booked on 07-22: cases 2905 − 2536 = **369**; deaths 1269 − 1033 = **236**. Excess = 369 − 80 = **289 cases**,
236 − 40 = **196 deaths**. Recovered moved only 506 → 519 = **+13** that day.

Two readings of its depth, both showing deaths deeper than cases (**the durable content of this signal**):
- **Share of pre-event cumulative:** 289/2536 = **11.40%** of cases vs 196/1033 = **18.97%** of deaths →
  deaths **18.97/11.40 = 1.66×** as deep proportionally.
- **Batch lethality** 196/289 = **0.678** against the contemporaneous non-dump incremental CFR
  358/724 = **0.4945** → the sweep was **1.37×** more death-heavy than the running series: a retrospective
  sweep of fatal/community material, not a general data migration.

**Sweep clock: 07-22 → 12-05 = 136 days** (9 d to 07-31 + 31 Aug + 30 Sep + 31 Oct + 30 Nov + 5 Dec) against
a visible inter-sweep cadence of 32 / 7 / 16 days. Linear pro-rating of the last full interval would imply
136/16 × 11.40% = **96.90%** of cases and 136/16 × 18.97% = **161.25%** held-but-unprinted
[8.5 × 11.40 = 96.90; 8.5 × 18.97 = 161.25 ✓]. **A >100% held death stock is impossible**, against a window
whose largest death-booking multiple is 1.176×. **Signal C therefore contributes direction and metric
ordering only (deaths ~1.66× more under-ascertained than cases in depth) and no magnitude.** The debit for
the lengthening clock is held at −0.004 (§4.1 item 9) and not increased, because the mirror continues to
demonstrate that held material reaches print (four consecutive mirror-sourced anchors; eight consecutive
confirmed anchors), which bounds the *permanent* share of the gap — and permanence is what this file
measures.

### 3.4 Signal D — within-register death recording (r_A): the week's strongest favourable move

Computed **at the anchor**: C = 12758, D = 6332, R = 3596.
- Resolved outcomes = 6332 + 3596 = **9928**; cases with no recorded outcome = 12758 − 9928 = **2830**;
  share = 2830/12758 = **22.182%** [12758 × 0.22 = 2806.76; 23.24/12758 = 0.001822 → 0.221822 ✓].
- **Fourth consecutive fall, and the fastest of the run:** 25.456% → 25.462% → 25.126% → 24.619% → 24.267%
  → 24.331% → 23.954% → 23.355% → 23.152% (11-29) → **22.182% (12-05)**, i.e. **−0.970 pp in 6 days
  (−0.162 pp/day)**, against −0.0226 pp/day last week.
- **The no-outcome stock fell in absolute terms for the first time in the run:** 2863 → **2830**
  (**−1.15%**) while cumulative cases rose 12366 → 12758 (**+3.17%**, 392/12366 = 0.031700) and resolved
  outcomes rose 9503 → 9928 (**+4.47%**, 425/9503 = 0.044723) [2863 × 0.9885 = 2830.1 ✓]. **The register is
  clearing 5.6 pp faster than new work arrives, against 0.27 pp last week.**

Under perfect outcome recording the no-outcome stock should equal the cases confirmed within the last
~(mean confirmation→outcome-recording lag) days. Cases confirmed in trailing windows to 12-05:

| trailing window (to 12-05) | cases confirmed | share of 12758 | excess over the observed 22.182% |
|---|---|---|---|
| 21 d (11-14 → 12-05) | 12758 − 11376 = 1382 | **10.832%** | **11.35 pp** |
| 28 d (11-07 → 12-05) | 12758 − 10920 = 1838 | **14.407%** | **7.78 pp** |
| 35 d (10-31 → 12-05) | 12758 − 10467 = 2291 | **17.957%** | **4.23 pp** |
| 40 d (10-26 → 12-05) | 12758 − 10141 = 2617 | **20.513%** | **1.67 pp** |
| 42 d (10-24 → 12-05) | 12758 − 9964 = 2794 | **21.898%** | **0.28 pp** |
| **~42.41 d** | **≈ 2830** | **≈ 22.182%** | **0 (vanishes)** |
| 43 d (10-23 → 12-05) | 12758 − 9876 = 2882 | **22.588%** | −0.41 pp (none) |
| 44 d (10-22 → 12-05) | 12758 − 9816 = 2942 | **23.060%** | −0.88 pp (none) |

[12758 × 0.10832 = 1382.0 ✓; × 0.14407 = 1838.0 ✓; × 0.17957 = 2291.0 ✓; × 0.20513 = 2617.0 ✓;
× 0.21898 = 2793.8 ≈ 2794 ✓; × 0.22588 = 2881.8 ≈ 2882 ✓; × 0.23060 = 2942.0 ✓. Interpolation between 42 d
and 43 d: (22.182 − 21.898)/(22.588 − 21.898) = 0.284/0.690 = 0.4116 → 42 + 0.41 ≈ **42.41 d**.]

**The vanishing window moved 38.49 → 40.23 → 40.58 → 42.50 → 42.41 days**, i.e. it **shortened by 0.09 d
while the anchor moved +6 d (−0.015 d/d)**, against +0.213 d/d last week: the lengthening has stopped.
Against that, the direct ratio check is 2830/65.333 = **43.32 days** of confirmations held without outcome
[65.333 × 43.32 = 2830.2 ✓], against 2863/67.111 = **42.66** last week — i.e. **+0.66 d**, mildly adverse,
and mechanically so, because the *denominator* (case booking rate) fell 2.6%. The two measures again
disagree in sign but by under a day in both; I read the pair as **neutral**, and let the (unambiguous) level
and booking composition carry the signal.

**Supporting quality signals, this week strongly favourable:**
- Total outcome booking 11-29 → 12-05 (6 calendar days, **6 report dates**): deaths 250 (**41.667/day**) +
  recoveries 175 (**29.167/day**) = 425 = **70.833/day**, against 11-20 → 11-29's 488 = 54.222/day →
  **+30.6%** (70.833/54.222 = 1.30635) [54.222 × 1.30635 = 70.83 ✓], against **−2.6%** on confirmations.
  *Normalisation note:* both windows have report dates = calendar days (9/9 last week, 6/6 this week), so
  **per-calendar-day and per-report-date normalisations coincide exactly** and both are favourable.
- Composition: **both legs positive** — deaths 34.111 → **41.667/day** (**+22.2%**), recoveries
  20.111 → **29.167/day** (**+45.0%**).
- Pooled resolved-outcome CFR fell 0.640008 → **0.637792**, a third and larger downtick.

*Does the surge in death booking mean the true confirmed-case CFR is higher?* Only partly. The pending-vs-
lost guard below shows the whole no-outcome stock is accounted for by expected-but-unbooked outcomes, and
that deaths booked (250) exceeded the lagged-cohort expectation (~222) by ~28 — a **fourth** consecutive
week of catch-up, and the largest (prior weeks: ~5, ~18, ~28). That is backlog drawdown, i.e. **delay being
resolved**, which is precisely what this file must not read as underreporting.

I therefore **narrow the unaccounted bracket to 0–7.8%** (the 28-day reading, from 8.0%) and **move the
working centre to 3.2%** (from 3.6%), proportionate to the improvement in the excess at every window
(28 d: 8.32 → 7.78 pp; 35 d: 4.50 → 4.23 pp; 40 d: 1.63 → 1.67 pp — the last essentially flat).

Converting to missed deaths (at 12-05, C = 12758, D = 6332), with the share of the truly-lost who died set
at 25/33/45%:

| unaccounted share | count (of 12758) | died share | missed deaths | implied r_A |
|---|---|---|---|---|
| 1.8% | 230 | 25% | 57 | 6332/6389 = **0.991** [6389 × 0.99108 = 6332.0 ✓] |
| 3.2% | 408 | 33% | 135 | 6332/6467 = **0.979** [6467 × 0.97912 = 6332.0 ✓] |
| 7.8% | 995 | 45% | 448 | 6332/6780 = **0.934** [6780 × 0.93392 = 6332.0 ✓] |

[12758 × 0.018 = 229.6 → 230; 230 × 0.25 = 57.5 → 57. 12758 × 0.032 = 408.3 → 408; 408 × 0.33 = 134.6 → 135.
12758 × 0.078 = 995.1 → 995; 995 × 0.45 = 447.75 → 448.]

*Cross-check that the register does not force a loss (the formal pending-vs-lost guard).* At
`CFR_obs` = 0.513, expected eventual deaths among the 12758 confirmed by 12-05 = 12758 × 0.513 = **6545**
[12758 × 0.5 = 6379; × 0.013 = 165.854; sum = 6544.854 ✓] (recorded 6332 = 96.75%
[6545 × 0.96746 = 6332.0 ✓]), and expected eventual recoveries = 12758 − 6545 = **6213** (recorded 3596 =
57.88% [6213 × 0.5788 = 3596.1 ✓]); pending = (6545 − 6332) + (6213 − 3596) = 213 + 2617 = **2830** =
exactly the observed no-outcome stock ✓. **Deaths booked this week (250) against the lagged-cohort
expectation 432 × 0.513 ≈ 222 is an excess of ~28 — a fourth consecutive week of catch-up — drawn well
inside the 213-death pending allowance, which itself fell 237 → 213 as a direct consequence.** This is the
guard the task requires against reading *delay* as underreporting, and it passes exactly at the anchor for
the twentieth consecutive run.

> **r_A ("within-register death recording") bracket 0.934–0.991, adopted centre 0.968** (prior 0.966,
> bracket 0.932–0.990; span 0.058 → **0.057**). Standing placement rule: ~0.011 below the working point
> (0.979 − 0.011 = 0.968) and ~0.006 above the bracket midpoint ((0.934 + 0.991)/2 = 0.9625;
> 0.9625 + 0.006 = 0.9685) → average (0.968 + 0.9685)/2 = 0.96825 → **0.968**. The prior's pre-registered
> test (d) specified **~0.969** if the share fell below 22.8% with outcome booking positive on **both**
> normalisations **and** the death leg positive. All three clauses hold (22.182%; +30.6% on both
> normalisations; death leg +22.2%), so the test fires; the placement rule lands at 0.968 rather than
> literally 0.969 because the bracket's **low** end improved only 0.932 → 0.934 (the 28-day reading and the
> died-share assumption both moved only slightly). I take the rule's output, 0.968, and name the 0.001
> shortfall rather than forcing the pre-registered round number.

### 3.5 Signal E — the suspected-death channel (deaths only), now dark for **147 days**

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
this week, both adverse:
- The channel is 6 days darker still (**147 days**) — un-narrowable. *Adverse.*
- The extrapolation stretch from the frozen July calibration **jumped** to 41.667/24.0 = **1.736×**
  (1.421× last week). Track: 1.600, 1.797, 1.396, 1.172, 1.243, 1.333, 1.385, 1.660, 1.560, 1.310, 1.458,
  1.438, 1.421, **1.736**. This is the widest stretch since the second week of the run. On the smoother
  3-point death flow (39.048/day) the stretch is 1.627× — still the widest of the recent record. *Adverse.*

> **r_B held at 0.807** (prior 0.807, held for a sixth week). Named judgement: a channel that published
> nothing new should not move the level in either direction; staleness and extrapolation stretch are
> arguments about **uncertainty**, not level. The bracket is **not narrowed** this week — the stretch
> deterioration is the explicit reason the deaths interval is not narrowed below the pre-registered figure
> (§4.1). r_B remains the **widest single input** to the deaths interval (0.690–0.941, span **0.251**) and
> the single largest reason the deaths low tail is long.

### 3.6 Signal F — capacity / isolation: the new low level held for a second week

`national_suspected_cases_in_isolation`, at and around the anchor (all mirror-sourced; every T−7 needed
exists this week):

| date | isolation stock | cases in prior 7 d | suspects isolated per weekly confirmed case | check |
|---|---|---|---|---|
| 11-29 (prior anchor) | 1194 | 480 | 2.4875 | 480 × 2.4875 = 1194.0 ✓ |
| 11-30 | 1197 | 471 | 2.5414 | 471 × 2.5414 = 1197.0 ✓ |
| 12-01 | 1244 | 463 | 2.6868 | 463 × 2.6868 = 1244.0 ✓ |
| 12-02 | 1194 | 461 | 2.5900 | 461 × 2.5900 = 1194.0 ✓ |
| 12-03 | 1117 | 441 | **2.5329** | 441 × 2.5329 = 1117.0 ✓ |
| 12-04 | 1074 | 414 | **2.5942** | 414 × 2.5942 = 1074.0 ✓ |
| **12-05 (anchor)** | **1019** | **440** | **2.3159** | 440 × 2.3159 = 1019.0 ✓ |

Three-point mean at the anchor (12-03, 12-04, 12-05) = (2.5329 + 2.5942 + 2.3159)/3 = 7.4430/3 =
**2.4810**, against last week's **2.4347** → **+1.9%** — flat, and well below the 3.0 threshold. Absolute
stock, three-point = (1117 + 1074 + 1019)/3 = 3210/3 = **1070.00**, against 1192.00 → **−10.2%**
[1192.00 × 0.89765 = 1070.0 ✓] — a further fall, and well below the 1400 threshold.

**Throughput signal (confirmations per unit of isolation stock), 7-day cases ÷ same-day stock:** 12-03,
441/1117 = **0.394807**; 12-04, 414/1074 = **0.385475**; 12-05, 440/1019 = **0.431796**
[1117 × 0.394807 = 441.0 ✓; 1074 × 0.385475 = 414.0 ✓; 1019 × 0.431796 = 440.0 ✓]. Three-point mean
(0.394807 + 0.385475 + 0.431796)/3 = 1.212078/3 = **0.404026**, against 0.410953 last week → **−1.7%** —
flat, and still above the 0.36 threshold and above the pre-escalation 0.3266.

**Level down further, volatility slightly up but contained.** Weekly mean stock 11-29…12-05 =
(1194+1197+1244+1194+1117+1074+1019)/7 = 8039/7 = **1148.43**, against 1180.00 → **−2.7%**
[1180.00 × 0.97325 = 1148.4 ✓]. Within-week **max/min = 1244/1019 = 1.221×**, against 1.143× last week and
2.58× four weeks ago — still the second-calmest week of the recent record.

**Reading.** Every dimension the prior used to establish, and then to retire, the bottleneck reading is now
settled at the low level for a **second** consecutive week: stock 1070 three-point (pre-escalation 1425),
per-case ratio 2.48 (pre-escalation 3.17), conversion 0.404 (pre-escalation 0.327). The prior's test (b)
specified exactly this branch ("If the 3-point per-case ratio stays below ~3.0 **and** the 3-point stock
below ~1400 for a second consecutive week, treat the escalation as a closed transient: return the remaining
0.003 of the notch, item 6 to −0.004, and shorten the cases low tail to ~0.198"); both clauses hold by a
wide margin. Response: **return the remaining 0.003 of the ratio notch** (§4.2), **item 6 to −0.004**
(§4.1), and **shorten the cases low tail to 0.198** (§4.2). The full 0.005 taken over the two escalation
weeks has now been returned across two weeks (0.002 + 0.003), exactly as pre-registered.

**The investigation-queue channel is dark for 123 days** (13393 at 08-04). Computing it against the anchor
gives 13393/12758 = 1.050, an **artefact** of a frozen numerator over a growing denominator, not evidence.
Last measured queue growth: 12010 (07-25) → 14673 (08-05) = +2663/11 d = **+242.1/day**; extrapolated 123
days from 08-04 gives 13393 + 123 × 242.1 = 13393 + 29778 = **43171** [242.1 × 123 = 29778.3 ✓] (used only
for the feasibility check in §4.4, flagged as extrapolation, not observation).

### 3.7 Signal G — reporting-system state, net

Positives: the mirror advanced **11-29 → 12-05** and **supplies the anchor for a fourth consecutive week**;
**11-29's 12366/6082 is carried unchanged with no conflict**, the eighth consecutive confirmation of a
published anchor; **no new parser–mirror conflict** (`github_parser_conflicts` held at 11 entries); the
series extended **six** dated rows with **complete date coverage** for a second week; no published value was
withdrawn or revised; the no-outcome share fell for a fourth week and the stock fell absolutely; outcome
booking rose 30.6% with both legs positive; and the isolation level held low for a second week.

Negatives: the anchor is **3 days** old (was 2) on **six** new rows (was nine); **11-02 was not backfilled**
and remains a wholly absent date; **10-07 and 10-08 remain blank** on cases and deaths (59/58 days);
**10-15, 10-20, 10-22 and 10-23 remain permanently parser-only** (four, unchanged); **no
republication/correction event for a ninth week** (61 days); `suspected deaths` **147 days** dark;
`suspected cases` / investigation queue **123 days** dark; the harmonisation clock is at **136 days**; the
r_B extrapolation stretch jumped to **1.736×**; the flow-vs-cohort bracket widened to **0.066** and flipped
sign; and `CFR_obs` rose for a fourth consecutive week, the largest move of the four.

Net: **the register side is the strongest it has been and the case-side queue is settled low; the
death-channel extrapolation and the CFR level are the two live adverse readings.** The provenance and
register gains are credited; the stale-channel stretch is debited more heavily than last week.

### 3.8 Signal H — what this repository cannot measure (widen only, never shift)

`Grep` across `data/` for `burial|community.?death|abscond|refus|turnaround|distrust|vaccin|insecur|
probable|case.?fatality|contact.?trac` (case-insensitive) returns **0 matches in 0 files**, re-run this week.
The task lists community-death share and unsafe burials, contact-follow-up gaps, suspected cases never
tested, and care-seeking/access barriers (distrust, mild presentation, abscondments, insecurity/access gaps)
among the signals to triangulate. For DRC **this repository contains no measurement of any of them**:

| task signal | in-repo measurement for DRC? | handled how |
|---|---|---|
| observed vs expected CFR | **yes** — §3.1, §3.2, §4.2 | drives both medians |
| deaths among recent cases not yet occurred/reported (delay guard) | **yes** — §3.4 cross-check; a fourth week of catch-up (+28 deaths) absorbed inside a 213-death pending allowance | prevents delay being read as underreporting |
| community-death share / unsafe burials | **no** | widen; deaths low tail |
| contact-follow-up gaps | **no for DRC** (Uganda's 821/831 = 98.8% is a *Uganda* figure and is not transferred) | widen |
| suspected cases never tested | **partial only** — queue 123 days stale; isolation stock live but is a queue, not an outcome, and has now held below its pre-escalation level for two weeks with conversion restored | §3.6 direction (median), §4.4 feasibility (caps the case low tail) |
| care-seeking / access barriers, abscondments, insecurity | **no** | widen; both low tails |
| count harmonisation | **yes** — §3.3, but direction/ordering only | sets r_d > r_c ordering |
| lab turnaround | **no** — still the single most-missed field; §3.6's throughput reading is the closest proxy and is indirect | widen |

Because the unmeasured channels all point the same way (more loss), the deaths distribution keeps a **longer
low tail than high tail**, and the cases distribution keeps a modest low-side tilt, now almost fully unwound
(§4.2).

---

## 4. Combining into ONE distribution per metric

### 4.1 Deaths

| # | channel / signal | in-repo basis | implied factor or push |
|---|---|---|---|
| **A** | deaths of confirmed cases never recorded | no-outcome-share test at the anchor, bracket 0–7.8% of cases, working centre 3.2%, × 25–45% dying (§3.4) | r_A ≈ 0.934–0.991, centre **0.968** (was 0.966) |
| **B** | deaths of people never confirmed as cases | suspected-death pool, stock and flow readings (§3.5); July-calibration stretch now **1.736×** | r_B ≈ 0.690–0.941, centre **0.807** (held) |
| 1 | anchor **3 days** old (was 2); series extended **6** dated rows (was 9) with complete coverage; **anchor row mirror-sourced for a fourth consecutive week** (§1.1, §2) | provenance strong, timeliness and volume both one notch worse | **+0.004** (was +0.005) |
| 2 | **mirror reached 12-05 and still carries 11-29's 12366/6082 unchanged, with no conflict**; eighth consecutive confirmation (§1.1) | the prior's pre-registered test (a), which specified **~+0.001** for exactly this outcome | **+0.001** (honouring the pre-registration) |
| 3 | the mirror carried the week cleanly but **filled no blank cell** (10-07/10-08 untouched) (§1.1) | delay-not-loss evidence renewed, not strengthened | **+0.001** (held) |
| 4 | **10-07/10-08 still blank** (59/58 days); **10-15, 10-20, 10-22, 10-23 still parser-only** (four, unchanged); **11-02 still absent and NOT backfilled**, but no second date went missing (§1.1) | the prior's test (e) fires on neither branch: the permanent-gap pattern neither cleared nor hardened | **−0.005** (held) |
| 5 | no-outcome share fell a fourth week to **22.182%** (−0.970 pp, −0.162 pp/day, fastest of the run); **stock fell absolutely** (−1.15%); outcome booking **+30.6%** on both normalisations with **both legs positive** against confirmations −2.6%; vanishing window flat (42.50 → 42.41), direct stock/rate ratio +0.66 d (§3.4) | momentum fully restored; the prior's test (d) fires on its favourable branch (level carried in r_A, momentum carried here) | **+0.003** (was +0.001 — restored to its pre-reversal value, not higher, to avoid double-counting r_A's +0.002) |
| 6 | isolation 3-point stock **1070.00** (−10.2%), per-case ratio **2.4810** (+1.9%, flat, <3.0), throughput **0.4040** (−1.7%, flat, >0.36), weekly mean stock **−2.7%**, max/min **1.221×** (§3.6) | the prior's test (b) second-week clause fires: the escalation is a closed transient | **−0.004** (was −0.005), the pre-registered return |
| 7 | L=6→L=8 spread **0.006045** vs the exact denominator-shift prediction **0.005970**, residual **+0.000075** (§3.2) | lag model fits; no lag-length signal from the scan geometry | **0.000** (held) |
| 8 | suspected-death indicator dark **147 days** (was 141); stretch **1.421× → 1.736×**, widest of the recent run (§3.5) | weaker death channel, un-narrowable; staleness adverse **and** stretch now adverse (last week the stretch was mildly favourable) | **−0.004** (was −0.003) |
| 9 | harmonisation sweeps: **136 days** since 07-22 (was 130); linear model implies an impossible 161% held death stock; no death-heavy dump in the window (§3.3) | direction and metric ordering only | **−0.004** (held) |
| 10 | **no new correction event for a ninth week** (`outdated_INSP_reports.csv` unchanged, newest **61 days** old) (§1.1) | too stale to earn credit; the prior's test (f) did not fire | **0.000** (held) |
| 11 | flow-vs-cohort bracket widened to **0.0663** and flipped sign; the two-week de-lagged reading is **0.040 above** the cohort level (third consecutive week ≥0.035); deaths booked 250 vs lagged expectation ~222 (§3.1, §3.4) | catch-up on delay confirmed for a fourth week, not loss; the prior's test (i) condition is met and is answered in §4.2, not here | **0.000** to the median (avoiding double-count with item 5 and with the undamped `CFR_obs` pass-through); `CFR_obs` range **held** at ±6.6% |
| 12 | **no new parser–mirror conflict**; the anchor is not parser-dependent (§1.1) | the parse-corruption risk remains lapsed for this anchor | **0.000** (held) |
| — | community-death share, unsafe burials, insecurity, lab turnaround, DRC contact follow-up, care-seeking barriers, suspected-never-tested (§3.8) | **not in repo** | widen only |

**The oscillation-damping rule (carried over).** I credit at **half weight** any directional item whose sign
flipped relative to the previous run *and* which rests on a single weekly diagnostic that has demonstrably
oscillated. **No item flipped sign this week:** item 5 remains positive (+,+,+,−,+,+,+,+) and item 6 negative
throughout — item 6 merely became *less* negative, on the pre-registered schedule. Item 8 deepened on a
genuine, directly observed deterioration (the stretch ratio), not on a sign flip. Items 1, 2, 4, 10, 12 rest
on directly observed provenance facts or pre-registered tests scored explicitly.

**Arithmetic.** Naive independent product of the two measurable channels:
0.968 × 0.807 = **0.781176** [0.968 × 0.8 = 0.774400; 0.968 × 0.007 = 0.006776; sum = 0.781176 ✓].
That double-counts, because part of the suspected-death pool consists of already-confirmed cases' deaths
(channel A material). The standing overlap credit is **+0.041 at a channel-A loss centre of 4.0%**, scaled
proportionally to this week's loss centre 1 − 0.968 = **3.2%**: 0.041 × (3.2/4.0) = 0.041 × 0.80 =
**0.0328 → +0.033**.
0.781176 + 0.033 = **0.814176**.
Net the directional items:
+0.004 + 0.001 + 0.001 − 0.005 + 0.003 − 0.004 + 0.000 − 0.004 − 0.004 + 0.000 + 0.000 + 0.000 = **−0.008**
[running: 0.004; +0.001 = 0.005; +0.001 = 0.006; −0.005 = 0.001; +0.003 = 0.004; −0.004 = 0.000;
+0.000 = 0.000; −0.004 = −0.004; −0.004 = −0.008; then three zeros → **−0.008** ✓].
0.814176 − 0.008 = **0.806176** → **0.806** at 3 dp.

**Rounding judgement (named).** The computed value 0.806176 rounds naturally to **0.806**. Adopted
**r_d = 0.806**, unchanged from the prior for a third consecutive week.

*Reconciliation with last week:* r_A rose 0.966 → 0.968 (product +0.001614: 0.002 × 0.807 = 0.001614), the
overlap credit fell 0.035 → 0.033 (−0.002, the mechanical consequence of a smaller channel-A loss centre),
and the directional net improved −0.009 → −0.008 (+0.001). Net +0.001614 − 0.002 + 0.001 = **+0.000614**;
0.805562 + 0.000614 = 0.806176 ✓. **Again a genuine near-cancellation of substantive moves, not inertia.**

> **DRC deaths: reporting rate r_d median 0.806; 90% [0.653, 0.913].** Factor median **1.24**, 90%
> [1.10, 1.53]. (Prior 0.806 / 1.24, 90% [0.651, 0.915].) The median is **unchanged**. **The interval
> narrows by 0.004 to 0.260:** 90% width 0.264 → **0.260**, low tail 0.155 → **0.153**, high tail 0.109 →
> **0.107** (tails held at the standing 0.587/0.413 split: 0.260 × 0.587 = 0.15262 → 0.153;
> 0.260 × 0.413 = 0.10738 → 0.107; 0.153 + 0.107 = 0.260 ✓). The prior pre-registered **0.260** on test (a),
> which fired in full (eighth confirmed anchor, fourth mirror-sourced anchor, no new conflict, six complete
> dated rows), and this week — unlike last week — the register side independently earned it: test (d) fired
> on its favourable branch and the **r_A bracket itself narrowed** (span 0.058 → 0.057). **I take the full
> pre-registered step to 0.260 and no further**, and name the reason not to go below it: the **r_B bracket
> did not narrow** and its extrapolation stretch jumped to 1.736×, the widest of the recent run, while the
> flow family diverged to a 0.066 bracket. The low tail stays longer than the high tail for the unmeasurable
> channels of §3.8. The high tail is checked against the joint-accounting floor in §4.4, where it remains
> **non-binding** (binding point ≈ 0.935 against hi90 = 0.913, 0.022 inside).

### 4.2 Cases, via the CFR-gap identity

Every confirmed death is also a confirmed case, so with D_rep = r_d·D_true and C_rep = r_c·C_true,

> CFR_obs = D_rep/C_rep = p_true · (r_d / r_c)  ⇒  **r_c = r_d · p_true / CFR_obs**

with `CFR_obs` = **0.513** (§3.2) and `p_true` = the true CFR among *all* true DRC infections. Two in-repo
anchors bracket `p_true`:
- **Lower anchor (in-repo, small-n, labelled uncertain):** the fully-resolved Uganda cohort, 2/20 = **0.100**
  (`data/processed/uganda/numerical_data_uganda_numerical_values.csv`; 20 confirmed, 2 deaths, 18
  recoveries, all outcomes resolved, 3525 persons tested, as-of 2026-07-28). Same virus, same outbreak,
  near-complete ascertainment — but n = 20 and 15/20 imported/screen-detected. Used **only as a floor**.
- **Upper anchor (in-repo):** DRC's own confirmed-case CFR **0.513**, which is what `p_true` would equal if
  cases and deaths were ascertained equally well (r_c = r_d).

The operative judgement is the **ratio** p_true/CFR_obs = r_c/r_d — how much better cases are ascertained
relative to deaths. Prior runs: 0.727, 0.727, 0.726, 0.728, 0.725, 0.725, 0.726, 0.724, 0.720, 0.721.

| direction | evidence this week | strength |
|---|---|---|
| **down** (cases worse relative to deaths) | the cohort L-scan rose **+0.00216** for a **fourth** consecutive week, lifting `CFR_obs` 0.511 → **0.513** and crossing the pre-registered 0.513 threshold: a higher confirmed-case CFR with `p_true` broadly unmoved means relatively more missed mild cases (§3.2) | **strong**: four consecutive rises, the largest of the four, and the pre-registered trigger to stop damping |
| **up** (cases better) | the isolation queue has now held **below both thresholds for a second consecutive week** (3-point ratio **2.4810**, stock **1070**, conversion **0.4040**): the one mechanism in the repo that hits *cases* specifically is a closed transient (§3.6) | **strong**: pre-registered second-week confirmation, and the fourth dimension (weekly mean stock −2.7%) agrees |
| **up** | provenance strong (fourth mirror-sourced anchor, eighth confirmation, no new conflict, six complete dated rows) | **weak**: pipeline facts, not case-ascertainment findings; already credited to r_d |
| **neutral / discounted** | de-lagged flow 0.5670, contemporaneous 3-point 0.6333, 7-day incremental 0.6273, 14-day 0.5571, crude 0.4963 | **weak**: the flow family diverged to a 0.066 span and flipped sign; used for the *range*, not the level |

> **Judgement: ratio 0.721 → 0.721 — the undamped `CFR_obs` pass-through contributes −0.003, and the
> Signal F second-week confirmation returns the pre-registered +0.003. They cancel exactly at 3 dp.**
> *Step 1, test (c) fires: full pass-through, no half-damping.* The prior pre-registered: "If `CFR_obs`
> rises a **fourth** consecutive week to ~0.513 or above at L=7, stop damping it with the half-pass-through
> rule and pass the whole move into the ratio (more missed mild cases)." L=7 = **0.513708** — a fourth
> consecutive rise, at/above 0.513. So the rule fires. Full pass-through means holding `p_true` fixed at
> last week's **0.368431** and letting the ratio absorb the whole `CFR_obs` move:
> ratio = 0.368431/0.513 = **0.718189** [0.513 × 0.718 = 0.368334; 0.000097/0.513 = 0.000189 →
> 0.718189 ✓], i.e. **−0.002811** from 0.721.
> *(For transparency: the eight-times-applied half-pass-through rule would instead have given the midpoint
> (0.718189 + 0.721)/2 = 0.719595 → 0.720, i.e. −0.001. Honouring the pre-registration costs r_c about
> 0.002 relative to continuing to damp.)*
> *Step 2, the Signal F second-week return.* Test (b) specified: "If the 3-point per-case ratio stays below
> ~3.0 **and** the 3-point stock below ~1400 for a second consecutive week, treat the escalation as a closed
> transient: return the remaining **0.003** of the notch (ratio to ~0.724) and item 6 to −0.004." Both
> clauses hold by a wide margin (2.4810; stock 1070 three-point, 1148 weekly mean), for a second consecutive
> week. The remaining notch is therefore returned in full: 0.718189 + 0.003 = **0.721189 → 0.721** at 3 dp.
> *Named judgement on the arithmetic order.* The pre-registration wrote the target as "~0.724", which
> assumed no further `CFR_obs` move. There was one, and under the now-undamped rule it costs 0.0028. I apply
> the **+0.003 return to the post-pass-through value (0.718189 + 0.003 = 0.721189)** rather than setting
> 0.724 literally, because the two adjustments answer different questions (the CFR level vs the isolation
> queue) and both are independently earned. The 0.005 notch taken over the two escalation weeks has now been
> returned in full (0.002 + 0.003), as pre-registered.
> *Test (i) — condition met, consequence declined, reason named.* The prior also pre-registered: "If the
> de-lagged flow CFR stays ≥0.035 above the L=7 cohort level for a **third** consecutive week while deaths
> booked exceed the lagged-cohort expectation, treat the effective lag as longer than 7 days: re-base
> `CFR_obs` on the L=8 family rather than L=7." Both conditions are met (two-week de-lagged 0.5541 vs L=7
> 0.5137 = +0.0404; deaths booked 250 vs ~222 expected). **I do not re-base.** Three reasons, named:
> (i) the prior's parenthetical for this test ("which would lower `CFR_obs` and raise r_c") was **wrong in
> sign** — L=8 (0.516853) is *above* L=7, so re-basing would *raise* `CFR_obs` to ~0.516 and *lower* r_c, so
> the test as written cannot be executed as intended; (ii) the same evidence — elevated death booking — is
> **already** being passed into `CFR_obs` undamped via test (c), and re-basing would double-count it; and
> (iii) §3.4 identifies the mechanism as **backlog drawdown** (the no-outcome stock fell in absolute terms,
> the pending death allowance fell 237 → 213), i.e. a transient booking phenomenon rather than a longer
> structural lag — and the L-scan's own geometry shows **no** lag-length signal (residual +0.000075, §3.2).
> A corrected, directionally-coherent version of this test is re-registered in §8.14(i).

p_true = CFR_obs × ratio = 0.513 × 0.721 = **0.369873**
[0.5 × 0.721 = 0.360500; 0.013 × 0.721 = 0.009373; sum = 0.369873 ✓]. (Prior 0.368431 → **+0.001442**, a
0.39% move, arising entirely from the Signal F return.)

r_c = r_d × ratio = 0.806 × 0.721 = **0.581126**
[0.8 × 0.721 = 0.576800; 0.006 × 0.721 = 0.004326; sum = 0.581126 ✓].
Equivalently via the identity: r_c = 0.806 × 0.369873 / 0.513 = 0.2981176/0.513 = **0.581126**
[0.8 × 0.369873 = 0.2958984; 0.006 × 0.369873 = 0.0022192; sum = 0.2981176;
0.513 × 0.581126 = 0.298118 ✓]. Exact agreement. Adopted **r_c = 0.581** (prior 0.581): r_d unchanged and
the ratio unchanged at 3 dp, so r_c is unchanged.

Sensitivity to `p_true`, holding r_d = 0.806 and CFR_obs = 0.513:

| p_true | r_c = 0.806·p_true/0.513 | factor |
|---|---|---|
| 0.30 | 0.241800/0.513 = **0.471** | 2.12 |
| 0.35 | 0.282100/0.513 = **0.550** | 1.82 |
| **0.369873** | **0.581** | **1.72** |
| 0.45 | 0.362700/0.513 = **0.707** | 1.41 |
| 0.513 | **0.806** | 1.24 |

[0.513 × 0.471345 = 0.241800 ✓; 0.513 × 0.549903 = 0.282100 ✓; 0.513 × 0.707018 = 0.362700 ✓]

Sensitivity to `CFR_obs`, holding r_d = 0.806 and p_true = 0.369873 (numerator 0.2981176):
CFR_obs = 0.479 → r_c = 0.2981176/0.479 = **0.622** (factor 1.61); CFR_obs = 0.547 → r_c = **0.545**
(factor 1.83). [0.479 × 0.622376 = 0.298118 ✓; 0.547 × 0.545005 = 0.298118 ✓] Span **0.077**, essentially
unchanged (0.078 last week) because the `CFR_obs` range is still ±6.6%.

Adopted median **r_c = 0.581** — a care/access multiplier of 0.369873/0.100 = **3.70×** over the Uganda
benchmark CFR (3.68× last week), and 0.369873/0.513 = **0.721** of DRC's own confirmed-case CFR. Both sit
strictly inside the bracket set by the two in-repo anchors.

> **DRC cases: reporting rate r_c median 0.581; 90% [0.383, 0.769].** Factor median **1.72**, 90%
> [1.30, 2.61]. (Prior 0.581 / 1.72, 90% [0.380, 0.769].) **90% width 0.389 → 0.386, tails 0.198 low /
> 0.188 high** (was 0.201/0.188). Reasoning, named: the low tail was lengthened 0.198 → 0.206 (+0.008)
> during the Signal F escalation; two-thirds of that was returned last week on the first benign reading
> (0.206 → 0.201), and the pre-registered second-week confirmation now returns the **remaining third**
> (0.201 → **0.198**, exactly the pre-registered figure and exactly the pre-escalation value), giving
> lo90 = 0.383. A second, independent reason points the same way: the §4.4 feasibility check at lo90 now
> rests on a live isolation stock of ~1070–1148 rather than ~1950, so the "materially larger unconfirmed
> pool" argument that supported a longer low tail has lapsed entirely. The high tail is held at **0.188**:
> nothing this week bears specifically on the upper (near-complete-ascertainment) end, the `CFR_obs` range
> was not narrowed, and the flow family diverged further — all reasons not to narrow the top. The dominant
> uncertainty — `p_true` between two bracketing in-repo anchors — remains roughly symmetric in r_c space,
> which is why the asymmetry is now small (0.198 vs 0.188).

### 4.3 Why cases and deaths differ, justified from the evidence

The missing cases are overwhelmingly **mild-to-moderate infections that never seek care, never generate an
alert, and survive** — invisible by construction, and entirely outside any channel this repository measures.
A death produces a body and a burial, and in this response is actively hunted: the **direct in-repo proof**
is the 07-22 sweep, which recovered material **1.66× deeper in deaths than in cases** proportionally (18.97%
vs 11.40% of pre-event cumulative) with an internal batch CFR of **0.678** against a running 0.4945
(**1.37×** more death-heavy): a retrospective sweep of fatal/community material. The system retrospectively
recovers missed deaths and publication gaps — it has recovered a blank **death** cell (10-30 = 5058),
absorbed an eight-day backlog, has now confirmed eight consecutive published anchors, and this week cleared
a death backlog of ~28 against the lagged cohort — and it does **not** retrospectively recover missed mild
cases. Hence r_d > r_c by a wide margin throughout. This week's largest booking days (12-05, +90 cases/+43
deaths, batch lethality **0.478**; 12-03, +67 cases/+49 deaths) are not fatal-material sweeps — the elevated
death booking is spread evenly across all six days — which leaves the 07-22 ordering as the only sweep
evidence in the repo.

**This week the live case-side mechanism closed rather than re-opened.** The isolation/throughput signature
(§3.6) has now held below its pre-escalation level on stock and per-case ratio for two consecutive weeks,
with conversion restored above its pre-escalation value, so the full case-specific penalty taken during the
escalation is returned. What has **not** changed is the structural asymmetry: ~1070–1148 suspects held
against ~440 weekly confirmations is still a reservoir of potentially unconfirmed infection with **no
death-side counterpart** — there is no queue of bodies awaiting classification in this repository, and the
one death-side queue there ever was (suspected deaths) has been dark for 147 days and is handled separately
as r_B.

This week: **r_d − r_c = 0.806 − 0.581 = 0.225** (prior 0.225), and r_d/r_c = 0.806/0.581 = **1.387263** ≈
CFR_obs/p_true = 0.513/0.369873 = **1.386961** [0.369873 × 1.386961 = 0.513000 ✓; the 0.02% discrepancy is
the 3-dp rounding of r_c, which is exactly 0.581126 → 0.806/0.581126 = 1.386963 ✓]. The gap is unchanged,
the net of a fourth `CFR_obs` rise (which widens it) and the completed isolation return (which narrows it).

Second, independent reason the two differ in *interval shape*: the deaths distribution has two separately
estimable channels (r_A, r_B) whose pessimistic combination is bounded below by in-repo arithmetic and whose
optimistic combination is bounded above by the p_m floor (§4.4), so it is left-skewed (tails 0.153/0.107);
the cases distribution rests on a single unmeasurable parameter (`p_true`) that is nearly symmetric between
its two in-repo anchors, so it is near-symmetric (tails 0.198/0.188) and much wider.

### 4.4 Joint-accounting check — does the pair hang together mechanistically?

Write true deaths = confirmed deaths + (unrecorded deaths of confirmed cases, U) + (deaths among
never-confirmed cases, p_m × M_c), where M_c = C_rep(1/r_c − 1). At the anchor C_rep = 12758, D_rep = 6332.

- **At the medians:** C_true = 12758/0.581 = **21959** [21959 × 0.581 = 10979.5 + 1756.72 + 21.96 =
  12758.18 ✓]; M_c = 21959 − 12758 = **9201**. D_true = 6332/0.806 = **7856** [7856 × 0.806 = 6284.8 +
  47.14 = 6331.94 ✓], missed deaths = 1524. With r_A = 0.968, U = 6332(1/0.968 − 1) = 6332 × 0.0330579 =
  **209** [6332/0.968 = 6541.3; 6541 − 6332 = 209 ✓], leaving 1524 − 209 = 1315 deaths among 9201 missed
  cases → **p_m = 1315/9201 = 0.1429** [9201 × 0.1429 = 1314.8 ✓]. A ~14.3% fatality among a never-detected
  stratum (mostly mild survivors plus a minority of unswabbed community deaths) is coherent and sits above
  the Uganda treated-cohort 0.100. Prior runs: 0.137, 0.130, 0.128, 0.128, 0.1235, 0.1345, 0.1274, 0.1362,
  0.1386, 0.1405, 0.1394, 0.1394, 0.1402 — **0.1429 is in family but at its top edge.** The prior's test (h)
  ("if p_m exceeds ~0.145, lower the ratio by 0.002") does **not** fire (0.1429 < 0.145), but it is now
  within 0.0021 of firing, and is re-registered in §8.14(h).
- **At the pessimistic tail** (r_c 0.383, r_d 0.653, r_A 0.934): C_true = 12758/0.383 = **33311**
  [0.383 × 33311 = 12639 + 119.1 = 12758.1 ✓], M_c = **20553**; D_true = 6332/0.653 = **9697**
  [0.653 × 9697 = 5877 + 455.1 = 6332.1 ✓], missed deaths 3365; U = 6332 × (0.066/0.934) =
  6332 × 0.0706638 = **447** [6332 × 0.07 = 443.24; 6332 × 0.0006638 = 4.20; sum 447.44 ✓], leaving
  2918/20553 → p_m = **0.1420** [20553 × 0.1420 = 2918.5 ✓].
  *Named note:* as in prior runs, this sits slightly **below** the median p_m (0.1429), which is coherent:
  a scenario in which case ascertainment is much worse implies a larger, milder missed stratum, hence a
  lower fatality within it.
- **At the optimistic tail** (r_c 0.769, r_d 0.913, r_A 0.991): C_true = 12758/0.769 = **16590**
  [0.769 × 16590 = 12757.7 ✓], M_c = **3832**; D_true = 6332/0.913 = **6935** [0.913 × 6935 = 6331.6 ✓],
  missed deaths 603; U = 6332 × (0.009/0.991) = 6332 × 0.0090817 = **57**, leaving 546/3832 → p_m =
  **0.1425** [3832 × 0.1425 = 546.06 ✓]. Comfortably above the in-repo floor 0.100.
  *Where would the floor bind?* Set p_m = 0.100 → deaths among missed cases = 0.100 × 3832 = **383**;
  plus U = 57 → missed deaths 440 → D_true = 6332 + 440 = 6772 → r_d = 6332/6772 = **0.9351**
  [6772 × 0.9351 = 6332.1 ✓]. The binding point is r_d hi90 ≈ **0.935**, and this week's **0.913 sits 0.022
  inside it** (0.019 last week). The floor is **not** binding this run.
- **Consistency of `p_true` with the corrected totals:** D_true/C_true = 7856/21959 = **0.357759**
  [21959 × 0.3577 = 7854.7; 1.3/21959 = 0.0000592 → 0.357759 ✓]; multiplied by the censoring ratio
  CFR_obs/crude = 0.513/0.496316 = **1.033616** [0.496316 × 1.033616 = 0.496316 + 0.016684 = 0.513000 ✓]
  gives 0.357759 × 1.033616 = 0.357759 + 0.012025 = **0.369784** ≈ the adopted p_true **0.369873** (to
  0.00009) ✓. The corrected totals and the CFR-gap identity are mutually consistent.
- **Feasibility against the pending pool (the main brake on the low tail):** 9201 missed cases against the
  last *published* queue of 13393 (08-04) = **68.7%** [13393 × 0.687 = 9201.0 ✓]; against the extrapolated
  queue at the anchor (43171, §3.6) = **21.3%** [43171 × 0.2131 = 9199.7 ✓], in family with 21.3/21.4/21.5%
  in prior runs. At the 5th percentile (r_c 0.383): 20553/43171 = **47.6%** [43171 × 0.476 = 20549 ✓]; at
  the 95th (r_c 0.769): 3832/43171 = **8.9%**. Roughly a fifth of a pool under active investigation being
  genuine unconfirmed Ebola is plausible; **just under half is a real stretch — which is why lo90 sits at
  0.383 and not lower.** The largest group of missed cases (mild infections that never generate an alert)
  never enters the pool at all, which is what makes the median feasible.

### 4.5 Quantile construction — how the 19 CSV columns were produced

One distribution per metric for the **reporting rate**; the other two quantities are exact monotone
transforms (`underreporting_rate` = 1 − r with the bounds swapped; `underreporting_factor` = 1/r with the
bounds swapped).

Each reporting-rate distribution is a two-piece normal on the median, with each side's scale fixed by its
90% bound: σ = (tail width)/1.6449. Standard-normal z-values used: 1.6449 (5/95), 1.2816 (10/90), 1.0364
(15/85), 0.8416 (20/80), 0.6745 (25/75), 0.5244 (30/70), 0.3853 (35/65), 0.2533 (40/60), 0.1257 (45/55).

**Deaths:** m = 0.806; lower tail 0.153 → σ_L = 0.153/1.6449 = **0.0930146**
[1.6449 × 0.0930146 = 0.0930146 + 0.6449 × 0.0930146 (= 0.0599848) = 0.1529994 ≈ 0.153 ✓]; upper tail 0.107
→ σ_U = 0.107/1.6449 = **0.0650496** [1.6449 × 0.0650496 = 0.0650496 + 0.6449 × 0.0650496 (= 0.0419505) =
0.1070001 ≈ 0.107 ✓].

Lower offsets (subtracted from 0.806), each worked by hand:
- 1.2816 σ_L = 0.0930146 + 0.0260441 + 0.0001488 = **0.1192075** → 0.806 − 0.119208 = 0.686792 → **0.687**
- 1.0364 σ_L = 0.0930146 + 0.0033857 = **0.0964003** → 0.709600 → **0.710**
- 0.8416 σ_L = 0.0744117 + 0.0037206 + 0.0001488 = **0.0782811** → 0.727719 → **0.728**
- 0.6745 σ_L = 0.0558088 + 0.0065110 + 0.0003721 + 0.0000465 = **0.0627384** → 0.743262 → **0.743**
- 0.5244 σ_L = 0.0465073 + 0.0018603 + 0.0003721 + 0.0000372 = **0.0487769** → 0.757223 → **0.757**
- 0.3853 σ_L = 0.0279044 + 0.0074412 + 0.0004651 + 0.0000279 = **0.0358386** → 0.770161 → **0.770**
- 0.2533 σ_L = 0.0232537 + 0.0002790 + 0.0000279 = **0.0235606** → 0.782439 → **0.782**
- 0.1257 σ_L = 0.0111618 + 0.0004651 + 0.0000651 = **0.0116920** → 0.794308 → **0.794**
- 1.6449 σ_L = 0.153 → **0.653**

Upper offsets (added to 0.806):
- 0.1257 σ_U = 0.0078060 + 0.0003252 + 0.0000455 = **0.0081767** → 0.814177 → **0.814**
- 0.2533 σ_U = 0.0162624 + 0.0001951 + 0.0000195 = **0.0164770** → 0.822477 → **0.822**
- 0.3853 σ_U = 0.0195149 + 0.0052040 + 0.0003252 + 0.0000195 = **0.0250636** → 0.831064 → **0.831**
- 0.5244 σ_U = 0.0325248 + 0.0013010 + 0.0002602 + 0.0000260 = **0.0341120** → 0.840112 → **0.840**
- 0.6745 σ_U = 0.0390298 + 0.0045535 + 0.0002602 + 0.0000325 = **0.0438760** → 0.849876 → **0.850**
- 0.8416 σ_U = 0.0520397 + 0.0026020 + 0.0001041 = **0.0547458** → 0.860746 → **0.861**
- 1.0364 σ_U = 0.0650496 + 0.0023678 = **0.0674174** → 0.873417 → **0.873**
- 1.2816 σ_U = 0.0650496 + 0.0182139 + 0.0001041 = **0.0833676** → 0.889368 → **0.889**
- 1.6449 σ_U = 0.107 → **0.913**

**Cases:** m = 0.581; lower tail 0.198 → σ_L = 0.198/1.6449 = **0.120372**
[1.6449 × 0.120372 = 0.120372 + 0.6449 × 0.120372 (= 0.0776279) = 0.1979999 ≈ 0.198 ✓]; upper tail 0.188 →
σ_U = 0.188/1.6449 = **0.114293** [1.6449 × 0.114293 = 0.114293 + 0.6449 × 0.114293 (= 0.0737076) =
0.1880006 ≈ 0.188 ✓].

Lower offsets (subtracted from 0.581):
- 1.2816 σ_L = 0.120372 + 0.0337042 + 0.0001926 = **0.1542688** → 0.581 − 0.154269 = 0.426731 → **0.427**
- 1.0364 σ_L = 0.120372 + 0.0043815 = **0.1247535** → 0.456246 → **0.456**
- 0.8416 σ_L = 0.0962976 + 0.0048149 + 0.0001926 = **0.1013051** → 0.479695 → **0.480**
- 0.6745 σ_L = 0.0722232 + 0.0084260 + 0.0004815 + 0.0000602 = **0.0811909** → 0.499809 → **0.500**
- 0.5244 σ_L = 0.0601860 + 0.0024074 + 0.0004815 + 0.0000481 = **0.0631230** → 0.517877 → **0.518**
- 0.3853 σ_L = 0.0361116 + 0.0096298 + 0.0006019 + 0.0000361 = **0.0463794** → 0.534621 → **0.535**
- 0.2533 σ_L = 0.0300930 + 0.0003611 + 0.0000361 = **0.0304902** → 0.550510 → **0.551**
- 0.1257 σ_L = 0.0144446 + 0.0006019 + 0.0000843 = **0.0151308** → 0.565869 → **0.566**
- 1.6449 σ_L = 0.198 → **0.383**

Upper offsets (added to 0.581) — the median and upper tail are unchanged from the prior, so these nine
offsets are identical to last week's and were re-verified:
- 0.1257 σ_U = 0.0137152 + 0.0005715 + 0.0000800 = **0.0143667** → 0.595367 → **0.595**
- 0.2533 σ_U = 0.0285733 + 0.0003429 + 0.0000343 = **0.0289505** → 0.609950 → **0.610**
- 0.3853 σ_U = 0.0342879 + 0.0091434 + 0.0005715 + 0.0000343 = **0.0440371** → 0.625037 → **0.625**
- 0.5244 σ_U = 0.0571465 + 0.0022859 + 0.0004572 + 0.0000457 = **0.0599353** → 0.640935 → **0.641**
- 0.6745 σ_U = 0.0685758 + 0.0080005 + 0.0004572 + 0.0000571 = **0.0770906** → 0.658091 → **0.658**
- 0.8416 σ_U = 0.0914344 + 0.0045717 + 0.0001829 = **0.0961890** → 0.677189 → **0.677**
- 1.0364 σ_U = 0.114293 + 0.0041603 = **0.1184533** → 0.699453 → **0.699**
- 1.2816 σ_U = 0.114293 + 0.0320020 + 0.0001829 = **0.1464779** → 0.727478 → **0.727**
- 1.6449 σ_U = 0.188 → **0.769**

Factor values, each computed by hand as 1/r — **deaths**: 1/0.913 = 1.09529 → 1.10; 1/0.889 = 1.12486 →
1.12; 1/0.873 = 1.14548 → 1.15; 1/0.861 = 1.16144 → 1.16; 1/0.850 = 1.17647 → 1.18; 1/0.840 = 1.19048 →
1.19; 1/0.831 = 1.20337 → 1.20; 1/0.822 = 1.21655 → 1.22; 1/0.814 = 1.22850 → 1.23; 1/0.806 = 1.24069 →
1.24; 1/0.794 = 1.25945 → 1.26; 1/0.782 = 1.27877 → 1.28; 1/0.770 = 1.29870 → 1.30; 1/0.757 = 1.32100 →
1.32; 1/0.743 = 1.34589 → 1.35; 1/0.728 = 1.37363 → 1.37; 1/0.710 = 1.40845 → 1.41; 1/0.687 = 1.45560 →
1.46; 1/0.653 = 1.53139 → 1.53.
**Cases**: 1/0.769 = 1.30039 → 1.30; 1/0.727 = 1.37551 → 1.38; 1/0.699 = 1.43062 → 1.43; 1/0.677 = 1.47710
→ 1.48; 1/0.658 = 1.51976 → 1.52; 1/0.641 = 1.56006 → 1.56; 1/0.625 = 1.60000 → 1.60; 1/0.610 = 1.63934 →
1.64; 1/0.595 = 1.68067 → 1.68; 1/0.581 = 1.72117 → 1.72; 1/0.566 = 1.76678 → 1.77; 1/0.551 = 1.81488 →
1.81; 1/0.535 = 1.86916 → 1.87; 1/0.518 = 1.93050 → 1.93; 1/0.500 = 2.00000 → 2.00; 1/0.480 = 2.08333 →
2.08; 1/0.456 = 2.19298 → 2.19; 1/0.427 = 2.34192 → 2.34; 1/0.383 = 2.61097 → 2.61.

[Spot checks of the reciprocals: 0.913 × 1.0953 = 1.00001 ✓; 0.873 × 1.1455 = 1.00002 ✓;
0.743 × 1.3459 = 1.00000 ✓; 0.687 × 1.4556 = 1.000 ✓; 0.653 × 1.5314 = 1.00000 ✓; 0.551 × 1.8149 = 1.00001 ✓;
0.535 × 1.86916 = 1.00000 ✓; 0.518 × 1.9305 = 1.00000 ✓; 0.456 × 2.19298 = 1.00000 ✓;
0.427 × 2.34192 = 1.00000 ✓; 0.383 × 2.61097 = 1.00000 ✓.]

---

## 5. Implied corrected DRC totals (context only; the CSV reports rates/factors)

- **Cases:** 12758 / 0.581 = **~21,959** (90%: 12758/0.769 = **16,590** to 12758/0.383 = **33,311**)
- **Deaths:** 6332 / 0.806 = **~7,856** (90%: 6332/0.913 = **6,935** to 6332/0.653 = **9,697**)
- Implied crude (still right-censored) true CFR = 7856/21959 = **0.3578**; de-censored × 1.033616 =
  **0.3698** ≈ `p_true` **0.3699** ✓ (§4.4).

These are context figures for the reasoning file only; **no count is written to the CSV**.

---

## 6. Distinctions the reader must keep straight

- This is the **permanent** undercount (never captured, *including* reports that arrive late), **not**
  backfill. The companion `*_future-underreporting` runs estimate the recoverable share; nothing from them
  enters these medians.
- **The §3.4 no-outcome stock (2830 cases, 22.18%) is overwhelmingly *pending*, not *lost*.** The §3.4
  cross-check shows the whole stock is exactly accounted for by expected-but-not-yet-booked outcomes
  (213 deaths + 2617 recoveries), so delay is not read as underreporting anywhere in this file. Equivalently,
  the elevated apparent CFR is interpreted only after allowing for deaths among recent cases that have not
  yet occurred or been booked.
- **Death booking ran *ahead* of the lagged case cohort for a fourth week** (250 booked vs ~222 expected;
  de-lagged flow 0.5670 and two-week 0.5541 against a cohort level 0.5137). This is catch-up on delay inside
  a 213-death pending allowance — the allowance itself fell 237 → 213 as a direct result — not evidence
  about permanent loss. The same drawdown is the named reason part of this week's `CFR_obs` rise is likely
  transient (§3.2).
- **The isolation reversal is not read as a four-week signal of anything.** It is used here only as evidence
  about *ascertainment*: a smaller pool of held-but-unconfirmed suspects per confirmed case, with restored
  conversion, holding for a second week. The pre-registered response (return the remaining 0.003 of the
  ratio notch, item 6 to −0.004, cases low tail to 0.198) is taken, and no more.
- **2026-11-02 still has no row at all.** This is a missing report date, not a missing value: the cumulative
  levels at 11-03 carry its accrual. It is debited for provenance but changes no level, and it removes no
  window from this week's diagnostics (all T−7 pairs needed exist).
- **The "4" and "2" on sitreps N°146/N°147 (10-07, 10-08), the "36" on N°166 (10-27), the 10-30 parsed
  deaths 5372, the 10-11 parsed 9065, the 08-02 parsed 14466, and the 11-06 parser values 10879/2935, are
  parse fragments or rendering differences, not data points.** They were dropped or overridden; 10-07/10-08
  remain permanently absent from the daily series on both primary metrics.
- **The 12-05 sitrep PDF filename contains `corrige_VF`.** No value in the series changed and
  `outdated_INSP_reports.csv` records no republication; the string is noted and relied on nowhere.
- Signal C (07-22 sweep) measures the **total current** gap, most of which is recoverable; it stays demoted
  to direction-and-ordering, because its linear extrapolation (161% of the death stock held at 136 days) is
  impossible.
- Nothing here is a forecast of counts, of the epidemic regime (the −11.8% case and +9.9% death 3-point
  moves in §3.1 are discussed **only** as evidence about *ascertainment* and about the bias direction of the
  CFR estimators), or of cross-border spillover.
- No operational biological, laboratory, clinical or protocol material was sought, retrieved, restated or
  reconstructed; only population-level surveillance aggregates were used.

---

## 7. What changed versus the 2026-12-01 prior, and why

**Scoring the prior's nine pre-registered tests** (its §8 item 14). This week's data resolves all nine.

| prior test | outcome this week | what I did about it |
|---|---|---|
| **(a)** "If the mirror advances past 11-29 and continues to carry **12366/6082** unchanged, take ~+0.001 on r_d and narrow the deaths 90% width to ~0.260; if it revises the 11-29 cases or deaths value, re-derive every level and widen the deaths width back to ~0.290." | **Fires favourably, in full.** Mirror `latest_date` 2026-11-29 → **2026-12-05**; the series still reads 12366/6082 at 11-29; no conflict entry for 11-30 … 12-05. Eighth consecutive confirmed anchor; fourth consecutive mirror-sourced anchor. | **+0.001 taken** (§4.1 item 2); **deaths 90% width 0.264 → 0.260**, the **full** pre-registered step this time (last week I took a half-step), because the register side independently earned it: test (d) fired favourably and the r_A bracket itself narrowed (0.058 → 0.057). Item 1 cut +0.005 → **+0.004** (anchor 2 d → **3 d**, nine dated rows → six). |
| **(b)** "If the 3-point per-case ratio stays below ~3.0 **and** the 3-point stock below ~1400 for a second consecutive week, treat the escalation as a closed transient: return the remaining **0.003** of the notch (ratio to ~0.724) and item 6 to −0.004, and shorten the cases low tail to ~0.198. If the ratio returns above ~4.0 **and** throughput falls below ~0.25, re-open the bottleneck reading. If between, hold both." | **Benign branch fires, both clauses, second consecutive week.** Ratio **2.4810** (< 3.0, +1.9% w/w); 3-point stock **1070.00** and weekly mean **1148.43** (both < 1400, −10.2%/−2.7%). Throughput **0.4040**, still above 0.36. | **Remaining 0.003 of the notch returned** → ratio **0.721** (applied to the post-pass-through 0.718189; see §4.2 for why not 0.724 literally); **item 6 −0.005 → −0.004**; **cases low tail shortened 0.201 → 0.198**, exactly the pre-registered figure, giving lo90 = **0.383**. The 0.005 escalation notch is now fully returned. |
| **(c)** "If `CFR_obs` rises a **fourth** consecutive week to ~0.513 or above at L=7, stop damping it with the half-pass-through rule and pass the whole move into the ratio; if L=7 falls back below ~0.509, pass the whole move the other way." | **Fires.** L=7 = **0.513708** — a fourth consecutive rise, at/above 0.513, and the largest of the four (+0.00216). | **Half-pass-through suspended.** `p_true` held at 0.368431 and the whole `CFR_obs` move 0.511 → 0.513 passed into the ratio: 0.368431/0.513 = **0.718189** (−0.0028, vs −0.001 under the old damping). Combined with test (b)'s +0.003 the ratio lands at **0.721**. `CFR_obs` range held at ±6.6% → **[0.479, 0.547]** (its narrowing clause fails: bracket 0.0663, de-lagged 0.5670). |
| **(d)** "If outcome booking is negative on **both** normalisations for a second consecutive week **and** the no-outcome share stalls above ~23.0%, lower r_A to ~0.964 and item 5 to 0.000. If the share falls below ~22.8% with booking positive on both normalisations and the death leg positive, r_A goes to ~0.969." | **Favourable branch fires, all three clauses.** Share **22.182%** (< 22.8%); outcome booking **+30.6%**, positive on both normalisations (which coincide exactly at 6/6 report dates); death leg **+22.2%**. The no-outcome **stock** also fell absolutely for the first time in the run. | **r_A 0.966 → 0.968**, bracket **0.932–0.990 → 0.934–0.991** (unaccounted bracket tightened to 0–7.8%, working centre 3.2%). The placement rule lands at 0.968 not the pre-registered round "~0.969" because the bracket's low end improved only 0.002 — named, not forced. Momentum item 5 restored **+0.001 → +0.003** (its pre-reversal value, not higher, to avoid double-counting the level move now carried in r_A). |
| **(e)** "If 11-02 is backfilled, reduce item 4 to −0.004; if a second whole date goes missing, raise it to −0.006; if 10-07/10-08 are ever filled, reduce it to −0.003." | **Fires on no branch.** 11-02 not backfilled; no second date missing (6 of 6 present); 10-07/10-08 still blank (59/58 days). | **Item 4 held at −0.005.** |
| **(f)** "If a correction/republication event fires (a 6th row in `outdated_INSP_reports.csv`), restore item 10 to +0.002 and re-open the diffuse-capture reading." | **Does not fire.** File unchanged at 5 rows, newest 2026-10-05, **61 days** old. (The `corrige_VF` string in the 12-05 PDF filename is not a republication event and changed no value.) | **Item 10 held at 0.000**; the diffuse-capture reading stays closed. |
| **(g)** "If any suspected-case, suspected-death or under-investigation value is published for the first time since July/August, re-derive r_B from the new data rather than from the frozen July calibration, and re-set the queue feasibility check on the observed value." | **Does not fire.** Suspected deaths still 07-11 (**147 days**); suspected cases / queue still 08-04 (**123 days**). | r_B still derived from the frozen July calibration (06-30 = 438 re-verified this run) and **held at 0.807**; the queue feasibility check still uses the +242.1/day extrapolation (43171), flagged as extrapolation (§4.4). The stretch deterioration (1.421 → **1.736×**) is debited through **item 8 (−0.003 → −0.004)** and is the named reason the deaths width was not narrowed below the pre-registered 0.260. |
| **(h)** "If p_m at the medians exceeds ~0.145, lower the ratio by 0.002 rather than raising r_d." | **Does not fire, but only just.** p_m at the medians = **0.1429**, 0.0021 below 0.145 (was 0.1402). | No action; re-registered with a tightened threshold in §8.14(h). |
| **(i)** "If the de-lagged flow CFR stays ≥0.035 above the L=7 cohort level for a **third** consecutive week while deaths booked exceed the lagged-cohort expectation, treat the effective lag as longer than 7 days: re-base `CFR_obs` on the L=8 family rather than L=7 (which would lower `CFR_obs` and raise r_c)." | **Condition met** (two-week de-lagged 0.5541 vs L=7 0.5137 = **+0.0404**, third consecutive week; deaths booked 250 vs ~222 expected). **But the test's stated consequence is mis-specified**: L=8 (0.516853) is *above* L=7 (0.513708), so re-basing would *raise* `CFR_obs` and *lower* r_c, the opposite of what the prior wrote. | **Declined, with three named reasons** (§4.2): the sign error; double-counting against the already-undamped test (c) pass-through of the same evidence; and §3.4's identification of the mechanism as **backlog drawdown** (no-outcome stock down absolutely, pending death allowance 237 → 213) rather than a structurally longer lag — corroborated by the L-scan's own geometry showing no lag-length signal (residual **+0.000075**). A corrected version is re-registered in §8.14(i). |

**Were the prior's medians and intervals right?** This week's medians sit exactly on top of them: deaths
0.806 vs 0.806, cases 0.581 vs 0.581. **The prior's most consequential open judgement — its §8 item 2, "the
isolation column has moved ~±40% in both directions within three weeks … if the new lower level holds for a
second week the remaining 0.003 should come back" — has now been resolved on its favourable branch,** and
the remaining 0.003 has been returned exactly as written. **The prior's second open judgement — its §8 item
4, "if booking stays negative for a second week with the share stalling, r_A should come down" — resolved
emphatically the other way:** booking turned +30.6% with both legs positive and the share fell 0.97 pp, so
r_A went **up** to 0.968.

The ten-week r_d track is 0.819 → 0.808 → 0.807 → 0.804 → 0.807 → 0.806 → 0.806 → **0.806**: a slow,
small-amplitude drift with no trend, and now three consecutive weeks at 0.806. The r_c track is 0.585 →
0.584 → 0.584 → 0.580 → 0.581 → **0.581**: the 0.004 fall five weeks ago remains the only move of more than
0.001 in six weeks, and the escalation notch behind it has now been fully returned, offset by four
consecutive `CFR_obs` rises.

| quantity | prior (anchor 2026-11-29) | this run (anchor 2026-12-05) | dominant reason |
|---|---|---|---|
| Anchor | 11-29, 12366 / 6082, 2 days old, mirror-sourced | **12-05, 12758 / 6332**, **3 days old**, **mirror-sourced (4th week)** | Mirror advanced 6 days |
| Data-quality regime | mirror to 11-29; 11-20 carried unchanged; no new conflict; 11-02 absent | **mirror to 12-05; 11-29 carried unchanged (8th confirmation); NO new conflict; 11-02 still absent** | Provenance holds at its strongest |
| Report-date completeness | 9 report dates (11-21 … 11-29), complete | **6 report dates (11-30 … 12-05), complete** | Second consecutive clean window |
| Epidemic regime (as ascertainment evidence only) | cases +5.1%, deaths +1.6% (3-point) | **cases −11.8%, deaths +9.9%** | Case booking eased while death booking caught up |
| DRC `CFR_obs` | 0.511, range [0.477, 0.545] (±6.6%) | **0.513**, range **[0.479, 0.547]** (±6.6% held) | L-scan rose +0.00216 at L=7 for a fourth week, crossing the 0.513 trigger; test (c) fired |
| Flow-vs-cohort bracket | 0.039034 (de-lagged 0.035 above cohort) | **0.066274** (sign flipped: contemporaneous 0.6333 now above de-lagged 0.5670) | Case booking −11.8% vs death booking +9.9% |
| L-scan residual vs lag mechanics | +0.000042 | **+0.000075** (exact denominator-shift form) | Lag model still fits; no lag debit |
| DRC r_A | 0.966, bracket 0.932–0.990 | **0.968**, bracket **0.934–0.991** | Test (d) fired favourably: share 22.18%, stock down absolutely, booking +30.6% on both legs |
| DRC r_B | 0.807 (held) | **0.807** (held) | 6 more dark days (**147**); stretch **1.421× → 1.736×**; nothing published |
| Overlap credit | +0.035 (loss centre 3.4%) | **+0.033** (loss centre 3.2%) | Scales with the channel-A loss centre |
| Net directional push on r_d | −0.009 | **−0.008** | Item 1 −0.001, item 5 +0.002, item 6 +0.001, item 8 −0.001 |
| DRC deaths r_d | 0.806 (1.24), 90% [0.651, 0.915] | **0.806 (1.24), 90% [0.653, 0.913]** | 0.968 × 0.807 + 0.033 = 0.814176; net directional −0.008 → 0.806176 → **0.806** |
| DRC cases r_c | 0.581 (1.72), 90% [0.380, 0.769] | **0.581 (1.72), 90% [0.383, 0.769]** | Identity r_c = r_d × ratio with the **ratio held at 0.721** (undamped −0.0028 on the `CFR_obs` rise; Signal F return +0.003). p_true 0.368431 → **0.369873** |
| Metric gap | r_d − r_c = 0.225 | **0.225** (r_d/r_c = **1.387**) | Fourth `CFR_obs` rise exactly offset by the completed isolation return |
| Intervals | cases 0.389 (0.201/0.188); deaths 0.264 (0.155/0.109) | **cases 0.386 (0.198/0.188); deaths 0.260 (0.153/0.107)** | Deaths took the **full** pre-registered step on fired tests (a)+(d) and a narrowed r_A bracket; cases low tail completed its pre-registered return to the pre-escalation 0.198. Deaths hi90 0.913 is 0.022 inside the p_m floor (binding ≈ 0.935) |
| Dark-channel clocks | suspected deaths 141 d; queue 117 d; sweep 130 d; corrections 55 d | **147 d / 123 d / 136 d / 61 d** | Six more days on each |
| p_m (joint-accounting coherence) | 0.1402 | **0.1429** | In family (0.1235 … 0.1429) but at its top edge |
| Isolation per-case 3-point ratio | 2.4347 (−41.9%); throughput 0.4110 (+70.0%) | **2.4810 (+1.9%, flat)**; throughput **0.4040 (−1.7%, flat)**; stock **1070 (−10.2%)** | The new low level held — a closed transient |

**Method discipline.** The core method (de-lagged `CFR_obs` + CFR-gap identity + joint-accounting check +
queue feasibility + two-piece-normal quantiles) is **unchanged** from the nineteen prior runs, so the series
remains directly comparable. The only methodological change is the one the prior itself pre-registered: the
half-pass-through rule, applied eight times, is **suspended** this week under its own test (c). The
oscillation-damping rule was checked and did not bite (no sign flips). All nine pre-registered tests were
scored explicitly, including one (i) whose stated consequence I declined with reasons given.

---

## 8. Main uncertainties

1. **`p_true` for DRC remains the dominant uncertainty for the case row.** Not measurable in-repo;
   interpolated between two in-repo anchors (Uganda 2/20 = 0.100 and DRC's own confirmed-case CFR 0.513).
   Everything in the case row scales with it: p_true = 0.30 → factor 2.12; p_true = 0.45 → factor 1.41. The
   implied 90% band on p_true from my paired tails is 0.513 × (0.383/0.653) = **0.301** to
   0.513 × (0.769/0.913) = **0.432** [0.383/0.653 = 0.586524 ✓; 0.769/0.913 = 0.842278 ✓;
   0.513 × 0.586524 = 0.300887 ✓; 0.513 × 0.842278 = 0.432089 ✓]; the two in-repo anchors remain contiguous
   but not overlapping.
2. **How much of this week's `CFR_obs` rise is transient?** The L=7 cohort estimator rose +0.00216 in a week
   when the register was demonstrably clearing a death backlog (no-outcome stock down absolutely; pending
   death allowance 237 → 213; deaths booked 250 vs ~222 expected). A backlog release inflates D(T+L) without
   touching C(T), so part of the rise should unwind. I passed the whole move through anyway because the
   prior pre-registered exactly that at a fourth consecutive rise — but **this is now the single biggest
   open question in this file**, and §8.14(c) registers the reversal test.
3. **The r_B extrapolation stretch is the widest of the recent run (1.736×)** against a calibration frozen
   on 2026-07-11 and now **147 days** dark. r_B (0.807, span 0.690–0.941) is the widest single input to the
   deaths interval and cannot be re-estimated from anything in this repository.
4. **The isolation column has now moved ~±40% in both directions and settled.** Four weeks ago the 3-point
   stock was 1425, then 1946, then 1192, now 1070; the per-case ratio 3.17 → 4.19 → 2.43 → 2.48. The
   repository shows the *what* and nothing of the *why*. The full 0.005 notch has now been returned across
   two weeks as pre-registered; a renewed surge would have to re-earn it.
5. **Gaps are static rather than growing, but none have cleared.** 10-07/10-08 carry no cases or deaths 59
   days on; 10-15, 10-20, 10-22, 10-23 are permanently parser-only; 11-02 is still wholly absent. No
   cumulative level is affected, but a reporting system that silently drops days can drop other things.
6. **r_A's whole 0.934–0.991 bracket turns on the unobserved mean confirmation→outcome-recording lag:** at
   21 days it implies 11.35% unaccounted, at 28 days 7.78%, at ~42.4 days none.
7. **The flow family diverged to a 0.066 bracket and flipped sign.** I read the de-lagged reading sitting
   0.040 above the cohort level as a fourth week of catch-up on delay inside a 213-death pending allowance,
   not as evidence about permanent loss — but a persistently above-cohort de-lagged reading could instead
   mean the effective lag is longer than 7 days, which would raise `CFR_obs` further and lower r_c.
8. **p_m is at the top of its family** (0.1429; family 0.1235 … 0.1429), 0.0021 from the test-(h) threshold.
   It is comfortably above the Uganda floor of 0.100, but a never-detected stratum with ~14.3% fatality is
   already a strong assumption about how much community death is missed. Note the tail inversion in §4.4
   (pessimistic-tail p_m 0.1420 sits just below the median 0.1429).
9. **Three surveillance channels remain dark.** Alert inflow and the investigation queue stop at 08-04
   (**123** days); suspected deaths stop at 07-11 (**147** days). The queue figure used in §4.4's feasibility
   check (43171) is an **extrapolation** at +242.1/day, not an observation — and at the case lo90 it implies
   47.6% of that pool is genuine unconfirmed Ebola, which is the binding reason lo90 is not lower.
10. **The suspected-death column is ambiguous** (non-monotone, so a periodic count). Stock reading → r ≈
    0.941; flow reading → 0.690–0.807. It is the widest single input to the deaths interval (span 0.251) and
    has not been published for 147 days.
11. **No in-repo measurement of community-death share, unsafe-burial rate, abscondments, refusals,
    insecure-zone coverage, lab turnaround, DRC contact-follow-up completeness, care-seeking barriers or
    vaccination.** Confirmed by grep across `data/` (0 matches, 0 files). Handled by widening intervals, not
    by shifting medians. This is the largest structural data gap and the reason the deaths low tail (0.153)
    is longer than its high tail (0.107).
12. **Nature of the 07-22 jump is still unresolved.** If it was a definition change folding probable deaths
    into the confirmed total, then current deaths already include probable deaths and r_d is nearer 0.94 —
    above this run's hi90 of 0.913 and just above the p_m-floor binding point of 0.935.
13. **The Uganda benchmark is coarse and 130 days stale** (as-of 2026-07-28; 3 + 31 + 30 + 31 + 30 + 5 = 130
    days to the anchor, 133 to `forecast_date`). With n = 20 it gives only a floor for `p_true`, and it is
    derived from a treated, 15/20-imported/screen-detected cohort, so it understates community lethality by
    an unknown amount. It is **not binding** this run (deaths hi90 0.913 against a binding point of 0.935).
14. **Stated tests for next week.**
    (a) If the mirror advances past 12-05 and continues to carry **12758/6332** unchanged, take ~+0.001 on
    r_d and narrow the deaths 90% width to ~0.256; **if it revises the 12-05 cases or deaths value,
    re-derive every level and widen the deaths width back to ~0.290.**
    (b) **Isolation, now a settled low level.** If the 3-point per-case ratio stays below ~3.0 **and** the
    3-point stock below ~1400 for a third consecutive week, make no further return (the full 0.005 notch is
    already back) but shorten the cases low tail a further 0.003 to ~0.195. If the ratio returns above ~4.0
    **and** throughput falls below ~0.25, re-open the bottleneck reading: take 0.003 off the ratio (to
    ~0.718), item 6 to −0.006, and lengthen the cases low tail to ~0.204.
    (c) **The `CFR_obs` reversal test — the decisive one.** If L=7 **falls back** to ~0.511 or below (which
    is what a transient backlog release predicts once the pending pool is drawn down), pass the whole fall
    into the ratio undamped, symmetrically with this week's rise. If L=7 rises a **fifth** consecutive week
    to ~0.516 or above, pass the whole move through again **and** lengthen the cases low tail by 0.005,
    because a sustained rise with no backlog explanation means mild cases are being missed at an increasing
    rate. If L=7 lands between ~0.512 and ~0.515, resume the half-pass-through rule.
    (d) If the no-outcome share falls below ~21.5% with outcome booking positive on both normalisations and
    the death leg positive, r_A goes to ~0.971. If booking turns negative on both normalisations **and** the
    share rises back above ~22.6%, r_A returns to ~0.965 and item 5 to 0.000.
    (e) If 11-02 is backfilled, reduce item 4 to −0.004; if a second whole date goes missing, raise it to
    −0.006; if 10-07/10-08 are ever filled, reduce it to −0.003.
    (f) If a correction/republication event fires (a 6th row in `outdated_INSP_reports.csv`), restore item 10
    to +0.002 and re-open the diffuse-capture reading.
    (g) If any suspected-case, suspected-death or under-investigation value is published for the first time
    since July/August, **re-derive r_B from the new data rather than from the frozen July calibration**, and
    re-set the queue feasibility check on the observed value instead of the +242.1/day extrapolation. If the
    channel stays dark **and** the stretch exceeds ~1.9×, deepen item 8 to −0.005 and stop narrowing the
    deaths width.
    (h) If p_m at the medians exceeds **~0.145**, lower the ratio by 0.002 rather than raising r_d. (It is
    now 0.1429.)
    (i) **Corrected lag-length test** (replacing the mis-signed version). If the two-week de-lagged flow CFR
    stays ≥0.035 above the L=7 cohort level for a **fourth** consecutive week **and** the no-outcome stock
    *stops falling* (i.e. the backlog-drawdown explanation lapses), treat the effective lag as longer than 7
    days and re-base `CFR_obs` on the **L=8** family — noting explicitly that this **raises** `CFR_obs` and
    **lowers** r_c by roughly 0.003. If instead the de-lagged gap closes below ~0.020, treat the episode as
    a closed backlog transient and leave the L=7 base untouched.

---

## 9. Self-check performed

- **Ranges.** Every row: `reporting_rate` ∈ (0,1] (min 0.383, max 0.913); `underreporting_rate` ∈ [0,1)
  (min 0.087, max 0.617); `underreporting_factor` ≥ 1 (min 1.10, max 2.61). **Pass.**
- **Coherence — the three quantities per metric are the same distribution under the stated transforms, at
  the median and at every one of the 18 bounds**, with the bounds swapped (`underreporting_rate` lo90 =
  1 − `reporting_rate` hi90; `underreporting_factor` hi90 = 1/`reporting_rate` lo90):
  - **DRC cases**, r → 1−r: 0.769→0.231, 0.727→0.273, 0.699→0.301, 0.677→0.323, 0.658→0.342, 0.641→0.359,
    0.625→0.375, 0.610→0.390, 0.595→0.405, **0.581→0.419**, 0.566→0.434, 0.551→0.449, 0.535→0.465,
    0.518→0.482, 0.500→0.500, 0.480→0.520, 0.456→0.544, 0.427→0.573, 0.383→0.617 ✓
    r → 1/r (2 dp): 1.30, 1.38, 1.43, 1.48, 1.52, 1.56, 1.60, 1.64, 1.68, **1.72**, 1.77, 1.81, 1.87, 1.93,
    2.00, 2.08, 2.19, 2.34, 2.61 — each verified by hand in §4.5 ✓
  - **DRC deaths**, r → 1−r: 0.913→0.087, 0.889→0.111, 0.873→0.127, 0.861→0.139, 0.850→0.150, 0.840→0.160,
    0.831→0.169, 0.822→0.178, 0.814→0.186, **0.806→0.194**, 0.794→0.206, 0.782→0.218, 0.770→0.230,
    0.757→0.243, 0.743→0.257, 0.728→0.272, 0.710→0.290, 0.687→0.313, 0.653→0.347 ✓
    r → 1/r (2 dp): 1.10, 1.12, 1.15, 1.16, 1.18, 1.19, 1.20, 1.22, 1.23, **1.24**, 1.26, 1.28, 1.30, 1.32,
    1.35, 1.37, 1.41, 1.46, 1.53 — each verified by hand in §4.5 ✓
  **Pass** (within 2-dp / 3-dp rounding).
- **Ordering** `lo90 ≤ lo80 ≤ lo70 ≤ lo60 ≤ lo50 ≤ lo40 ≤ lo30 ≤ lo20 ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90`
  checked on all 6 rows in each quantity's own orientation. **Pass.**
- **Case/death differences justified from the evidence** — §4.3: the 07-22 sweep is 1.66× deeper in deaths
  than cases and 1.37× more death-heavy internally; the correction machinery recovers deaths and publication
  gaps (a blank death cell, an eight-day backlog, eight consecutive confirmed anchors, and this week a ~28-
  death catch-up against the lagged cohort) and does not recover mild cases; missing cases are mild
  survivors outside every measured channel; and the case-side isolation queue (~1070–1148 suspects held
  against ~440 weekly confirmations) has no death-side counterpart. r_d − r_c = 0.225; the interval *shapes*
  also differ (deaths left-skewed on two bounded channels with a p_m-floor cap above; cases near-symmetric on
  one unmeasurable parameter, with the low-side tilt now almost fully unwound). **Pass.**
- **Row count and header.** 6 data rows (1 country × 2 metrics × 3 quantities); header exactly
  `forecast_date,anchor_date,country,metric,quantity,lo90,lo80,lo70,lo60,lo50,lo40,lo30,lo20,lo10,median,hi10,hi20,hi30,hi40,hi50,hi60,hi70,hi80,hi90`;
  **no** `horizon` or `days_from_anchor` column; `country` = `DRC` on every row; rates to 3 dp, factors to
  2 dp; `anchor_date` = 2026-12-05 on every row; `forecast_date` = 2026-12-08. **Pass.**
- **Traceability.** Every CSV value traces to §4.1 (deaths median), §4.2 (cases median) and §4.5 (quantile
  construction, all offsets and reciprocals worked by hand). Every current-outbreak figure traces to
  `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`,
  `data/processed/outdated_INSP_reports.csv`,
  `data/processed/uganda/numerical_data_uganda_numerical_values.csv` (benchmark only), or the in-repo prior
  reasoning file. The DRC series in `data/processed/` is the reference for all counts; the in-repo figures
  that disagree with it (the retained parser values 5372 at 10-30, 10879/2935 at 11-06, 9065 at 10-11, 36 at
  10-27, 14466 at 08-02, and the "4"/"2" fragments) are identified in §1.1 and §6, resolved in favour of the
  series, and used nowhere. No external or remembered outbreak number is used; the only CFR benchmark is
  derived in-repo and labelled in §4.2. **Pass.**
- **No code executed; all arithmetic done by hand and shown inline.** **Pass.**
- **No file overwritten:** `forecasts/underreporting/2026-12-08.csv` and
  `reasoning/2026-12-08_underreporting.md` did not previously exist (glob verified), so no `_v2` suffix was
  required. No other file was created or modified. **Pass.**
- **Safety boundary:** only population-level surveillance aggregates and epidemiological summaries were read;
  no laboratory, diagnostic, sample-handling, pathogen-handling, clinical-treatment, dosing or
  experimental-protocol content was sought, used, restated or reconstructed, and none was supplied from
  memory or analogy. The one file that could plausibly have contained operational detail
  (`README_bdbv2026_mobility_data.md`) was checked at the dataset-inventory level only and not used.
  **Pass.**
