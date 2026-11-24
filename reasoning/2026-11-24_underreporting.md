# Current-underreporting nowcast — 2026 Bundibugyo Ebola outbreak, **DRC only**

**forecast_date:** 2026-11-24 (pipeline runtime contract)
**Information cutoff:** 2026-11-24T06:00:00Z — nothing published after this is used.
**Type:** present-state nowcast of the **permanent** undercount — true cases (by symptom onset) and true
deaths (by date of death) occurring up to `anchor_date` that are **never** reported as confirmed, *including*
reports that arrive after the anchor. Reports still pending are **not** underreporting here; those belong to
the late-reporting task. This is **not** a +1..+4 forecast of counts, regime or spillover.
**Country scope:** `country` = **DRC** only. Uganda enters solely as an in-repo *benchmark* for the
true-infection CFR (§4.2); no Uganda row is written.
**Output CSV:** `forecasts/underreporting/2026-11-24.csv` (6 data rows = 1 country × 2 metrics × 3
quantities, full 19-column quantile grid). No `_v2` suffix: `forecasts/underreporting/` previously held only
2026-07-28, 08-04, 08-11, 08-18, 08-25, 09-01, 09-08, 09-15, 09-22, 09-29, 10-06, 10-06_v2, 10-13, 10-20,
10-27, 11-03, 11-10 and 11-17 (verified by glob); no 2026-11-24 file existed.
**Prior:** no `prior_forecasts/` mount this run. Per the runtime contract the in-repo prior round is
`forecasts/underreporting/2026-11-17.csv` + `reasoning/2026-11-17_underreporting.md`. It is a **prior, not a
template**: every number below is re-derived from the data files. §7 scores it, including its seven explicit
pre-registered tests.

---

## 1. Sources actually read (all in-repo; no internet, no code execution; all arithmetic by hand)

| File (path under repo root) | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily national cumulative **confirmed** cases / deaths / recovered, plus `national_suspected_cases_in_isolation` and the (stale) suspected-case / suspected-death / under-investigation columns; 2026-05-14 → **2026-11-20**. **Six** new dated rows since last week (11-15 … 11-20), every one present with non-blank cases, deaths and recovered — **complete date coverage, no gap in the new window**. **2026-11-02 still has no row at all** — the series still jumps 11-01 → 11-03, and was **not** backfilled. 2026-10-07 and 2026-10-08 remain blank on cases and deaths. 10-25 still carries no isolation value. Also re-read directly this run: the July suspected-death rows (07-01 … 07-11), the 07-17 … 07-27 flanking days around the 07-22 sweep, and the October/November rows used in every lag window below. **Last week's anchor row 11-14 still reads 11376 / 5568 / 3083 / 1681, unrevised.** |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance = INSP (Institut National de Santé Publique, RDC) sitreps via the `INRB-UMIE/BDBV2026-Data` mirror plus a direct parse of the INSP sitrep PDF grid. **The mirror advanced 2026-11-14 → `latest_date` 2026-11-20** on all four live indicators: cases **11762**, deaths **5775**, recovered **3240**, isolation **2036** — i.e. **the anchor is mirror-sourced for a second consecutive week**. `github_parser_conflicts` is **unchanged at 11 entries**, newest still 2026-11-06 — **no new parse conflict**, and **no conflict was ever recorded for 11-14 … 11-20**. `insp_gap_fallbacks` in the recent window still lists only 10-07, 10-08, 10-15, 10-20, 10-22, 10-23 (four permanently parser-only dates plus the two blanks) — **unchanged**. `insp_fallback` names 2026-11-20 / sitrep **N°190** with `needed: true` but **`values: {}`**, the same empty-valued pattern as last week: the fallback fired and supplied nothing because the mirror already carried the date; the four grid indicators are listed as found, the three dark ones as missing. (The 11-20 PDF filename contains `corrige_VF`, i.e. a corrected final sitrep version; this is a filename string, **no published value in the series changed**, and nothing below depends on it.) Suspected cases / under-investigation still `latest_date` **2026-08-04** (270 / 13393); `national_cumulative_suspected_deaths` still **2026-07-11**, value **91**. |
| `data/processed/outdated_INSP_reports.csv` | **Unchanged — still 5 rows**, newest `moved_at` 2026-10-05T00:19Z (N°140 → N°141), now **46 days** old at the anchor (10-05 → 11-20 = 26 + 20). **Seventh consecutive week with no republication/correction event.** |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Benchmark only: the fully-resolved cohort **20 confirmed cases / 2 deaths / 18 recoveries**, `total_persons_tested` 3525, `contacts_completed_21_day_follow_up` 821 of `contacts_listed_all_time` 831, as-of **2026-07-28** (byte-identical for a thirteenth week; **115 days** stale at the anchor, 119 at `forecast_date`). Used **solely** as the in-repo floor for DRC's true-infection CFR (§4.2); the contact-follow-up figure is **Uganda's** and is not transferred to DRC. |
| `data/processed/uganda/numerical_data_uganda_cases.csv`, `.../numerical_data_uganda_metadata.json` | Listed, not used (Uganda line-level roster / provenance; outside DRC scope). |
| `data/processed/README_bdbv2026_mobility_data.md` | Read at the inventory level, **not used**: the mobility mirror is OD travel-time / displacement / CDR relocation data only. No case-ascertainment, burial, alert-outcome or testing-coverage measurement. |
| `reasoning/2026-11-17_underreporting.md`, `forecasts/underreporting/2026-11-17.csv` | Prior (r_c 0.584 / r_d 0.807), its `CFR_obs` 0.508, `p_true` 0.367792, ratio 0.724, r_A 0.965, r_B 0.807, its method, and its **seven pre-registered tests** (§8 item 12 a–g), all scored in §7. |

### 1.1 Data-quality events this week

**Second consecutive mirror-sourced anchor, and the previous anchor held.** `latest_date` moved
2026-11-14 → **2026-11-20** on all four published indicators, so the anchor row
(11762 / 5775 / 3240 / 2036) comes from the mirror, not from a direct parse. Last week's anchor **11-14
(11376 / 5568) is still carried unchanged** with no entry in `github_parser_conflicts` — the **sixth**
consecutive confirmation of a previously-published anchor. This is the prior's pre-registered test (a)
firing in its favourable branch.

**No new parse conflicts.** `github_parser_conflicts` is unchanged at 11 entries (newest 2026-11-06).

**Complete date coverage in the new window.** Six dated rows 11-15 … 11-20, each with non-blank cases,
deaths and recovered. The window is six calendar days and **six report dates** — not the seven-report-date
week the prior's test (d) pre-specified, but a window with no missing date, which is the substantive point.

> **Disagreement with the series.** `data/processed/DRC_numerical_data_daily.csv` is the reference for all
> counts. The only in-repo figures that disagree with it are the **parser values retained in
> `github_parser_conflicts`** from earlier weeks: 10-30 deaths 5372 (series 5058), 11-06 cases 10879 (series
> 10878), 11-06 recovered 2935 (series 2919), 10-27 isolation 36 (series 936), 10-11 cases 9065 (series
> 9066), and the 10-01/10-04/10-05/10-06 "4"/"2" fragments. In every case the series value is adopted and the
> parser value is used nowhere. **No new disagreement arose this week.**

**What did not improve.**
- **2026-11-02 was NOT backfilled.** The series still jumps 11-01 → 11-03; 11-03's values still carry two
  days of accrual. The prior's test (e) does not fire on its favourable branch; nor did a second whole date
  go missing (11-15 … 11-20 are all present), so it does not fire on its adverse branch either.
- **10-07 and 10-08 still carry no cases or deaths**, now 44 and 43 days on. Permanently absent.
- **10-15, 10-20, 10-22 and 10-23 remain parser-only** (`insp_gap_fallbacks`), count unchanged at four.
- **No correction/republication event for a seventh week** (`outdated_INSP_reports.csv` unchanged at 5 rows,
  newest 2026-10-05, **46 days** old).
- **Dark channels, darker still.** `national_cumulative_suspected_cases` / `..._under_investigation` stop at
  **2026-08-04** (270 / 13393): 08-04 → 11-20 = 27 (Aug 5–31) + 30 (Sep) + 31 (Oct) + 20 (Nov) = **108 days**
  stale (was 102). `national_cumulative_suspected_deaths` stops at **2026-07-11**, value 91: 20 d (to 07-31)
  + 31 + 30 + 31 + 20 = **132 days** stale (was 126). Seventeenth consecutive dark week.

**What turned favourable this week.**
- **The register improved for a second week and crossed below 23.5%** (§3.4): the no-outcome share fell
  23.954% → **23.355%** (−0.599 pp, the largest weekly fall of the outbreak), with outcome booking **+9.4%**
  positive on **both** normalisations against confirmations −1.2%, and the vanishing-window lengthening
  essentially stalled (+0.35 d against +1.74 d last week).
- **The flow-vs-cohort CFR bracket narrowed again**, 0.0162 → **0.0132**, and deaths booked (207) again
  slightly exceeded the lagged-cohort expectation (~202) — a second week of mild catch-up, i.e. delay, not
  loss.
- **The L-scan residual against lag mechanics is now essentially exactly zero** (−0.000009, §3.2).

**What turned adverse this week.**
- **The isolation bottleneck is confirmed, at a higher level** (§3.6). The 3-point per-case ratio rose
  3.1684 → **4.1877** (+32.2%), the 3-point stock 1424.67 → **1945.67** (+36.6%), throughput fell a further
  **−26.0%** to 0.2417, and the weekly mean stock rose **+50.2%**. Critically, the within-week volatility
  **collapsed** from 2.58× to **1.24×**: last week's reading could have been reporting instability; this week
  the column is comparatively stable and has simply settled much higher. This fires the adverse branch of the
  prior's pre-registered test (b).
- **The cohort CFR level rose** 0.509344 → **0.510685** at L=7 (§3.2), a second consecutive rise and about
  3× last week's move. A higher confirmed-case CFR, with `p_true` unmoved, means relatively more missed mild
  cases.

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

`anchor_date` = the latest date on or before the 2026-11-24T06:00Z cutoff on which the DRC series reports
either cumulative confirmed cases or deaths = **2026-11-20** (last row of
`data/processed/DRC_numerical_data_daily.csv`; both metrics present).

> **Anchor: 2026-11-20 — confirmed cases C = 11762, confirmed deaths D = 5775.** Four days before
> `forecast_date`. Auxiliary indicators current at the same date: `recovered` **3240**, `isolation`
> **2036**. All of cases/deaths/recovered monotone; no reconstruction or quarantine needed. Source channel:
> **the mirror** (`latest_date` 2026-11-20 on all four indicator files), corroborated by INSP sitrep N°190.

*Why 11-20 and not 11-19.* Both metrics are present at both dates; 11-20 is strictly later and is the series'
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

**At the anchor (2026-11-20):**
- Crude cumulative CFR = 5775 / 11762 = **0.490988**
  [11762 × 0.491 = 5775.142; 5775.142 − 5775 = 0.142; 0.142/11762 = 0.0000121 → 0.491 − 0.0000121 =
  0.4909879 ✓]
  (Prior anchor 11-14: 5568/11376 = 0.489452, so crude **rose** by 0.001536 in six days = +0.000256/day,
  against +0.000285/day last week.)

**Increments since the prior anchor (11-14 → 11-20, 6 calendar days, 6 report dates):** cases **+386**
(64.333/day), deaths **+207** (34.500/day), recoveries **+157** (26.167/day). Incremental CFR = 207/386 =
**0.536269** [386 × 0.536 = 206.896; 0.104/386 = 0.000269 → 0.536269 ✓]. Against the prior window
(11-07 → 11-14, 7 d) at 65.143 cases/day, 35.000 deaths/day, 20.429 recoveries/day → cases **−1.2%**
(64.333/65.143 = 0.98756), deaths **−1.4%** (34.500/35.000 = 0.98571), recoveries **+28.1%**
(26.167/20.429 = 1.28088) [20.429 × 1.28088 = 26.167 ✓]. **Case and death booking flat; recovery booking
surged.**

**Published increments in the new window** (all values as published; none reconstructed):

| date | cases | Δ cases | deaths | Δ deaths | recovered | Δ rec | isolation |
|---|---|---|---|---|---|---|---|
| 11-14 (prior anchor) | 11376 | — | 5568 | — | 3083 | — | 1681 |
| 11-15 | 11432 | +56 | 5593 | +25 | 3109 | +26 | 1681 |
| 11-16 | 11504 | +72 | 5630 | +37 | 3142 | +33 | 1743 |
| 11-17 | 11613 | +109 | 5678 | +48 | 3148 | +6 | 1743 |
| 11-18 | 11680 | +67 | 5715 | +37 | 3190 | +42 | 1722 |
| 11-19 | 11723 | +43 | 5752 | +37 | 3215 | +25 | **2079** |
| **11-20 (anchor)** | **11762** | **+39** | **5775** | **+23** | **3240** | **+25** | **2036** |

[Case increments 56+72+109+67+43+39 = **386** = 11762 − 11376 ✓ (56+72=128; +109=237; +67=304; +43=347;
+39=386). Death increments 25+37+48+37+37+23 = **207** = 5775 − 5568 ✓ (25+37=62; +48=110; +37=147;
+37=184; +23=207). Recovered 26+33+6+42+25+25 = **157** = 3240 − 3083 ✓ (26+33=59; +6=65; +42=107;
+25=132; +25=157).]

**Is there a reconciliation dump in this window?** No. The largest daily booking is 109 cases (11-17) against
the window mean 64.333 = **1.694×**, and 48 deaths (11-17) against 34.500 = **1.391×** — a single
catch-up-looking day, but its internal batch lethality is 48/109 = **0.440**, *below* the running incremental
CFR 0.536, i.e. **case-heavy, not death-heavy**: the opposite signature to a retrospective fatal-material
sweep (compare 07-22's 4.59× multiple and 0.678 batch lethality, §3.3). Cases and deaths both carry an
unbroken run of dated rows from 11-03 to 11-20 (**18 of 18 dates**); the only absent date in the recent
record remains 11-02.

*Noted provenance quirk:* the isolation column shows two carried-forward repeats in the window
(1681 on 11-14 and 11-15; 1743 on 11-16 and 11-17). This is treated in §3.6 as a reason to damp, not
amplify, the isolation reading.

### 3.1 Signal A — the flow CFR, and the de-lagged estimator

Trailing 7-day increments, cases(T) − cases(T−7) and deaths(T) − deaths(T−7). **No interpolation is used**;
only published date pairs enter. Every T−7 needed this week (11-08 … 11-13) exists, so all seven windows are
computable for the first time in several runs.

| 7-day window ending | T−7 | new confirmed cases | new confirmed deaths | incremental CFR |
|---|---|---|---|---|
| 11-14 (prior anchor) | 11-07 | 11376 − 10920 = **456** | 5568 − 5323 = **245** | 245/456 = **0.537281** |
| 11-15 | 11-08 | 11432 − 10990 = **442** | 5593 − 5354 = **239** | 239/442 = **0.540724** |
| 11-16 | 11-09 | 11504 − 11042 = **462** | 5630 − 5387 = **243** | 243/462 = **0.525974** |
| 11-17 | 11-10 | 11613 − 11114 = **499** | 5678 − 5433 = **245** | 245/499 = **0.490982** |
| 11-18 | 11-11 | 11680 − 11197 = **483** | 5715 − 5471 = **244** | 244/483 = **0.505176** |
| 11-19 | 11-12 | 11723 − 11254 = **469** | 5752 − 5505 = **247** | 247/469 = **0.526651** |
| **11-20 (anchor)** | 11-13 | 11762 − 11316 = **446** | 5775 − 5532 = **243** | 243/446 = **0.544843** |

[Checks: 442 × 0.540724 = 239.0 ✓; 462 × 0.525974 = 243.0 ✓; 499 × 0.490982 = 245.0 ✓;
483 × 0.505176 = 244.0 ✓; 469 × 0.526651 = 247.0 ✓; 446 × 0.544843 = 243.0 ✓.]

Three-point means, anchor end (11-18, 11-19, 11-20) vs the week-earlier triple (11-12, 11-13, 11-14):
- **Cases:** (483 + 469 + 446)/3 = 1398/3 = **466.00/week = 66.571/day**, vs (451 + 438 + 456)/3 = 1345/3 =
  **448.33** → **+3.9%** (466.00/448.333 = 1.03941) [448.333 × 1.03941 = 466.00 ✓]. Against −1.8% last week:
  case incidence ticked up.
- **Deaths:** (244 + 247 + 243)/3 = 734/3 = **244.67/week = 34.95/day**, vs (238 + 230 + 245)/3 = 713/3 =
  **237.67** → **+2.9%** (244.667/237.667 = 1.02945) [237.667 × 1.02945 = 244.667 ✓].
- **Incremental CFR:** (0.505176 + 0.526651 + 0.544843)/3 = 1.576670/3 = **0.525557**, vs 0.530037 →
  **−0.8%**.

**Direction-of-bias check (de-lagged flow: deaths in a window vs cases in a same-length window shifted back
7 days), published dates only:**
- deaths 11-13…11-20 (7 d, **243**) vs cases 11-06…11-13 (7 d, **438**) → 243/438 = **0.554795**
  [438 × 0.5548 = 243.00 ✓]
- deaths 11-14…11-20 (6 d, **207**) vs cases 11-07…11-13 (6 d, 11316 − 10920 = **396**) → 207/396 =
  **0.522727** [396 × 0.522727 = 207.0 ✓]

Mean **0.538761**. Contemporaneous 3-point **0.525557**; de-lagged **0.538761**; **bracket width 0.013204**
(0.016156 last week, 0.054197 the week before). **The flow family has converged for a third consecutive
week, and the de-lagged member sits 0.028 *above* the cohort level** (0.510685, §3.2).

Two-week check: deaths 11-07…11-20 = 5775 − 5323 = **452** against lagged cases 10-31…11-13 =
11316 − 10467 = **849** → 452/849 = **0.532391** [849 × 0.532391 = 452.0 ✓], i.e. **0.022 above** the cohort
level, against 0.023 *below* a week ago. The two-week de-lagged reading has flipped from below to above the
cohort level at almost identical magnitude — **the estimator is oscillating about the cohort level, which is
the signature of lag, not of loss.** Consequence here: no median move on this account (§4.1 item 11 = 0.000);
the `CFR_obs` range is held rather than narrowed, because the prior's pre-registered narrowing clause
(test (c)) required the bracket below ~0.010 **and** the de-lagged CFR in [0.49, 0.53] — the bracket is
0.0132 and the de-lagged reading 0.5388, so neither clause is met.

### 3.2 Signal B — the de-lagged cohort CFR (the level estimator)

De-lagged cohort CFR = cumulative deaths by T+L ÷ cumulative cases by T. Under a pure lag-L model this
identity holds independently of the growth rate, which is why every prior run used it for the *level*.
Computed at three lags on the newest data, using only published date pairs.

| lag | cohorts used (T → T+L) | values | mean |
|---|---|---|---|
| L = 6 | 11-11→11-17, 11-12→11-18, 11-13→11-19, 11-14→11-20 | 5678/11197 = 0.507100; 5715/11254 = 0.507819; 5752/11316 = 0.508307; 5775/11376 = 0.507648 | **0.507719** |
| **L = 7** | 11-10→11-17, 11-11→11-18, 11-12→11-19, 11-13→11-20 | 5678/11114 = 0.510887; 5715/11197 = 0.510405; 5752/11254 = 0.511107; 5775/11316 = 0.510339 | **0.510685** |
| L = 8 | 11-09→11-17, 11-10→11-18, 11-11→11-19, 11-12→11-20 | 5678/11042 = 0.514219; 5715/11114 = 0.514216; 5752/11197 = 0.513709; 5775/11254 = 0.513151 | **0.513824** |

[L=6: 11197 × 0.5071 = 5677.999 → 0.507100 ✓. 11254 × 0.5078 = 5714.781; 0.219/11254 = 0.0000195 →
0.507819 ✓. 11316 × 0.5083 = 5751.923; 0.077/11316 = 0.0000068 → 0.508307 ✓. 11376 × 0.5076 = 5774.458;
0.542/11376 = 0.0000476 → 0.507648 ✓. Sum 0.507100+0.507819 = 1.014919; +0.508307 = 1.523226;
+0.507648 = 2.030874; /4 = **0.5077185** ✓.
L=7: 11114 × 0.5109 = 5678.143; −0.143/11114 = −0.0000129 → 0.510887 ✓. 11197 × 0.5104 = 5714.949;
0.051/11197 = 0.0000046 → 0.510405 ✓. 11254 × 0.5111 = 5751.919; 0.081/11254 = 0.0000072 → 0.511107 ✓.
11316 × 0.5103 = 5774.555; 0.445/11316 = 0.0000393 → 0.510339 ✓. Sum 0.510887+0.510405 = 1.021292;
+0.511107 = 1.532399; +0.510339 = 2.042738; /4 = **0.5106845** ✓.
L=8: 11042 × 0.5142 = 5677.796; 0.204/11042 = 0.0000185 → 0.514219 ✓. 11114 × 0.5142 = 5714.819;
0.181/11114 = 0.0000163 → 0.514216 ✓. 11197 × 0.5137 = 5751.899; 0.101/11197 = 0.000009 → 0.513709 ✓.
11254 × 0.5131 = 5774.427; 0.573/11254 = 0.0000509 → 0.513151 ✓. Sum 0.514219+0.514216 = 1.028435;
+0.513709 = 1.542144; +0.513151 = 2.055295; /4 = **0.51382375** ✓.]

> **Week-over-week the whole L-scan rose near-uniformly, for a second consecutive week and ~3× larger:**
> L=6 0.506434 → **0.507719** (+0.001285); L=7 0.509344 → **0.510685** (+0.001341); L=8 0.512326 →
> **0.513824** (+0.001498). **The level has drifted up by ~0.0013.**
> The **L=6→L=8 spread is 0.513824 − 0.507719 = 0.006105** against the mechanical prediction of two extra
> days of death accrual over the mean L=6 denominator ((11197 + 11254 + 11316 + 11376)/4 = 45143/4 =
> 11285.75): 2 × 34.500 / 11285.75 = 69/11285.75 = **0.006114** [11285.75 × 0.006114 = 69.001 ✓].
> Residual = **−0.000009**, i.e. essentially exactly zero, against −0.000531, +0.000474, −0.000507 in the
> three prior runs. **The lag model fits the spread almost perfectly; there is no lag-length signal.
> No lag debit** (§4.1 item 7 = 0.000).
> Internal scatter: L=6 span 0.001207, **L=7 span 0.000768 (tightest this week)**, L=8 span 0.001068. L=7 is
> retained as the primary family, as in all seventeen prior runs, and this week it is also the tightest.

**Other CFR readings at the anchor, for triangulation:**
- Crude at anchor **0.490988**; drift since 11-14 = **+0.000256/day**.
- 7-day incremental **0.544843**; 6-day incremental since the prior anchor **0.536269**; contemporaneous
  3-point flow **0.525557**; de-lagged flow **0.538761**.
- **14-day smoothed** 11-06 → 11-20: cases 11762 − 10878 = **884**, deaths 5775 − 5302 = **473**, ratio
  473/884 = **0.535068** [884 × 0.535068 = 473.0 ✓]. Preceding 14 days (10-23 → 11-06): cases
  10878 − 9876 = **1002**, deaths 5302 − 4803 = **499**, ratio 499/1002 = **0.498004**
  [1002 × 0.498004 = 499.0 ✓] → **+7.4%** (0.535068/0.498004 = 1.07442). The 14-day family has moved from
  bracketing the cohort level to sitting **above** it.
- Flow resolved-outcome CFR 11-14 → 11-20 (6 d): deaths **207**, recoveries **157** → 207/364 =
  **0.568681** [364 × 0.568681 = 207.0 ✓], **down sharply from 0.631443**, because recovery booking rose to
  157/6 = **26.167/day** (+28.1%) while death booking eased 35.000 → **34.500/day** (−1.4%).
- Pooled resolved-outcome CFR at 11-20 (known biased **up**) = 5775/(5775 + 3240) = 5775/9015 =
  **0.640599** [9015 × 0.640599 = 5775.0 ✓]. Its seven-reading track: 0.6479 → 0.6435 → 0.6445 → 0.6437 →
  0.6442 → 0.6436 → **0.6406** — the first material downtick in six weeks, driven by the recovery surge.

> **Adopted `CFR_obs` (confirmed-case CFR, DRC, current) = 0.510**, plausible range **[0.476, 0.544]**.
> Placed by the standing rule used in all seventeen prior runs — at/just below the L=7 cohort mean, between
> L=6 and L=7: 0.510685 − 0.0009 = 0.509785 → **0.510** at 3 dp, the same 0.0009 offset every prior run
> used. This is a **+0.002 rise** from 0.508, and it is the mechanical consequence of the L-scan's
> second consecutive near-uniform rise. 0.510 lies strictly between L=6 (0.5077) and L=7 (0.5107) ✓.
> **The range is held at ±6.6%** (0.510 × 0.066 = 0.03366 → [0.47634, 0.54366] → **[0.476, 0.544]**),
> because the prior's test (c) — which would have taken the remaining half-step to ±6.3% — requires the
> flow-vs-cohort bracket below ~0.010 **and** the de-lagged flow CFR in [0.49, 0.53]; the bracket is 0.0132
> and the de-lagged reading 0.5388, so neither clause is met.
>
> *Why the cohort estimator remains the level.* The fixed-shift de-lagged flow estimator has now swung
> 0.4374 → 0.5408 → 0.5388 on weekly death-booking rhythm alone, and the 14-day family moved +7.4% in one
> step. D(T+L)/C(T) is growth-rate-invariant by construction, is computed on the full cumulative stock, its
> internal scatter is 0.0008–0.0012, and its spread across L now matches lag mechanics to nine parts in a
> million. **Its +0.0013 move is the honest level signal.**

### 3.3 Signal C — count-harmonisation sweeps: direction and metric-ordering only; clock at 121 days

The 2026-07-22 event, **re-derived from the CSV this run** (rows 07-17 … 07-27 read directly). Baseline from
the nine non-dump flanking days 07-18…07-21 and 07-23…07-27:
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

**Sweep clock: 07-22 → 11-20 = 121 days** (9 d to 07-31 + 31 Aug + 30 Sep + 31 Oct + 20 Nov) against a
visible inter-sweep cadence of 32 / 7 / 16 days. Linear pro-rating of the last full interval would imply
121/16 × 11.40% = **86.21%** of cases and 121/16 × 18.97% = **143.46%** held-but-unprinted
[7.5625 × 11.40 = 86.21; 7.5625 × 18.97 = 143.46 ✓]. **A >100% held death stock is impossible**, against a
window whose largest death-booking multiple is 1.391× and whose one large case day is case-heavy, not
death-heavy (§3.0). **Signal C therefore contributes direction and metric ordering only (deaths ~1.66× more
under-ascertained than cases in depth) and no magnitude.** The debit for the lengthening clock is held at
−0.004 (§4.1 item 9) and not increased, because the mirror continues to demonstrate that held material
reaches print (it has now carried two consecutive anchors and confirmed six published anchors in a row),
which bounds the *permanent* share of the gap — and permanence is what this file measures.

### 3.4 Signal D — within-register death recording (r_A): improvement for a second week, below 23.5%

Computed **at the anchor**: C = 11762, D = 5775, R = 3240.
- Resolved outcomes = 5775 + 3240 = **9015**; cases with no recorded outcome = 11762 − 9015 = **2747**;
  share = 2747/11762 = **23.355%** [11762 × 0.2335 = 2746.427; 0.573/11762 = 0.0000487 → 0.2335487 ✓].
- **The share fell below 23.5%:** 25.456% → 25.462% → 25.126% → 24.619% → 24.267% → 24.331% →
  23.954% (11-14) → **23.355% (11-20)**, i.e. **−0.599 pp in 6 days (−0.0998 pp/day)**, the largest weekly
  fall of the outbreak and the second consecutive improvement. The no-outcome stock rose 2725 → 2747 =
  **+0.81%** while cumulative cases rose 11376 → 11762 = **+3.39%** and resolved outcomes rose 8651 → 9015 =
  **+4.21%**. **The register is clearing work materially faster than new work arrives.**

Under perfect outcome recording the no-outcome stock should equal the cases confirmed within the last
~(mean confirmation→outcome-recording lag) days. Cases confirmed in trailing windows to 11-20:

| trailing window (to 11-20) | cases confirmed | share of 11762 | excess over the observed 23.355% |
|---|---|---|---|
| 21 d (10-30 → 11-20) | 11762 − 10414 = 1348 | **11.461%** | **11.89 pp** |
| 28 d (10-23 → 11-20) | 11762 − 9876 = 1886 | **16.034%** | **7.32 pp** |
| 35 d (10-16 → 11-20) | 11762 − 9415 = 2347 | **19.954%** | **3.40 pp** |
| 40 d (10-11 → 11-20) | 11762 − 9066 = 2696 | **22.921%** | **0.43 pp** |
| **~40.58 d** | **≈ 2747** | **≈ 23.355%** | **0 (vanishes)** |
| 41 d (10-10 → 11-20) | 11762 − 8978 = 2784 | **23.670%** | −0.32 pp (none) |
| 42 d (10-09 → 11-20) | 11762 − 8914 = 2848 | **24.214%** | −0.86 pp (none) |

[11762 × 0.11461 = 1348.0 ✓; × 0.16034 = 1885.9 ✓; × 0.19954 = 2347.0 ✓; × 0.22921 = 2696.0 ✓;
× 0.23670 = 2784.1 ✓; × 0.24214 = 2848.0 ✓. Interpolation between 40 d and 41 d:
(23.355 − 22.921)/(23.670 − 22.921) = 0.434/0.749 = 0.5794 → 40 + 0.58 ≈ **40.58 d**.]

**The vanishing window moved … 37.45 → 37.34 → 38.49 → 40.23 → 40.58 days**, i.e. it **lengthened by only
0.35 d while the anchor moved +6 d (+0.058 d/d)**, against +0.249 d/d last week. *Named caveat:* the window
is the no-outcome stock divided by the recent confirmation rate along the cumulative curve, so it
mechanically lengthens when incidence flattens. The direct ratio check is 2747/64.333 = **42.70 days** of
confirmations held without outcome [64.333 × 42.70 = 2747.0 ✓], against 2725/65.143 = **41.8** last week — a
+0.9 d move. **The lengthening has essentially stalled**, which removes most of last week's weak adverse
reading.

**Supporting quality signals, this week unusually clean:**
- Total outcome booking 11-14 → 11-20 (6 calendar days, **6 report dates**): deaths 207 (**34.500/day**) +
  recoveries 157 (**26.167/day**) = 364 = **60.667/day**, against 11-07 → 11-14's 388 = 55.429/day →
  **+9.4%** (60.667/55.429 = 1.09450) [55.429 × 1.0945 = 60.67 ✓], against **−1.2%** on confirmations.
  *Normalisation note:* both windows have report dates = calendar days (7/7 last week, 6/6 this week), so
  **per-calendar-day and per-report-date normalisations coincide exactly** and both are favourable. Last
  week they disagreed (+15.5% vs −1.0%); this week they do not. This is the cleanest register week of the
  run.
- Composition, named asymmetry: the gain is **recovery-led** — recovery booking 20.429 → **26.167/day**
  (**+28.1%**) while death booking eased 35.000 → **34.500/day** (**−1.4%**).
- Pooled resolved-outcome CFR fell 0.643625 → **0.640599**, consistent with the recovery leg catching up.

*Does the flat death leg mean deaths are being under-booked?* No. The de-lagged flow estimator (§3.1) puts
death booking at 0.5388 and the two-week reading at 0.5324, both **above** the cohort level 0.5107, i.e.
deaths are if anything running slightly **ahead** of the lagged case cohort. The flat death-booking rate
reflects flat case incidence 7 days earlier, not suppressed death recording.

I therefore **narrow the unaccounted bracket to 0–8.0%** (from 0–8.5%) on two consecutive weeks of
improvement with a stalled window, and move the working centre to **~3.6%** (from 3.8%).

Converting to missed deaths (at 11-20, C = 11762, D = 5775), with the share of the truly-lost who died set at
25/33/45%:

| unaccounted share | count (of 11762) | died share | missed deaths | implied r_A |
|---|---|---|---|---|
| 2.0% | 235 | 25% | 59 | 5775/5834 = **0.990** [5834 × 0.9899 = 5775.1 ✓] |
| 3.6% | 423 | 33% | 140 | 5775/5915 = **0.976** [5915 × 0.97633 = 5775.0 ✓] |
| 8.0% | 941 | 45% | 423 | 5775/6198 = **0.932** [6198 × 0.93175 = 5775.0 ✓] |

*Cross-check that the register does not force a loss (the formal pending-vs-lost guard).* At
`CFR_obs` = 0.510, expected eventual deaths among the 11762 confirmed by 11-20 = 11762 × 0.510 = **5999**
[11762 × 0.5 = 5881; × 0.01 = 117.62; sum = 5998.62 ✓] (recorded 5775 = 96.27%
[5998.62 × 0.96272 = 5775.0 ✓]), and expected eventual recoveries = 11762 − 5999 = **5763** (recorded 3240 =
56.22% [5763 × 0.56221 = 3240.0 ✓]); pending = (5999 − 5775) + (5763 − 3240) = 224 + 2523 = **2747** =
exactly the observed no-outcome stock ✓. **Deaths booked this week (207) against the lagged-cohort
expectation 396 × 0.510 ≈ 202 is an excess of ~5 — a second consecutive week of mild catch-up, drawn well
inside the 224-death pending allowance.** This is precisely the guard the task requires against reading
*delay* as underreporting, and it passes exactly at the anchor for the eighteenth consecutive run.

> **r_A ("within-register death recording") bracket 0.932–0.990, adopted centre 0.966** (prior 0.965,
> bracket 0.928–0.990). Standing placement rule: ~0.011 below the working point (0.976 − 0.011 = 0.965) and
> ~0.006 above the bracket midpoint ((0.932 + 0.990)/2 = 0.961; 0.961 + 0.006 = 0.967) → average
> **0.966**. The prior's pre-registered test (d) specified **~0.968** if the share fell below 23.5% in a
> *second consecutive seven-report-date week* with booking positive on both normalisations. Two of its three
> clauses fire outright (share 23.355% ✓; booking +9.4% positive on both normalisations ✓) and the third
> fires in substance but not in letter (the window has **six** report dates with **complete date coverage**,
> not seven). I therefore take **+0.001, to 0.966**, i.e. one-third of the pre-registered step, and name the
> two reasons for stopping short: the week is six report dates rather than seven, and **the improvement is
> recovery-led while the death-booking leg was flat (−1.4%)** — and r_A is specifically a statement about
> *death* recording.

### 3.5 Signal E — the suspected-death channel (deaths only), now dark for **132 days**

`national_cumulative_suspected_deaths` stops at **2026-07-11, value 91** (row re-read this run). Because the
reported metric is **confirmed** deaths only, probable Ebola deaths are structurally excluded from the
numerator forever unless a swab is obtained. The column is **non-monotone** (131, 148, 160, 176, 220, 223,
238, 246, 223, 236, … then 64, 49, 54, 35, …), so despite its name it is a periodic count and admits two
readings. Both re-computed from the CSV this run (July rows 07-01 … 07-11 read directly):

*Stock reading* — value ≈ a standing pool of unclassified suspected deaths, as a share of same-day confirmed
deaths, all 11 July dates: 41/452 = 0.090708; 63/473 = 0.133192; 67/492 = 0.136179; 110/506 = 0.217391;
23/521 = 0.044146; 70/580 = 0.120690; 92/600 = 0.153333; 60/625 = 0.096000; 81/648 = 0.125000;
91/672 = 0.135417; 91/702 = 0.129630. Sum = **1.381686**; mean = 1.381686/11 = **0.125608**. If roughly half
that pool is truly Ebola and never confirmed, missed deaths ≈ 6.28% of confirmed → r ≈ 1/1.0628 = **0.941**.

*Flow reading* — value ≈ newly reported suspected deaths per report. July sum
= 41+63+67+110+23+70+92+60+81+91+91 = **789**; mean **71.727 per report**. New confirmed deaths 07-01…07-11
= (702 − 438)/11 = 264/11 = **24.0/day**, so the flagged-death flow was **2.989×** the confirmed-death flow.
If only 8–15% of that flow is true Ebola never confirmed: 0.08 × 71.727 = 5.738/day and
0.15 × 71.727 = 10.759/day missed → r ≈ 24/29.738 = **0.807** down to 24/34.759 = **0.690**.

The two readings straddle **0.690–0.941**; arithmetic midpoint (0.690 + 0.941)/2 = **0.8155**. Two changes
this week:
- The channel is 6 days darker still (**132 days**) — un-narrowable. *Adverse.*
- The extrapolation stretch from the frozen July calibration **eased slightly** to 34.500/24.0 = **1.438×**
  (1.458× last week). Track: 1.600, 1.797, 1.396, 1.172, 1.243, 1.333, 1.385, 1.660, 1.560, 1.310, 1.458,
  **1.438** — mid-range, below the 1.56–1.66 peak. *Mildly favourable.*

> **r_B held at 0.807** (prior 0.807, held for a fourth week). Named judgement: a channel that published
> nothing new should not move the level in either direction; staleness and extrapolation stretch are
> arguments about **uncertainty**, not level. The bracket is **not widened** because the stretch eased. r_B
> remains the **widest single input** to the deaths interval (0.690–0.941, span **0.251**) and the single
> largest reason the deaths low tail is long.

### 3.6 Signal F — capacity / isolation: the bottleneck is confirmed, at a higher and steadier level

`national_suspected_cases_in_isolation`, at and around the anchor (all mirror-sourced; every T−7 needed
exists this week):

| date | isolation stock | cases in prior 7 d | suspects isolated per weekly confirmed case | check |
|---|---|---|---|---|
| 11-14 (prior anchor) | 1681 | 456 | 3.6864 | 456 × 3.6864 = 1681.0 ✓ |
| 11-15 | 1681 | 442 | 3.8032 | 442 × 3.8032 = 1681.0 ✓ |
| 11-16 | 1743 | 462 | 3.7727 | 462 × 3.7727 = 1743.0 ✓ |
| 11-17 | 1743 | 499 | 3.4930 | 499 × 3.4930 = 1743.0 ✓ |
| 11-18 | 1722 | 483 | **3.5652** | 483 × 3.5652 = 1722.0 ✓ |
| 11-19 | **2079** | 469 | **4.4328** | 469 × 4.4328 = 2079.0 ✓ |
| **11-20 (anchor)** | **2036** | **446** | **4.5650** | 446 × 4.5650 = 2036.0 ✓ |

Three-point mean at the anchor (11-18, 11-19, 11-20) = (3.5652 + 4.4328 + 4.5650)/3 = 12.5630/3 =
**4.1877**, against last week's **3.1684** → **+32.2%** [3.1684 × 1.32171 = 4.1877 ✓]. Absolute stock,
three-point = (1722 + 2079 + 2036)/3 = 5837/3 = **1945.67**, against 1424.67 → **+36.6%**
[1424.67 × 1.36570 = 1945.67 ✓].

**Throughput signal (confirmations per unit of isolation stock), 7-day cases ÷ same-day stock:** 11-18,
483/1722 = **0.280488**; 11-19, 469/2079 = **0.225589**; 11-20, 446/2036 = **0.219059**
[1722 × 0.280488 = 483.0 ✓; 2079 × 0.225589 = 469.0 ✓; 2036 × 0.219059 = 446.0 ✓]. Three-point mean
(0.280488 + 0.225589 + 0.219059)/3 = 0.725136/3 = **0.241712**, against 0.326557 last week → **−26.0%**
[0.326557 × 0.74018 = 0.241714 ✓].

**Level up, volatility down — the decisive change.** Weekly mean stock 11-15…11-20 =
(1681+1743+1743+1722+2079+2036)/6 = 11004/6 = **1834.00**, against 11-08…11-14's 1221.14 → **+50.2%**
[1221.14 × 1.50188 = 1833.98 ✓]. Within-week **max/min = 2079/1681 = 1.237×**, against **2.58×** last week.
Last week's surge was accompanied by day-on-day moves of −32.6% and +70.8%, which is why half of it was read
as possible reporting instability. **This week the column is comparatively stable and has simply settled
~50% higher, with throughput down a further 26%.** The two carried-forward repeats (1681/1681, 1743/1743) are
a mild provenance caveat and a reason to damp rather than amplify.

**Reading.** The "wider net that is being tested" interpretation predicts that a larger held pool converts
into confirmations; conversion per unit stock has instead fallen for a second consecutive week (0.4494 →
0.3266 → 0.2417, i.e. −46% over two weeks) while confirmations are roughly flat. The "reporting instability"
interpretation predicted the level would snap back; it did not, and the volatility collapsed. **Both
competing readings from last week are now disfavoured by the data, so I treat this as a confirmed
testing/triage bottleneck: a large reservoir of compatible illness is being detained without being
confirmed → lower r_c.** The prior's pre-registered test (b) specified exactly this branch ("ratio stays
above ~3.0 **and** throughput stays below ~0.36 for a second week"); both clauses hold by a wide margin
(4.1877 and 0.2417). Response: **deepen the ratio notch a further 0.003** (§4.2) and lengthen the cases low
tail (§4.2); on the deaths side, **deepen the general capacity debit −0.005 → −0.006** (§4.1 item 6), damped
for the carried-forward repeats and for the fact that part of a 50% stock rise may reflect an expanded
response footprint rather than ascertainment loss.

**The investigation-queue channel is dark for 108 days** (13393 at 08-04). Computing it against the anchor
gives 13393/11762 = 1.139, an **artefact** of a frozen numerator over a growing denominator, not evidence.
Last measured queue growth: 12010 (07-25) → 14673 (08-05) = +2663/11 d = **+242.1/day**; extrapolated 108
days from 08-04 gives 13393 + 108 × 242.1 = 13393 + 26147 = **39540** [242.1 × 108 = 26146.8 ✓] (used only
for the feasibility check in §4.4, flagged as extrapolation, not observation).

### 3.7 Signal G — reporting-system state, net

Positives: the mirror advanced **11-14 → 11-20** and **supplies the anchor for a second consecutive week**;
**11-14's 11376/5568 is carried unchanged with no conflict**, the sixth consecutive confirmation of a
published anchor; **no new parser–mirror conflict** (`github_parser_conflicts` held at 11 entries); the
series extended **six** dated rows with **complete date coverage**; no published value was withdrawn or
revised; the register improved for a second week on both normalisations; and the L-scan's spread now matches
lag mechanics almost exactly.

Negatives: **11-02 was not backfilled** and remains a wholly absent date; **10-07 and 10-08 remain blank** on
cases and deaths (44/43 days); **10-15, 10-20, 10-22 and 10-23 remain permanently parser-only** (four,
unchanged); **no republication/correction event for a seventh week** (46 days); `suspected deaths` **132 days**
dark; `suspected cases` / investigation queue **108 days** dark; the harmonisation clock is at **121 days**;
the anchor is **4 days** old rather than 3; and **the isolation bottleneck is confirmed at a 50%-higher
level with throughput down a further 26%**.

Net: **pipeline provenance and the register continue to improve; the one live case-side indicator has
confirmed a deterioration.** The provenance and register gains support the deaths median and the
pre-registered narrowing of the deaths width; the confirmed bottleneck is debited on both metrics, pushes the
case-side ratio down, and widens the cases interval on its low side.

### 3.8 Signal H — what this repository cannot measure (widen only, never shift)

`Grep` across `data/` for `burial|community.?death|abscond|refus|turnaround|distrust|vaccin|insecur|
probable|case.?fatality|contact.?trac` (case-insensitive) returns **0 matches in 0 files**, re-run this week.
The task lists community-death share and unsafe burials, contact-follow-up gaps, suspected cases never
tested, and care-seeking/access barriers (distrust, mild presentation, abscondments, insecurity/access gaps)
among the signals to triangulate. For DRC **this repository contains no measurement of any of them**:

| task signal | in-repo measurement for DRC? | handled how |
|---|---|---|
| observed vs expected CFR | **yes** — §3.1, §3.2, §4.2 | drives both medians |
| deaths among recent cases not yet occurred/reported (delay guard) | **yes** — §3.4 cross-check; a second week of mild catch-up (+5 deaths) absorbed inside a 224-death pending allowance | prevents delay being read as underreporting |
| community-death share / unsafe burials | **no** | widen; deaths low tail |
| contact-follow-up gaps | **no for DRC** (Uganda's 821/831 = 98.8% is a *Uganda* figure and is not transferred) | widen |
| suspected cases never tested | **partial only** — queue 108 days stale; isolation stock live but is a queue, not an outcome, and now shows a confirmed two-week conversion collapse | §3.6 direction (median), §4.4 feasibility (caps the case low tail) |
| care-seeking / access barriers, abscondments, insecurity | **no** | widen; both low tails |
| count harmonisation | **yes** — §3.3, but direction/ordering only | sets r_d > r_c ordering |
| lab turnaround | **no** — still the single most-missed field; §3.6's throughput collapse is the closest proxy and is indirect | widen |

Because the unmeasured channels all point the same way (more loss), the deaths distribution keeps a **longer
low tail than high tail**, and the cases distribution keeps the low-side tilt introduced last week and
lengthens it this week (§4.2).

---

## 4. Combining into ONE distribution per metric

### 4.1 Deaths

| # | channel / signal | in-repo basis | implied factor or push |
|---|---|---|---|
| **A** | deaths of confirmed cases never recorded | no-outcome-share test at the anchor, bracket 0–8.0% of cases, working centre 3.6%, × 25–45% dying (§3.4) | r_A ≈ 0.932–0.990, centre **0.966** |
| **B** | deaths of people never confirmed as cases | suspected-death pool, stock and flow readings (§3.5); July-calibration stretch now **1.438×** | r_B ≈ 0.690–0.941, centre **0.807** |
| 1 | anchor **4 days** old; series extended **6** dated rows with complete date coverage; **the anchor row is mirror-sourced for a second consecutive week** (§1.1, §2) | provenance strong; timeliness one day worse than last week | **+0.004** (held: the second mirror-sourced anchor offsets the extra day) |
| 2 | **mirror reached 11-20 and still carries 11-14's 11376/5568 unchanged, with no conflict**; sixth consecutive confirmation (§1.1) | the prior's pre-registered test (a), which specified **~+0.001** for exactly this outcome | **+0.001** (honouring the pre-registration; was +0.002 for the stronger parser-vindication event) |
| 3 | the mirror carried the week cleanly but **filled no blank cell** (10-07/10-08 untouched) (§1.1) | delay-not-loss evidence renewed, not strengthened | **+0.001** (held) |
| 4 | **10-07/10-08 still blank** (44/43 days); **10-15, 10-20, 10-22, 10-23 still parser-only** (four, unchanged); **11-02 still absent and NOT backfilled**, but no second date went missing (§1.1) | the prior's test (e) fires on neither branch: the permanent-gap pattern neither cleared nor hardened | **−0.005** (held) |
| 5 | no-outcome share fell **below 23.5%** (23.954% → 23.355%, −0.599 pp, largest fall of the outbreak), second consecutive improvement; outcome booking **+9.4%** and positive on **both** normalisations against confirmations −1.2%; vanishing-window lengthening **stalled** (+0.35 d vs +1.74 d) (§3.4) | the headline register diagnostic crossed its pre-registered threshold with no normalisation ambiguity | **+0.003** (was +0.002) |
| 6 | isolation 3-point stock **1945.67** (+36.6%), per-case ratio **4.1877** (+32.2%), throughput **0.2417** (−26.0%, −46% over two weeks), weekly mean stock **+50.2%**, within-week max/min **1.24×** (volatility collapsed) (§3.6) | the prior's test (b) **adverse** branch fires: bottleneck confirmed, not an artefact | **−0.006** (was −0.005): deepened one step, damped (see note) |
| 7 | L=6→L=8 spread **0.006105** vs mechanical **0.006114**, residual **−0.000009** — essentially exact (§3.2) | lag model fits; no lag-length signal | **0.000** (held) |
| 8 | suspected-death indicator dark **132 days** (was 126); stretch 1.458× → **1.438×** (§3.5) | weaker death channel, un-narrowable; staleness adverse, stretch mildly favourable; level not moved by a silent channel | **−0.003** (held) |
| 9 | harmonisation sweeps: **121 days** since 07-22 (was 115); linear model implies an impossible 143% held death stock; no death-heavy dump in the window (largest day is case-heavy, batch lethality 0.440) (§3.3) | direction and metric ordering only | **−0.004** (held) |
| 10 | **no new correction event for a seventh week** (`outdated_INSP_reports.csv` unchanged, newest **46 days** old) (§1.1) | too stale to earn credit; the prior's test (f) did not fire | **0.000** (held) |
| 11 | flow-vs-cohort bracket narrowed 0.0162 → **0.0132**; the two-week de-lagged reading flipped from 0.023 *below* to 0.022 *above* the cohort level; deaths booked 207 vs lagged expectation ~202 (§3.1, §3.4) | delay confirmed again, not loss; but the prior's test (c) narrowing clause is **not** met (bracket > 0.010, de-lagged > 0.53) | **0.000** to the median (avoiding double-count with item 5); `CFR_obs` range **held** at ±6.6% |
| 12 | **no new parser–mirror conflict**; the anchor is not parser-dependent (§1.1) | the parse-corruption risk remains lapsed for this anchor | **0.000** (held) |
| — | community-death share, unsafe burials, insecurity, lab turnaround, DRC contact follow-up, care-seeking barriers, suspected-never-tested (§3.8) | **not in repo** | widen only |

**The oscillation-damping rule (carried over).** I credit at **half weight** any directional item whose sign
flipped relative to the previous run *and* which rests on a single weekly diagnostic that has demonstrably
oscillated. **No item qualifies on sign this week:** item 5 is positive for a second consecutive run
(+,+,+,−,+,+) and item 6 negative throughout. **Item 6 qualifies on magnitude only**: an undamped
proportional reading of a +32% ratio move with throughput down 26% would be about −0.009; it is set at
**−0.006** because (i) the column carried forward duplicate values twice in the window, a provenance caveat,
and (ii) part of a 50% stock rise can reflect an expanded response footprint rather than ascertainment loss.
Items 1, 2, 4, 10, 12 rest on directly observed provenance facts or pre-registered tests scored explicitly.

**Arithmetic.** Naive independent product of the two measurable channels:
0.966 × 0.807 = **0.779562** [0.9 × 0.807 = 0.726300; 0.066 × 0.807 = 0.053262; sum = 0.779562 ✓].
That double-counts, because part of the suspected-death pool consists of already-confirmed cases' deaths
(channel A material). The standing overlap credit is **+0.041 at a channel-A loss centre of 4.0%**, scaled
proportionally to this week's loss centre 1 − 0.966 = **3.4%**: 0.041 × (3.4/4.0) = 0.041 × 0.85 =
**0.03485 → +0.035**.
0.779562 + 0.035 = **0.814562**.
Net the directional items:
+0.004 + 0.001 + 0.001 − 0.005 + 0.003 − 0.006 + 0.000 − 0.003 − 0.004 + 0.000 + 0.000 + 0.000 = **−0.009**
[running: 0.004; +0.001 = 0.005; +0.001 = 0.006; −0.005 = 0.001; +0.003 = 0.004; −0.006 = −0.002;
+0.000 = −0.002; −0.003 = −0.005; −0.004 = −0.009; then three zeros → **−0.009** ✓].
0.814562 − 0.009 = **0.805562** → **0.806** at 3 dp.

**Rounding judgement (named).** The computed value 0.805562 rounds naturally to **0.806**. No conservatism
toward the prior is applied. Adopted **r_d = 0.806**.

*Reconciliation with last week:* product **+0.000807** (0.779562 vs 0.778755, from r_A +0.001 with r_B
held), overlap **−0.001** (0.035 vs 0.036, because less channel-A material remains to de-double-count),
directional **−0.001** (−0.009 vs −0.008) → net **−0.001193**, i.e. 0.806755 → 0.805562 ✓.

> **DRC deaths: reporting rate r_d median 0.806; 90% [0.650, 0.916].** Factor median **1.24**, 90%
> [1.09, 1.54]. (Prior 0.807 / 1.24, 90% [0.649, 0.919].) The median falls **−0.001**: the second
> mirror-sourced anchor, the sixth anchor confirmation and the register crossing below 23.5% on both
> normalisations are slightly outweighed by the **confirmed** isolation bottleneck (−0.006) and six more
> days on each dark clock. **The interval narrows by 0.004 to the pre-registered figure:** 90% width 0.270 →
> **0.266**, low tail 0.158 → **0.156**, high tail 0.112 → **0.110** (tails held at the standing 0.587/0.413
> split: 0.266 × 0.587 = 0.156142 → 0.156; 0.266 × 0.413 = 0.109858 → 0.110; 0.156 + 0.110 = 0.266 ✓). The
> prior pre-registered exactly 0.266 on test (a), which fired in full; the r_A bracket genuinely narrowed
> (0.928–0.990 → 0.932–0.990) and the flow family converged for a third week, so the narrowing is earned and
> not merely honoured. The low tail stays longer than the high tail for the unmeasurable channels of §3.8.
> The high tail is checked against the joint-accounting floor in §4.4, where it remains **non-binding**
> (binding point ≈ 0.933 against hi90 = 0.916, 0.017 inside).

### 4.2 Cases, via the CFR-gap identity

Every confirmed death is also a confirmed case, so with D_rep = r_d·D_true and C_rep = r_c·C_true,

> CFR_obs = D_rep/C_rep = p_true · (r_d / r_c)  ⇒  **r_c = r_d · p_true / CFR_obs**

with `CFR_obs` = **0.510** (§3.2) and `p_true` = the true CFR among *all* true DRC infections. Two in-repo
anchors bracket `p_true`:
- **Lower anchor (in-repo, small-n, labelled uncertain):** the fully-resolved Uganda cohort, 2/20 = **0.100**
  (`data/processed/uganda/numerical_data_uganda_numerical_values.csv`; 20 confirmed, 2 deaths, 18
  recoveries, all outcomes resolved, 3525 persons tested, as-of 2026-07-28). Same virus, same outbreak,
  near-complete ascertainment — but n = 20 and 15/20 imported/screen-detected. Used **only as a floor**.
- **Upper anchor (in-repo):** DRC's own confirmed-case CFR **0.510**, which is what `p_true` would equal if
  cases and deaths were ascertained equally well (r_c = r_d).

The operative judgement is the **ratio** p_true/CFR_obs = r_c/r_d — how much better cases are ascertained
relative to deaths. Prior runs: 0.727, 0.727, 0.726, 0.728, 0.725, 0.725, 0.726, 0.724.

| direction | evidence this week | strength |
|---|---|---|
| **down** (cases worse relative to deaths) | the isolation bottleneck is **confirmed**: per-case ratio **4.1877** (+32.2%), stock +36.6% (weekly mean +50.2%), throughput **−26.0%** (−46% over two weeks), with volatility collapsing from 2.58× to 1.24× — the two benign readings from last week (wider-net, reporting artefact) are both now disfavoured (§3.6) | **strong**: the one mechanism in the repo that hits *cases* specifically has now failed its own falsification test for a second week |
| **down** | the cohort L-scan rose +0.0013 for a second week, lifting `CFR_obs` 0.508 → **0.510**: a higher confirmed-case CFR with `p_true` unmoved means relatively more missed mild cases (§3.2) | **moderate**: the move is small and within the estimator's weekly noise, which is why the half-pass-through rule damps it |
| **up** (cases better) | provenance strong (second mirror-sourced anchor, sixth confirmation, no new conflict); register improved on both normalisations | **weak**: register/pipeline facts, not case-ascertainment findings; already credited to r_d |
| **neutral / discounted** | de-lagged flow 0.5388, contemporaneous 3-point 0.5256, 7-day incremental 0.5448, 14-day 0.5351, crude 0.4910 | **weak**: the flow family has converged to a 0.013 span but is computed on one week's 207 deaths; used for the *range*, not the level |

> **Judgement: ratio 0.724 → 0.720 — the half-pass-through rule contributes −0.001, and the Signal F
> escalation takes the pre-registered 0.003 notch.**
> *Step 1, the standing half-pass-through rule.* `CFR_obs` moved 0.508 → 0.510. Holding `p_true` fixed at
> 0.367792 forces the ratio to 0.367792/0.510 = **0.7212** [0.510 × 0.7211 = 0.367761; 0.000031/0.510 =
> 0.0000608 → 0.7211608 ✓]; holding the ratio fixed at 0.724 forces `p_true` to 0.510 × 0.724 = **0.369240**,
> i.e. a ratio of 0.724. Half-pass-through takes the midpoint in ratio space: (0.7212 + 0.724)/2 =
> **0.7226 → 0.723** at 3 dp.
> *Step 2, the Signal F escalation notch.* The prior's test (b) specified: "if the ratio stays above ~3.0
> **and** throughput stays below ~0.36 for a second week, treat it as a confirmed bottleneck: deepen the
> notch a further 0.003." Both clauses hold by a wide margin (4.1877; 0.2417), for a second consecutive week,
> and the artefact reading is now disfavoured by the collapse in volatility. The notch is therefore deepened
> by the pre-registered **0.003**: 0.723 − 0.003 = **0.720**. I do not take more than the pre-registered
> step, because the carried-forward duplicates and the possibility of an expanded response footprint mean an
> unknown part of the stock rise is not ascertainment loss; the remainder of the signal is carried as
> interval shape below.

p_true = CFR_obs × ratio = 0.510 × 0.720 = **0.367200**
[0.5 × 0.720 = 0.360000; 0.010 × 0.720 = 0.007200; sum = 0.367200 ✓]. (Prior 0.367792 → **−0.000592**, a
0.16% move — the level of `p_true` is essentially unchanged; what moved is how it is split between
`CFR_obs` and the ratio.)

r_c = r_d × ratio = 0.806 × 0.720 = **0.580320**
[0.8 × 0.720 = 0.576000; 0.006 × 0.720 = 0.004320; sum = 0.580320 ✓].
Equivalently via the identity: r_c = 0.806 × 0.367200 / 0.510 = 0.2959632/0.510 = **0.580320**
[0.8 × 0.3672 = 0.293760; 0.006 × 0.3672 = 0.0022032; sum = 0.2959632; 0.510 × 0.580320 = 0.2959632 ✓].
Exact agreement. Adopted **r_c = 0.580** (prior 0.584): the r_d move (−0.001, worth −0.001 × 0.720 =
−0.00072 on r_c) plus the ratio move (−0.004, worth −0.004 × 0.806 = −0.003224) = **−0.003944**, i.e.
0.584268 → 0.580320 ✓.

Sensitivity to `p_true`, holding r_d = 0.806 and CFR_obs = 0.510:

| p_true | r_c = 0.806·p_true/0.510 | factor |
|---|---|---|
| 0.30 | 0.241800/0.510 = **0.474** | 2.11 |
| 0.35 | 0.282100/0.510 = **0.553** | 1.81 |
| **0.367200** | **0.580** | **1.72** |
| 0.45 | 0.362700/0.510 = **0.711** | 1.41 |
| 0.510 | **0.806** | 1.24 |

[0.510 × 0.474118 = 0.241800 ✓; 0.510 × 0.553137 = 0.282100 ✓; 0.510 × 0.711176 = 0.362700 ✓]

Sensitivity to `CFR_obs`, holding r_d = 0.806 and p_true = 0.367200 (numerator 0.2959632):
CFR_obs = 0.476 → r_c = 0.2959632/0.476 = **0.622** (factor 1.61); CFR_obs = 0.544 → r_c = **0.544**
(factor 1.84). [0.476 × 0.621772 = 0.295963 ✓; 0.544 × 0.544050 = 0.295963 ✓] Span **0.078**, unchanged from
last week because the `CFR_obs` range is held at ±6.6%.

Adopted median **r_c = 0.580** — a care/access multiplier of 0.367200/0.100 = **3.67×** over the Uganda
benchmark CFR (3.68× last week), and 0.367200/0.510 = **0.720** of DRC's own confirmed-case CFR. Both sit
strictly inside the bracket set by the two in-repo anchors.

> **DRC cases: reporting rate r_c median 0.580; 90% [0.374, 0.768].** Factor median **1.72**, 90%
> [1.30, 2.67]. (Prior 0.584 / 1.71, 90% [0.386, 0.772].) **90% width 0.386 → 0.394, tails 0.206 low /
> 0.188 high** (was 0.198/0.188). Reasoning, named: the prior pre-registered "lengthen the cases low tail to
> ~0.210 (lo90 ≈ 0.374)" on exactly this branch. The two halves of that instruction now conflict slightly,
> because the median itself fell 0.004 for the *same* Signal F reason: a 0.210 tail would put lo90 at 0.370.
> **I honour the lo90 ≈ 0.374 reading and set the low tail to 0.206**, so that the escalation is counted
> once — 0.004 of it in the median via the notch, the rest in the tail — rather than twice. The high tail is
> held at 0.188: nothing this week bears specifically on the upper (near-complete-ascertainment) end beyond
> the bottleneck, which is already expressed through the median and the low tail, and the `CFR_obs` range was
> not narrowed (test (c) did not fire). The dominant uncertainty — `p_true` between two bracketing in-repo
> anchors — remains roughly symmetric in r_c space, which is why the asymmetry stays modest.

### 4.3 Why cases and deaths differ, justified from the evidence

The missing cases are overwhelmingly **mild-to-moderate infections that never seek care, never generate an
alert, and survive** — invisible by construction, and entirely outside any channel this repository measures.
A death produces a body and a burial, and in this response is actively hunted: the **direct in-repo proof**
is the 07-22 sweep, which recovered material **1.66× deeper in deaths than in cases** proportionally (18.97%
vs 11.40% of pre-event cumulative) with an internal batch CFR of **0.678** against a running 0.4945
(**1.37×** more death-heavy): a retrospective sweep of fatal/community material. The system retrospectively
recovers missed deaths and publication gaps — it has recovered a blank **death** cell (10-30 = 5058),
absorbed an eight-day backlog, and has now confirmed six consecutive published anchors — and it does **not**
retrospectively recover missed mild cases. Hence r_d > r_c by a wide margin throughout. This week's one large
booking day (11-17, +109 cases / +48 deaths) is **case-heavy** (batch lethality 0.440 < running 0.536), i.e.
not a fatal-material sweep, which leaves the 07-22 ordering as the only sweep evidence in the repo.

**This week the live case-side mechanism was confirmed rather than merely suspected.** The
isolation/throughput signature (§3.6) has now failed both of its benign explanations: conversion per unit
stock fell again (−26%, −46% over two weeks) rather than rising as a "wider net that is tested" would
predict, and the level did not snap back as a reporting artefact would — instead the volatility collapsed
(2.58× → 1.24×) while the level rose ~50%. ~1700–2100 suspects held against ~450 weekly confirmations is a
reservoir of potentially unconfirmed infection with **no death-side counterpart**: there is no queue of
bodies awaiting classification in this repository, and the one death-side queue there ever was (suspected
deaths) has been dark for 132 days and is handled separately as r_B.

This week: **r_d − r_c = 0.806 − 0.580 = 0.226** (prior 0.223), and r_d/r_c = 0.806/0.580 = **1.389655** ≈
CFR_obs/p_true = 0.510/0.367200 = **1.388889** [0.367200 × 1.388889 = 0.510000 ✓; the 0.06% discrepancy is
the 3-dp rounding of r_c, which is exactly 0.580320 → 0.806/0.580320 = 1.388889 ✓]. The gap has widened by
0.003 for the first time in five weeks, which is the expected consequence of a confirmed case-side
bottleneck with no death-side analogue.

Second, independent reason the two differ in *interval shape*: the deaths distribution has two separately
estimable channels (r_A, r_B) whose pessimistic combination is bounded below by in-repo arithmetic and whose
optimistic combination is bounded above by the p_m floor (§4.4), so it is left-skewed (tails 0.156/0.110);
the cases distribution rests on a single unmeasurable parameter (`p_true`) that is nearly symmetric between
its two in-repo anchors, so it is near-symmetric (tails 0.206/0.188) and much wider.

### 4.4 Joint-accounting check — does the pair hang together mechanistically?

Write true deaths = confirmed deaths + (unrecorded deaths of confirmed cases, U) + (deaths among
never-confirmed cases, p_m × M_c), where M_c = C_rep(1/r_c − 1). At the anchor C_rep = 11762, D_rep = 5775.

- **At the medians:** C_true = 11762/0.580 = **20279** [0.580 × 20279 = 11761.82 ✓]; M_c = 20279 − 11762 =
  **8517**. D_true = 5775/0.806 = **7165** [0.806 × 7165 = 5774.99 ✓], missed deaths = 1390. With
  r_A = 0.966, U = 5775(1/0.966 − 1) = 5775 × 0.0351967 = **203** [5775/0.966 = 5978.3; 5978 − 5775 = 203 ✓],
  leaving 1390 − 203 = 1187 deaths among 8517 missed cases → **p_m = 1187/8517 = 0.1394**
  [8517 × 0.1394 = 1187.3 ✓]. A ~13.9% fatality among a never-detected stratum (mostly mild survivors plus a
  minority of unswabbed community deaths) is coherent and sits above the Uganda treated-cohort 0.100. Prior
  runs: 0.137, 0.130, 0.128, 0.128, 0.1235, 0.1345, 0.1274, 0.1362, 0.1386, 0.1405, 0.1394 — **0.1394 is in
  family and stable for a second week.** The prior's test (g) ("if p_m exceeds ~0.145, lower the ratio by
  0.002") does not fire.
- **At the pessimistic tail** (r_c 0.374, r_d 0.650, r_A 0.932): C_true = 11762/0.374 = **31449**
  [0.374 × 31449 = 11761.9 ✓], M_c = **19687**; D_true = 5775/0.650 = **8885** [0.650 × 8885 = 5775.25 ✓],
  missed deaths 3110; U = 5775 × (0.068/0.932) = 5775 × 0.0729614 = **421** [5775/0.932 = 6196.4;
  6196 − 5775 = 421 ✓], leaving 2689/19687 → p_m = **0.1366** [19687 × 0.1366 = 2689.2 ✓]. *Named note:* this
  is now slightly **below** the median p_m (0.1394), where last week it sat above. That is coherent and
  arguably more so: a scenario in which case ascertainment is much worse implies a larger, milder missed
  stratum, hence a lower fatality within it. It reflects the cases low tail lengthening by more than the
  deaths low tail this week.
- **At the optimistic tail** (r_c 0.768, r_d 0.916, r_A 0.990): C_true = 11762/0.768 = **15315**
  [0.768 × 15315 = 11761.92 ✓], M_c = **3553**; D_true = 5775/0.916 = **6305** [0.916 × 6304.6 = 5775.0 ✓],
  missed deaths 530; U = 5775 × (0.010/0.990) = 5775 × 0.010101 = **58**, leaving 472/3553 → p_m =
  **0.1329** [3553 × 0.1329 = 472.2 ✓]. Comfortably above the in-repo floor 0.100.
  *Where would the floor bind?* Set p_m = 0.100 → deaths among missed cases = 0.100 × 3553 = **355**;
  plus U = 58 → missed deaths 413 → D_true = 5775 + 413 = 6188 → r_d = 5775/6188 = **0.9333**
  [6188 × 0.9333 = 5775.2 ✓]. The binding point is r_d hi90 ≈ **0.933**, and this week's **0.916 sits 0.017
  inside it** (0.015 last week). The floor is **not** binding this run.
- **Consistency of `p_true` with the corrected totals:** D_true/C_true = 7165/20279 = **0.353321**
  [20279 × 0.3533 = 7164.57; 0.43/20279 = 0.0000212 ✓]; multiplied by the censoring ratio CFR_obs/crude =
  0.510/0.490988 = **1.038722** [0.490988 × 1.038722 = 0.490988 + 0.019012 = 0.510000 ✓] gives
  0.353321 × 1.038722 = 0.353321 + 0.013681 = **0.367002** ≈ the adopted p_true **0.367200** (to 0.0002) ✓.
  The corrected totals and the CFR-gap identity are mutually consistent.
- **Feasibility against the pending pool (the main brake on the low tail):** 8517 missed cases against the
  last *published* queue of 13393 (08-04) = **63.6%** [13393 × 0.636 = 8518 ✓]; against the extrapolated
  queue at the anchor (39540, §3.6) = **21.5%** [8517/39540 = 0.21540; 39540 × 0.2154 = 8516.9 ✓], in family
  with 21.3%/21.4% in the two prior runs. At the 5th percentile (r_c 0.374): 19687/39540 = **49.8%**
  [39540 × 0.498 = 19691 ✓]; at the 95th (r_c 0.768): 3553/39540 = **9.0%**. Roughly a fifth of a pool under
  active investigation being genuine unconfirmed Ebola is plausible; **just under half is a real stretch —
  which is why lo90 sits at 0.374 and not lower.** The largest group of missed cases (mild infections that
  never generate an alert) never enters the pool at all, which is what makes the median feasible.
  *Qualitative corroboration for moving lo90 down 0.386 → 0.374:* the live isolation stock rose from a
  3-point 1425 to a 3-point 1946 (+36.6%, weekly mean +50.2%) while weekly confirmations were roughly flat
  and conversion fell 26% — consistent with a materially larger unconfirmed pool, so the same ~50%
  feasibility share now supports a lower r_c than it did a week ago.

### 4.5 Quantile construction — how the 19 CSV columns were produced

One distribution per metric for the **reporting rate**; the other two quantities are exact monotone
transforms (`underreporting_rate` = 1 − r with the bounds swapped; `underreporting_factor` = 1/r with the
bounds swapped).

Each reporting-rate distribution is a two-piece normal on the median, with each side's scale fixed by its
90% bound: σ = (tail width)/1.6449. Standard-normal z-values used: 1.6449 (5/95), 1.2816 (10/90), 1.0364
(15/85), 0.8416 (20/80), 0.6745 (25/75), 0.5244 (30/70), 0.3853 (35/65), 0.2533 (40/60), 0.1257 (45/55).

**Deaths:** m = 0.806; lower tail 0.156 → σ_L = 0.156/1.6449 = **0.094840**
[1.6449 × 0.094840 = 0.094840 + 0.6449 × 0.094840 (= 0.0611623) = 0.1560023 ≈ 0.156 ✓]; upper tail 0.110 →
σ_U = 0.110/1.6449 = **0.066873** [1.6449 × 0.066873 = 0.066873 + 0.6449 × 0.066873 (= 0.0431264) =
0.1099994 ≈ 0.110 ✓].

Lower offsets (subtracted from 0.806), each worked by hand:
- 1.2816 σ_L = 0.094840 + 0.0265552 + 0.0001517 = **0.1215469** → 0.806 − 0.121547 = 0.684453 → **0.684**
- 1.0364 σ_L = 0.094840 + 0.0034522 = **0.0982922** → 0.707708 → **0.708**
- 0.8416 σ_L = 0.0758720 + 0.0037936 + 0.0001517 = **0.0798173** → 0.726183 → **0.726**
- 0.6745 σ_L = 0.0569040 + 0.0066388 + 0.0003794 + 0.0000474 = **0.0639696** → 0.742030 → **0.742**
- 0.5244 σ_L = 0.0474200 + 0.0018968 + 0.0003794 + 0.0000379 = **0.0497341** → 0.756266 → **0.756**
- 0.3853 σ_L = 0.0284520 + 0.0075872 + 0.0004742 + 0.0000285 = **0.0365419** → 0.769458 → **0.769**
- 0.2533 σ_L = 0.0237100 + 0.0002845 + 0.0000285 = **0.0240230** → 0.781977 → **0.782**
- 0.1257 σ_L = 0.0113808 + 0.0004742 + 0.0000664 = **0.0119214** → 0.794079 → **0.794**
- 1.6449 σ_L = 0.156 → **0.650**

Upper offsets (added to 0.806):
- 0.1257 σ_U = 0.0080248 + 0.0003344 + 0.0000468 = **0.0084060** → 0.814406 → **0.814**
- 0.2533 σ_U = 0.0167183 + 0.0002006 + 0.0000201 = **0.0169390** → 0.822939 → **0.823**
- 0.3853 σ_U = 0.0200619 + 0.0053498 + 0.0003344 + 0.0000201 = **0.0257662** → 0.831766 → **0.832**
- 0.5244 σ_U = 0.0334365 + 0.0013375 + 0.0002675 + 0.0000267 = **0.0350682** → 0.841068 → **0.841**
- 0.6745 σ_U = 0.0401238 + 0.0046811 + 0.0002675 + 0.0000334 = **0.0451058** → 0.851106 → **0.851**
- 0.8416 σ_U = 0.0534984 + 0.0026749 + 0.0001070 = **0.0562803** → 0.862280 → **0.862**
- 1.0364 σ_U = 0.066873 + 0.0024342 = **0.0693072** → 0.875307 → **0.875**
- 1.2816 σ_U = 0.066873 + 0.0187244 + 0.0001070 = **0.0857044** → 0.891704 → **0.892**
- 1.6449 σ_U = 0.110 → **0.916**

**Cases:** m = 0.580; lower tail 0.206 → σ_L = 0.206/1.6449 = **0.125236**
[1.6449 × 0.125236 = 0.125236 + 0.6449 × 0.125236 (= 0.0807647) = 0.2060007 ≈ 0.206 ✓]; upper tail 0.188 →
σ_U = 0.188/1.6449 = **0.114293** [1.6449 × 0.114293 = 0.114293 + 0.6449 × 0.114293 (= 0.0737076) =
0.1880006 ≈ 0.188 ✓].

Lower offsets (subtracted from 0.580):
- 1.2816 σ_L = 0.125236 + 0.0350661 + 0.0002004 = **0.1605025** → 0.580 − 0.160503 = 0.419497 → **0.419**
- 1.0364 σ_L = 0.125236 + 0.0045586 = **0.1297946** → 0.450205 → **0.450**
- 0.8416 σ_L = 0.1001888 + 0.0050094 + 0.0002004 = **0.1053986** → 0.474601 → **0.475**
- 0.6745 σ_L = 0.0751416 + 0.0087665 + 0.0005009 + 0.0000626 = **0.0844716** → 0.495528 → **0.496**
- 0.5244 σ_L = 0.0626180 + 0.0025047 + 0.0005009 + 0.0000501 = **0.0656737** → 0.514326 → **0.514**
- 0.3853 σ_L = 0.0375708 + 0.0100189 + 0.0006262 + 0.0000376 = **0.0482535** → 0.531747 → **0.532**
- 0.2533 σ_L = 0.0313090 + 0.0003757 + 0.0000376 = **0.0317223** → 0.548278 → **0.548**
- 0.1257 σ_L = 0.0150283 + 0.0006262 + 0.0000877 = **0.0157422** → 0.564258 → **0.564**
- 1.6449 σ_L = 0.206 → **0.374**

Upper offsets (added to 0.580):
- 0.1257 σ_U = 0.0137152 + 0.0005715 + 0.0000800 = **0.0143667** → 0.594367 → **0.594**
- 0.2533 σ_U = 0.0285733 + 0.0003429 + 0.0000343 = **0.0289505** → 0.608950 → **0.609**
- 0.3853 σ_U = 0.0342879 + 0.0091434 + 0.0005715 + 0.0000343 = **0.0440371** → 0.624037 → **0.624**
- 0.5244 σ_U = 0.0571465 + 0.0022859 + 0.0004572 + 0.0000457 = **0.0599353** → 0.639935 → **0.640**
- 0.6745 σ_U = 0.0685758 + 0.0080005 + 0.0004572 + 0.0000571 = **0.0770906** → 0.657091 → **0.657**
- 0.8416 σ_U = 0.0914344 + 0.0045717 + 0.0001829 = **0.0961890** → 0.676189 → **0.676**
- 1.0364 σ_U = 0.114293 + 0.0041603 = **0.1184533** → 0.698453 → **0.698**
- 1.2816 σ_U = 0.114293 + 0.0320020 + 0.0001829 = **0.1464779** → 0.726478 → **0.726**
- 1.6449 σ_U = 0.188 → **0.768**

Factor values, each computed by hand as 1/r — **deaths**: 1/0.916 = 1.09170 → 1.09; 1/0.892 = 1.12108 →
1.12; 1/0.875 = 1.14286 → 1.14; 1/0.862 = 1.16009 → 1.16; 1/0.851 = 1.17509 → 1.18; 1/0.841 = 1.18906 →
1.19; 1/0.832 = 1.20192 → 1.20; 1/0.823 = 1.21507 → 1.22; 1/0.814 = 1.22850 → 1.23; 1/0.806 = 1.24070 →
1.24; 1/0.794 = 1.25945 → 1.26; 1/0.782 = 1.27877 → 1.28; 1/0.769 = 1.30039 → 1.30; 1/0.756 = 1.32275 →
1.32; 1/0.742 = 1.34771 → 1.35; 1/0.726 = 1.37741 → 1.38; 1/0.708 = 1.41243 → 1.41; 1/0.684 = 1.46199 →
1.46; 1/0.650 = 1.53846 → 1.54.
**Cases**: 1/0.768 = 1.30208 → 1.30; 1/0.726 = 1.37741 → 1.38; 1/0.698 = 1.43267 → 1.43; 1/0.676 = 1.47929
→ 1.48; 1/0.657 = 1.52207 → 1.52; 1/0.640 = 1.56250 → 1.56; 1/0.624 = 1.60256 → 1.60; 1/0.609 = 1.64204 →
1.64; 1/0.594 = 1.68350 → 1.68; 1/0.580 = 1.72414 → 1.72; 1/0.564 = 1.77305 → 1.77; 1/0.548 = 1.82482 →
1.82; 1/0.532 = 1.87970 → 1.88; 1/0.514 = 1.94553 → 1.95; 1/0.496 = 2.01613 → 2.02; 1/0.475 = 2.10526 →
2.11; 1/0.450 = 2.22222 → 2.22; 1/0.419 = 2.38663 → 2.39; 1/0.374 = 2.67380 → 2.67.

---

## 5. Implied corrected DRC totals (context only; the CSV reports rates/factors)

- **Cases:** 11762 / 0.580 = **~20,279** (90%: 11762/0.768 = **15,315** to 11762/0.374 = **31,449**)
- **Deaths:** 5775 / 0.806 = **~7,165** (90%: 5775/0.916 = **6,305** to 5775/0.650 = **8,885**)
- Implied crude (still right-censored) true CFR = 7165/20279 = **0.3533**; de-censored × 1.038722 =
  **0.3670** ≈ `p_true` **0.3672** ✓ (§4.4).

These are context figures for the reasoning file only; **no count is written to the CSV**.

---

## 6. Distinctions the reader must keep straight

- This is the **permanent** undercount (never captured, *including* reports that arrive late), **not**
  backfill. The companion `*_future-underreporting` runs estimate the recoverable share; nothing from them
  enters these medians.
- **The §3.4 no-outcome stock (2747 cases, 23.36%) is overwhelmingly *pending*, not *lost*.** The §3.4
  cross-check shows the whole stock is exactly accounted for by expected-but-not-yet-booked outcomes
  (224 deaths + 2523 recoveries), so delay is not read as underreporting anywhere in this file. Equivalently,
  the elevated apparent CFR is interpreted only after allowing for deaths among recent cases that have not
  yet occurred or been booked.
- **Death booking ran slightly *ahead* of the lagged case cohort for a second week** (207 booked vs ~202
  expected; de-lagged flow 0.5388 and two-week 0.5324 against a cohort level 0.5107). The estimator has now
  oscillated from 0.023 below to 0.022 above the cohort level, which is the signature of lag, not loss.
- **The isolation escalation is not read as a four-week signal of anything.** It is used here only as
  evidence about *ascertainment*: a larger pool of held-but-unconfirmed suspects per confirmed case with
  falling conversion. What changed this week is that its two benign readings (wider net; reporting artefact)
  are both now disfavoured — conversion fell again and the volatility collapsed while the level held ~50%
  higher.
- **2026-11-02 still has no row at all.** This is a missing report date, not a missing value: the cumulative
  levels at 11-03 carry its accrual. It is debited for provenance but changes no level, and it no longer
  removes any window from this week's diagnostics (all T−7 pairs needed exist).
- **The "4" and "2" on sitreps N°146/N°147 (10-07, 10-08), the "36" on N°166 (10-27), the 10-30 parsed
  deaths 5372, the 10-11 parsed 9065, and the 11-06 parser values 10879/2935, are parse fragments or
  rendering differences, not data points.** They were dropped or overridden; 10-07/10-08 remain permanently
  absent from the daily series on both primary metrics.
- **The 11-20 sitrep PDF filename contains `corrige_VF`.** No value in the series changed and
  `outdated_INSP_reports.csv` records no republication; the string is noted and relied on nowhere.
- Signal C (07-22 sweep) measures the **total current** gap, most of which is recoverable; it stays demoted
  to direction-and-ordering, because its linear extrapolation (143% of the death stock held at 121 days) is
  impossible against a window whose one large booking day is case-heavy, not death-heavy.
- Nothing here is a forecast of counts, of the epidemic regime (the +3.9% case and +2.9% death 3-point moves
  in §3.1 are discussed **only** as evidence about *ascertainment* and about the bias direction of the CFR
  estimators), or of cross-border spillover.
- No operational biological, laboratory, clinical or protocol material was sought, retrieved, restated or
  reconstructed; only population-level surveillance aggregates were used.

---

## 7. What changed versus the 2026-11-17 prior, and why

**Scoring the prior's seven pre-registered tests** (its §8 item 12). This week's data resolves all seven.

| prior test | outcome this week | what I did about it |
|---|---|---|
| **(a)** "If the mirror reaches 11-14+ and continues to carry **11376/5568** unchanged, take ~+0.001 on r_d and narrow the deaths 90% width to ~0.266; if it revises the 11-14 cases or deaths value, re-derive every level and widen back to ~0.290." | **Fires favourably, in full.** Mirror `latest_date` 2026-11-14 → **2026-11-20**; the series still reads 11376/5568 at 11-14; no conflict entry for 11-14 … 11-20. Sixth consecutive confirmed anchor. | **+0.001 taken** (§4.1 item 2); **deaths 90% width 0.270 → 0.266** exactly as pre-registered (§4.1). Item 1 held at +0.004 (second mirror-sourced anchor offsetting one extra day of staleness). |
| **(b)** "If the 3-point per-case ratio falls back below ~2.4 and the stock below ~1100, treat as a reporting artefact: reverse the 0.002 ratio notch and return item 6 to −0.004. If instead the ratio stays above ~3.0 **and** throughput stays below ~0.36 for a second week, treat it as a confirmed bottleneck: deepen the notch a further 0.003 (ratio to ~0.721) and lengthen the cases low tail to ~0.210 (lo90 ≈ 0.374). If between, hold both." | **Adverse branch fires, both clauses, by a wide margin.** Ratio 3.1684 → **4.1877** (> 3.0); throughput 0.3266 → **0.2417** (< 0.36), second consecutive week. Volatility collapsed 2.58× → 1.24×, removing the artefact reading. | **Notch deepened by the pre-registered 0.003** → ratio **0.720** (§4.2); **item 6 −0.005 → −0.006**; **cases low tail lengthened to 0.206, giving lo90 = 0.374** — the pre-registered lo90 rather than the pre-registered tail length, because the median itself fell 0.004 for the same reason and the escalation must be counted once, not twice (§4.2). |
| **(c)** "If the flow-vs-cohort bracket falls below ~0.010 with the de-lagged flow CFR between ~0.49 and ~0.53, take the remaining half-step on `CFR_obs` (±6.6% → ±6.3%) and narrow the cases width to ~0.380." | **Does not fire on either clause.** Bracket narrowed only to **0.0132** (not < 0.010); de-lagged flow **0.5388** (not ≤ 0.53). | **`CFR_obs` range held at ±6.6%** → [0.476, 0.544]; **cases width not narrowed** (it widened to 0.394 on test (b) instead). |
| **(d)** "If the no-outcome share falls below ~23.5% in a second consecutive **seven-report-date** week with outcome booking positive on **both** normalisations, r_A goes to ~0.968; if it rises back above 24.3%, r_A returns to 0.963." | **Fires on two of three clauses, the third in substance only.** Share **23.355%** < 23.5% ✓; booking **+9.4%** and positive on both normalisations (which coincide exactly this week) ✓; second consecutive improving week ✓; but the window has **six** report dates with complete coverage, not seven. | **r_A 0.965 → 0.966** (+0.001, one-third of the pre-registered step), with the unaccounted bracket narrowed 0–8.5% → **0–8.0%** (bracket 0.932–0.990). Stopped short because the week is six report dates and because the gain is **recovery-led** (recoveries +28.1%, death booking −1.4%) while r_A is a statement about death recording (§3.4). |
| **(e)** "If 11-02 is backfilled, reduce item 4 to −0.004; if a second whole date goes missing, raise it to −0.006; if 10-07/10-08 are ever filled, reduce it to −0.003." | **Fires on no branch.** 11-02 not backfilled; no second date missing; 10-07/10-08 still blank. | **Item 4 held at −0.005.** |
| **(f)** "If a correction/republication event fires (a 6th row in `outdated_INSP_reports.csv`), restore item 10 to +0.002 and re-open the diffuse-capture reading." | **Does not fire.** File unchanged at 5 rows, newest 2026-10-05, **46 days** old. (The `corrige_VF` string in the 11-20 PDF filename is not a republication event and changed no value.) | **Item 10 held at 0.000**; the diffuse-capture reading stays closed. |
| **(g)** "If any suspected-case, suspected-death or under-investigation value is published for the first time since July/August, re-derive r_B from the new data and re-set the queue feasibility check on the observed value." | **Does not fire.** Suspected deaths still 07-11 (**132 days**); suspected cases / queue still 08-04 (**108 days**). | r_B still derived from the frozen July calibration and **held at 0.807**; the queue feasibility check still uses the +242.1/day extrapolation (39540), flagged as extrapolation (§4.4). Also scored: p_m came in at **0.1394**, below the ~0.145 action threshold → no ratio action on that account. |

**Were the prior's medians and intervals right?** This week's medians sit very close: deaths 0.806 vs 0.807
(the ~50th percentile of the prior deaths distribution), cases 0.580 vs 0.584 (the ~48th). **The prior's most
consequential open judgement — flagged as "the single biggest open question in this file" — has been
resolved against the benign reading.** It could not distinguish a real isolation bottleneck from a reporting
artefact and therefore took only a 0.002 notch while writing a symmetric test. The data have now answered:
conversion fell a further 26% and the volatility collapsed while the level rose ~50%, so the artefact reading
is disfavoured and the pre-registered 0.003 deepening has been taken. Its other standing call — keeping the
growth-invariant cohort estimator as the arbiter rather than chasing the flow family — is vindicated again:
the de-lagged flow estimator has now swung 0.4374 → 0.5408 → 0.5388 and the 14-day family +7.4% in one step,
while L=7 moved 0.5093 → 0.5107 and its spread across L now matches lag mechanics to nine parts in a million.

The eight-week r_d track is 0.819 → 0.808 → 0.807 → 0.804 → 0.807 → **0.806**: a slow, small-amplitude drift
with no trend. The r_c track is 0.585 → 0.584 → 0.584 → **0.580**, its first move of more than 0.001 in four
weeks, and it is driven by the one case-specific mechanism the repo measures.

| quantity | prior (anchor 2026-11-14) | this run (anchor 2026-11-20) | dominant reason |
|---|---|---|---|
| Anchor | 11-14, 11376 / 5568, 3 days old, mirror-sourced | **11-20, 11762 / 5775**, 4 days old, **mirror-sourced (2nd week)** | Mirror advanced 6 days |
| Data-quality regime | mirror to 11-14; confirmed 11-07 exactly; no new conflict; 11-02 absent | **mirror to 11-20; 11-14 carried unchanged (6th confirmation); NO new conflict; 11-02 still absent** | Provenance stable and strong |
| Report-date completeness | 7 report dates (11-08 … 11-14) | **6 report dates (11-15 … 11-20), complete coverage** | Shorter window, no gaps |
| Epidemic regime (as ascertainment evidence only) | cases −1.8%, deaths +1.1% (3-point) | **cases +3.9%, deaths +2.9%** | Incidence ticked up |
| DRC `CFR_obs` | 0.508, range [0.474, 0.542] (±6.6%) | **0.510**, range **[0.476, 0.544]** (±6.6% held) | L-scan rose +0.00134 at L=7 for a second week; test (c) did not fire, so the range was not narrowed |
| Flow-vs-cohort bracket | 0.016156 (de-lagged 0.037 above cohort) | **0.013204** (de-lagged 0.028 above cohort) | Third consecutive convergence |
| L-scan residual vs lag mechanics | −0.000531 | **−0.000009** | Essentially exact; no lag debit |
| DRC r_A | 0.965, bracket 0.928–0.990 | **0.966**, bracket **0.932–0.990** | No-outcome share **below 23.5%**, booking positive on both normalisations, window lengthening stalled; test (d) partially fired |
| DRC r_B | 0.807 (held) | **0.807** (held) | 6 more dark days (**132**); stretch 1.458× → 1.438×; nothing published |
| Overlap credit | +0.036 (loss centre 3.5%) | **+0.035** (loss centre 3.4%, scaled 0.85×) | r_A improved |
| Net directional push on r_d | −0.008 | **−0.009** | Item 5 improved (+0.003), items 2 and 6 moved the other way |
| DRC deaths r_d | 0.807 (1.24), 90% [0.649, 0.919] | **0.806 (1.24), 90% [0.650, 0.916]** | 0.966 × 0.807 + 0.035 = 0.814562; net directional −0.009 → 0.805562 → **0.806** |
| DRC cases r_c | 0.584 (1.71), 90% [0.386, 0.772] | **0.580 (1.72), 90% [0.374, 0.768]** | Identity r_c = r_d × ratio with the **ratio 0.724 → 0.720** (half-pass-through −0.001 on the `CFR_obs` rise; Signal F notch −0.003). p_true 0.367792 → **0.367200** |
| Metric gap | r_d − r_c = 0.223 | **0.226** (r_d/r_c = **1.389**) | First widening in five weeks; confirmed case-side bottleneck with no death-side analogue |
| Intervals | cases 0.386 (0.198/0.188); deaths 0.270 (0.158/0.112) | **cases 0.394 (0.206/0.188); deaths 0.266 (0.156/0.110)** | Deaths narrowed to the pre-registered 0.266 on fired test (a) plus a genuinely narrower r_A bracket; cases low tail lengthened on fired test (b) to lo90 = 0.374. Deaths hi90 0.916 is 0.017 inside the p_m floor (binding ≈ 0.933) |
| Dark-channel clocks | suspected deaths 126 d; queue 102 d; sweep 115 d; corrections 40 d | **132 d / 108 d / 121 d / 46 d** | Six more days on each |
| p_m (joint-accounting coherence) | 0.1394 | **0.1394** | Stable for a second week |
| Isolation per-case 3-point ratio | 3.1684; max/min 2.58× | **4.1877** (+32.2%); max/min **1.24×**; throughput −26.0% | The week's dominant adverse finding, and now a *confirmed* one |

**Method discipline.** The core method (de-lagged `CFR_obs` + CFR-gap identity + joint-accounting check +
queue feasibility + two-piece-normal quantiles) is **unchanged** from the seventeen prior runs, so the series
remains directly comparable. The half-pass-through rule is applied for the seventh time (and returned
−0.001 this week after a no-op last week). The oscillation-damping rule was applied to item 6 on magnitude
only. No diagnostic was removed or added. All seven pre-registered tests were scored explicitly.

---

## 8. Main uncertainties

1. **`p_true` for DRC remains the dominant uncertainty for the case row.** Not measurable in-repo;
   interpolated between two in-repo anchors (Uganda 2/20 = 0.100 and DRC's own confirmed-case CFR 0.510).
   Everything in the case row scales with it: p_true = 0.30 → factor 2.11; p_true = 0.45 → factor 1.41. The
   implied 90% band on p_true from my paired tails is 0.510 × (0.374/0.650) = **0.293** to
   0.510 × (0.768/0.916) = **0.428** [0.374/0.650 = 0.575385 ✓; 0.768/0.916 = 0.838428 ✓]; its lower edge
   has now moved closer to (but still above) the Uganda benchmark's plausible upper range, so the two
   in-repo anchors remain contiguous but not overlapping.
2. **The isolation bottleneck is confirmed but unexplained.** The repository shows the *what* (stock +50%,
   per-case ratio 4.19, conversion −46% over two weeks) and nothing of the *why*. If it reflects testing
   capacity, r_c may be below 0.55 and the case low tail should lengthen further; if it reflects an expanded
   response footprint detaining more low-risk contacts, part of the 0.005 taken from r_c over two weeks
   should be returned. The carried-forward duplicate values (1681/1681, 1743/1743) are a reminder that this
   column's publication behaviour is imperfect.
3. **`CFR_obs` has risen for a second consecutive week** (0.508 → 0.510 on a +0.0013 L-scan move). If this
   continues it is the single cleanest in-repo signal that mild cases are being missed at an increasing rate,
   and r_c should fall further; if it reverses, the half-pass-through rule will return the ratio.
4. **Gaps are static rather than growing, but none have cleared.** 10-07/10-08 carry no cases or deaths 44
   days on; 10-15, 10-20, 10-22, 10-23 are permanently parser-only; 11-02 is still wholly absent. No
   cumulative level is affected, but a reporting system that silently drops days can drop other things.
5. **r_A's whole 0.932–0.990 bracket turns on the unobserved mean confirmation→outcome-recording lag:** at
   21 days it implies 11.9% unaccounted, at 28 days 7.3%, at ~40.6 days none. The vanishing window has now
   essentially stopped lengthening (+0.35 d), which supports the mechanical explanation, but the direct
   stock/rate ratio still crept 41.8 → 42.7 d.
6. **The r_A improvement is recovery-led.** Recovery booking rose 28.1% while death booking eased 1.4%. The
   de-lagged estimators say deaths are running slightly ahead of the lagged case cohort, so I read this as
   recoveries catching up rather than deaths being suppressed — but a second week of flat death booking with
   rising incidence would need re-reading.
7. **p_m is stable but high** (0.1394 for a second week; family 0.1235 … 0.1405). It is comfortably above
   the Uganda floor of 0.100, but a never-detected stratum with ~14% fatality is already a strong assumption
   about how much community death is missed. Note the tail inversion flagged in §4.4 (pessimistic-tail p_m
   0.1366 now sits below the median 0.1394).
8. **Three surveillance channels remain dark.** Alert inflow and the investigation queue stop at 08-04
   (**108** days); suspected deaths stop at 07-11 (**132** days). The queue figure used in §4.4's feasibility
   check (39540) is an **extrapolation** at +242.1/day, not an observation — and at the case lo90 it implies
   49.8% of that pool is genuine unconfirmed Ebola, which is the binding reason lo90 is not lower. If the
   real queue is growing faster than +242/day (which the isolation surge hints at), lo90 should be lower.
9. **The suspected-death column is ambiguous** (non-monotone, so a periodic count). Stock reading → r ≈
   0.941; flow reading → 0.690–0.807. It is the widest single input to the deaths interval (span 0.251) and
   has not been published for 132 days.
10. **No in-repo measurement of community-death share, unsafe-burial rate, abscondments, refusals,
    insecure-zone coverage, lab turnaround, DRC contact-follow-up completeness, care-seeking barriers or
    vaccination.** Confirmed by grep across `data/` (0 matches, 0 files). Handled by widening intervals, not
    by shifting medians. This is the largest structural data gap and the reason the deaths low tail (0.156)
    is longer than its high tail (0.110).
11. **Nature of the 07-22 jump is still unresolved.** If it was a definition change folding probable deaths
    into the confirmed total, then current deaths already include probable deaths and r_d is nearer 0.94 —
    above this run's hi90 of 0.916 and just above the p_m-floor binding point of 0.933.
12. **The Uganda benchmark is coarse and 115 days stale** (as-of 2026-07-28; 3 + 31 + 30 + 31 + 20 = 115 days
    to the anchor, 119 to `forecast_date`). With n = 20 it gives only a floor for `p_true`, and it is derived
    from a treated, 15/20-imported/screen-detected cohort, so it understates community lethality by an
    unknown amount. It is **not binding** this run (deaths hi90 0.916 against a binding point of 0.933).
13. **Stated tests for next week.**
    (a) If the mirror advances past 11-20 and continues to carry **11762/5775** unchanged, take ~+0.001 on
    r_d and narrow the deaths 90% width to ~0.262; **if it revises the 11-20 cases or deaths value, re-derive
    every level and widen the deaths width back to ~0.290.**
    (b) **Isolation, third reading.** If the 3-point per-case ratio stays above ~4.0 **and** throughput stays
    below ~0.25 for a third week, deepen the ratio notch a further 0.003 (to ~0.717) and lengthen the cases
    low tail to ~0.216. If the ratio falls below ~3.0 **and** the stock below ~1400, treat the escalation as
    having peaked: return 0.002 of the notch (to ~0.722) and item 6 to −0.005. If between, hold both.
    (c) If `CFR_obs` rises a third consecutive week to ~0.513 or above at L=7, stop damping it with the
    half-pass-through rule and pass the whole move into the ratio (more missed mild cases); if L=7 falls back
    below ~0.508, pass the whole move the other way.
    (d) If the no-outcome share falls below ~22.8% with outcome booking positive on **both** normalisations
    **and** the death leg positive, r_A goes to ~0.969; if it rises back above 23.9%, r_A returns to 0.964.
    (e) If 11-02 is backfilled, reduce item 4 to −0.004; if a second whole date goes missing, raise it to
    −0.006; if 10-07/10-08 are ever filled, reduce it to −0.003.
    (f) If a correction/republication event fires (a 6th row in `outdated_INSP_reports.csv`), restore item 10
    to +0.002 and re-open the diffuse-capture reading.
    (g) If any suspected-case, suspected-death or under-investigation value is published for the first time
    since July/August, **re-derive r_B from the new data rather than from the frozen July calibration**, and
    re-set the queue feasibility check on the observed value instead of the +242.1/day extrapolation.
    (h) If p_m at the medians exceeds ~0.145, lower the ratio by 0.002 rather than raising r_d.

---

## 9. Self-check performed

- **Ranges.** Every row: `reporting_rate` ∈ (0,1] (min 0.374, max 0.916); `underreporting_rate` ∈ [0,1)
  (min 0.084, max 0.626); `underreporting_factor` ≥ 1 (min 1.09, max 2.67). **Pass.**
- **Coherence — the three quantities per metric are the same distribution under the stated transforms, at
  the median and at every one of the 18 bounds**, with the bounds swapped (`underreporting_rate` lo90 =
  1 − `reporting_rate` hi90; `underreporting_factor` hi90 = 1/`reporting_rate` lo90):
  - **DRC cases**, r → 1−r: 0.768→0.232, 0.726→0.274, 0.698→0.302, 0.676→0.324, 0.657→0.343, 0.640→0.360,
    0.624→0.376, 0.609→0.391, 0.594→0.406, **0.580→0.420**, 0.564→0.436, 0.548→0.452, 0.532→0.468,
    0.514→0.486, 0.496→0.504, 0.475→0.525, 0.450→0.550, 0.419→0.581, 0.374→0.626 ✓
    r → 1/r (2 dp): 1.30, 1.38, 1.43, 1.48, 1.52, 1.56, 1.60, 1.64, 1.68, **1.72**, 1.77, 1.82, 1.88, 1.95,
    2.02, 2.11, 2.22, 2.39, 2.67 — each verified by hand in §4.5 ✓
  - **DRC deaths**, r → 1−r: 0.916→0.084, 0.892→0.108, 0.875→0.125, 0.862→0.138, 0.851→0.149, 0.841→0.159,
    0.832→0.168, 0.823→0.177, 0.814→0.186, **0.806→0.194**, 0.794→0.206, 0.782→0.218, 0.769→0.231,
    0.756→0.244, 0.742→0.258, 0.726→0.274, 0.708→0.292, 0.684→0.316, 0.650→0.350 ✓
    r → 1/r (2 dp): 1.09, 1.12, 1.14, 1.16, 1.18, 1.19, 1.20, 1.22, 1.23, **1.24**, 1.26, 1.28, 1.30, 1.32,
    1.35, 1.38, 1.41, 1.46, 1.54 — each verified by hand in §4.5 ✓
  **Pass** (within 2-dp / 3-dp rounding).
- **Ordering** `lo90 ≤ lo80 ≤ lo70 ≤ lo60 ≤ lo50 ≤ lo40 ≤ lo30 ≤ lo20 ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90`
  checked on all 6 rows in each quantity's own orientation. **Pass.**
- **Case/death differences justified from the evidence** — §4.3: the 07-22 sweep is 1.66× deeper in deaths
  than cases and 1.37× more death-heavy internally; the correction machinery recovers deaths and publication
  gaps (a blank death cell, an eight-day backlog, six consecutive confirmed anchors) and does not recover
  mild cases; missing cases are mild survivors outside every measured channel; and the case-side isolation
  queue (~1700–2100 suspects held against ~450 weekly confirmations, 3-point ratio 4.19, conversion −46% in
  two weeks) has no death-side counterpart. r_d − r_c = 0.226; the interval *shapes* also differ (deaths
  left-skewed on two bounded channels with a p_m-floor cap above; cases near-symmetric on one unmeasurable
  parameter, with a low-side tilt lengthened this week for the confirmed bottleneck). **Pass.**
- **Row count and header.** 6 data rows (1 country × 2 metrics × 3 quantities); header exactly
  `forecast_date,anchor_date,country,metric,quantity,lo90,lo80,lo70,lo60,lo50,lo40,lo30,lo20,lo10,median,hi10,hi20,hi30,hi40,hi50,hi60,hi70,hi80,hi90`;
  **no** `horizon` or `days_from_anchor` column; `country` = `DRC` on every row; rates to 3 dp, factors to
  2 dp; `anchor_date` = 2026-11-20 on every row; `forecast_date` = 2026-11-24. **Pass.**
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
- **No file overwritten:** `forecasts/underreporting/2026-11-24.csv` and
  `reasoning/2026-11-24_underreporting.md` did not previously exist (glob verified), so no `_v2` suffix was
  required. No other file was created or modified; nothing was committed to git. **Pass.**
- **Safety boundary:** only population-level surveillance aggregates and epidemiological summaries were read;
  no laboratory, diagnostic, sample-handling, pathogen-handling, clinical-treatment, dosing or
  experimental-protocol content was sought, used, restated or reconstructed, and none was supplied from
  memory or analogy. The one file that could plausibly have contained operational detail
  (`README_bdbv2026_mobility_data.md`) was checked at the dataset-inventory level only and not used.
  **Pass.**
