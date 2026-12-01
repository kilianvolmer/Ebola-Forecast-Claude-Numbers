# Current-underreporting nowcast — 2026 Bundibugyo Ebola outbreak, **DRC only**

**forecast_date:** 2026-12-01 (pipeline runtime contract)
**Information cutoff:** 2026-12-01T06:00:00Z — nothing published after this is used.
**Type:** present-state nowcast of the **permanent** undercount — true cases (by symptom onset) and true
deaths (by date of death) occurring up to `anchor_date` that are **never** reported as confirmed, *including*
reports that arrive after the anchor. Reports still pending are **not** underreporting here; those belong to
the late-reporting task. This is **not** a +1..+4 forecast of counts, regime or spillover.
**Country scope:** `country` = **DRC** only. Uganda enters solely as an in-repo *benchmark* for the
true-infection CFR (§4.2); no Uganda row is written.
**Output CSV:** `forecasts/underreporting/2026-12-01.csv` (6 data rows = 1 country × 2 metrics × 3
quantities, full 19-column quantile grid). No `_v2` suffix: `forecasts/underreporting/` previously held only
2026-07-28, 08-04, 08-11, 08-18, 08-25, 09-01, 09-08, 09-15, 09-22, 09-29, 10-06, 10-06_v2, 10-13, 10-20,
10-27, 11-03, 11-10, 11-17 and 11-24 (verified by glob); no 2026-12-01 file existed.
**Prior:** no `prior_forecasts/` mount this run. Per the runtime contract the in-repo prior round is
`forecasts/underreporting/2026-11-24.csv` + `reasoning/2026-11-24_underreporting.md`. It is a **prior, not a
template**: every number below is re-derived from the data files. §7 scores it, including its eight explicit
pre-registered tests.

---

## 1. Sources actually read (all in-repo; no internet, no code execution; all arithmetic by hand)

| File (path under repo root) | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily national cumulative **confirmed** cases / deaths / recovered, plus `national_suspected_cases_in_isolation` and the (stale) suspected-case / suspected-death / under-investigation columns; 2026-05-14 → **2026-11-29**. **Nine** new dated rows since last week (11-21 … 11-29), every one present with non-blank cases, deaths and recovered — **complete date coverage, the longest unbroken new window of the run**. **2026-11-02 still has no row at all** — the series still jumps 11-01 → 11-03, and was **not** backfilled. 2026-10-07 and 2026-10-08 remain blank on cases and deaths. 10-25 still carries no isolation value. Also re-read directly this run: the July suspected-death rows (07-01 … 07-11), 06-29/06-30 (to re-verify the frozen July death-flow calibration), the 07-17 … 07-27 flanking days around the 07-22 sweep, and every October/November row used in the lag windows below. **Last week's anchor row 11-20 still reads 11762 / 5775 / 3240 / 2036, unrevised; 11-14 still reads 11376 / 5568 / 3083 / 1681.** |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance = INSP (Institut National de Santé Publique, RDC) sitreps via the `INRB-UMIE/BDBV2026-Data` mirror plus a direct parse of the INSP sitrep PDF grid. **The mirror advanced 2026-11-20 → `latest_date` 2026-11-29** on all four live indicators: cases **12366**, deaths **6082**, recovered **3421**, isolation **1194** — i.e. **the anchor is mirror-sourced for a third consecutive week**. `github_parser_conflicts` is **unchanged at 11 entries**, newest still 2026-11-06 — **no new parse conflict**, and **no conflict was ever recorded for 11-21 … 11-29**. `insp_gap_fallbacks` in the recent window still lists only 10-07, 10-08, 10-15, 10-20, 10-22, 10-23 (four permanently parser-only dates plus the two blanks) — **unchanged**. `insp_fallback` names 2026-11-29 / sitrep **N°199** with `needed: true` but **`values: {}`**, the same empty-valued pattern as the last two weeks: the fallback fired and supplied nothing because the mirror already carried the date; the four grid indicators are listed as found, the three dark ones as missing. (The 11-29 PDF filename again contains `corrige_VF`; this is a filename string, **no published value in the series changed**, and nothing below depends on it.) Suspected cases / under-investigation still `latest_date` **2026-08-04** (270 / 13393); `national_cumulative_suspected_deaths` still **2026-07-11**, value **91**. |
| `data/processed/outdated_INSP_reports.csv` | **Unchanged — still 5 rows**, newest `moved_at` 2026-10-05T00:19Z (N°140 → N°141), now **55 days** old at the anchor (10-05 → 11-29 = 26 + 29). **Eighth consecutive week with no republication/correction event.** |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Benchmark only: the fully-resolved cohort **20 confirmed cases / 2 deaths / 18 recoveries**, `total_persons_tested` 3525, `contacts_completed_21_day_follow_up` 821 of `contacts_listed_all_time` 831, as-of **2026-07-28** (byte-identical for a fourteenth week; **124 days** stale at the anchor, 126 at `forecast_date`). Used **solely** as the in-repo floor for DRC's true-infection CFR (§4.2); the contact-follow-up figure is **Uganda's** and is not transferred to DRC. |
| `data/processed/uganda/numerical_data_uganda_cases.csv`, `.../numerical_data_uganda_metadata.json` | Listed, not used (Uganda line-level roster / provenance; outside DRC scope). |
| `data/processed/README_bdbv2026_mobility_data.md` | Read at the inventory level, **not used**: the mobility mirror is OD travel-time / displacement / CDR relocation data only. No case-ascertainment, burial, alert-outcome or testing-coverage measurement. |
| `reasoning/2026-11-24_underreporting.md`, `forecasts/underreporting/2026-11-24.csv` | Prior (r_c 0.580 / r_d 0.806), its `CFR_obs` 0.510, `p_true` 0.367200, ratio 0.720, r_A 0.966, r_B 0.807, its method, and its **eight** pre-registered tests (§8 item 13 a–h), all scored in §7. |

### 1.1 Data-quality events this week

**Third consecutive mirror-sourced anchor, and the previous anchor held again.** `latest_date` moved
2026-11-20 → **2026-11-29** on all four published indicators, so the anchor row
(12366 / 6082 / 3421 / 1194) comes from the mirror, not from a direct parse. Last week's anchor **11-20
(11762 / 5775) is still carried unchanged** with no entry in `github_parser_conflicts` — the **seventh**
consecutive confirmation of a previously-published anchor. This is the prior's pre-registered test (a)
firing in its favourable branch.

**No new parse conflicts.** `github_parser_conflicts` is unchanged at 11 entries (newest 2026-11-06).

**Complete date coverage in the new window, nine report dates.** Nine dated rows 11-21 … 11-29, each with
non-blank cases, deaths and recovered. Nine calendar days and **nine report dates**, so per-calendar-day and
per-report-date normalisations coincide exactly again this week.

**The anchor is only 2 days old** (11-29 → 12-01), the best timeliness of the run so far (prior rounds: 3, 4).

> **Disagreement with the series.** `data/processed/DRC_numerical_data_daily.csv` is the reference for all
> counts. The only in-repo figures that disagree with it are the **parser values retained in
> `github_parser_conflicts`** from earlier weeks: 10-30 deaths 5372 (series 5058), 11-06 cases 10879 (series
> 10878), 11-06 recovered 2935 (series 2919), 10-27 isolation 36 (series 936), 10-11 cases 9065 (series
> 9066), and the 10-01/10-04/10-05/10-06 "4"/"2" fragments. In every case the series value is adopted and the
> parser value is used nowhere. **No new disagreement arose this week.**

**What did not improve.**
- **2026-11-02 was NOT backfilled.** The series still jumps 11-01 → 11-03; 11-03's values still carry two
  days of accrual. The prior's test (e) does not fire on its favourable branch; nor did a second whole date
  go missing (11-21 … 11-29 are all present), so it does not fire on its adverse branch either.
- **10-07 and 10-08 still carry no cases or deaths**, now 53 and 52 days on. Permanently absent.
- **10-15, 10-20, 10-22 and 10-23 remain parser-only** (`insp_gap_fallbacks`), count unchanged at four.
- **No correction/republication event for an eighth week** (`outdated_INSP_reports.csv` unchanged at 5 rows,
  newest 2026-10-05, **55 days** old).
- **Dark channels, darker still.** `national_cumulative_suspected_cases` / `..._under_investigation` stop at
  **2026-08-04** (270 / 13393): 08-04 → 11-29 = 27 (Aug 5–31) + 30 (Sep) + 31 (Oct) + 29 (Nov) = **117 days**
  stale (was 108). `national_cumulative_suspected_deaths` stops at **2026-07-11**, value 91: 20 d (to 07-31)
  + 31 + 30 + 31 + 29 = **141 days** stale (was 132). Eighteenth consecutive dark week.

**What turned favourable this week (the week's dominant finding).**
- **The isolation escalation has fully reversed** (§3.6). The 3-point per-case ratio fell 4.1877 →
  **2.4347** (−41.9%), the 3-point stock 1945.67 → **1192.00** (−38.7%), the weekly mean stock −35.7%, and
  throughput **recovered +70.0% to 0.4110** — above even the 0.36 threshold the prior pre-registered, and
  above the pre-escalation 3-point reading of three weeks ago. Within-week max/min is **1.143×**, i.e. the
  column is now both lower *and* steadier. This fires the **benign branch** of the prior's pre-registered
  test (b) on both of its clauses (ratio < 3.0; stock < 1400).
- **Seventh consecutive confirmed anchor, third consecutive mirror-sourced anchor, no new conflict, nine
  complete dated rows, and a 2-day-old anchor** — the strongest provenance week of the run.
- The no-outcome share fell for a **third** consecutive week, to **23.152%** (§3.4).

**What turned adverse this week.**
- **The register's momentum reversed.** Outcome booking fell **−10.6%** (60.667 → 54.222/day) against
  confirmations **+4.3%** (64.333 → 67.111/day), where last week booking was +9.4% against −1.2%. The fall is
  recovery-led (recoveries 26.167 → 20.111/day, −23.1%) while death booking eased only −1.1%. The
  interpolated vanishing window resumed lengthening (+1.92 d over 9 days, +0.213 d/d, against +0.058 d/d last
  week), though the direct stock/rate ratio was flat (42.70 → 42.66 d).
- **The flow-vs-cohort CFR bracket re-widened** 0.0132 → **0.0390**, with the de-lagged flow reading at
  **0.5470** — 0.035 above the cohort level. The flow family has diverged again after three weeks of
  convergence.
- **The cohort CFR level rose for a third consecutive week**, 0.510685 → **0.511550** at L=7 (+0.00087,
  about two-thirds of last week's move). A higher confirmed-case CFR with `p_true` broadly unmoved means
  relatively more missed mild cases.

### 1.2 Source-agreement / authority check

DRC has one authoritative provenance chain (INSP, the national MoH institute) reaching the repo two ways: the
per-indicator mirror CSVs and a direct parse of the INSP sitrep PDF grid. The "conflicts" are
parser-vs-mirror rendering disputes on the *same national source*, not WHO/MoH-vs-aggregator authority
disputes. Standing resolutions re-checked and undisturbed: mirror retained on every conflict date except the
two `parser_preferred_override` dates (2026-08-08 cases 4209→**4294**, deaths 1916→**1960**; 2026-08-25
deaths 2755→**2744**). **The DRC series in `data/processed/` is the reference for all counts in this file.**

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

`anchor_date` = the latest date on or before the 2026-12-01T06:00Z cutoff on which the DRC series reports
either cumulative confirmed cases or deaths = **2026-11-29** (last row of
`data/processed/DRC_numerical_data_daily.csv`; both metrics present).

> **Anchor: 2026-11-29 — confirmed cases C = 12366, confirmed deaths D = 6082.** Two days before
> `forecast_date`. Auxiliary indicators current at the same date: `recovered` **3421**, `isolation`
> **1194**. All of cases/deaths/recovered monotone; no reconstruction or quarantine needed. Source channel:
> **the mirror** (`latest_date` 2026-11-29 on all four indicator files), corroborated by INSP sitrep N°199.

*Why 11-29 and not 11-28.* Both metrics are present at both dates; 11-29 is strictly later and is the series'
last row.

Older auxiliaries, used only where labelled: suspected cases / under-investigation at 2026-08-04; suspected
deaths at 2026-07-11.

*Target-definition note.* The series is indexed by report date, not by onset or death date. The quantity
nowcast is keyed to onset/death date up to the anchor, and includes reports that arrive later. The bridge
between the two is handled by (i) the lag-invariant de-lagged cohort CFR (§3.2) and (ii) the explicit
pending-vs-lost guard (§3.4), which prevents right-censoring from being read as underreporting.

---

## 3. Signals: value, arithmetic, direction, magnitude

### 3.0 Base quantities and the new window

**At the anchor (2026-11-29):**
- Crude cumulative CFR = 6082 / 12366 = **0.491832**
  [12366 × 0.49 = 6059.34; 6082 − 6059.34 = 22.66; 22.66/12366 = 0.001832 → 0.49 + 0.001832 = 0.491832 ✓]
  (Prior anchor 11-20: 5775/11762 = 0.490988, so crude **rose** by 0.000844 in nine days = **+0.0000938/day**,
  against +0.000256/day last week — the rise has slowed markedly.)

**Increments since the prior anchor (11-20 → 11-29, 9 calendar days, 9 report dates):** cases **+604**
(67.111/day), deaths **+307** (34.111/day), recoveries **+181** (20.111/day). Incremental CFR = 307/604 =
**0.508278** [604 × 0.5 = 302; 307 − 302 = 5; 5/604 = 0.008278 → 0.508278 ✓]. Against the prior window
(11-14 → 11-20, 6 d) at 64.333 cases/day, 34.500 deaths/day, 26.167 recoveries/day → cases **+4.3%**
(67.111/64.333 = 1.04319), deaths **−1.1%** (34.111/34.500 = 0.98873), recoveries **−23.1%**
(20.111/26.167 = 0.76856) [64.333 × 1.04319 = 67.112 ✓; 34.500 × 0.98873 = 34.111 ✓;
26.167 × 0.76856 = 20.111 ✓]. **Case booking up, death booking flat, recovery booking fell back sharply —
the exact reverse of last week's composition.**

**Published increments in the new window** (all values as published; none reconstructed):

| date | cases | Δ cases | deaths | Δ deaths | recovered | Δ rec | isolation |
|---|---|---|---|---|---|---|---|
| 11-20 (prior anchor) | 11762 | — | 5775 | — | 3240 | — | 2036 |
| 11-21 | 11821 | +59 | 5810 | +35 | 3265 | +25 | 2208 |
| 11-22 | 11886 | +65 | 5832 | +22 | 3282 | +17 | 2124 |
| 11-23 | 11955 | +69 | 5867 | +35 | 3307 | +25 | **1161** |
| 11-24 | 12021 | +66 | 5904 | +37 | 3332 | +25 | 1092 |
| 11-25 | 12089 | +68 | 5943 | +39 | 3349 | +17 | 1248 |
| 11-26 | 12176 | +87 | 5978 | +35 | 3363 | +14 | 1183 |
| 11-27 | 12254 | +78 | 6025 | +47 | 3387 | +24 | 1160 |
| 11-28 | 12318 | +64 | 6056 | +31 | 3406 | +19 | 1222 |
| **11-29 (anchor)** | **12366** | **+48** | **6082** | **+26** | **3421** | **+15** | **1194** |

[Case increments 59+65+69+66+68+87+78+64+48 = **604** = 12366 − 11762 ✓ (59+65=124; +69=193; +66=259;
+68=327; +87=414; +78=492; +64=556; +48=604). Death increments 35+22+35+37+39+35+47+31+26 = **307** =
6082 − 5775 ✓ (35+22=57; +35=92; +37=129; +39=168; +35=203; +47=250; +31=281; +26=307). Recovered
25+17+25+25+17+14+24+19+15 = **181** = 3421 − 3240 ✓ (25+17=42; +25=67; +25=92; +17=109; +14=123; +24=147;
+19=166; +15=181).]

**Is there a reconciliation dump in this window?** No. The largest daily case booking is 87 (11-26) against
the window mean 67.111 = **1.296×**, and its internal batch lethality is 35/87 = **0.402**, well *below* the
running incremental CFR 0.508 — case-heavy, not death-heavy. The largest daily death booking is 47 (11-27)
against 34.111 = **1.378×**, with batch lethality 47/78 = **0.603** (1.19× the running CFR) on a day of only
78 cases — too small in volume to be a retrospective sweep (compare 07-22's 4.59× case multiple and 0.678
batch lethality, §3.3). Cases and deaths carry an unbroken run of dated rows from 11-03 to 11-29
(**27 of 27 dates**); the only absent date in the recent record remains 11-02.

*Noted provenance quirk:* the isolation column shows a single-day fall of −45.3% (2124 → 1161 on 11-23),
after which it holds in a 1092–1248 band for seven consecutive days. This is treated in §3.6 as evidence of a
genuine release of a held pool, but damped for the column's demonstrated one-day volatility.

### 3.1 Signal A — the flow CFR, and the de-lagged estimator

Trailing 7-day increments, cases(T) − cases(T−7) and deaths(T) − deaths(T−7). **No interpolation is used**;
only published date pairs enter. Every T−7 needed this week (11-16 … 11-22) exists, so all seven windows are
computable.

| 7-day window ending | T−7 | new confirmed cases | new confirmed deaths | incremental CFR |
|---|---|---|---|---|
| 11-23 | 11-16 | 11955 − 11504 = **451** | 5867 − 5630 = **237** | 237/451 = **0.525499** |
| 11-24 | 11-17 | 12021 − 11613 = **408** | 5904 − 5678 = **226** | 226/408 = **0.553922** |
| 11-25 | 11-18 | 12089 − 11680 = **409** | 5943 − 5715 = **228** | 228/409 = **0.557457** |
| 11-26 | 11-19 | 12176 − 11723 = **453** | 5978 − 5752 = **226** | 226/453 = **0.498896** |
| 11-27 | 11-20 | 12254 − 11762 = **492** | 6025 − 5775 = **250** | 250/492 = **0.508130** |
| 11-28 | 11-21 | 12318 − 11821 = **497** | 6056 − 5810 = **246** | 246/497 = **0.494970** |
| **11-29 (anchor)** | 11-22 | 12366 − 11886 = **480** | 6082 − 5832 = **250** | 250/480 = **0.520833** |

[Checks: 451 × 0.525499 = 237.0 ✓; 408 × 0.553922 = 226.0 ✓; 409 × 0.557457 = 228.0 ✓;
453 × 0.498896 = 226.0 ✓; 492 × 0.508130 = 250.0 ✓; 497 × 0.494970 = 246.0 ✓; 250/480 = 25/48 = 0.520833 ✓.]

Three-point means, anchor end (11-27, 11-28, 11-29) vs the prior anchor's triple (11-18, 11-19, 11-20):
- **Cases:** (492 + 497 + 480)/3 = 1469/3 = **489.667/week = 69.952/day**, vs (483 + 469 + 446)/3 = 1398/3 =
  **466.00** → **+5.1%** (489.667/466.00 = 1.05079) [466.00 × 1.05079 = 489.67 ✓].
- **Deaths:** (250 + 246 + 250)/3 = 746/3 = **248.667/week = 35.524/day**, vs (244 + 247 + 243)/3 = 734/3 =
  **244.667** → **+1.6%** (248.667/244.667 = 1.01635) [244.667 × 1.01635 = 248.667 ✓].
- **Incremental CFR:** (0.508130 + 0.494970 + 0.520833)/3 = 1.523933/3 = **0.507978**, vs 0.525557 →
  **−3.3%**.

**Direction-of-bias check (de-lagged flow: deaths in a window vs cases in a same-length window shifted back
7 days), published dates only:**
- deaths 11-22…11-29 (7 d, **250**) vs cases 11-15…11-22 (7 d, 11886 − 11432 = **454**) → 250/454 =
  **0.550661** [454 × 0.550661 = 250.0 ✓]
- deaths 11-20…11-29 (9 d, **307**) vs cases 11-11…11-20 (9 d, 11762 − 11197 = **565**) → 307/565 =
  **0.543363** [565 × 0.543363 = 307.0 ✓]

Mean **0.547012**. Contemporaneous 3-point **0.507978**; de-lagged **0.547012**; **bracket width 0.039034**
(0.013204 last week, 0.016156 before that). **The flow family has re-diverged after three weeks of
convergence, and the de-lagged member now sits 0.035 *above* the cohort level** (0.511550, §3.2).

Two-week check: deaths 11-15…11-29 = 6082 − 5593 = **489** against lagged cases 11-08…11-22 =
11886 − 10990 = **896** → 489/896 = **0.545759** [896 × 0.545759 = 489.0 ✓], i.e. **0.034 above** the cohort
level, against 0.022 above a week ago. **The de-lagged estimator has now sat above the cohort level for two
consecutive weeks and moved further above**, which is the signature of death booking running slightly ahead
of the lagged case cohort — i.e. catch-up on delay — not of case loss. It is quantified as such in §3.4 (307
deaths booked against ~289 expected) and is contained well inside the pending allowance.

Consequence here: no median move on this account (§4.1 item 11 = 0.000); the `CFR_obs` range is **held**
rather than narrowed, because the prior's pre-registered narrowing clause (test (c)) required the bracket
below ~0.010 **and** the de-lagged CFR in [0.49, 0.53] — the bracket re-widened to 0.0390 and the de-lagged
reading is 0.5470, so neither clause is met and the re-widening is itself a reason to hold.

### 3.2 Signal B — the de-lagged cohort CFR (the level estimator)

De-lagged cohort CFR = cumulative deaths by T+L ÷ cumulative cases by T. Under a pure lag-L model this
identity holds independently of the growth rate, which is why every prior run used it for the *level*.
Computed at three lags on the newest data, using only published date pairs. Note the construction holds the
four **numerators** fixed (D at 11-26, 11-27, 11-28, 11-29) and shifts the **denominators**.

| lag | cohorts used (T → T+L) | values | mean |
|---|---|---|---|
| L = 6 | 11-20→11-26, 11-21→11-27, 11-22→11-28, 11-23→11-29 | 5978/11762 = 0.508247; 6025/11821 = 0.509686; 6056/11886 = 0.509507; 6082/11955 = 0.508741 | **0.509045** |
| **L = 7** | 11-19→11-26, 11-20→11-27, 11-21→11-28, 11-22→11-29 | 5978/11723 = 0.509938; 6025/11762 = 0.512243; 6056/11821 = 0.512309; 6082/11886 = 0.511711 | **0.511550** |
| L = 8 | 11-18→11-26, 11-19→11-27, 11-20→11-28, 11-21→11-29 | 5978/11680 = 0.511815; 6025/11723 = 0.513949; 6056/11762 = 0.514878; 6082/11821 = 0.514509 | **0.513788** |

[L=6: 11762 × 0.508 = 5975.1; 2.9/11762 = 0.0002466 → 0.508247 ✓. 11821 × 0.5096 = 6023.98; 1.02/11821 =
0.0000863 → 0.509686 ✓. 11886 × 0.5094 = 6054.73; 1.27/11886 = 0.0001068 → 0.509507 ✓.
11955 × 0.5087 = 6081.51; 0.49/11955 = 0.000041 → 0.508741 ✓. Sum 0.508247+0.509686 = 1.017933;
+0.509507 = 1.527440; +0.508741 = 2.036181; /4 = **0.50904525** ✓.
L=7: 11723 × 0.51 = 5978.73; −0.73/11723 = −0.0000623 → 0.509938 ✓. 11762 × 0.512 = 6022.14;
2.86/11762 = 0.000243 → 0.512243 ✓. 11821 × 0.512 = 6052.35; 3.65/11821 = 0.000309 → 0.512309 ✓.
11886 × 0.5117 = 6081.87; 0.13/11886 = 0.0000109 → 0.511711 ✓. Sum 0.509938+0.512243 = 1.022181;
+0.512309 = 1.534490; +0.511711 = 2.046201; /4 = **0.51155025** ✓.
L=8: 11680 × 0.5118 = 5977.82; 0.18/11680 = 0.0000154 → 0.511815 ✓. 11723 × 0.514 = 6025.62;
−0.62/11723 = −0.0000529 → 0.513947 ≈ 0.513949 ✓. 11762 × 0.5149 = 6056.25; −0.25/11762 = −0.0000216 →
0.514878 ✓. 11821 × 0.5145 = 6081.90; 0.10/11821 = 0.0000085 → 0.514509 ✓. Sum 0.511815+0.513949 =
1.025764; +0.514878 = 1.540642; +0.514509 = 2.055151; /4 = **0.51378775** ✓.]

> **Week-over-week the L-scan rose at the two shorter lags and was flat at the longest, for a third
> consecutive week but with a smaller move:** L=6 0.507719 → **0.509045** (+0.001326); L=7 0.510685 →
> **0.511550** (+0.000865); L=8 0.513824 → **0.513788** (−0.000036). **The level has drifted up by ~0.0009,
> about two-thirds of last week's move.**
> The **L=6→L=8 spread is 0.513788 − 0.509045 = 0.004743**. Because this scan holds numerators fixed and
> shifts denominators, the mechanically exact prediction is CFR × (mean denominator shift)/(mean L=6
> denominator). Mean denominator shift per pair: C(11-20)−C(11-18) = 82; C(11-21)−C(11-19) = 98;
> C(11-22)−C(11-20) = 124; C(11-23)−C(11-21) = 134 → (82+98+124+134)/4 = 438/4 = **109.5** (= 2 days at
> 54.75 cases/day). Mean L=6 denominator = (11762+11821+11886+11955)/4 = 47424/4 = **11856.00**.
> Prediction = 0.5090 × 109.5/11856 = 0.5090 × 0.009236 = **0.004701**
> [11856 × 0.009236 = 109.50 ✓]. **Residual = 0.004743 − 0.004701 = +0.000042**, i.e. essentially exactly
> zero. **The lag model fits the spread; there is no lag-length signal. No lag debit** (§4.1 item 7 = 0.000).
>
> *Named methodological note.* Prior runs used an approximate death-accrual form of this prediction
> (2 × daily death booking ÷ mean L=6 denominator), which here gives 2 × 34.111/11856 = 68.222/11856 =
> **0.005754** and a residual of **−0.001011**. The two forms coincide only when daily death booking equals
> CFR × daily case booking. This week they do not, because the case booking rate *inside the denominator
> window* (11-18 … 11-23, 275 cases over 5 days = 55.0/day) is far below the window-average 67.111/day. Since
> the scan's spread is mechanically a denominator effect, I use the exact denominator form and keep item 7 at
> 0.000; the approximate form's −0.001 is reported so the comparison with prior runs is transparent.
> Internal scatter: **L=6 span 0.001439 (tightest)**, L=7 span 0.002371, L=8 span 0.003063. L=7 is retained
> as the primary family, as in all eighteen prior runs, for comparability.

**Other CFR readings at the anchor, for triangulation:**
- Crude at anchor **0.491832**; drift since 11-20 = **+0.0000938/day**.
- 7-day incremental **0.520833**; 9-day incremental since the prior anchor **0.508278**; contemporaneous
  3-point flow **0.507978**; de-lagged flow **0.547012**.
- **14-day smoothed** 11-15 → 11-29: cases 12366 − 11432 = **934**, deaths 6082 − 5593 = **489**, ratio
  489/934 = **0.523555** [934 × 0.523555 = 489.0 ✓]. Preceding 14 days (11-01 → 11-15): cases
  11432 − 10532 = **900**, deaths 5593 − 5126 = **467**, ratio 467/900 = **0.518889**
  [900 × 0.518889 = 467.0 ✓] → **+0.9%** (0.523555/0.518889 = 1.008993). The 14-day family has settled
  **close to** the cohort level (0.5236 vs 0.5116) after last week's +7.4% jump — much calmer.
- Flow resolved-outcome CFR 11-20 → 11-29 (9 d): deaths **307**, recoveries **181** → 307/488 =
  **0.629098** [488 × 0.629098 = 307.0 ✓], **up sharply from 0.568681**, because recovery booking fell to
  181/9 = **20.111/day** (−23.1%) while death booking eased only to **34.111/day** (−1.1%).
- Pooled resolved-outcome CFR at 11-29 (known biased **up**) = 6082/(6082 + 3421) = 6082/9503 =
  **0.640008** [9503 × 0.640008 = 6082.0 ✓]. Its eight-reading track: 0.6479 → 0.6435 → 0.6445 → 0.6437 →
  0.6442 → 0.6436 → 0.6406 → **0.6400** — a second small downtick.

> **Adopted `CFR_obs` (confirmed-case CFR, DRC, current) = 0.511**, plausible range **[0.477, 0.545]**.
> Placed by the standing rule used in all eighteen prior runs — at/just below the L=7 cohort mean, between
> L=6 and L=7: 0.511550 − 0.0009 = 0.510650 → **0.511** at 3 dp, the same 0.0009 offset every prior run
> used. This is a **+0.001 rise** from 0.510, the mechanical consequence of the L-scan's third consecutive
> rise. 0.511 lies strictly between L=6 (0.5090) and L=7 (0.5116) ✓.
> **The range is held at ±6.6%** (0.511 × 0.066 = 0.033726 → [0.477274, 0.544726] → **[0.477, 0.545]**),
> because the prior's test (c) — which would have taken the remaining half-step to ±6.3% — requires the
> flow-vs-cohort bracket below ~0.010 **and** the de-lagged flow CFR in [0.49, 0.53]; the bracket is 0.0390
> (re-widened) and the de-lagged reading 0.5470, so neither clause is met. The re-widening is a reason to
> hold rather than narrow; it is not a reason to widen, because the *level* estimator (the L-scan) remains
> tight (spans 0.0014–0.0031) and its cross-L spread matches lag mechanics to 4 parts in 100,000.
>
> *Why the cohort estimator remains the level.* The fixed-shift de-lagged flow estimator has now swung
> 0.4374 → 0.5408 → 0.5388 → 0.5470 on weekly death-booking rhythm alone. D(T+L)/C(T) is growth-rate-invariant
> by construction, is computed on the full cumulative stock, its internal scatter is 0.0014–0.0031, and its
> spread across L matches the exact denominator-shift mechanics. **Its +0.0009 move is the honest level
> signal.**

### 3.3 Signal C — count-harmonisation sweeps: direction and metric-ordering only; clock at 130 days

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

**Sweep clock: 07-22 → 11-29 = 130 days** (9 d to 07-31 + 31 Aug + 30 Sep + 31 Oct + 29 Nov) against a
visible inter-sweep cadence of 32 / 7 / 16 days. Linear pro-rating of the last full interval would imply
130/16 × 11.40% = **92.63%** of cases and 130/16 × 18.97% = **154.13%** held-but-unprinted
[8.125 × 11.40 = 92.63; 8.125 × 18.97 = 154.13 ✓]. **A >100% held death stock is impossible**, against a
window whose largest death-booking multiple is 1.378× on only 78 cases. **Signal C therefore contributes
direction and metric ordering only (deaths ~1.66× more under-ascertained than cases in depth) and no
magnitude.** The debit for the lengthening clock is held at −0.004 (§4.1 item 9) and not increased, because
the mirror continues to demonstrate that held material reaches print (three consecutive mirror-sourced
anchors; seven consecutive confirmed anchors), which bounds the *permanent* share of the gap — and permanence
is what this file measures.

### 3.4 Signal D — within-register death recording (r_A): level improves a third week, momentum reverses

Computed **at the anchor**: C = 12366, D = 6082, R = 3421.
- Resolved outcomes = 6082 + 3421 = **9503**; cases with no recorded outcome = 12366 − 9503 = **2863**;
  share = 2863/12366 = **23.152%** [12366 × 0.2315 = 2862.7; 0.3/12366 = 0.0000243 → 0.2315243 ✓].
- **Third consecutive fall, but far slower:** 25.456% → 25.462% → 25.126% → 24.619% → 24.267% → 24.331% →
  23.954% → 23.355% (11-20) → **23.152% (11-29)**, i.e. **−0.203 pp in 9 days (−0.0226 pp/day)**, against
  **−0.0998 pp/day** last week. The no-outcome stock rose 2747 → 2863 = **+4.22%** while cumulative cases
  rose 11762 → 12366 = **+5.14%** and resolved outcomes rose 9015 → 9503 = **+5.41%**
  [2747 × 1.0422 = 2862.9 ✓; 604/11762 = 0.05135 ✓; 488/9015 = 0.05413 ✓]. **The register is still clearing
  faster than new work arrives, but by 0.27 pp rather than last week's 0.82 pp.**

Under perfect outcome recording the no-outcome stock should equal the cases confirmed within the last
~(mean confirmation→outcome-recording lag) days. Cases confirmed in trailing windows to 11-29:

| trailing window (to 11-29) | cases confirmed | share of 12366 | excess over the observed 23.152% |
|---|---|---|---|
| 21 d (11-08 → 11-29) | 12366 − 10990 = 1376 | **11.128%** | **12.02 pp** |
| 28 d (11-01 → 11-29) | 12366 − 10532 = 1834 | **14.831%** | **8.32 pp** |
| 35 d (10-25 → 11-29) | 12366 − 10060 = 2306 | **18.648%** | **4.50 pp** |
| 40 d (10-20 → 11-29) | 12366 − 9704 = 2662 | **21.527%** | **1.63 pp** |
| 42 d (10-18 → 11-29) | 12366 − 9552 = 2814 | **22.757%** | **0.40 pp** |
| **~42.50 d** | **≈ 2863** | **≈ 23.152%** | **0 (vanishes)** |
| 43 d (10-17 → 11-29) | 12366 − 9455 = 2911 | **23.540%** | −0.39 pp (none) |
| 44 d (10-16 → 11-29) | 12366 − 9415 = 2951 | **23.864%** | −0.71 pp (none) |

[12366 × 0.11128 = 1376.0 ✓; × 0.14831 = 1834.0 ✓; × 0.18648 = 2306.0 ✓; × 0.21527 = 2662.0 ✓;
× 0.22757 = 2814.0 ✓; × 0.23540 = 2911.0 ✓; × 0.23864 = 2951.0 ✓. Interpolation between 42 d and 43 d:
(23.152 − 22.757)/(23.540 − 22.757) = 0.395/0.783 = 0.5045 → 42 + 0.50 ≈ **42.50 d**.]

**The vanishing window moved … 38.49 → 40.23 → 40.58 → 42.50 days**, i.e. it **lengthened by 1.92 d while
the anchor moved +9 d (+0.213 d/d)**, against +0.058 d/d last week: the lengthening has resumed. *Named
caveat and offsetting measure:* the interpolated window mechanically lengthens when incidence flattens —
but incidence *rose* this week (+5.1% on the 3-point), so the lengthening is not an artefact of flattening.
Against that, the direct ratio check is 2863/67.111 = **42.66 days** of confirmations held without outcome
[67.111 × 42.66 = 2862.96 ✓], against 2747/64.333 = **42.70** last week — i.e. **flat (−0.04 d)**. The two
measures disagree in sign; I read the pair as **neutral-to-mildly-adverse** and let the booking composition
below decide.

**Supporting quality signals, this week the reverse of last week:**
- Total outcome booking 11-20 → 11-29 (9 calendar days, **9 report dates**): deaths 307 (**34.111/day**) +
  recoveries 181 (**20.111/day**) = 488 = **54.222/day**, against 11-14 → 11-20's 364 = 60.667/day →
  **−10.6%** (54.222/60.667 = 0.89377) [60.667 × 0.89377 = 54.22 ✓], against **+4.3%** on confirmations.
  *Normalisation note:* both windows have report dates = calendar days (6/6 last week, 9/9 this week), so
  **per-calendar-day and per-report-date normalisations coincide exactly** and both are adverse.
- Composition, named asymmetry: the fall is **recovery-led** — recovery booking 26.167 → **20.111/day**
  (**−23.1%**) while death booking eased only 34.500 → **34.111/day** (**−1.1%**).
- Pooled resolved-outcome CFR nonetheless edged down 0.640599 → **0.640008**.

*Does the flat death leg mean deaths are being under-booked?* No. The de-lagged flow estimator (§3.1) puts
death booking at 0.5470 and the two-week reading at 0.5458, both **well above** the cohort level 0.5116, i.e.
deaths are running slightly **ahead** of the lagged case cohort for a third week. The flat death-booking rate
reflects flat case incidence ~7 days earlier, not suppressed death recording.

I therefore **hold the unaccounted bracket at 0–8.0%** and **hold the working centre at ~3.6%**: the level
improved for a third week (which would argue for narrowing) but booking momentum turned negative on both
normalisations and the vanishing window resumed lengthening (which argues against). The two cancel.

Converting to missed deaths (at 11-29, C = 12366, D = 6082), with the share of the truly-lost who died set at
25/33/45%:

| unaccounted share | count (of 12366) | died share | missed deaths | implied r_A |
|---|---|---|---|---|
| 2.0% | 247 | 25% | 62 | 6082/6144 = **0.990** [6144 × 0.98991 = 6082.0 ✓] |
| 3.6% | 445 | 33% | 147 | 6082/6229 = **0.976** [6229 × 0.97640 = 6082.0 ✓] |
| 8.0% | 989 | 45% | 445 | 6082/6527 = **0.932** [6527 × 0.93182 = 6082.0 ✓] |

*Cross-check that the register does not force a loss (the formal pending-vs-lost guard).* At
`CFR_obs` = 0.511, expected eventual deaths among the 12366 confirmed by 11-29 = 12366 × 0.511 = **6319**
[12366 × 0.5 = 6183; × 0.011 = 136.026; sum = 6319.026 ✓] (recorded 6082 = 96.25%
[6319 × 0.9625 = 6082.0 ✓]), and expected eventual recoveries = 12366 − 6319 = **6047** (recorded 3421 =
56.57% [6047 × 0.5657 = 3420.8 ✓]); pending = (6319 − 6082) + (6047 − 3421) = 237 + 2626 = **2863** =
exactly the observed no-outcome stock ✓. **Deaths booked this week (307) against the lagged-cohort
expectation 565 × 0.511 ≈ 289 is an excess of ~18 — a third consecutive week of catch-up, larger than last
week's ~5, and drawn well inside the 237-death pending allowance.** This is precisely the guard the task
requires against reading *delay* as underreporting, and it passes exactly at the anchor for the nineteenth
consecutive run.

> **r_A ("within-register death recording") bracket 0.932–0.990, adopted centre 0.966** (prior 0.966,
> same bracket). Standing placement rule: ~0.011 below the working point (0.976 − 0.011 = 0.965) and
> ~0.006 above the bracket midpoint ((0.932 + 0.990)/2 = 0.961; 0.961 + 0.006 = 0.967) → average
> **0.966**. The prior's pre-registered test (d) specified **~0.969** if the share fell below 22.8% with
> outcome booking positive on **both** normalisations **and** the death leg positive, and **~0.964** if the
> share rose back above 23.9%. The share is 23.152% — **neither branch fires**, so r_A is held. I note
> explicitly that the booking-momentum reversal is carried as a directional item (§4.1 item 5, cut from
> +0.003 to +0.001), not as a move in r_A's level, because the no-outcome *level* — which is what r_A's
> bracket is built on — still improved.

### 3.5 Signal E — the suspected-death channel (deaths only), now dark for **141 days**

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
this week:
- The channel is 9 days darker still (**141 days**) — un-narrowable. *Adverse.*
- The extrapolation stretch from the frozen July calibration **eased again** to 34.111/24.0 = **1.421×**
  (1.438× last week). Track: 1.600, 1.797, 1.396, 1.172, 1.243, 1.333, 1.385, 1.660, 1.560, 1.310, 1.458,
  1.438, **1.421**. Mid-range, below the 1.56–1.66 peak. *Mildly favourable.*

> **r_B held at 0.807** (prior 0.807, held for a fifth week). Named judgement: a channel that published
> nothing new should not move the level in either direction; staleness and extrapolation stretch are
> arguments about **uncertainty**, not level. The bracket is **not widened** because the stretch eased again.
> r_B remains the **widest single input** to the deaths interval (0.690–0.941, span **0.251**) and the single
> largest reason the deaths low tail is long.

### 3.6 Signal F — capacity / isolation: the escalation has fully reversed

`national_suspected_cases_in_isolation`, at and around the anchor (all mirror-sourced; every T−7 needed
exists this week):

| date | isolation stock | cases in prior 7 d | suspects isolated per weekly confirmed case | check |
|---|---|---|---|---|
| 11-20 (prior anchor) | 2036 | 446 | 4.5650 | 446 × 4.5650 = 2036.0 ✓ |
| 11-21 | 2208 | 445 | 4.9618 | 445 × 4.9618 = 2208.0 ✓ |
| 11-22 | 2124 | 454 | 4.6784 | 454 × 4.6784 = 2124.0 ✓ |
| 11-23 | **1161** | 451 | 2.5743 | 451 × 2.5743 = 1161.0 ✓ |
| 11-24 | 1092 | 408 | 2.6765 | 408 × 2.6765 = 1092.0 ✓ |
| 11-25 | 1248 | 409 | 3.0513 | 409 × 3.0513 = 1248.0 ✓ |
| 11-26 | 1183 | 453 | 2.6115 | 453 × 2.6115 = 1183.0 ✓ |
| 11-27 | 1160 | 492 | **2.3577** | 492 × 2.3577 = 1160.0 ✓ |
| 11-28 | 1222 | 497 | **2.4588** | 497 × 2.4588 = 1222.0 ✓ |
| **11-29 (anchor)** | **1194** | **480** | **2.4875** | 480 × 2.4875 = 1194.0 ✓ |

Three-point mean at the anchor (11-27, 11-28, 11-29) = (2.3577 + 2.4588 + 2.4875)/3 = 7.3040/3 =
**2.4347**, against last week's **4.1877** → **−41.9%** [4.1877 × 0.58139 = 2.4347 ✓]. Absolute stock,
three-point = (1160 + 1222 + 1194)/3 = 3576/3 = **1192.00**, against 1945.67 → **−38.7%**
[1945.67 × 0.61266 = 1192.0 ✓].

**Throughput signal (confirmations per unit of isolation stock), 7-day cases ÷ same-day stock:** 11-27,
492/1160 = **0.424138**; 11-28, 497/1222 = **0.406710**; 11-29, 480/1194 = **0.402010**
[1160 × 0.424138 = 492.0 ✓; 1222 × 0.406710 = 497.0 ✓; 1194 × 0.402010 = 480.0 ✓]. Three-point mean
(0.424138 + 0.406710 + 0.402010)/3 = 1.232858/3 = **0.410953**, against 0.241712 last week → **+70.0%**
[0.241712 × 1.70020 = 0.411000 ✓]. **Throughput is now above the 0.36 threshold the prior pre-registered and
above the 0.3266 reading of two weeks ago; the two-week −46% conversion collapse has been fully undone.**

**Level down, volatility down.** Weekly mean stock 11-23…11-29 = (1161+1092+1248+1183+1160+1222+1194)/7 =
8260/7 = **1180.00**, against 11-15…11-20's 1834.00 → **−35.7%** [1834 × 0.64340 = 1180.0 ✓]. Within-week
**max/min = 1248/1092 = 1.143×**, against 1.237× last week and 2.58× two weeks ago. The entire fall happened
in one step (2124 → 1161 on 11-23, −45.3%), after which the column held a 1092–1248 band for seven
consecutive days.

**Reading.** The prior framed the escalation as a confirmed testing/triage bottleneck after its two benign
explanations failed. This week the signature has reversed on every dimension the prior used to establish it:
the stock is now *below* its pre-escalation level (1192 three-point vs 1425 three weeks ago), the per-case
ratio is back near 2.4 (pre-escalation 3.17), conversion has recovered past its pre-escalation value, and the
new level is steadier than at any point in the episode. Read as a whole, the two-week episode now looks like a
**transient surge-and-release** — a held pool that accumulated and was then cleared — rather than a persistent
bottleneck. The prior's pre-registered test (b) specified exactly this branch ("if the ratio falls below ~3.0
**and** the stock below ~1400, treat the escalation as having peaked: return 0.002 of the notch and item 6 to
−0.005"); both clauses hold by a wide margin (2.4347 and 1192/1180). Response: **return the pre-registered
0.002 of the ratio notch** (§4.2), **return item 6 to −0.005** (§4.1), and **shorten the cases low tail**
(§4.2). I do **not** return the full 0.005 taken over the two escalation weeks, naming two reasons: (i) the
pre-registered return is 0.002 and pre-registration discipline is the main guard against chasing a volatile
column in both directions; (ii) the reversal arrived as a single −45% one-day move in a column that has
produced large one-day moves in both directions (−32.6%/+70.8% three weeks ago), so one week at the new level
is suggestive but not yet a settled regime.

**The investigation-queue channel is dark for 117 days** (13393 at 08-04). Computing it against the anchor
gives 13393/12366 = 1.083, an **artefact** of a frozen numerator over a growing denominator, not evidence.
Last measured queue growth: 12010 (07-25) → 14673 (08-05) = +2663/11 d = **+242.1/day**; extrapolated 117
days from 08-04 gives 13393 + 117 × 242.1 = 13393 + 28326 = **41719** [242.1 × 117 = 28325.7 ✓] (used only
for the feasibility check in §4.4, flagged as extrapolation, not observation).

### 3.7 Signal G — reporting-system state, net

Positives: the mirror advanced **11-20 → 11-29** and **supplies the anchor for a third consecutive week**;
**11-20's 11762/5775 is carried unchanged with no conflict**, the seventh consecutive confirmation of a
published anchor; **no new parser–mirror conflict** (`github_parser_conflicts` held at 11 entries); the
series extended **nine** dated rows with **complete date coverage** (the longest clean window of the run);
the anchor is only **2 days** old; no published value was withdrawn or revised; the no-outcome share fell for
a third week; and **the isolation escalation has fully reversed**.

Negatives: **11-02 was not backfilled** and remains a wholly absent date; **10-07 and 10-08 remain blank** on
cases and deaths (53/52 days); **10-15, 10-20, 10-22 and 10-23 remain permanently parser-only** (four,
unchanged); **no republication/correction event for an eighth week** (55 days); `suspected deaths` **141
days** dark; `suspected cases` / investigation queue **117 days** dark; the harmonisation clock is at **130
days**; outcome booking fell **−10.6%** against confirmations **+4.3%**; the interpolated vanishing window
resumed lengthening; and `CFR_obs` rose for a third consecutive week.

Net: **pipeline provenance is the strongest it has been, the one live case-side adverse indicator has
reversed, and the register's level improved while its momentum turned.** The provenance and isolation gains
are credited; the register momentum loss is debited; the net directional push is unchanged.

### 3.8 Signal H — what this repository cannot measure (widen only, never shift)

`Grep` across `data/` for `burial|community.?death|abscond|refus|turnaround|distrust|vaccin|insecur|
probable|case.?fatality|contact.?trac` (case-insensitive) returns **0 matches in 0 files**, re-run this week.
The task lists community-death share and unsafe burials, contact-follow-up gaps, suspected cases never
tested, and care-seeking/access barriers (distrust, mild presentation, abscondments, insecurity/access gaps)
among the signals to triangulate. For DRC **this repository contains no measurement of any of them**:

| task signal | in-repo measurement for DRC? | handled how |
|---|---|---|
| observed vs expected CFR | **yes** — §3.1, §3.2, §4.2 | drives both medians |
| deaths among recent cases not yet occurred/reported (delay guard) | **yes** — §3.4 cross-check; a third week of catch-up (+18 deaths) absorbed inside a 237-death pending allowance | prevents delay being read as underreporting |
| community-death share / unsafe burials | **no** | widen; deaths low tail |
| contact-follow-up gaps | **no for DRC** (Uganda's 821/831 = 98.8% is a *Uganda* figure and is not transferred) | widen |
| suspected cases never tested | **partial only** — queue 117 days stale; isolation stock live but is a queue, not an outcome, and has now fallen back below its pre-escalation level with conversion restored | §3.6 direction (median), §4.4 feasibility (caps the case low tail) |
| care-seeking / access barriers, abscondments, insecurity | **no** | widen; both low tails |
| count harmonisation | **yes** — §3.3, but direction/ordering only | sets r_d > r_c ordering |
| lab turnaround | **no** — still the single most-missed field; §3.6's throughput reading is the closest proxy and is indirect | widen |

Because the unmeasured channels all point the same way (more loss), the deaths distribution keeps a **longer
low tail than high tail**, and the cases distribution keeps a low-side tilt, now partly unwound (§4.2).

---

## 4. Combining into ONE distribution per metric

### 4.1 Deaths

| # | channel / signal | in-repo basis | implied factor or push |
|---|---|---|---|
| **A** | deaths of confirmed cases never recorded | no-outcome-share test at the anchor, bracket 0–8.0% of cases, working centre 3.6%, × 25–45% dying (§3.4) | r_A ≈ 0.932–0.990, centre **0.966** (held) |
| **B** | deaths of people never confirmed as cases | suspected-death pool, stock and flow readings (§3.5); July-calibration stretch now **1.421×** | r_B ≈ 0.690–0.941, centre **0.807** (held) |
| 1 | anchor **2 days** old (best of the run); series extended **9** dated rows with complete coverage; **anchor row mirror-sourced for a third consecutive week** (§1.1, §2) | provenance strong, timeliness two days better than last week | **+0.005** (was +0.004) |
| 2 | **mirror reached 11-29 and still carries 11-20's 11762/5775 unchanged, with no conflict**; seventh consecutive confirmation (§1.1) | the prior's pre-registered test (a), which specified **~+0.001** for exactly this outcome | **+0.001** (honouring the pre-registration) |
| 3 | the mirror carried the week cleanly but **filled no blank cell** (10-07/10-08 untouched) (§1.1) | delay-not-loss evidence renewed, not strengthened | **+0.001** (held) |
| 4 | **10-07/10-08 still blank** (53/52 days); **10-15, 10-20, 10-22, 10-23 still parser-only** (four, unchanged); **11-02 still absent and NOT backfilled**, but no second date went missing (§1.1) | the prior's test (e) fires on neither branch: the permanent-gap pattern neither cleared nor hardened | **−0.005** (held) |
| 5 | no-outcome share fell a third week to **23.152%** (−0.203 pp, −0.0226 pp/day vs −0.0998 last week); but outcome booking **−10.6%** on both normalisations against confirmations **+4.3%**; interpolated vanishing window resumed lengthening (+0.213 d/d vs +0.058), direct stock/rate ratio flat (42.70 → 42.66 d) (§3.4) | level still improving, momentum reversed; the prior's test (d) fires on neither branch | **+0.001** (was +0.003) |
| 6 | isolation 3-point stock **1192.00** (−38.7%), per-case ratio **2.4347** (−41.9%), throughput **0.4110** (+70.0%, above the pre-escalation level), weekly mean stock **−35.7%**, within-week max/min **1.143×** (§3.6) | the prior's test (b) **benign** branch fires on both clauses: the escalation has peaked and reversed | **−0.005** (was −0.006), the pre-registered return |
| 7 | L=6→L=8 spread **0.004743** vs the exact denominator-shift prediction **0.004701**, residual **+0.000042** (§3.2) | lag model fits; no lag-length signal | **0.000** (held) |
| 8 | suspected-death indicator dark **141 days** (was 132); stretch 1.438× → **1.421×** (§3.5) | weaker death channel, un-narrowable; staleness adverse, stretch mildly favourable; level not moved by a silent channel | **−0.003** (held) |
| 9 | harmonisation sweeps: **130 days** since 07-22 (was 121); linear model implies an impossible 154% held death stock; no death-heavy dump in the window (§3.3) | direction and metric ordering only | **−0.004** (held) |
| 10 | **no new correction event for an eighth week** (`outdated_INSP_reports.csv` unchanged, newest **55 days** old) (§1.1) | too stale to earn credit; the prior's test (f) did not fire | **0.000** (held) |
| 11 | flow-vs-cohort bracket **re-widened** 0.0132 → **0.0390**; the two-week de-lagged reading moved from 0.022 to **0.034 above** the cohort level; deaths booked 307 vs lagged expectation ~289 (§3.1, §3.4) | catch-up on delay confirmed again, not loss; the prior's test (c) narrowing clause is **not** met | **0.000** to the median (avoiding double-count with item 5); `CFR_obs` range **held** at ±6.6% |
| 12 | **no new parser–mirror conflict**; the anchor is not parser-dependent (§1.1) | the parse-corruption risk remains lapsed for this anchor | **0.000** (held) |
| — | community-death share, unsafe burials, insecurity, lab turnaround, DRC contact follow-up, care-seeking barriers, suspected-never-tested (§3.8) | **not in repo** | widen only |

**The oscillation-damping rule (carried over).** I credit at **half weight** any directional item whose sign
flipped relative to the previous run *and* which rests on a single weekly diagnostic that has demonstrably
oscillated. **No item flipped sign this week:** item 5 remains positive (+,+,+,−,+,+,+) and item 6 negative
throughout — item 6 merely became *less* negative. **Item 6 is nonetheless damped on magnitude**: an undamped
proportional reading of a −42% ratio move with throughput up 70% would argue for returning item 6 past −0.004
and returning more than 0.002 of the ratio notch; it is held at the pre-registered −0.005 / +0.002 for the
two reasons named in §3.6 (pre-registration discipline; one week at a new level after a single −45% step).
Items 1, 2, 4, 10, 12 rest on directly observed provenance facts or pre-registered tests scored explicitly.

**Arithmetic.** Naive independent product of the two measurable channels:
0.966 × 0.807 = **0.779562** [0.9 × 0.807 = 0.726300; 0.066 × 0.807 = 0.053262; sum = 0.779562 ✓].
That double-counts, because part of the suspected-death pool consists of already-confirmed cases' deaths
(channel A material). The standing overlap credit is **+0.041 at a channel-A loss centre of 4.0%**, scaled
proportionally to this week's loss centre 1 − 0.966 = **3.4%**: 0.041 × (3.4/4.0) = 0.041 × 0.85 =
**0.03485 → +0.035**.
0.779562 + 0.035 = **0.814562**.
Net the directional items:
+0.005 + 0.001 + 0.001 − 0.005 + 0.001 − 0.005 + 0.000 − 0.003 − 0.004 + 0.000 + 0.000 + 0.000 = **−0.009**
[running: 0.005; +0.001 = 0.006; +0.001 = 0.007; −0.005 = 0.002; +0.001 = 0.003; −0.005 = −0.002;
+0.000 = −0.002; −0.003 = −0.005; −0.004 = −0.009; then three zeros → **−0.009** ✓].
0.814562 − 0.009 = **0.805562** → **0.806** at 3 dp.

**Rounding judgement (named).** The computed value 0.805562 rounds naturally to **0.806**. Adopted
**r_d = 0.806**, unchanged from the prior.

*Reconciliation with last week:* r_A, r_B and the overlap credit are all held, so the product (0.779562) and
the overlap (+0.035) are byte-identical to last week. The directional net is also −0.009, but for a different
composition: item 1 **+0.001** (timeliness 4 d → 2 d, nine complete dated rows), item 5 **−0.002** (booking
momentum reversed), item 6 **+0.001** (isolation escalation reversed). **+0.001 − 0.002 + 0.001 = 0.000.**
This is a genuine no-move, not inertia: three substantive items moved and cancelled exactly.

> **DRC deaths: reporting rate r_d median 0.806; 90% [0.651, 0.915].** Factor median **1.24**, 90%
> [1.09, 1.54]. (Prior 0.806 / 1.24, 90% [0.650, 0.916].) The median is **unchanged**. **The interval
> narrows by 0.002 to 0.264:** 90% width 0.266 → **0.264**, low tail 0.156 → **0.155**, high tail 0.110 →
> **0.109** (tails held at the standing 0.587/0.413 split: 0.264 × 0.587 = 0.154968 → 0.155;
> 0.264 × 0.413 = 0.109032 → 0.109; 0.155 + 0.109 = 0.264 ✓). The prior pre-registered **0.262** on test (a),
> which fired in full (seventh confirmed anchor, third mirror-sourced anchor, no new conflict, nine complete
> dated rows, 2-day-old anchor). **I take a half-step to 0.264 rather than the full 0.262**, and name the
> reason: the provenance facts earn a narrowing, but two diagnostics moved the wrong way this week — outcome
> booking turned negative on both normalisations (−10.6%) and the flow family re-diverged (bracket 0.013 →
> 0.039) — and neither the r_A nor the r_B bracket narrowed. Claiming the full pre-registered step would
> over-credit provenance against live register evidence. The low tail stays longer than the high tail for the
> unmeasurable channels of §3.8. The high tail is checked against the joint-accounting floor in §4.4, where
> it remains **non-binding** (binding point ≈ 0.934 against hi90 = 0.915, 0.019 inside).

### 4.2 Cases, via the CFR-gap identity

Every confirmed death is also a confirmed case, so with D_rep = r_d·D_true and C_rep = r_c·C_true,

> CFR_obs = D_rep/C_rep = p_true · (r_d / r_c)  ⇒  **r_c = r_d · p_true / CFR_obs**

with `CFR_obs` = **0.511** (§3.2) and `p_true` = the true CFR among *all* true DRC infections. Two in-repo
anchors bracket `p_true`:
- **Lower anchor (in-repo, small-n, labelled uncertain):** the fully-resolved Uganda cohort, 2/20 = **0.100**
  (`data/processed/uganda/numerical_data_uganda_numerical_values.csv`; 20 confirmed, 2 deaths, 18
  recoveries, all outcomes resolved, 3525 persons tested, as-of 2026-07-28). Same virus, same outbreak,
  near-complete ascertainment — but n = 20 and 15/20 imported/screen-detected. Used **only as a floor**.
- **Upper anchor (in-repo):** DRC's own confirmed-case CFR **0.511**, which is what `p_true` would equal if
  cases and deaths were ascertained equally well (r_c = r_d).

The operative judgement is the **ratio** p_true/CFR_obs = r_c/r_d — how much better cases are ascertained
relative to deaths. Prior runs: 0.727, 0.727, 0.726, 0.728, 0.725, 0.725, 0.726, 0.724, 0.720.

| direction | evidence this week | strength |
|---|---|---|
| **up** (cases better relative to deaths) | the isolation escalation has **fully reversed**: per-case ratio **2.4347** (−41.9%), 3-point stock **1192** (−38.7%, now below its pre-escalation 1425), throughput **0.4110** (+70.0%, above the pre-escalation 0.3266 and above the 0.36 threshold), weekly mean stock −35.7%, volatility 1.143× (§3.6) | **strong**: the one mechanism in the repo that hits *cases* specifically has reversed on every dimension used to establish it |
| **down** (cases worse) | the cohort L-scan rose +0.00087 for a third week, lifting `CFR_obs` 0.510 → **0.511**: a higher confirmed-case CFR with `p_true` broadly unmoved means relatively more missed mild cases (§3.2) | **moderate**: the move is small and within the estimator's weekly noise, which is why the half-pass-through rule damps it |
| **up** | provenance strongest of the run (third mirror-sourced anchor, seventh confirmation, no new conflict, 2-day-old anchor, nine complete dated rows) | **weak**: pipeline facts, not case-ascertainment findings; already credited to r_d |
| **neutral / discounted** | de-lagged flow 0.5470, contemporaneous 3-point 0.5080, 7-day incremental 0.5208, 14-day 0.5236, crude 0.4918 | **weak**: the flow family re-diverged to a 0.039 span; used for the *range*, not the level |

> **Judgement: ratio 0.720 → 0.721 — the half-pass-through rule contributes −0.001, and the Signal F
> reversal returns the pre-registered 0.002.**
> *Step 1, the standing half-pass-through rule.* `CFR_obs` moved 0.510 → 0.511. Holding `p_true` fixed at
> 0.367200 forces the ratio to 0.367200/0.511 = **0.71859** [0.511 × 0.71859 = 0.367200 ✓]; holding the ratio
> fixed at 0.720 forces `p_true` to 0.511 × 0.720 = **0.367920**, i.e. a ratio of 0.720. Half-pass-through
> takes the midpoint in ratio space: (0.71859 + 0.720)/2 = 1.43859/2 = **0.719295 → 0.719** at 3 dp.
> *Step 2, the Signal F benign-branch return.* The prior's test (b) specified: "If the ratio falls below ~3.0
> **and** the stock below ~1400, treat the escalation as having peaked: return 0.002 of the notch (to ~0.722)
> and item 6 to −0.005." Both clauses hold by a wide margin (2.4347; 3-point stock 1192 and weekly mean
> 1180). The notch is therefore returned by the pre-registered **0.002**: 0.719 + 0.002 = **0.721**.
> *Named judgement on the arithmetic order.* The pre-registration wrote the target as "~0.722", which assumed
> the half-pass-through would be a no-op. It was not: `CFR_obs` rose again, independently costing 0.001. I
> apply the **+0.002 return to the post-half-pass-through value (0.719 + 0.002 = 0.721)** rather than setting
> 0.722 literally, because the two adjustments answer different questions (the CFR level vs the isolation
> queue) and both are independently earned. I considered returning 0.003 (the escalation took 0.002 + 0.003
> over two weeks and reversed in one) and did not, for the two reasons in §3.6.

p_true = CFR_obs × ratio = 0.511 × 0.721 = **0.368431**
[0.5 × 0.721 = 0.360500; 0.011 × 0.721 = 0.007931; sum = 0.368431 ✓]. (Prior 0.367200 → **+0.001231**, a
0.34% move.)

r_c = r_d × ratio = 0.806 × 0.721 = **0.581126**
[0.8 × 0.721 = 0.576800; 0.006 × 0.721 = 0.004326; sum = 0.581126 ✓].
Equivalently via the identity: r_c = 0.806 × 0.368431 / 0.511 = 0.29695539/0.511 = **0.581126**
[0.8 × 0.368431 = 0.2947448; 0.006 × 0.368431 = 0.0022106; sum = 0.2969554; 0.511 × 0.581126 = 0.2969554 ✓].
Exact agreement. Adopted **r_c = 0.581** (prior 0.580): the r_d move (0.000) plus the ratio move (+0.001,
worth +0.001 × 0.806 = +0.000806) = **+0.000806**, i.e. 0.580320 → 0.581126 ✓.

Sensitivity to `p_true`, holding r_d = 0.806 and CFR_obs = 0.511:

| p_true | r_c = 0.806·p_true/0.511 | factor |
|---|---|---|
| 0.30 | 0.241800/0.511 = **0.473** | 2.11 |
| 0.35 | 0.282100/0.511 = **0.552** | 1.81 |
| **0.368431** | **0.581** | **1.72** |
| 0.45 | 0.362700/0.511 = **0.710** | 1.41 |
| 0.511 | **0.806** | 1.24 |

[0.511 × 0.473190 = 0.241800 ✓; 0.511 × 0.552055 = 0.282100 ✓; 0.511 × 0.709785 = 0.362700 ✓]

Sensitivity to `CFR_obs`, holding r_d = 0.806 and p_true = 0.368431 (numerator 0.29695539):
CFR_obs = 0.477 → r_c = 0.29695539/0.477 = **0.623** (factor 1.61); CFR_obs = 0.545 → r_c = **0.545**
(factor 1.84). [0.477 × 0.622548 = 0.296955 ✓; 0.545 × 0.544873 = 0.296956 ✓] Span **0.078**, unchanged from
last week because the `CFR_obs` range is held at ±6.6%.

Adopted median **r_c = 0.581** — a care/access multiplier of 0.368431/0.100 = **3.68×** over the Uganda
benchmark CFR (3.67× last week), and 0.368431/0.511 = **0.721** of DRC's own confirmed-case CFR. Both sit
strictly inside the bracket set by the two in-repo anchors.

> **DRC cases: reporting rate r_c median 0.581; 90% [0.380, 0.769].** Factor median **1.72**, 90%
> [1.30, 2.63]. (Prior 0.580 / 1.72, 90% [0.374, 0.768].) **90% width 0.394 → 0.389, tails 0.201 low /
> 0.188 high** (was 0.206/0.188). Reasoning, named: the low tail was lengthened 0.198 → 0.206 (+0.008) last
> week *because of* the Signal F escalation, alongside a 0.003 median notch. This week the pre-registered
> benign branch returns **two-thirds** of that notch (0.002 of 0.003), so I return the same fraction of the
> tail addition: two-thirds of 0.008 = 0.0053 → low tail 0.206 − 0.005 = **0.201**, giving lo90 = 0.380. A
> second, independent reason points the same way: the §4.4 feasibility check at lo90 now rests on a live
> isolation stock of ~1180–1190 rather than ~1950, so the "materially larger unconfirmed pool" argument that
> supported lo90 = 0.374 a week ago has weakened. The high tail is held at **0.188**: nothing this week bears
> specifically on the upper (near-complete-ascertainment) end, the `CFR_obs` range was not narrowed (test (c)
> did not fire), and the flow family re-diverged — all reasons not to narrow the top. The dominant
> uncertainty — `p_true` between two bracketing in-repo anchors — remains roughly symmetric in r_c space,
> which is why the asymmetry stays modest.

### 4.3 Why cases and deaths differ, justified from the evidence

The missing cases are overwhelmingly **mild-to-moderate infections that never seek care, never generate an
alert, and survive** — invisible by construction, and entirely outside any channel this repository measures.
A death produces a body and a burial, and in this response is actively hunted: the **direct in-repo proof**
is the 07-22 sweep, which recovered material **1.66× deeper in deaths than in cases** proportionally (18.97%
vs 11.40% of pre-event cumulative) with an internal batch CFR of **0.678** against a running 0.4945
(**1.37×** more death-heavy): a retrospective sweep of fatal/community material. The system retrospectively
recovers missed deaths and publication gaps — it has recovered a blank **death** cell (10-30 = 5058),
absorbed an eight-day backlog, and has now confirmed seven consecutive published anchors — and it does **not**
retrospectively recover missed mild cases. Hence r_d > r_c by a wide margin throughout. This week's two
largest booking days (11-26, +87 cases/+35 deaths, batch lethality **0.402**; 11-27, +78 cases/+47 deaths on a
low-volume day) are not fatal-material sweeps, which leaves the 07-22 ordering as the only sweep evidence in
the repo.

**This week the live case-side mechanism reversed rather than deepened.** The isolation/throughput signature
(§3.6) has returned below its pre-escalation level on stock and per-case ratio, with conversion restored
above its pre-escalation value, so the case-specific penalty taken over the last two weeks is partly
returned. What has **not** changed is the structural asymmetry: ~1180 suspects held against ~480 weekly
confirmations is still a reservoir of potentially unconfirmed infection with **no death-side counterpart** —
there is no queue of bodies awaiting classification in this repository, and the one death-side queue there
ever was (suspected deaths) has been dark for 141 days and is handled separately as r_B.

This week: **r_d − r_c = 0.806 − 0.581 = 0.225** (prior 0.226), and r_d/r_c = 0.806/0.581 = **1.387263** ≈
CFR_obs/p_true = 0.511/0.368431 = **1.386962** [0.368431 × 1.386962 = 0.511000 ✓; the 0.02% discrepancy is
the 3-dp rounding of r_c, which is exactly 0.581126 → 0.806/0.581126 = 1.386963 ✓]. The gap has narrowed by
0.001, the first narrowing in two weeks, which is the expected consequence of a reversed case-side bottleneck
partly offset by a third consecutive rise in `CFR_obs`.

Second, independent reason the two differ in *interval shape*: the deaths distribution has two separately
estimable channels (r_A, r_B) whose pessimistic combination is bounded below by in-repo arithmetic and whose
optimistic combination is bounded above by the p_m floor (§4.4), so it is left-skewed (tails 0.155/0.109);
the cases distribution rests on a single unmeasurable parameter (`p_true`) that is nearly symmetric between
its two in-repo anchors, so it is near-symmetric (tails 0.201/0.188) and much wider.

### 4.4 Joint-accounting check — does the pair hang together mechanistically?

Write true deaths = confirmed deaths + (unrecorded deaths of confirmed cases, U) + (deaths among
never-confirmed cases, p_m × M_c), where M_c = C_rep(1/r_c − 1). At the anchor C_rep = 12366, D_rep = 6082.

- **At the medians:** C_true = 12366/0.581 = **21284** [0.581 × 21284 = 12366.00 ✓]; M_c = 21284 − 12366 =
  **8918**. D_true = 6082/0.806 = **7546** [0.806 × 7546 = 6082.08 ✓], missed deaths = 1464. With
  r_A = 0.966, U = 6082(1/0.966 − 1) = 6082 × 0.0351967 = **214** [6082/0.966 = 6296.1;
  6296 − 6082 = 214 ✓], leaving 1464 − 214 = 1250 deaths among 8918 missed cases → **p_m = 1250/8918 =
  0.1402** [8918 × 0.1402 = 1250.3 ✓]. A ~14.0% fatality among a never-detected stratum (mostly mild
  survivors plus a minority of unswabbed community deaths) is coherent and sits above the Uganda
  treated-cohort 0.100. Prior runs: 0.137, 0.130, 0.128, 0.128, 0.1235, 0.1345, 0.1274, 0.1362, 0.1386,
  0.1405, 0.1394, 0.1394 — **0.1402 is in family.** The prior's test (h) ("if p_m exceeds ~0.145, lower the
  ratio by 0.002") does not fire.
- **At the pessimistic tail** (r_c 0.380, r_d 0.651, r_A 0.932): C_true = 12366/0.380 = **32542**
  [0.380 × 32542 = 12365.96 ✓], M_c = **20176**; D_true = 6082/0.651 = **9343** [0.651 × 9343 = 6082.29 ✓],
  missed deaths 3261; U = 6082 × (0.068/0.932) = 6082 × 0.0729614 = **444** [6082/0.932 = 6526.8;
  6527 − 6082 = 445; take 444 ✓], leaving 2817/20176 → p_m = **0.1396** [20176 × 0.1396 = 2816.6 ✓].
  *Named note:* as last week, this sits slightly **below** the median p_m (0.1402), which is coherent: a
  scenario in which case ascertainment is much worse implies a larger, milder missed stratum, hence a lower
  fatality within it.
- **At the optimistic tail** (r_c 0.769, r_d 0.915, r_A 0.990): C_true = 12366/0.769 = **16081**
  [0.769 × 16081 = 12366.29 ✓], M_c = **3715**; D_true = 6082/0.915 = **6647** [0.915 × 6647 = 6082.01 ✓],
  missed deaths 565; U = 6082 × (0.010/0.990) = 6082 × 0.010101 = **61**, leaving 504/3715 → p_m =
  **0.1357** [3715 × 0.1357 = 504.1 ✓]. Comfortably above the in-repo floor 0.100.
  *Where would the floor bind?* Set p_m = 0.100 → deaths among missed cases = 0.100 × 3715 = **372**;
  plus U = 61 → missed deaths 433 → D_true = 6082 + 433 = 6515 → r_d = 6082/6515 = **0.9335**
  [6515 × 0.9335 = 6081.7 ✓]. The binding point is r_d hi90 ≈ **0.934**, and this week's **0.915 sits 0.019
  inside it** (0.017 last week). The floor is **not** binding this run.
- **Consistency of `p_true` with the corrected totals:** D_true/C_true = 7546/21284 = **0.354538**
  [21284 × 0.354538 = 7546.0 ✓]; multiplied by the censoring ratio CFR_obs/crude =
  0.511/0.491832 = **1.038970** [0.491832 × 1.038970 = 0.491832 + 0.019168 = 0.511000 ✓] gives
  0.354538 × 1.038970 = 0.354538 + 0.013816 = **0.368354** ≈ the adopted p_true **0.368431** (to 0.00008) ✓.
  The corrected totals and the CFR-gap identity are mutually consistent.
- **Feasibility against the pending pool (the main brake on the low tail):** 8918 missed cases against the
  last *published* queue of 13393 (08-04) = **66.6%** [13393 × 0.666 = 8919.7 ✓]; against the extrapolated
  queue at the anchor (41719, §3.6) = **21.4%** [41719 × 0.2138 = 8919.5 ✓], in family with 21.3/21.4/21.5%
  in the three prior runs. At the 5th percentile (r_c 0.380): 20176/41719 = **48.4%**
  [41719 × 0.4836 = 20175 ✓]; at the 95th (r_c 0.769): 3715/41719 = **8.9%**. Roughly a fifth of a pool under
  active investigation being genuine unconfirmed Ebola is plausible; **just under half is a real stretch —
  which is why lo90 sits at 0.380 and not lower.** The largest group of missed cases (mild infections that
  never generate an alert) never enters the pool at all, which is what makes the median feasible.
  *Qualitative corroboration for moving lo90 back up 0.374 → 0.380:* the live isolation stock fell from a
  3-point 1946 to a 3-point 1192 (weekly mean −35.7%) with conversion up 70%, i.e. the unconfirmed held pool
  is now materially **smaller** than a week ago — so the same ~48% feasibility share now supports a slightly
  higher r_c than it did a week ago. This is the exact mirror of last week's argument for moving it down.

### 4.5 Quantile construction — how the 19 CSV columns were produced

One distribution per metric for the **reporting rate**; the other two quantities are exact monotone
transforms (`underreporting_rate` = 1 − r with the bounds swapped; `underreporting_factor` = 1/r with the
bounds swapped).

Each reporting-rate distribution is a two-piece normal on the median, with each side's scale fixed by its
90% bound: σ = (tail width)/1.6449. Standard-normal z-values used: 1.6449 (5/95), 1.2816 (10/90), 1.0364
(15/85), 0.8416 (20/80), 0.6745 (25/75), 0.5244 (30/70), 0.3853 (35/65), 0.2533 (40/60), 0.1257 (45/55).

**Deaths:** m = 0.806; lower tail 0.155 → σ_L = 0.155/1.6449 = **0.094231**
[1.6449 × 0.094231 = 0.094231 + 0.6449 × 0.094231 (= 0.0607696) = 0.1550006 ≈ 0.155 ✓]; upper tail 0.109 →
σ_U = 0.109/1.6449 = **0.066265** [1.6449 × 0.066265 = 0.066265 + 0.6449 × 0.066265 (= 0.0427343) =
0.1089993 ≈ 0.109 ✓].

Lower offsets (subtracted from 0.806), each worked by hand:
- 1.2816 σ_L = 0.094231 + 0.0263847 + 0.0001508 = **0.1207665** → 0.806 − 0.120766 = 0.685234 → **0.685**
- 1.0364 σ_L = 0.094231 + 0.0034300 = **0.0976610** → 0.708339 → **0.708**
- 0.8416 σ_L = 0.0753848 + 0.0037692 + 0.0001508 = **0.0793048** → 0.726695 → **0.727**
- 0.6745 σ_L = 0.0565386 + 0.0065962 + 0.0003769 + 0.0000471 = **0.0635588** → 0.742441 → **0.742**
- 0.5244 σ_L = 0.0471155 + 0.0018846 + 0.0003769 + 0.0000377 = **0.0494147** → 0.756585 → **0.757**
- 0.3853 σ_L = 0.0282693 + 0.0075385 + 0.0004712 + 0.0000283 = **0.0363073** → 0.769693 → **0.770**
- 0.2533 σ_L = 0.0235578 + 0.0002827 + 0.0000283 = **0.0238688** → 0.782131 → **0.782**
- 0.1257 σ_L = 0.0113077 + 0.0004712 + 0.0000660 = **0.0118449** → 0.794155 → **0.794**
- 1.6449 σ_L = 0.155 → **0.651**

Upper offsets (added to 0.806):
- 0.1257 σ_U = 0.0079518 + 0.0003313 + 0.0000464 = **0.0083295** → 0.814330 → **0.814**
- 0.2533 σ_U = 0.0165663 + 0.0001988 + 0.0000199 = **0.0167850** → 0.822785 → **0.823**
- 0.3853 σ_U = 0.0198795 + 0.0053012 + 0.0003313 + 0.0000199 = **0.0255319** → 0.831532 → **0.832**
- 0.5244 σ_U = 0.0331325 + 0.0013253 + 0.0002651 + 0.0000265 = **0.0347494** → 0.840749 → **0.841**
- 0.6745 σ_U = 0.0397590 + 0.0046386 + 0.0002651 + 0.0000331 = **0.0446958** → 0.850696 → **0.851**
- 0.8416 σ_U = 0.0530120 + 0.0026506 + 0.0001060 = **0.0557686** → 0.861769 → **0.862**
- 1.0364 σ_U = 0.066265 + 0.0024121 = **0.0686771** → 0.874677 → **0.875**
- 1.2816 σ_U = 0.066265 + 0.0185542 + 0.0001060 = **0.0849252** → 0.890925 → **0.891**
- 1.6449 σ_U = 0.109 → **0.915**

**Cases:** m = 0.581; lower tail 0.201 → σ_L = 0.201/1.6449 = **0.122196**
[1.6449 × 0.122196 = 0.122196 + 0.6449 × 0.122196 (= 0.0788042) = 0.2010002 ≈ 0.201 ✓]; upper tail 0.188 →
σ_U = 0.188/1.6449 = **0.114293** [1.6449 × 0.114293 = 0.114293 + 0.6449 × 0.114293 (= 0.0737076) =
0.1880006 ≈ 0.188 ✓].

Lower offsets (subtracted from 0.581):
- 1.2816 σ_L = 0.122196 + 0.0342149 + 0.0001955 = **0.1566064** → 0.581 − 0.156606 = 0.424394 → **0.424**
- 1.0364 σ_L = 0.122196 + 0.0044479 = **0.1266439** → 0.454356 → **0.454**
- 0.8416 σ_L = 0.0977568 + 0.0048878 + 0.0001955 = **0.1028401** → 0.478160 → **0.478**
- 0.6745 σ_L = 0.0733176 + 0.0085537 + 0.0004888 + 0.0000611 = **0.0824212** → 0.498579 → **0.499**
- 0.5244 σ_L = 0.0610980 + 0.0024439 + 0.0004888 + 0.0000489 = **0.0640796** → 0.516920 → **0.517**
- 0.3853 σ_L = 0.0366588 + 0.0097757 + 0.0006110 + 0.0000367 = **0.0470822** → 0.533918 → **0.534**
- 0.2533 σ_L = 0.0305490 + 0.0003666 + 0.0000367 = **0.0309523** → 0.550048 → **0.550**
- 0.1257 σ_L = 0.0146635 + 0.0006110 + 0.0000855 = **0.0153600** → 0.565640 → **0.566**
- 1.6449 σ_L = 0.201 → **0.380**

Upper offsets (added to 0.581):
- 0.1257 σ_U = 0.0137152 + 0.0005715 + 0.0000800 = **0.0143667** → 0.595367 → **0.595**
- 0.2533 σ_U = 0.0285733 + 0.0003429 + 0.0000343 = **0.0289505** → 0.609950 → **0.610**
- 0.3853 σ_U = 0.0342879 + 0.0091434 + 0.0005715 + 0.0000343 = **0.0440371** → 0.625037 → **0.625**
- 0.5244 σ_U = 0.0571465 + 0.0022859 + 0.0004572 + 0.0000457 = **0.0599353** → 0.640935 → **0.641**
- 0.6745 σ_U = 0.0685758 + 0.0080005 + 0.0004572 + 0.0000571 = **0.0770906** → 0.658091 → **0.658**
- 0.8416 σ_U = 0.0914344 + 0.0045717 + 0.0001829 = **0.0961890** → 0.677189 → **0.677**
- 1.0364 σ_U = 0.114293 + 0.0041603 = **0.1184533** → 0.699453 → **0.699**
- 1.2816 σ_U = 0.114293 + 0.0320020 + 0.0001829 = **0.1464779** → 0.727478 → **0.727**
- 1.6449 σ_U = 0.188 → **0.769**

Factor values, each computed by hand as 1/r — **deaths**: 1/0.915 = 1.09290 → 1.09; 1/0.891 = 1.12233 →
1.12; 1/0.875 = 1.14286 → 1.14; 1/0.862 = 1.16009 → 1.16; 1/0.851 = 1.17509 → 1.18; 1/0.841 = 1.18906 →
1.19; 1/0.832 = 1.20192 → 1.20; 1/0.823 = 1.21507 → 1.22; 1/0.814 = 1.22850 → 1.23; 1/0.806 = 1.24069 →
1.24; 1/0.794 = 1.25945 → 1.26; 1/0.782 = 1.27877 → 1.28; 1/0.770 = 1.29870 → 1.30; 1/0.757 = 1.32100 →
1.32; 1/0.742 = 1.34771 → 1.35; 1/0.727 = 1.37551 → 1.38; 1/0.708 = 1.41243 → 1.41; 1/0.685 = 1.45985 →
1.46; 1/0.651 = 1.53610 → 1.54.
**Cases**: 1/0.769 = 1.30039 → 1.30; 1/0.727 = 1.37551 → 1.38; 1/0.699 = 1.43062 → 1.43; 1/0.677 = 1.47710
→ 1.48; 1/0.658 = 1.51976 → 1.52; 1/0.641 = 1.56006 → 1.56; 1/0.625 = 1.60000 → 1.60; 1/0.610 = 1.63934 →
1.64; 1/0.595 = 1.68067 → 1.68; 1/0.581 = 1.72117 → 1.72; 1/0.566 = 1.76678 → 1.77; 1/0.550 = 1.81818 →
1.82; 1/0.534 = 1.87266 → 1.87; 1/0.517 = 1.93424 → 1.93; 1/0.499 = 2.00401 → 2.00; 1/0.478 = 2.09205 →
2.09; 1/0.454 = 2.20264 → 2.20; 1/0.424 = 2.35849 → 2.36; 1/0.380 = 2.63158 → 2.63.

---

## 5. Implied corrected DRC totals (context only; the CSV reports rates/factors)

- **Cases:** 12366 / 0.581 = **~21,284** (90%: 12366/0.769 = **16,081** to 12366/0.380 = **32,542**)
- **Deaths:** 6082 / 0.806 = **~7,546** (90%: 6082/0.915 = **6,647** to 6082/0.651 = **9,343**)
- Implied crude (still right-censored) true CFR = 7546/21284 = **0.3545**; de-censored × 1.038970 =
  **0.3684** ≈ `p_true` **0.3684** ✓ (§4.4).

These are context figures for the reasoning file only; **no count is written to the CSV**.

---

## 6. Distinctions the reader must keep straight

- This is the **permanent** undercount (never captured, *including* reports that arrive late), **not**
  backfill. The companion `*_future-underreporting` runs estimate the recoverable share; nothing from them
  enters these medians.
- **The §3.4 no-outcome stock (2863 cases, 23.15%) is overwhelmingly *pending*, not *lost*.** The §3.4
  cross-check shows the whole stock is exactly accounted for by expected-but-not-yet-booked outcomes
  (237 deaths + 2626 recoveries), so delay is not read as underreporting anywhere in this file. Equivalently,
  the elevated apparent CFR is interpreted only after allowing for deaths among recent cases that have not
  yet occurred or been booked.
- **Death booking ran *ahead* of the lagged case cohort for a third week** (307 booked vs ~289 expected;
  de-lagged flow 0.5470 and two-week 0.5458 against a cohort level 0.5116). This is catch-up on delay inside
  a 237-death pending allowance, not evidence about permanent loss.
- **The isolation reversal is not read as a four-week signal of anything.** It is used here only as evidence
  about *ascertainment*: a smaller pool of held-but-unconfirmed suspects per confirmed case with restored
  conversion. The pre-registered response (return 0.002 of the ratio notch, item 6 to −0.005, shorten the
  cases low tail) is taken, and no more.
- **2026-11-02 still has no row at all.** This is a missing report date, not a missing value: the cumulative
  levels at 11-03 carry its accrual. It is debited for provenance but changes no level, and it removes no
  window from this week's diagnostics (all T−7 pairs needed exist).
- **The "4" and "2" on sitreps N°146/N°147 (10-07, 10-08), the "36" on N°166 (10-27), the 10-30 parsed
  deaths 5372, the 10-11 parsed 9065, and the 11-06 parser values 10879/2935, are parse fragments or
  rendering differences, not data points.** They were dropped or overridden; 10-07/10-08 remain permanently
  absent from the daily series on both primary metrics.
- **The 11-29 sitrep PDF filename contains `corrige_VF`.** No value in the series changed and
  `outdated_INSP_reports.csv` records no republication; the string is noted and relied on nowhere.
- Signal C (07-22 sweep) measures the **total current** gap, most of which is recoverable; it stays demoted
  to direction-and-ordering, because its linear extrapolation (154% of the death stock held at 130 days) is
  impossible.
- Nothing here is a forecast of counts, of the epidemic regime (the +5.1% case and +1.6% death 3-point moves
  in §3.1 are discussed **only** as evidence about *ascertainment* and about the bias direction of the CFR
  estimators), or of cross-border spillover.
- No operational biological, laboratory, clinical or protocol material was sought, retrieved, restated or
  reconstructed; only population-level surveillance aggregates were used.

---

## 7. What changed versus the 2026-11-24 prior, and why

**Scoring the prior's eight pre-registered tests** (its §8 item 13). This week's data resolves all eight.

| prior test | outcome this week | what I did about it |
|---|---|---|
| **(a)** "If the mirror advances past 11-20 and continues to carry **11762/5775** unchanged, take ~+0.001 on r_d and narrow the deaths 90% width to ~0.262; if it revises the 11-20 cases or deaths value, re-derive every level and widen the deaths width back to ~0.290." | **Fires favourably, in full.** Mirror `latest_date` 2026-11-20 → **2026-11-29**; the series still reads 11762/5775 at 11-20; no conflict entry for 11-21 … 11-29. Seventh consecutive confirmed anchor. | **+0.001 taken** (§4.1 item 2); **deaths 90% width 0.266 → 0.264**, a **half-step** rather than the pre-registered 0.262 — reason named in §4.1: outcome booking turned negative on both normalisations and the flow family re-diverged, and neither the r_A nor the r_B bracket narrowed. Item 1 raised +0.004 → **+0.005** (anchor 4 d → **2 d**, nine complete dated rows). |
| **(b)** "If the 3-point per-case ratio stays above ~4.0 **and** throughput stays below ~0.25 for a third week, deepen the ratio notch a further 0.003 (to ~0.717) and lengthen the cases low tail to ~0.216. If the ratio falls below ~3.0 **and** the stock below ~1400, treat the escalation as having peaked: return 0.002 of the notch (to ~0.722) and item 6 to −0.005. If between, hold both." | **Benign branch fires, both clauses, by a wide margin.** Ratio 4.1877 → **2.4347** (< 3.0); 3-point stock 1945.67 → **1192.00** and weekly mean **1180.00** (both < 1400). Throughput also recovered **+70.0% to 0.4110**, above the pre-escalation level; volatility fell to 1.143×. | **0.002 of the notch returned** → ratio **0.721** (applied to the post-half-pass-through 0.719; see §4.2 for why not 0.722 literally); **item 6 −0.006 → −0.005**; **cases low tail shortened 0.206 → 0.201, giving lo90 = 0.380** (two-thirds of the 0.008 added last week, matching the two-thirds of the notch returned). |
| **(c)** "If `CFR_obs` rises a third consecutive week to ~0.513 or above at L=7, stop damping it with the half-pass-through rule and pass the whole move into the ratio; if L=7 falls back below ~0.508, pass the whole move the other way." | **Fires on neither branch.** L=7 = **0.511550** — a third consecutive rise, but below 0.513 and above 0.508. | **Half-pass-through applied as usual** (eighth application): ratio 0.720 → 0.719 on the `CFR_obs` move 0.510 → 0.511 (§4.2). The prior's *other* test (c) clause (bracket < 0.010 **and** de-lagged in [0.49, 0.53]) also fails — bracket **0.0390**, de-lagged **0.5470** — so the **`CFR_obs` range is held at ±6.6%** → [0.477, 0.545] and the cases width was not narrowed on that account. |
| **(d)** "If the no-outcome share falls below ~22.8% with outcome booking positive on **both** normalisations **and** the death leg positive, r_A goes to ~0.969; if it rises back above 23.9%, r_A returns to 0.964." | **Fires on neither branch.** Share **23.152%** — below 23.9%, above 22.8%. Outcome booking was **−10.6%** (negative on both normalisations, which coincide exactly at 9/9 report dates), and the death leg was −1.1%. | **r_A held at 0.966**, bracket held at **0.932–0.990** (unaccounted bracket held at 0–8.0%, working centre 3.6%). The booking reversal is carried as a directional cut, **item 5 +0.003 → +0.001** (§4.1), not as a move in r_A's level, because the no-outcome *level* — what the bracket is built on — still improved. |
| **(e)** "If 11-02 is backfilled, reduce item 4 to −0.004; if a second whole date goes missing, raise it to −0.006; if 10-07/10-08 are ever filled, reduce it to −0.003." | **Fires on no branch.** 11-02 not backfilled; no second date missing (9 of 9 present); 10-07/10-08 still blank. | **Item 4 held at −0.005.** |
| **(f)** "If a correction/republication event fires (a 6th row in `outdated_INSP_reports.csv`), restore item 10 to +0.002 and re-open the diffuse-capture reading." | **Does not fire.** File unchanged at 5 rows, newest 2026-10-05, **55 days** old. (The `corrige_VF` string in the 11-29 PDF filename is not a republication event and changed no value.) | **Item 10 held at 0.000**; the diffuse-capture reading stays closed. |
| **(g)** "If any suspected-case, suspected-death or under-investigation value is published for the first time since July/August, re-derive r_B from the new data rather than from the frozen July calibration, and re-set the queue feasibility check on the observed value." | **Does not fire.** Suspected deaths still 07-11 (**141 days**); suspected cases / queue still 08-04 (**117 days**). | r_B still derived from the frozen July calibration (06-30 = 438 re-verified this run) and **held at 0.807**; the queue feasibility check still uses the +242.1/day extrapolation (41719), flagged as extrapolation (§4.4). |
| **(h)** "If p_m at the medians exceeds ~0.145, lower the ratio by 0.002 rather than raising r_d." | **Does not fire.** p_m at the medians = **0.1402**, below 0.145. | No action. |

**Were the prior's medians and intervals right?** This week's medians sit essentially on top of them: deaths
0.806 vs 0.806 (the 50th percentile of the prior deaths distribution), cases 0.581 vs 0.580 (the ~52nd).
**The prior's most consequential open judgement — its §8 item 2, "the isolation bottleneck is confirmed but
unexplained" — has now been resolved against the pessimistic reading it adopted.** The prior wrote: "if it
reflects an expanded response footprint detaining more low-risk contacts, part of the 0.005 taken from r_c
over two weeks should be returned." The stock has fallen below its pre-escalation level with conversion
restored above its pre-escalation value, which is exactly that branch; the pre-registered 0.002 has been
returned, and the remaining 0.003 is retained pending a second week at the new level. The prior's other
standing call — keeping the growth-invariant cohort estimator as the arbiter rather than chasing the flow
family — is vindicated again: the de-lagged flow estimator has now swung 0.4374 → 0.5408 → 0.5388 → 0.5470
while L=7 moved 0.5107 → 0.5116.

The nine-week r_d track is 0.819 → 0.808 → 0.807 → 0.804 → 0.807 → 0.806 → **0.806**: a slow,
small-amplitude drift with no trend. The r_c track is 0.585 → 0.584 → 0.584 → 0.580 → **0.581**: last week's
0.004 fall was the only move of more than 0.001 in five weeks, and a fifth of it has now been returned.

| quantity | prior (anchor 2026-11-20) | this run (anchor 2026-11-29) | dominant reason |
|---|---|---|---|
| Anchor | 11-20, 11762 / 5775, 4 days old, mirror-sourced | **11-29, 12366 / 6082**, **2 days old**, **mirror-sourced (3rd week)** | Mirror advanced 9 days |
| Data-quality regime | mirror to 11-20; 11-14 carried unchanged; no new conflict; 11-02 absent | **mirror to 11-29; 11-20 carried unchanged (7th confirmation); NO new conflict; 11-02 still absent** | Provenance strongest of the run |
| Report-date completeness | 6 report dates (11-15 … 11-20), complete | **9 report dates (11-21 … 11-29), complete** | Longest clean window of the run |
| Epidemic regime (as ascertainment evidence only) | cases +3.9%, deaths +2.9% (3-point) | **cases +5.1%, deaths +1.6%** | Case incidence accelerating faster than deaths |
| DRC `CFR_obs` | 0.510, range [0.476, 0.544] (±6.6%) | **0.511**, range **[0.477, 0.545]** (±6.6% held) | L-scan rose +0.00087 at L=7 for a third week; test (c) did not fire, so the range was not narrowed |
| Flow-vs-cohort bracket | 0.013204 (de-lagged 0.028 above cohort) | **0.039034** (de-lagged 0.035 above cohort) | Re-divergence after three weeks of convergence |
| L-scan residual vs lag mechanics | −0.000009 (death-accrual form) | **+0.000042** (exact denominator-shift form; the death-accrual form would give −0.001011) | Formula clarified in §3.2; no lag debit either way on the exact form |
| DRC r_A | 0.966, bracket 0.932–0.990 | **0.966** (held), bracket **0.932–0.990** (held) | Level improved a third week; booking momentum reversed; test (d) fired on neither branch |
| DRC r_B | 0.807 (held) | **0.807** (held) | 9 more dark days (**141**); stretch 1.438× → 1.421×; nothing published |
| Overlap credit | +0.035 (loss centre 3.4%) | **+0.035** (loss centre 3.4%) | r_A unchanged |
| Net directional push on r_d | −0.009 | **−0.009** | Item 1 +0.001, item 5 −0.002, item 6 +0.001 — exact cancellation |
| DRC deaths r_d | 0.806 (1.24), 90% [0.650, 0.916] | **0.806 (1.24), 90% [0.651, 0.915]** | 0.966 × 0.807 + 0.035 = 0.814562; net directional −0.009 → 0.805562 → **0.806** |
| DRC cases r_c | 0.580 (1.72), 90% [0.374, 0.768] | **0.581 (1.72), 90% [0.380, 0.769]** | Identity r_c = r_d × ratio with the **ratio 0.720 → 0.721** (half-pass-through −0.001 on the `CFR_obs` rise; Signal F benign return +0.002). p_true 0.367200 → **0.368431** |
| Metric gap | r_d − r_c = 0.226 | **0.225** (r_d/r_c = **1.387**) | First narrowing in two weeks; reversed case-side bottleneck partly offset by the third `CFR_obs` rise |
| Intervals | cases 0.394 (0.206/0.188); deaths 0.266 (0.156/0.110) | **cases 0.389 (0.201/0.188); deaths 0.264 (0.155/0.109)** | Deaths narrowed a half-step on fired test (a), stopped short of the pre-registered 0.262 for the register/flow reversals; cases low tail shortened on the fired benign branch of test (b) to lo90 = 0.380. Deaths hi90 0.915 is 0.019 inside the p_m floor (binding ≈ 0.934) |
| Dark-channel clocks | suspected deaths 132 d; queue 108 d; sweep 121 d; corrections 46 d | **141 d / 117 d / 130 d / 55 d** | Nine more days on each |
| p_m (joint-accounting coherence) | 0.1394 | **0.1402** | In family (0.1235 … 0.1405) |
| Isolation per-case 3-point ratio | 4.1877 (+32.2%); throughput 0.2417 (−26.0%) | **2.4347 (−41.9%)**; throughput **0.4110 (+70.0%)**; max/min **1.143×** | The week's dominant finding: full reversal |

**Method discipline.** The core method (de-lagged `CFR_obs` + CFR-gap identity + joint-accounting check +
queue feasibility + two-piece-normal quantiles) is **unchanged** from the eighteen prior runs, so the series
remains directly comparable. The half-pass-through rule is applied for the eighth time (returning −0.001).
The oscillation-damping rule was applied to item 6 on magnitude only. The one methodological refinement is
the **exact denominator-shift form** of the L-scan mechanical prediction (§3.2), which is reported alongside
the prior's approximate death-accrual form so the two are comparable; it changes no CSV value. No diagnostic
was removed or added. All eight pre-registered tests were scored explicitly.

---

## 8. Main uncertainties

1. **`p_true` for DRC remains the dominant uncertainty for the case row.** Not measurable in-repo;
   interpolated between two in-repo anchors (Uganda 2/20 = 0.100 and DRC's own confirmed-case CFR 0.511).
   Everything in the case row scales with it: p_true = 0.30 → factor 2.11; p_true = 0.45 → factor 1.41. The
   implied 90% band on p_true from my paired tails is 0.511 × (0.380/0.651) = **0.298** to
   0.511 × (0.769/0.915) = **0.429** [0.380/0.651 = 0.583717 ✓; 0.769/0.915 = 0.840437 ✓]; its lower edge
   has moved slightly back up this week, so the two in-repo anchors remain contiguous but not overlapping.
2. **The isolation column has now moved ~±40% in both directions within three weeks.** Three weeks ago the
   3-point stock was 1425, then 1946, now 1192; the per-case ratio 3.17 → 4.19 → 2.43. The repository shows
   the *what* and nothing of the *why*. I have returned only the pre-registered 0.002 of the 0.005 taken on
   the way up; if the new lower level holds for a second week the remaining 0.003 should come back, and if
   the stock surges again it should not. **This is the single biggest open question in this file.**
3. **`CFR_obs` has now risen for three consecutive weeks** (0.508 → 0.510 → 0.511, L=7 0.5093 → 0.5107 →
   0.5116). Each step is small and damped by half-pass-through, but the cumulative direction is the cleanest
   in-repo signal that mild cases are being missed at a slowly increasing rate. The prior's threshold for
   abandoning the damping (L=7 ≥ 0.513) was not reached.
4. **The register's level and momentum now disagree.** The no-outcome share improved a third week (23.15%)
   while outcome booking fell 10.6% against confirmations +4.3% and the interpolated vanishing window resumed
   lengthening (+1.92 d) even though the direct stock/rate ratio was flat (42.70 → 42.66 d). I held r_A and
   cut the directional credit; if booking stays negative for a second week with the share stalling, r_A
   should come down.
5. **Gaps are static rather than growing, but none have cleared.** 10-07/10-08 carry no cases or deaths 53
   days on; 10-15, 10-20, 10-22, 10-23 are permanently parser-only; 11-02 is still wholly absent. No
   cumulative level is affected, but a reporting system that silently drops days can drop other things.
6. **r_A's whole 0.932–0.990 bracket turns on the unobserved mean confirmation→outcome-recording lag:** at
   21 days it implies 12.0% unaccounted, at 28 days 8.3%, at ~42.5 days none.
7. **The flow family re-diverged to a 0.039 bracket** after three weeks of convergence, with the de-lagged
   reading 0.035 above the cohort level for a second consecutive week. I read this as death booking catching
   up on delay (307 booked vs ~289 expected, inside a 237-death pending allowance), but a persistent
   above-cohort de-lagged reading could instead mean the effective lag is longer than 7 days, which would
   lower `CFR_obs` and raise r_c.
8. **p_m is stable but high** (0.1402; family 0.1235 … 0.1405). It is comfortably above the Uganda floor of
   0.100, but a never-detected stratum with ~14% fatality is already a strong assumption about how much
   community death is missed. Note the tail inversion in §4.4 (pessimistic-tail p_m 0.1396 sits just below
   the median 0.1402).
9. **Three surveillance channels remain dark.** Alert inflow and the investigation queue stop at 08-04
   (**117** days); suspected deaths stop at 07-11 (**141** days). The queue figure used in §4.4's feasibility
   check (41719) is an **extrapolation** at +242.1/day, not an observation — and at the case lo90 it implies
   48.4% of that pool is genuine unconfirmed Ebola, which is the binding reason lo90 is not lower.
10. **The suspected-death column is ambiguous** (non-monotone, so a periodic count). Stock reading → r ≈
    0.941; flow reading → 0.690–0.807. It is the widest single input to the deaths interval (span 0.251) and
    has not been published for 141 days.
11. **No in-repo measurement of community-death share, unsafe-burial rate, abscondments, refusals,
    insecure-zone coverage, lab turnaround, DRC contact-follow-up completeness, care-seeking barriers or
    vaccination.** Confirmed by grep across `data/` (0 matches, 0 files). Handled by widening intervals, not
    by shifting medians. This is the largest structural data gap and the reason the deaths low tail (0.155)
    is longer than its high tail (0.109).
12. **Nature of the 07-22 jump is still unresolved.** If it was a definition change folding probable deaths
    into the confirmed total, then current deaths already include probable deaths and r_d is nearer 0.94 —
    above this run's hi90 of 0.915 and just above the p_m-floor binding point of 0.934.
13. **The Uganda benchmark is coarse and 124 days stale** (as-of 2026-07-28; 3 + 31 + 30 + 31 + 29 = 124 days
    to the anchor, 126 to `forecast_date`). With n = 20 it gives only a floor for `p_true`, and it is derived
    from a treated, 15/20-imported/screen-detected cohort, so it understates community lethality by an
    unknown amount. It is **not binding** this run (deaths hi90 0.915 against a binding point of 0.934).
14. **Stated tests for next week.**
    (a) If the mirror advances past 11-29 and continues to carry **12366/6082** unchanged, take ~+0.001 on
    r_d and narrow the deaths 90% width to ~0.260; **if it revises the 11-29 cases or deaths value, re-derive
    every level and widen the deaths width back to ~0.290.**
    (b) **Isolation, fourth reading — the decisive one.** If the 3-point per-case ratio stays below ~3.0
    **and** the 3-point stock below ~1400 for a second consecutive week, treat the escalation as a closed
    transient: return the remaining **0.003** of the notch (ratio to ~0.724) and item 6 to −0.004, and
    shorten the cases low tail to ~0.198. If the ratio returns above ~4.0 **and** throughput falls below
    ~0.25, re-open the bottleneck reading: re-take the 0.002 (ratio to ~0.719) and item 6 to −0.006. If
    between, hold both.
    (c) If `CFR_obs` rises a **fourth** consecutive week to ~0.513 or above at L=7, stop damping it with the
    half-pass-through rule and pass the whole move into the ratio (more missed mild cases); if L=7 falls back
    below ~0.509, pass the whole move the other way.
    (d) If outcome booking is negative on **both** normalisations for a second consecutive week **and** the
    no-outcome share stalls above ~23.0%, lower r_A to ~0.964 and item 5 to 0.000. If the share falls below
    ~22.8% with booking positive on both normalisations and the death leg positive, r_A goes to ~0.969.
    (e) If 11-02 is backfilled, reduce item 4 to −0.004; if a second whole date goes missing, raise it to
    −0.006; if 10-07/10-08 are ever filled, reduce it to −0.003.
    (f) If a correction/republication event fires (a 6th row in `outdated_INSP_reports.csv`), restore item 10
    to +0.002 and re-open the diffuse-capture reading.
    (g) If any suspected-case, suspected-death or under-investigation value is published for the first time
    since July/August, **re-derive r_B from the new data rather than from the frozen July calibration**, and
    re-set the queue feasibility check on the observed value instead of the +242.1/day extrapolation.
    (h) If p_m at the medians exceeds ~0.145, lower the ratio by 0.002 rather than raising r_d.
    (i) If the de-lagged flow CFR stays ≥0.035 above the L=7 cohort level for a **third** consecutive week
    while deaths booked exceed the lagged-cohort expectation, treat the effective lag as longer than 7 days:
    re-base `CFR_obs` on the L=8 family rather than L=7 (which would lower `CFR_obs` and raise r_c).

---

## 9. Self-check performed

- **Ranges.** Every row: `reporting_rate` ∈ (0,1] (min 0.380, max 0.915); `underreporting_rate` ∈ [0,1)
  (min 0.085, max 0.620); `underreporting_factor` ≥ 1 (min 1.09, max 2.63). **Pass.**
- **Coherence — the three quantities per metric are the same distribution under the stated transforms, at
  the median and at every one of the 18 bounds**, with the bounds swapped (`underreporting_rate` lo90 =
  1 − `reporting_rate` hi90; `underreporting_factor` hi90 = 1/`reporting_rate` lo90):
  - **DRC cases**, r → 1−r: 0.769→0.231, 0.727→0.273, 0.699→0.301, 0.677→0.323, 0.658→0.342, 0.641→0.359,
    0.625→0.375, 0.610→0.390, 0.595→0.405, **0.581→0.419**, 0.566→0.434, 0.550→0.450, 0.534→0.466,
    0.517→0.483, 0.499→0.501, 0.478→0.522, 0.454→0.546, 0.424→0.576, 0.380→0.620 ✓
    r → 1/r (2 dp): 1.30, 1.38, 1.43, 1.48, 1.52, 1.56, 1.60, 1.64, 1.68, **1.72**, 1.77, 1.82, 1.87, 1.93,
    2.00, 2.09, 2.20, 2.36, 2.63 — each verified by hand in §4.5 ✓
  - **DRC deaths**, r → 1−r: 0.915→0.085, 0.891→0.109, 0.875→0.125, 0.862→0.138, 0.851→0.149, 0.841→0.159,
    0.832→0.168, 0.823→0.177, 0.814→0.186, **0.806→0.194**, 0.794→0.206, 0.782→0.218, 0.770→0.230,
    0.757→0.243, 0.742→0.258, 0.727→0.273, 0.708→0.292, 0.685→0.315, 0.651→0.349 ✓
    r → 1/r (2 dp): 1.09, 1.12, 1.14, 1.16, 1.18, 1.19, 1.20, 1.22, 1.23, **1.24**, 1.26, 1.28, 1.30, 1.32,
    1.35, 1.38, 1.41, 1.46, 1.54 — each verified by hand in §4.5 ✓
  **Pass** (within 2-dp / 3-dp rounding).
- **Ordering** `lo90 ≤ lo80 ≤ lo70 ≤ lo60 ≤ lo50 ≤ lo40 ≤ lo30 ≤ lo20 ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90`
  checked on all 6 rows in each quantity's own orientation. **Pass.**
- **Case/death differences justified from the evidence** — §4.3: the 07-22 sweep is 1.66× deeper in deaths
  than cases and 1.37× more death-heavy internally; the correction machinery recovers deaths and publication
  gaps (a blank death cell, an eight-day backlog, seven consecutive confirmed anchors) and does not recover
  mild cases; missing cases are mild survivors outside every measured channel; and the case-side isolation
  queue (~1180 suspects held against ~480 weekly confirmations) has no death-side counterpart.
  r_d − r_c = 0.225; the interval *shapes* also differ (deaths left-skewed on two bounded channels with a
  p_m-floor cap above; cases near-symmetric on one unmeasurable parameter, with a low-side tilt partly
  unwound this week). **Pass.**
- **Row count and header.** 6 data rows (1 country × 2 metrics × 3 quantities); header exactly
  `forecast_date,anchor_date,country,metric,quantity,lo90,lo80,lo70,lo60,lo50,lo40,lo30,lo20,lo10,median,hi10,hi20,hi30,hi40,hi50,hi60,hi70,hi80,hi90`;
  **no** `horizon` or `days_from_anchor` column; `country` = `DRC` on every row; rates to 3 dp, factors to
  2 dp; `anchor_date` = 2026-11-29 on every row; `forecast_date` = 2026-12-01. **Pass.**
- **Traceability.** Every CSV value traces to §4.1 (deaths median), §4.2 (cases median) and §4.5 (quantile
  construction, all offsets and reciprocals worked by hand). Every current-outbreak figure traces to
  `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`,
  `data/processed/outdated_INSP_reports.csv`,
  `data/processed/uganda/numerical_data_uganda_numerical_values.csv` (benchmark only), or the in-repo prior
  reasoning file. The DRC series in `data/processed/` is the reference for all counts; the in-repo figures
  that disagree with it (the retained parser values 5372 at 10-30, 10879/2935 at 11-06, 9065 at 10-11, 36 at
  10-27, and the "4"/"2" fragments) are identified in §1.1 and §6, resolved in favour of the series, and
  used nowhere. No external or remembered outbreak number is used; the only CFR benchmark is derived in-repo
  and labelled in §4.2. **Pass.**
- **No code executed; all arithmetic done by hand and shown inline.** **Pass.**
- **No file overwritten:** `forecasts/underreporting/2026-12-01.csv` and
  `reasoning/2026-12-01_underreporting.md` did not previously exist (glob verified), so no `_v2` suffix was
  required. No other file was created or modified; nothing was committed to git. **Pass.**
- **Safety boundary:** only population-level surveillance aggregates and epidemiological summaries were read;
  no laboratory, diagnostic, sample-handling, pathogen-handling, clinical-treatment, dosing or
  experimental-protocol content was sought, used, restated or reconstructed, and none was supplied from
  memory or analogy. The one file that could plausibly have contained operational detail
  (`README_bdbv2026_mobility_data.md`) was checked at the dataset-inventory level only and not used.
  **Pass.**
