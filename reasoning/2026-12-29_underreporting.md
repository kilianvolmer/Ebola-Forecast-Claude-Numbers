# Current-underreporting nowcast — 2026 Bundibugyo Ebola outbreak, **DRC only**

**forecast_date:** 2026-12-29 (pipeline runtime contract)
**Information cutoff:** 2026-12-29T06:15Z — nothing published after this is used.
**Type:** present-state nowcast of the **permanent** undercount — true cases (by symptom onset) and true
deaths (by date of death) occurring up to `anchor_date` that are **never** reported as confirmed, *including*
reports that arrive after the anchor. Reports still pending are **not** underreporting here; those belong to
the late-reporting task. This is **not** a +1..+4 forecast of counts, regime or spillover.
**Country scope:** `country` = **DRC** only. Uganda enters solely as an in-repo *benchmark* for the
true-infection CFR (§4.2); no Uganda row is written.
**Output CSV:** `forecasts/underreporting/2026-12-29.csv` (6 data rows = 1 country × 2 metrics × 3
quantities, full 19-column quantile grid). No `_v2` suffix: `forecasts/underreporting/` previously held only
2026-07-28 … 2026-12-22 (glob verified twice); no 2026-12-29 file existed.
**Prior:** `prior_forecasts/` is **not mounted** this run (glob returns nothing). Per the runtime contract the
in-repo prior round is `forecasts/underreporting/2026-12-22.csv` + `reasoning/2026-12-22_underreporting.md`
(r_c 0.570 / r_d 0.799). It is a **prior, not a template**: every number below is re-derived from the data
files. §7 scores it, including its nine live pre-registered tests.

---

## 1. Sources actually read (all in-repo; no internet, no code execution; all arithmetic by hand)

| File (path under repo root) | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily national cumulative **confirmed** cases / deaths / recovered, plus `national_suspected_cases_in_isolation` and the (stale) suspected-case / suspected-death / under-investigation columns; 2026-05-14 → **2026-12-27**. **Nine** new dated rows since last week (12-19 … 12-27). **Seven of them (12-19 … 12-25) are complete on the primary metrics**; the last two (12-26, 12-27) are **blank on BOTH confirmed cases and confirmed deaths** (12-26 carries only `isolation` 229; 12-27 carries `recovered` 3963 and `isolation` 900) — verified directly, cause identified in §1.1. **Last week's 12-19 blank was BACKFILLED by the mirror to 13637 / 6843**, exactly 13566 + 71 and 6800 + 43. **2026-11-02 still has no row at all** (series jumps 11-01 → 11-03); **2026-10-07 and 2026-10-08 remain blank** on cases and deaths (rows 140–141 re-read directly); 10-25 still carries no isolation value. Rows re-read directly this run: 09-25 … 10-18, 10-17 … 12-27 (the whole recent block), plus 06-29/06-30 and the July suspected-death rows 07-01 … 07-11. **Last week's anchor row 12-18 still reads 13566 / 6800 / 3815 / 1036, unrevised; 12-12 still reads 13210 / 6598 / 3721 / 1082.** |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance = INSP (Institut National de Santé Publique, RDC) sitreps via the `INRB-UMIE/BDBV2026-Data` mirror plus a direct parse of the INSP sitrep PDF grid. **Mirror advanced 2026-12-18 → `latest_date` 2026-12-25** on all four live indicators: cases **14001**, deaths **7066**, recovered **3945**, isolation **846** — the anchor is mirror-sourced for a **seventh** consecutive week. `github_parser_conflicts` **grew 24 → 31 entries** (12-19 … 12-25). `insp_fallback` names **2026-12-27 / sitrep N°227** with `needed: true` and values cases `"59"`, deaths `"26"`, recovered `"3963"`, isolation `"900"`; `insp_gap_fallbacks` adds a **2026-12-26 / sitrep N°226** entry with cases `"47"`, deaths `"34"`, isolation `"229"`. In both the 59/26 and 47/34 are **daily increments, not cumulative totals**, and the combined series shows them **rejected** on the primary metrics while the stock/cumulative reads were accepted. Suspected cases / under-investigation still `latest_date` **2026-08-04** (270 / 13393); `national_cumulative_suspected_deaths` still **2026-07-11**, value **91**. |
| `data/processed/outdated_INSP_reports.csv` | **Unchanged — still 5 rows**, newest `moved_at` 2026-10-05T00:19Z (N°140 → N°141), now **81 days** old at the anchor (10-05 → 12-25 = 26 + 30 + 25). **Twelfth consecutive week with no republication/correction event.** |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Benchmark only: the fully-resolved cohort **20 confirmed cases / 2 deaths / 18 recoveries**, `total_persons_tested` 3525, `contacts_completed_21_day_follow_up` 821 of `contacts_listed_all_time` 831, as-of **2026-07-28** (byte-identical for an eighteenth week; **150** days stale at the anchor, 154 at `forecast_date`). Used **solely** as the in-repo floor for DRC's true-infection CFR (§4.2); the contact-follow-up figure is **Uganda's** and is not transferred to DRC. |
| `data/processed/uganda/numerical_data_uganda_cases.csv`, `.../numerical_data_uganda_metadata.json` | Listed, not used (Uganda line-level roster / provenance; outside DRC scope). |
| `data/processed/README_bdbv2026_mobility_data.md` | Listed at the inventory level, **not used**: the mobility mirror is OD travel-time / displacement / CDR relocation data only. No case-ascertainment, burial, alert-outcome or testing-coverage measurement. |
| `reasoning/2026-12-22_underreporting.md`, `forecasts/underreporting/2026-12-22.csv` | Prior (r_c 0.570 / r_d 0.799), its `CFR_obs` 0.516, L=7 cohort mean 0.517035, `p_true` 0.368424, ratio 0.714, r_A 0.967, r_B 0.807, its method, and its nine live pre-registered tests (§8 item 15 a–h, j), all scored in §7. |

### 1.1 Data-quality events this week

**The week's dominant event: last week's worst provenance item reversed.** The 2026-12-19 row, which the
prior had to leave blank on both primary metrics because the fallback supplied "new today" increments
(71 / 43) that the monotonicity guard rejected, has now been **filled by the mirror** with
**13637 / 6843** — exactly 13566 + 71 and 6800 + 43. The guard's conservatism cost one week of anchor
currency and nothing else; the fallback's content was correct *as increments*. The gap closed.

**Parser–mirror increment audit: 13 of 14 exact, one failure, anchor unaffected.** Re-derived by hand from
the series and `github_parser_conflicts`:

| date | mirror cases | Δ cases | parser cases | mirror deaths | Δ deaths | parser deaths |
|---|---|---|---|---|---|---|
| 12-19 | 13637 | 13637 − 13566 = **71** | **71** ✓ | 6843 | 6843 − 6800 = **43** | **43** ✓ |
| 12-20 | 13709 | **72** | **72** ✓ | 6879 | **36** | **36** ✓ |
| 12-21 | 13759 | **50** | **50** ✓ | 6917 | **38** | **38** ✓ |
| 12-22 | 13828 | **69** | **69** ✓ | 6955 | **38** | **38** ✓ |
| 12-23 | 13875 | **47** | **47** ✓ | 6974 | **19** | **19** ✓ |
| 12-24 | 13946 | **71** | **71** ✓ | 7021 | **47** | **43** ✗ |
| **12-25 (anchor)** | **14001** | **55** | **55** ✓ | **7066** | **45** | **45** ✓ |

**13 of 14 reconcile exactly; 12-24 fails on deaths only, by −4** (parser 43 against the mirror increment
47). The **anchor date 12-25 reconciles on both metrics**, and the failure is 4 in 7021 deaths (0.057%).

Two further parse-regime items, both on post-anchor dates:
- **12-26 and 12-27 fallbacks again supplied increments as cumulative values** (47/34 and 59/26). The
  monotonicity guard rejected both on the primary metrics, so the two newest rows are blank on cases and
  deaths. **Third consecutive week** in which the only channel able to extend the series past the mirror
  emits unusable primary values.
- **12-26 `isolation` = 229 was accepted into the series.** Against 846 on 12-25 and 900 on 12-27 this is a
  −73% one-day move that reverts the next day — on its face a wrong-cell read now sitting in the published
  series. It is **post-anchor and used nowhere** in this file, but it is debited as a parse defect.

> **Reading.** The parse regime remains unstable (one audit failure, one implausible accepted stock value,
> two rejected fallback rows), but it is **no worse than last week and materially better on content**: the
> 12-19 hole closed, seven complete rows arrived, and the anchor date itself audits clean. The prior's test
> (j) middle branch is the correct score, and it is debited once, in item 12, rather than spread across
> items (no double-counting).

**Seventh consecutive mirror-sourced anchor, and the previous anchor held again.** `latest_date` moved
2026-12-18 → **2026-12-25** on all four published indicators. Last week's anchor **12-18 (13566/6800) is
still carried unchanged**, with no conflict entry disputing its *cumulative* value — the **eleventh**
consecutive confirmation of a previously-published anchor. The prior's test (a) fires in its favourable
branch.

**Seven complete dated rows, plus two blank-primaries rows.** 12-19 … 12-25 each carry non-blank cases,
deaths, recovered and isolation; 12-26 and 12-27 do not. Seven calendar days and **seven report dates** in
the measurement window, so per-calendar-day and per-report-date normalisations coincide exactly again.

**The anchor is 4 days old** (12-25 → 12-29), the same as last week (prior rounds: 2, 3, 3, 3, 4, 4).

> **Disagreement with the series.** `data/processed/DRC_numerical_data_daily.csv` is the reference for all
> counts. The only in-repo figures that disagree with it are the **parser values retained in
> `github_parser_conflicts`** and the **rejected fallback values for 12-26 / 12-27**: the seven new
> daily-increment reads above (71/43, 72/36, 50/38, 69/38, 47/19, 71/43, 55/45 — increments, not cumulative
> totals, used nowhere as levels), the 12-26 fallback's 47/34 and the 12-27 fallback's 59/26, plus the
> standing earlier ones (12-06 … 12-18 increment reads; the 12-15 recovered mis-read 1135; 10-30 deaths 5372
> vs series 5058; 11-06 cases 10879 vs 10878 and recovered 2935 vs 2919; 10-27 isolation 36 vs 936; 10-11
> cases 9065 vs 9066; 08-02 under-investigation 14466 vs 14050; the 10-01/10-04/10-05/10-06 "4"/"2"
> fragments). In every case the series value is adopted, except the two standing `parser_preferred_override`
> dates (2026-08-08 cases 4209→**4294**, deaths 1916→**1960**; 2026-08-25 deaths 2755→**2744**).

**What improved this week.**
- **12-19 backfilled** (13637/6843) — last week's newest-row hole is gone, and test (e)'s "make it permanent"
  clause therefore does **not** fire.
- **Seven complete dated rows** (was six), the most since 12-12.
- **Eleventh consecutive confirmed anchor; seventh consecutive mirror-sourced anchor.**
- **13 of 14 audit reconciliations exact, and the anchor date audits clean on both metrics.**
- **Register momentum turned strongly positive** (§3.4): outcome booking **+14.7%** with **both legs
  positive** (deaths +12.9%, recoveries +18.5%); the no-outcome share fell at 2.6× last week's rate.
- **Isolation pressure eased sharply** (§3.6): 3-point per-case ratio **1.996** (−27.6%), 3-point stock
  **876.33** (−20.7%), throughput **0.5018** (+37.8%) — all three best of the recent record.
- **The flow-vs-cohort bracket narrowed** 0.0934 → **0.0678**, and the de-lagged flow crossed back **above**
  the cohort level.

**What did not improve / turned adverse.**
- **One audit failure (12-24 deaths, −4).**
- **12-26 and 12-27 blank on both primaries**; **12-26 isolation 229** accepted and implausible.
- **2026-11-02 was NOT backfilled.** The series still jumps 11-01 → 11-03.
- **10-07 and 10-08 still carry no cases or deaths**, now 79 and 78 days on. Permanently absent.
- **10-15, 10-20, 10-22 and 10-23 remain parser-only** (`insp_gap_fallbacks`).
- **No correction/republication event for a twelfth week** (`outdated_INSP_reports.csv` unchanged at 5 rows,
  newest 2026-10-05, **81 days** old).
- **Dark channels, darker still.** `national_cumulative_suspected_cases` / `..._under_investigation` stop at
  **2026-08-04** (270 / 13393): 08-04 → 12-25 = 27 + 30 + 31 + 30 + 25 = **143 days** stale (was 136).
  `national_cumulative_suspected_deaths` stops at **2026-07-11**, value 91: 20 + 31 + 30 + 31 + 30 + 25 =
  **167 days** stale (was 160). Twenty-second consecutive dark week.
- **The r_B extrapolation stretch widened again**, 1.403× → **1.583×** (§3.5).
- **Death booking resumed running ahead of the lagged case cohort** (+54 against expectation, §3.4), so this
  week's cohort-CFR rise is at least partly a catch-up artefact — named explicitly in §3.2 and §8.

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

`anchor_date` = the latest date on or before the 2026-12-29T06:15Z cutoff on which the DRC series reports
either cumulative confirmed cases or deaths = **2026-12-25**.

*Why 12-25 and not 12-26 or 12-27.* The series' last two rows **are** 2026-12-26 and 2026-12-27, but neither
carries a value for `national_cumulative_confirmed_cases` or `national_cumulative_confirmed_deaths` (verified
directly; 12-26 holds only `isolation` 229 and 12-27 holds `recovered` 3963 and `isolation` 900, because both
fallbacks' primary-metric values were increments and were rejected — §1.1). The anchor definition requires a
reported cumulative confirmed **case or death** value, so neither can anchor. 12-25 is the latest date that
does, on both metrics.

> **Anchor: 2026-12-25 — confirmed cases C = 14001, confirmed deaths D = 7066.** Four days before
> `forecast_date`. Auxiliary indicators current at the same date: `recovered` **3945**, `isolation`
> **846**. All of cases/deaths/recovered monotone; no reconstruction or quarantine needed. Source channel:
> **the mirror** (`latest_date` 2026-12-25 on all four indicator files), corroborated by INSP sitrep N°225
> and by the parser's exact-increment read for that date (+55/+45).

Older auxiliaries, used only where labelled: suspected cases / under-investigation at 2026-08-04; suspected
deaths at 2026-07-11.

*Target-definition note.* The series is indexed by report date, not by onset or death date. The quantity
nowcast is keyed to onset/death date up to the anchor, and includes reports that arrive later. The bridge
between the two is handled by (i) the lag-invariant de-lagged cohort CFR (§3.2) and (ii) the explicit
pending-vs-lost guard (§3.4), which prevents right-censoring from being read as underreporting.

---

## 3. Signals: value, arithmetic, direction, magnitude

### 3.0 Base quantities and the new window

**At the anchor (2026-12-25):**
- Crude cumulative CFR = 7066 / 14001 = **0.504678**
  [14001 × 0.5 = 7000.5; 7066 − 7000.5 = 65.5; 65.5/14001 = 0.004678 → 0.504678 ✓;
  back-check 14001 × 0.504678 = 7000.5 + 65.50 = 7066.0 ✓]
  (Prior anchor 12-18: 6800/13566 = 0.501253, so crude **rose** by 0.003425 in seven days =
  **+0.000489/day**, against +0.000297/day last week — the crude drift accelerated.)

**Increments since the prior anchor (12-18 → 12-25, 7 calendar days, 7 report dates):** cases **+435**
(62.143/day), deaths **+266** (38.000/day), recoveries **+130** (18.571/day). Incremental CFR = 266/435 =
**0.611494** [435 × 0.6 = 261.0; 435 × 0.011494 = 5.0; sum 266.0 ✓]. Against the prior window (12-12 → 12-18,
6 d) at 59.333 cases/day, 33.667 deaths/day, 15.667 recoveries/day → cases **+4.7%**
(62.143/59.333 = 1.04736), deaths **+12.9%** (38.000/33.667 = 1.12871), recoveries **+18.5%**
(18.571/15.667 = 1.18535) [59.333 × 1.04736 = 62.143 ✓; 33.667 × 1.12871 = 38.000 ✓;
15.667 × 1.18535 = 18.571 ✓]. **All three legs rose, and the two outcome legs rose fastest — the exact
mirror image of last week.**

**Published increments in the new window** (all values as published; none reconstructed):

| date | cases | Δ cases | deaths | Δ deaths | recovered | Δ rec | isolation |
|---|---|---|---|---|---|---|---|
| 12-18 (prior anchor) | 13566 | — | 6800 | — | 3815 | — | 1036 |
| 12-19 | 13637 | +71 | 6843 | +43 | 3849 | +34 | 909 |
| 12-20 | 13709 | +72 | 6879 | +36 | 3858 | +9 | 946 |
| 12-21 | 13759 | +50 | 6917 | +38 | 3885 | +27 | 890 |
| 12-22 | 13828 | +69 | 6955 | +38 | 3908 | +23 | 929 |
| 12-23 | 13875 | +47 | 6974 | +19 | 3921 | +13 | 909 |
| 12-24 | 13946 | +71 | 7021 | +47 | 3937 | +16 | 874 |
| **12-25 (anchor)** | **14001** | **+55** | **7066** | **+45** | **3945** | **+8** | **846** |
| 12-26 (post-anchor, primaries blank) | — | — | — | — | — | — | 229 |
| 12-27 (post-anchor, primaries blank) | — | — | — | — | 3963 | +18 | 900 |

[Case increments 71+72+50+69+47+71+55 = **435** = 14001 − 13566 ✓ (71+72=143; +50=193; +69=262; +47=309;
+71=380; +55=435). Death increments 43+36+38+38+19+47+45 = **266** = 7066 − 6800 ✓ (43+36=79; +38=117;
+38=155; +19=174; +47=221; +45=266). Recovered 34+9+27+23+13+16+8 = **130** = 3945 − 3815 ✓ (34+9=43; +27=70;
+23=93; +13=106; +16=122; +8=130).]

**Is there a reconciliation dump in this window?** No. The largest daily case booking is 72 (12-20) against
the window mean 62.143 = **1.159×**, with internal batch lethality 36/72 = **0.500**, *below* the running
incremental CFR 0.611. The largest daily death booking is 47 (12-24) against 38.000 = **1.237×**. Compare the
07-22 sweep's **4.59×** case multiple (§3.3): nothing here is a retrospective sweep. Cases and deaths carry an
unbroken run of dated rows from 11-03 to 12-25 (**53 of 53 dates**); the only absent date in the recent
record remains 11-02, and the two newest rows (12-26, 12-27) are blank on primaries.

### 3.1 Signal A — the flow CFR, and the de-lagged estimator

Trailing 7-day increments, cases(T) − cases(T−7) and deaths(T) − deaths(T−7). **No interpolation is used**;
only published date pairs enter. Every T−7 needed this week (12-12 … 12-18) exists.

| 7-day window ending | T−7 | new confirmed cases | new confirmed deaths | incremental CFR |
|---|---|---|---|---|
| 12-19 | 12-12 | 13637 − 13210 = **427** | 6843 − 6598 = **245** | 245/427 = **0.573770** |
| 12-20 | 12-13 | 13709 − 13278 = **431** | 6879 − 6635 = **244** | 244/431 = **0.566125** |
| 12-21 | 12-14 | 13759 − 13346 = **413** | 6917 − 6678 = **239** | 239/413 = **0.578693** |
| 12-22 | 12-15 | 13828 − 13392 = **436** | 6955 − 6710 = **245** | 245/436 = **0.561927** |
| 12-23 | 12-16 | 13875 − 13445 = **430** | 6974 − 6741 = **233** | 233/430 = **0.541860** |
| 12-24 | 12-17 | 13946 − 13493 = **453** | 7021 − 6767 = **254** | 254/453 = **0.560706** |
| **12-25 (anchor)** | 12-18 | 14001 − 13566 = **435** | 7066 − 6800 = **266** | 266/435 = **0.611494** |

[Checks: 427 × 0.573770 = 213.5 + 31.5 = 245.0 ✓; 431 × 0.566125 = 215.5 + 28.5 = 244.0 ✓;
413 × 0.578693 = 206.5 + 32.5 = 239.0 ✓; 436 × 0.561927 = 218.0 + 27.0 = 245.0 ✓;
430 × 0.541860 = 215.0 + 18.0 = 233.0 ✓; 453 × 0.560706 = 226.5 + 27.5 = 254.0 ✓;
435 × 0.611494 = 261.0 + 5.0 = 266.0 ✓.]

Three-point means, anchor end (12-23, 12-24, 12-25) vs the prior anchor's triple (12-16, 12-17, 12-18):
- **Cases:** (430 + 453 + 435)/3 = 1318/3 = **439.333/week = 62.762/day**, vs 1204/3 = **401.333** →
  **+9.5%** (439.333/401.333 = 1.09469) [401.333 × 1.09469 = 439.33 ✓].
- **Deaths:** (233 + 254 + 266)/3 = 753/3 = **251.000/week = 35.857/day**, vs 693/3 = **231.000** →
  **+8.7%** (251.000/231.000 = 1.08658) [231.000 × 1.08658 = 251.00 ✓].
- **Incremental CFR:** (0.541860 + 0.560706 + 0.611494)/3 = 1.714060/3 = **0.571353**, vs 0.575526 →
  **−0.7%**.

**Direction-of-bias check (de-lagged flow: deaths in a window vs cases in a same-length window shifted back
7 days), published dates only:**
- deaths 12-18…12-25 (7 d, 7066 − 6800 = **266**) vs cases 12-11…12-18 (7 d, 13566 − 13158 = **408**) →
  266/408 = **0.651961** [408 × 0.651961 = 204.0 + 62.0 = 266.0 ✓]
- deaths 12-19…12-25 (6 d, 7066 − 6843 = **223**) vs cases 12-12…12-18 (6 d, 13566 − 13210 = **356**) →
  223/356 = **0.626404** [356 × 0.626404 = 178.0 + 45.0 = 223.0 ✓]

Mean **0.639183** [(0.651961 + 0.626404)/2 = 1.278365/2 ✓]. Contemporaneous 3-point **0.571353**; de-lagged
**0.639183**; **bracket width 0.067830** (0.093434 last week). **The bracket narrowed by 27%, and the
de-lagged reading has crossed back ABOVE the cohort level (0.519813)** — the reverse of last week's
configuration. The mechanism is arithmetic and is the exact counterpart of last week's: the de-lagged
numerator is this week's recovered death booking (+8.7% on the 3-point) while its denominator is the
*previous* week's reduced case booking (408, 356).

Two-week check: deaths 12-11…12-25 = 7066 − 6575 = **491** against lagged cases 12-04…12-18 =
13566 − 12668 = **898** → 491/898 = **0.546771** [898 × 0.5 = 449; 898 × 0.046771 = 42.0; sum 491.0 ✓], i.e.
**0.027 above** the cohort level (0.519813), against 0.048 above a week ago. The gap narrowed for a second
week.

14-day smoothed 12-11 → 12-25: cases 14001 − 13158 = **843**, deaths **491**, ratio 491/843 = **0.582444**
[843 × 0.582444 = 421.5 + 69.5 = 491.0 ✓]. Preceding 14 days (11-27 → 12-11): cases 13158 − 12254 = **904**,
deaths 6575 − 6025 = **550**, ratio 550/904 = **0.608407** [904 × 0.608407 = 452.0 + 98.0 = 550.0 ✓] →
**−4.3%**. The 14-day family fell.

Consequence here: no separate median move on this account (§4.1 item 11 = 0.000, to avoid double-counting
with item 5 and with the `CFR_obs` pass-through). The `CFR_obs` **range is held** at ±6.6%: the prior's
narrowing clause required the bracket below ~0.010 **and** the de-lagged CFR in [0.49, 0.53]; the bracket is
**0.0678** and the de-lagged reading **0.6392** is well outside [0.49, 0.53], so it fails on both counts. The
bracket's *narrowing* is instead handled where it belongs — as **estimator dispersion**, releasing half of
last week's symmetric widening on the cases interval (−0.002 per side, §4.2).

### 3.2 Signal B — the de-lagged cohort CFR (the level estimator)

De-lagged cohort CFR = cumulative deaths by T+L ÷ cumulative cases by T. Under a pure lag-L model this
identity holds independently of the growth rate, which is why every prior run used it for the *level*.
Computed at three lags on the newest data, using only published date pairs. The construction holds the four
**numerators** fixed (D at 12-22, 12-23, 12-24, 12-25) and shifts the **denominators**.

| lag | cohorts used (T → T+L) | values | mean |
|---|---|---|---|
| L = 6 | 12-16→12-22, 12-17→12-23, 12-18→12-24, 12-19→12-25 | 6955/13445 = 0.517292; 6974/13493 = 0.516861; 7021/13566 = 0.517544; 7066/13637 = 0.518149 | **0.517462** |
| **L = 7** | 12-15→12-22, 12-16→12-23, 12-17→12-24, 12-18→12-25 | 6955/13392 = 0.519340; 6974/13445 = 0.518706; 7021/13493 = 0.520344; 7066/13566 = 0.520861 | **0.519813** |
| L = 8 | 12-14→12-22, 12-15→12-23, 12-16→12-24, 12-17→12-25 | 6955/13346 = 0.521130; 6974/13392 = 0.520759; 7021/13445 = 0.522202; 7066/13493 = 0.523679 | **0.521943** |

[L=6: 13445 × 0.517 = 6951.07, 3.93/13445 = 0.000292 → 0.517292 ✓. 13493 × 0.517 = 6975.88, −1.88/13493 =
−0.000139 → 0.516861 ✓. 13566 × 0.517 = 7013.62, 7.38/13566 = 0.000544 → 0.517544 ✓. 13637 × 0.518 = 7063.97,
2.03/13637 = 0.000149 → 0.518149 ✓. Sum 0.517292+0.516861 = 1.034153; +0.517544 = 1.551697;
+0.518149 = 2.069846; /4 = **0.517462** ✓ (2.069846/4 = 0.5174615).
L=7: 13392 × 0.519 = 6950.45, 4.55/13392 = 0.000340 → 0.519340 ✓. 13445 × 0.518 = 6964.51, 9.49/13445 =
0.000706 → 0.518706 ✓. 13493 × 0.520 = 7016.36, 4.64/13493 = 0.000344 → 0.520344 ✓. 13566 × 0.520 = 7054.32,
11.68/13566 = 0.000861 → 0.520861 ✓. Sum 0.519340+0.518706 = 1.038046; +0.520344 = 1.558390;
+0.520861 = 2.079251; /4 = **0.519813** ✓ (2.079251/4 = 0.5198128).
L=8: 13346 × 0.521 = 6953.27, 1.73/13346 = 0.000130 → 0.521130 ✓. 13392 × 0.520 = 6963.84, 10.16/13392 =
0.000759 → 0.520759 ✓. 13445 × 0.522 = 7018.29, 2.71/13445 = 0.000202 → 0.522202 ✓. 13493 × 0.523 = 7056.84,
9.16/13493 = 0.000679 → 0.523679 ✓. Sum 0.521130+0.520759 = 1.041889; +0.522202 = 1.564091;
+0.523679 = 2.087770; /4 = **0.521943** ✓.]

> **Week-over-week the L-scan ROSE at every lag, reversing last week's single-week fall:**
> L=6 0.514531 → **0.517462** (+0.002931); L=7 0.517035 → **0.519813** (+0.002778); L=8 0.519721 →
> **0.521943** (+0.002222). The level is now **0.0028 above** its pre-fall value of two weeks ago.
> The **L=6→L=8 spread is 0.521943 − 0.517462 = 0.004481**. Because this scan holds numerators fixed and
> shifts denominators, the mechanically exact prediction is CFR × (mean denominator shift)/(mean L=6
> denominator). Mean denominator shift per pair: C(12-16)−C(12-14) = 13445 − 13346 = 99;
> C(12-17)−C(12-15) = 13493 − 13392 = 101; C(12-18)−C(12-16) = 13566 − 13445 = 121; C(12-19)−C(12-17) =
> 13637 − 13493 = 144 → (99+101+121+144)/4 = 465/4 = **116.25** (= 2 days at 58.125 cases/day). Mean L=6
> denominator = (13445+13493+13566+13637)/4 = 54141/4 = **13535.25**.
> Prediction = 0.517462 × 116.25/13535.25 = 0.517462 × 0.0085885 = **0.004444**
> [13535.25 × 0.0085885 = 108.282 + 7.965 = 116.247 ✓; 0.5 × 0.0085885 = 0.0042943;
> 0.017462 × 0.0085885 = 0.00015; sum 0.0044443].
> **Residual = 0.004481 − 0.004444 = +0.000037**, i.e. essentially zero for a third consecutive week.
> **The lag model fits the spread; the scan geometry carries no lag-length information. No lag debit**
> (§4.1 item 7 = 0.000).
> Internal scatter: L=6 span **0.001288**, L=7 span 0.002155, L=8 span 0.002920. L=7 is retained as the
> primary family, as in all twenty-two prior runs.

**Other CFR readings at the anchor, for triangulation:**
- Crude at anchor **0.504678**; drift since 12-18 = **+0.000489/day**.
- 7-day incremental **0.611494**; contemporaneous 3-point flow **0.571353**; de-lagged flow **0.639183**;
  two-week de-lagged **0.546771**; 14-day **0.582444**.
- Flow resolved-outcome CFR 12-18 → 12-25 (7 d): deaths **266**, recoveries **130** → 266/396 =
  **0.671717** [396 × 0.67 = 265.32; 396 × 0.001717 = 0.68; sum 266.0 ✓], down from 0.682432 because the
  recovery leg rose faster than the death leg.
- Pooled resolved-outcome CFR at 12-25 (known biased **up**) = 7066/(7066 + 3945) = 7066/11011 =
  **0.641722** [11011 × 0.64 = 7047.04; 18.96/11011 = 0.001722 → 0.641722 ✓]. Track: 0.6400 → 0.6378 →
  0.6394 → 0.6406 → **0.6417** — a third consecutive uptick.

> **Adopted `CFR_obs` (confirmed-case CFR, DRC, current) = 0.519**, plausible range **[0.485, 0.553]**.
> Placed by the standing rule used in all twenty-two prior runs — at/just below the L=7 cohort mean, between
> L=6 and L=7: 0.519813 − 0.0009 = 0.518913 → **0.519** at 3 dp, the same 0.0009 offset every prior run
> used. This is a **+0.003 rise** from 0.516, the mechanical consequence of the L-scan's reversal.
> 0.519 lies strictly between L=6 (0.517462) and L=7 (0.519813) ✓.
> **The range is held at ±6.6%** (0.519 × 0.066 = 0.034254 → [0.484746, 0.553254] → **[0.485, 0.553]**).
>
> *Why the cohort estimator remains the level.* D(T+L)/C(T) is growth-rate-invariant by construction, is
> computed on the full cumulative stock, its internal scatter is 0.0013–0.0029, and its spread across L
> matches the exact denominator-shift mechanics to 4 parts in 100,000. Critically, it **does not use
> recoveries at all**, so neither the recovery-booking surge nor the general booking surge can drive it
> directly.
>
> *The mechanism, named, and the caveat that goes with it.* Last week the L-scan fell for the first time in
> six weeks and I read that as the five-week upward convergence resolving toward a lower current-cohort
> lethality. This week it reversed and more: the current-cohort readings also turned back up (de-lagged flow
> 0.482 → **0.639**, 7-day incremental 0.551 → **0.611**), and **death booking resumed running ahead of the
> lagged case cohort** (266 booked against ~212 expected, §3.4). So the rise is at least partly a *catch-up
> artefact*, exactly as last week's fall was partly a *slowdown artefact*. The prior pre-registered what to
> do with a reading at or above 0.519 — pass it through undamped and lengthen the cases low tail by 0.005 —
> and I take that action in full (§4.2, §7 test (c)). The artefact risk is handled where it belongs: in the
> interval, not by damping the median.
>
> *Named caveat.* Over the last three weeks L=7 has gone 0.5181 → 0.5170 → 0.5198, i.e. the "level" is
> oscillating within ±0.003 around ~0.518 while weekly booking swings ±15%. Treating any single week's move
> as a level shift is the main methodological risk in this file; §8.15(c) registers a test designed to
> settle it.

### 3.3 Signal C — count-harmonisation sweeps: direction and metric-ordering only; clock at 156 days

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

**Sweep clock: 07-22 → 12-25 = 156 days** (9 d to 07-31 + 31 Aug + 30 Sep + 31 Oct + 30 Nov + 25 Dec) against
a visible inter-sweep cadence of 32 / 7 / 16 days. Linear pro-rating of the last full interval would imply
156/16 × 11.40% = **111.2%** of cases and 156/16 × 18.97% = **184.9%** held-but-unprinted
[9.75 × 11.40 = 111.15; 9.75 × 18.97 = 184.96 ✓]. **Both remain impossible (>100%)**, against a window
whose largest death-booking multiple is 1.237×. **Signal C therefore contributes direction and metric
ordering only (deaths ~1.66× more under-ascertained than cases in depth) and no magnitude.** The debit for
the lengthening clock is held at −0.004 (§4.1 item 9) and not increased, because the mirror continues to
demonstrate that held material reaches print (seven consecutive mirror-sourced anchors; eleven consecutive
confirmed anchors; and this week a blank primary row *backfilled*), which bounds the *permanent* share of
the gap — and permanence is what this file measures.

### 3.4 Signal D — within-register death recording (r_A): momentum turned clearly favourable

Computed **at the anchor**: C = 14001, D = 7066, R = 3945.
- Resolved outcomes = 7066 + 3945 = **11011**; cases with no recorded outcome = 14001 − 11011 = **2990**;
  share = 2990/14001 = **21.356%** [14001 × 0.2 = 2800.2; 14001 × 0.01356 = 189.85; sum 2990.05 ✓].
- **Seventh consecutive fall, and the largest of the run since mid-November:** 23.954% → 23.355% → 23.152% →
  22.182% → 21.885% (12-12) → 21.753% (12-18) → **21.356% (12-25)**, i.e. **−0.397 pp in 7 days
  (−0.0567 pp/day)**, against −0.0220 pp/day last week — **2.6× faster clearing**.
- **The no-outcome stock still rose in absolute terms, but barely:** 2951 → **2990** (**+1.32%**), while
  cumulative cases rose 13566 → 14001 (**+3.207%**, 435/13566 = 0.032066) and resolved outcomes rose
  10615 → 11011 (**+3.730%**, 396/10615 = 0.037306) [2951 × 1.01322 = 2990.0 ✓]. **The register is now
  clearing 0.52 pp faster than new work arrives, against 0.17 pp last week.**

Under perfect outcome recording the no-outcome stock should equal the cases confirmed within the last
~(mean confirmation→outcome-recording lag) days. Cases confirmed in trailing windows to 12-25:

| trailing window (to 12-25) | cases confirmed | share of 14001 | excess over the observed 21.356% |
|---|---|---|---|
| 21 d (12-04 → 12-25) | 14001 − 12668 = 1333 | **9.521%** | **11.84 pp** |
| 28 d (11-27 → 12-25) | 14001 − 12254 = 1747 | **12.478%** | **8.88 pp** |
| 35 d (11-20 → 12-25) | 14001 − 11762 = 2239 | **15.992%** | **5.36 pp** |
| 42 d (11-13 → 12-25) | 14001 − 11316 = 2685 | **19.177%** | **2.18 pp** |
| 45 d (11-10 → 12-25) | 14001 − 11114 = 2887 | **20.620%** | **0.74 pp** |
| 46 d (11-09 → 12-25) | 14001 − 11042 = 2959 | **21.134%** | **0.22 pp** |
| **~46.60 d** | **≈ 2990** | **≈ 21.356%** | **0 (vanishes)** |
| 47 d (11-08 → 12-25) | 14001 − 10990 = 3011 | **21.506%** | −0.15 pp (none) |
| 49 d (11-06 → 12-25) | 14001 − 10878 = 3123 | **22.306%** | −0.95 pp (none) |

[14001 × 0.09521 = 1333.0 ✓; × 0.12478 = 1747.0 ✓; × 0.15992 = 2239.0 ✓; × 0.19177 = 2685.0 ✓;
× 0.20620 = 2887.0 ✓; × 0.21134 = 2959.0 ✓; × 0.21506 = 3011.0 ✓; × 0.22306 = 3123.0 ✓. Interpolation
between 46 d and 47 d: (21.356 − 21.134)/(21.506 − 21.134) = 0.222/0.372 = 0.5968 → 46 + 0.597 = **46.60 d**.]

**The vanishing window moved 42.41 → 44.42 → 45.78 → 46.60 days**, i.e. it **lengthened by 0.82 d while the
anchor moved +7 d (+0.117 d/d)**, against +0.227 d/d last week — **still lengthening, but at half the rate.**
The direct ratio check now moves the other way: 2990/62.143 = **48.11 days** of confirmations held without
outcome [62.143 × 48.11 = 2989.7 ✓], against 2951/59.333 = 49.74 last week — i.e. **−1.63 d, an
improvement**. *Named caveat:* the direct ratio is flattered this week because its denominator (the
case-booking rate) rose 4.7%; the vanishing-window measure, which uses the actual cumulative trajectory
rather than a current rate, is the more robust of the two and still says **+0.82 d**. The two no longer agree
in sign; I weight the robust one, which keeps a residual adverse reading on the lag.

**Supporting quality signals, this week clearly favourable:**
- Total outcome booking 12-18 → 12-25 (7 calendar days, **7 report dates**): deaths 266 (**38.000/day**) +
  recoveries 130 (**18.571/day**) = 396 = **56.571/day**, against 12-12 → 12-18's 296 = 49.333/day →
  **+14.7%** (56.571/49.333 = 1.14672) [49.333 × 1.14672 = 56.571 ✓], against **+4.7%** on confirmations.
  **Outcome booking rose three times faster than confirmations.**
  *Normalisation note:* both windows have report dates = calendar days (6/6 last week, 7/7 this week), so
  **per-calendar-day and per-report-date normalisations coincide exactly** and both are favourable.
- Composition: **both legs positive** — deaths 33.667 → **38.000/day** (**+12.9%**), recoveries 15.667 →
  **18.571/day** (**+18.5%**). The recovery leg, which collapsed two weeks ago, led the recovery.
- Pooled resolved-outcome CFR rose 0.640603 → **0.641722**, a third small uptick.

*The decisive change this week: the death-booking catch-up has resumed.* Deaths booked 12-18…12-25 = **266**
against the lagged-cohort expectation 408 × 0.519 = **211.8** — an **excess of ~54**, after last week's
deficit of ~4 and the five preceding weeks of excess (~5, ~18, ~28, ~28, ~38). **Deaths are again being
booked ahead of the lagged case cohort**, which is the known upward confound on the cohort CFR and the reason
§3.2 carries an explicit artefact caveat.

I therefore **hold the unaccounted bracket at 0–8.5%** and **hold the working centre at 3.2%**. Named
judgement, with the two sides stated: the *level and momentum* measures improved sharply (share −0.397 pp,
booking +14.7% on both legs and both normalisations, direct ratio −1.63 d) and argue for narrowing to 0–8.0%;
the *window-excess* measures all drifted up (28-day 8.46 → 8.88 pp, 35-day 5.17 → 5.36 pp, 42-day 1.94 → 2.18
pp) and the vanishing window lengthened again, arguing against. The prior's test (d) pre-registered the
narrowing to 0–8.0% **only** if the share fell below 21.0%; it is 21.356%, so the narrowing is not earned.
Hold.

Converting to missed deaths (at 12-25, C = 14001, D = 7066), with the share of the truly-lost who died set
at 25/33/45%:

| unaccounted share | count (of 14001) | died share | missed deaths | implied r_A |
|---|---|---|---|---|
| 1.8% | 252 | 25% | 63 | 7066/7129 = **0.991** [7129 × 0.99116 = 7065.98 ✓] |
| 3.2% | 448 | 33% | 148 | 7066/7214 = **0.979** [7214 × 0.97950 = 7066.1 ✓] |
| 8.5% | 1190 | 45% | 536 | 7066/7602 = **0.929** [7602 × 0.92949 = 7066.0 ✓] |

[14001 × 0.018 = 252.0 → 252; 252 × 0.25 = 63.0. 14001 × 0.032 = 448.0 → 448; 448 × 0.33 = 147.8 → 148.
14001 × 0.085 = 1190.1 → 1190; 1190 × 0.45 = 535.5 → 536.]

*Cross-check that the register does not force a loss (the formal pending-vs-lost guard).* At
`CFR_obs` = 0.519, expected eventual deaths among the 14001 confirmed by 12-25 = 14001 × 0.519 = **7266.5**
[14001 × 0.5 = 7000.5; × 0.019 = 266.0; sum = 7266.5 ✓] (recorded 7066 = 97.24%
[7266.5 × 0.9724 = 7066.0 ✓]), and expected eventual recoveries = 14001 − 7266.5 = **6734.5** (recorded 3945 =
58.58% [6734.5 × 0.5858 = 3944.9 ✓]); pending = (7266.5 − 7066) + (6734.5 − 3945) = 200.5 + 2789.5 = **2990** =
exactly the observed no-outcome stock ✓. **Deaths booked this week (266) exceed the lagged-cohort
expectation (~212) by ~54, i.e. the week drew ~54 out of the ~200-death pending allowance** rather than
adding to it — the allowance remains positive, so the guard passes, but with less headroom than last week.
This is the guard the task requires against reading *delay* as underreporting, and it passes exactly at the
anchor for the twenty-third consecutive run.

> **r_A ("within-register death recording") bracket 0.929–0.991, adopted centre 0.967** (prior 0.967,
> bracket 0.929–0.991; both held). Standing placement rule: ~0.011 below the working point
> (0.979 − 0.011 = **0.968**) and ~0.006 above the bracket midpoint ((0.929 + 0.991)/2 = 0.960;
> 0.960 + 0.006 = **0.966**). **The two legs straddle again**, so I take their mean,
> (0.968 + 0.966)/2 = **0.967**, and name that as the judgement. The prior's pre-registered test (d)
> specified ~0.971 if the share fell below 21.0% **and** booking turned positive on both normalisations with
> the death leg positive, and ~0.963 if the share rose back above 22.2% with booking negative for a third
> consecutive week. **Neither branch fires**: booking *did* turn positive on both normalisations with the
> death leg positive, but the share fell only to 21.356% (not < 21.0%). In that explicitly intermediate case
> the placement rule governs, and it gives **0.967**. The un-taken improvement (0.971 − 0.967 = 0.004) is
> credited at **half weight** as directional item 5 (+0.002, §4.1), which is the oscillation-damping rule
> applied to a diagnostic that was adverse last week and favourable this week.

### 3.5 Signal E — the suspected-death channel (deaths only), now dark for **167 days**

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
- The channel is 7 days darker still (**167 days**) — un-narrowable. *Adverse.*
- The extrapolation stretch from the frozen July calibration **widened back** to 38.000/24.0 = **1.583×**
  (1.403× last week). Track: 1.421, 1.736, 1.583, 1.403, **1.583**. On the smoother 3-point death flow
  (35.857/day) the stretch is 1.494×. *Adverse, but the prior's test (g) adverse clause (stretch > ~1.9×)
  does **not** fire.*

> **r_B held at 0.807** (prior 0.807, held for a ninth week). Named judgement: a channel that published
> nothing new should not move the level in either direction; staleness and extrapolation stretch are
> arguments about **uncertainty**, not level. The bracket is **not narrowed** — 167 days of darkness is the
> binding reason. r_B remains the **widest single input** to the deaths interval (0.690–0.941, span
> **0.251**) and the single largest reason the deaths low tail is long. Item 8 is **held at −0.004** rather
> than deepened, because the pre-registered deepening threshold (1.9×) is not reached; the fact that both
> sub-signals are adverse this week (where they offset last week) is noted and carried into §8.15(g).

### 3.6 Signal F — capacity / isolation: fifth benign week, and momentum reversed favourably

`national_suspected_cases_in_isolation`, at and around the anchor (all mirror-sourced; every T−7 needed
exists this week):

| date | isolation stock | cases in prior 7 d | suspects isolated per weekly confirmed case | check |
|---|---|---|---|---|
| 12-19 | 909 | 427 | 2.1288 | 427 × 2.1288 = 909.0 ✓ |
| 12-20 | 946 | 431 | 2.1948 | 431 × 2.1948 = 946.0 ✓ |
| 12-21 | 890 | 413 | 2.1550 | 413 × 2.1550 = 890.0 ✓ |
| 12-22 | 929 | 436 | 2.1307 | 436 × 2.1307 = 929.0 ✓ |
| 12-23 | 909 | 430 | **2.1140** | 430 × 2.1140 = 909.0 ✓ |
| 12-24 | 874 | 453 | **1.9294** | 453 × 1.9294 = 874.0 ✓ |
| **12-25 (anchor)** | **846** | **435** | **1.9448** | 435 × 1.9448 = 846.0 ✓ |

Three-point mean at the anchor (12-23, 12-24, 12-25) = (2.1140 + 1.9294 + 1.9448)/3 = 5.9882/3 =
**1.99607**, against last week's **2.7557** → **−27.6%** (1.99607/2.7557 = 0.72435) [2.7557 × 0.72435 =
1.9961 ✓] — far **below the 3.0 threshold**, and the fall is driven on both sides (stock down, weekly
confirmations up). Absolute stock, three-point = (909 + 874 + 846)/3 = 2629/3 = **876.33**, against 1104.67 →
**−20.7%** (876.33/1104.67 = 0.79330) [1104.67 × 0.79330 = 876.3 ✓], far below the 1400 threshold and the
lowest since early October.

**Throughput signal (confirmations per unit of isolation stock), 7-day cases ÷ same-day stock:** 12-23,
430/909 = **0.473047**; 12-24, 453/874 = **0.518307**; 12-25, 435/846 = **0.514184**
[909 × 0.473047 = 430.0 ✓; 874 × 0.518307 = 453.0 ✓; 846 × 0.514184 = 435.0 ✓]. Three-point mean
(0.473047 + 0.518307 + 0.514184)/3 = 1.505538/3 = **0.501846**, against 0.364250 last week → **+37.8%**
(0.501846/0.364250 = 1.37775) [0.364250 × 1.37775 = 0.50184 ✓] — **above the 0.40 recovery threshold**, far
above the 0.25 re-open threshold and well above the pre-escalation 0.3266.

**Level and volatility.** Weekly mean stock 12-19…12-25 (7 d) =
(909+946+890+929+909+874+846)/7 = 6303/7 = **900.43**, against 1109.17 → **−18.8%**. Within-week
**max/min = 946/846 = 1.1182×**, against 1.1033× last week — marginally more volatile but still among the
calmest of the record.
(Post-anchor, 12-26 shows **229** — a −73% one-day move reverting to 900 on 12-27. It lies beyond the anchor
and is **not used**; it is treated as a parse defect in §1.1 and debited in item 12.)

**Reading.** Fifth consecutive week inside both benign thresholds on level, and the **first week in which
all three measures — level, per-case ratio and throughput — moved favourably together.** The prior's test (b)
**full favourable branch fires**: ratio 1.996 < 3.0 ✓, 3-point stock 876.33 < 1400 ✓ for a fifth consecutive
week, **and** throughput 0.5018 recovered above 0.40 ✓. Response: **take the prescribed 0.003 shortening of
the cases low tail**, and **hold item 6 at −0.004** (the pre-registration prescribes no change to item 6, and
I do not move items that no test moves).

**The investigation-queue channel is dark for 143 days** (13393 at 08-04). Computing it against the anchor
gives 13393/14001 = 0.957, an **artefact** of a frozen numerator over a growing denominator, not evidence.
Last measured queue growth: 12010 (07-25) → 14673 (08-05) = +2663/11 d = **+242.1/day**; extrapolated 143
days from 08-04 gives 13393 + 143 × 242.1 = 13393 + 34620 = **48013** [242.1 × 143 = 242.1 × 140 = 33894;
+ 242.1 × 3 = 726.3; sum 34620.3 ✓] (used only for the feasibility check in §4.4, flagged as extrapolation,
not observation).

### 3.7 Signal G — reporting-system state, net

Positives: the mirror advanced **12-18 → 12-25** and **supplies the anchor for a seventh consecutive week**;
**12-18's 13566/6800 is carried unchanged**, the eleventh consecutive confirmation of a published anchor;
**the 12-19 blank was backfilled** to 13637/6843, closing last week's worst provenance item; the series
extended **seven** complete dated rows; **13 of 14 audit reconciliations are exact and the anchor date audits
clean on both metrics**; no published value was withdrawn or revised; the register's outcome booking turned
positive on both legs and both normalisations; and the capacity signature improved on all three measures.

Negatives: **one reconciliation failure (12-24 deaths, parser 43 vs mirror Δ 47)**; the **two newest rows
(12-26, 12-27) are blank on both primary metrics** because the fallback again emitted increments; the
**12-26 isolation value 229 is implausible** and was accepted into the series; the anchor is **4 days**
old; **11-02 was not backfilled**; **10-07 and 10-08 remain blank** on cases and deaths (79/78 days);
**10-15, 10-20, 10-22 and 10-23 remain permanently parser-only**; **no republication/correction event for a
twelfth week** (81 days); `suspected deaths` **167 days** dark; `suspected cases` / investigation queue
**143 days** dark; the harmonisation clock is at **156 days**; the **r_B stretch widened back to 1.583×**;
and **death booking resumed running ahead of the lagged case cohort** (+54), which makes this week's
cohort-CFR rise partly a catch-up artefact.

Net: **provenance improved materially** (hole closed, seven complete rows, 13/14 audit, anchor clean,
eleventh confirmed anchor) **while the substantive epidemiology is ambiguous** (register clearing faster and
capacity easing — both favourable — against a cohort CFR pushed up by a resumed death-booking catch-up,
which cuts case ascertainment). Last week's provenance debit is therefore partially withdrawn; the
substantive CFR move flows through the `CFR_obs` pass-through rather than through the directional items.

### 3.8 Signal H — what this repository cannot measure (widen only, never shift)

`Grep` across `data/` for `burial|community.?death|abscond|refus|turnaround|distrust|vaccin|insecur|
probable|case.?fatality|contact.?trac` (case-insensitive) returns **0 matches in 0 files**, re-run this week.
The task lists community-death share and unsafe burials, contact-follow-up gaps, suspected cases never
tested, and care-seeking/access barriers (distrust, mild presentation, abscondments, insecurity/access gaps)
among the signals to triangulate. For DRC **this repository contains no measurement of any of them**:

| task signal | in-repo measurement for DRC? | handled how |
|---|---|---|
| observed vs expected CFR | **yes** — §3.1, §3.2, §4.2 | drives both medians |
| deaths among recent cases not yet occurred/reported (delay guard) | **yes** — §3.4 cross-check; this week deaths booked ~54 *above* the lagged-cohort expectation, drawing on but not exhausting a ~200-death pending allowance | prevents delay being read as underreporting |
| community-death share / unsafe burials | **no** | widen; deaths low tail |
| contact-follow-up gaps | **no for DRC** (Uganda's 821/831 = 98.8% is a *Uganda* figure and is not transferred) | widen |
| suspected cases never tested | **partial only** — queue 143 days stale; isolation stock live but is a queue, not an outcome, and has now held inside both thresholds for five weeks with momentum favourable on all three measures | §3.6 direction (cases low tail), §4.4 feasibility (caps the case low tail) |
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
| **A** | deaths of confirmed cases never recorded | no-outcome-share test at the anchor, bracket 0–8.5% of cases, working centre 3.2%, × 25–45% dying (§3.4) | r_A ≈ 0.929–0.991, centre **0.967** (held) |
| **B** | deaths of people never confirmed as cases | suspected-death pool, stock and flow readings (§3.5); July-calibration stretch back to **1.583×** | r_B ≈ 0.690–0.941, centre **0.807** (held) |
| 1 | anchor **4 days** old (unchanged); series extended **7** complete dated rows (was 6); **anchor row mirror-sourced for a seventh consecutive week** (§1.1, §2) | timeliness unchanged, volume one notch better, provenance channel unchanged | **+0.004** (was +0.003; the prior's own scale had 3 d + 6 rows = +0.004, 4 d + 6 rows = +0.003) |
| 2 | **mirror reached 12-25 and still carries 12-18's 13566/6800 unchanged**; eleventh consecutive confirmation (§1.1) | the prior's pre-registered test (a), which specified **~+0.001** for exactly this outcome | **+0.001** (honouring the pre-registration) |
| 3 | parser audit **13 of 14 exact**, the one failure (12-24 deaths, −4) **does not touch the anchor**, which reconciles on both metrics (§1.1) | the prior's test (j) middle branch, which specified holding item 3 at **+0.001** | **+0.001** (held) |
| 4 | **10-07/10-08 still blank** (79/78 days); **10-15, 10-20, 10-22, 10-23 still parser-only**; **11-02 still absent and NOT backfilled** — but **12-19 WAS backfilled**, so test (e)'s "make the 12-19 debit permanent" clause does **not** fire (§1.1) | the prior's test (e) fires on no branch — the permanent gaps are unchanged and the transient one closed | **−0.005** (held; the new 12-26/12-27 blanks and the 12-26 isolation read are debited in item 12, not here, because their cause is the parse regime) |
| 5 | no-outcome share fell a seventh week to **21.356%** (−0.397 pp, 2.6× last week's rate); stock up only +1.32% against +3.21% cases and +3.73% resolved; outcome booking **+14.7%** positive on **both** normalisations with **both legs positive**; direct ratio −1.63 d; vanishing window +0.82 d (half last week's rate) (§3.4) | the prior's test (d) fires on neither branch (share did not reach 21.0%), so r_A was **held** at 0.967 rather than raised to the 0.971 the favourable branch would have given | **+0.002** — half the un-taken 0.004, by the oscillation-damping rule, since this diagnostic was adverse last week and favourable this week |
| 6 | isolation 3-point stock **876.33** (−20.7%), per-case ratio **1.99607** (−27.6%, <3.0 for a fifth week), throughput **0.501846** (+37.8%, >0.40), max/min **1.1182×** (§3.6) | the prior's test (b) **full favourable branch**: cases low-tail shortening only, no change to item 6 | **−0.004** (held) |
| 7 | L=6→L=8 spread **0.004481** vs the exact denominator-shift prediction **0.004444**, residual **+0.000037** (§3.2) | lag model fits; no lag-length signal from the scan geometry | **0.000** (held) |
| 8 | suspected-death indicator dark **167 days** (was 160); stretch **1.403× → 1.583×** (§3.5) | both sub-signals adverse this week, but the pre-registered deepening threshold (1.9×) is not reached | **−0.004** (held) |
| 9 | harmonisation sweeps: **156 days** since 07-22 (was 149); linear model implies impossible >100% held stock on **both** metrics; no sweep in the window (§3.3) | direction and metric ordering only | **−0.004** (held) |
| 10 | **no new correction event for a twelfth week** (`outdated_INSP_reports.csv` unchanged, newest **81 days** old) (§1.1) | too stale to earn credit; the prior's test (f) did not fire | **0.000** (held) |
| 11 | flow-vs-cohort bracket **narrowed 0.0934 → 0.0678** and the de-lagged flow crossed back **above** the cohort level; deaths booked 266 vs lagged expectation ~212 (§3.1, §3.4) | estimator dispersion, handled as interval width on the cases row (§4.2), not as a median move; the level move is handled by the `CFR_obs` pass-through | **0.000**; `CFR_obs` range **held** at ±6.6% |
| 12 | **parse-regime instability, three items**: the 12-24 deaths audit failure (−4, off-anchor), the 12-26/12-27 fallbacks emitting increments as cumulative values (guard rejected; both newest rows blank on primaries), and the implausible 12-26 isolation value 229 accepted into the series (§1.1) | the prior's test (j) middle branch — "one reconciliation fails **or** one new defect occurs" — specified holding item 12 at **−0.003**; all items share one cause and are debited once | **−0.003** (held) |
| — | community-death share, unsafe burials, insecurity, lab turnaround, DRC contact follow-up, care-seeking barriers, suspected-never-tested (§3.8) | **not in repo** | widen only |

**The oscillation-damping rule (carried over).** I credit at **half weight** any directional item whose sign
flipped relative to the previous run *and* which rests on a single weekly diagnostic that has demonstrably
oscillated. **Item 5 is exactly such a case** (register momentum: adverse last week, favourable this week),
and is credited at +0.002 against a full-weight 0.004 — the rule is applied explicitly. No other item flipped
sign (item 1 moves within sign). Items 1, 2, 3, 4, 10, 12 rest on directly observed provenance facts or on
pre-registered tests scored explicitly in §7.

**Arithmetic.** Naive independent product of the two measurable channels:
0.967 × 0.807 = **0.780369** [0.967 × 0.8 = 0.773600; 0.967 × 0.007 = 0.006769; sum = 0.780369 ✓].
That double-counts, because part of the suspected-death pool consists of already-confirmed cases' deaths
(channel A material). The standing overlap credit is **+0.041 at a channel-A loss centre of 4.0%**, scaled
proportionally to this week's loss centre 1 − 0.967 = **3.3%**: 0.041 × (3.3/4.0) = 0.041 × 0.825 =
**0.033825 → +0.034**.
0.780369 + 0.034 = **0.814369**.
Net the directional items:
+0.004 + 0.001 + 0.001 − 0.005 + 0.002 − 0.004 + 0.000 − 0.004 − 0.004 + 0.000 + 0.000 − 0.003 = **−0.012**
[running: 0.004; +0.001 = 0.005; +0.001 = 0.006; −0.005 = 0.001; +0.002 = 0.003; −0.004 = −0.001;
+0.000 = −0.001; −0.004 = −0.005; −0.004 = −0.009; +0.000 = −0.009; +0.000 = −0.009; −0.003 = **−0.012** ✓].
0.814369 − 0.012 = **0.802369** → **0.802** at 3 dp.

**Rounding judgement (named).** The computed value 0.802369 rounds naturally to **0.802**. Adopted
**r_d = 0.802**, three notches above the prior's 0.799.

*Reconciliation with last week:* the two measurable channels did not move at all (0.814369 → 0.814369: r_A
and r_B both held, so the overlap credit is identical), so **the whole +0.003 move is in the directional
net**, −0.015 → −0.012: item 1 +0.001 (seven complete rows, not six), item 5 +0.002 (register momentum
turned, credited at half weight). **Every component of the move is a provenance or register fact observed
this week.**

> **DRC deaths: reporting rate r_d median 0.802; 90% [0.647, 0.911].** Factor median **1.25**, 90%
> [1.10, 1.55]. (Prior 0.799 / 1.25, 90% [0.642, 0.909].) **The interval narrows by 0.003 to 0.264.**
> Arithmetic of the width, as the explicit net of the fired pre-registrations: start 0.267; test (a)'s
> favourable branch prescribes narrowing to **~0.264**, i.e. **−0.003**; test (j)'s middle branch prescribes
> **no width change**; 0.267 − 0.003 = **0.264**. The r_A bracket is unchanged (0.929–0.991), which supports
> holding rather than widening. Tails at the standing 0.587/0.413 split: 0.264 × 0.587 = 0.154968 →
> **0.155** low; 0.264 × 0.413 = 0.109032 → **0.109** high; 0.155 + 0.109 = 0.264 ✓. The low tail stays
> longer than the high tail for the unmeasurable channels of §3.8. The high tail is checked against the
> joint-accounting floor in §4.4, where it remains **non-binding** (binding point ≈ 0.933 against
> hi90 = 0.911, 0.022 inside).

### 4.2 Cases, via the CFR-gap identity

Every confirmed death is also a confirmed case, so with D_rep = r_d·D_true and C_rep = r_c·C_true,

> CFR_obs = D_rep/C_rep = p_true · (r_d / r_c)  ⇒  **r_c = r_d · p_true / CFR_obs**

with `CFR_obs` = **0.519** (§3.2) and `p_true` = the true CFR among *all* true DRC infections. Two in-repo
anchors bracket `p_true`:
- **Lower anchor (in-repo, small-n, labelled uncertain):** the fully-resolved Uganda cohort, 2/20 = **0.100**
  (`data/processed/uganda/numerical_data_uganda_numerical_values.csv`; 20 confirmed, 2 deaths, 18
  recoveries, all outcomes resolved, 3525 persons tested, as-of 2026-07-28). Same virus, same outbreak,
  near-complete ascertainment — but n = 20 and 15/20 imported/screen-detected. Used **only as a floor**.
- **Upper anchor (in-repo):** DRC's own confirmed-case CFR **0.519**, which is what `p_true` would equal if
  cases and deaths were ascertained equally well (r_c = r_d).

The operative judgement is the **ratio** p_true/CFR_obs = r_c/r_d. Prior runs: 0.727, 0.726, 0.728, 0.725,
0.725, 0.726, 0.724, 0.720, 0.721, 0.721, 0.715, 0.714.

| direction | evidence this week | strength |
|---|---|---|
| **down** (cases worse relative to deaths) | the cohort L-scan **rose at every lag** (L=7 0.517035 → **0.519813**, +0.00278, more than reversing last week's −0.00108), pulling `CFR_obs` 0.516 → **0.519**; the current-cohort readings also turned up (de-lagged flow 0.482 → **0.639**, 7-day incremental 0.551 → **0.611**) (§3.1, §3.2). A higher confirmed-case CFR with `p_true` broadly unmoved means relatively more missed mild cases | **decisive within the method**: the prior's test (c) pre-registered the ≥0.519 branch explicitly, including the undamped pass-through |
| **up** (cases better) | the isolation stock, per-case ratio **and** throughput all improved for the first time together, fifth consecutive benign week (§3.6) | **moderate**: the pre-registration prescribes a 0.003 low-tail shortening only, no ratio return |
| **up** | the joint-accounting coherence check puts p_m at the medians at **0.1417**, comfortably below the 0.145 ceiling, so test (h) does **not** fire and no corrective ratio trim is applied | **neutral this week** (it bound last week) |
| **neutral / discounted** | crude 0.5047, 7-day incremental 0.6115, 3-point flow 0.5714, two-week de-lagged 0.5468, de-lagged flow 0.6392 | **weak for the level, moderate for dispersion**: the family bracket narrowed from the record 0.0934 to 0.0678, which **releases half** of last week's symmetric widening |
| **caveat, not a direction** | death booking resumed running ahead of the lagged cohort (+54), so part of the `CFR_obs` rise is catch-up, not lethality (§3.4) | handled in the **low tail** (test (c)'s prescribed +0.005), not by damping the median |

> **Judgement: ratio 0.714 → 0.710 — a full undamped pass-through of the `CFR_obs` rise, with no test-(h)
> correction this week.**
> *Step 1, test (c) fires on its "rises back" branch.* The prior pre-registered: "If L=7 falls a second
> consecutive week to ~0.515 or below, pass the whole fall into the ratio undamped **and** shorten the cases
> low tail by 0.005. If L=7 **rises back to ~0.519 or above**, pass the whole move through undamped **and
> lengthen the cases low tail by 0.005** (this week's fall was then an artefact of the booking slowdown). If
> L=7 lands between ~0.516 and ~0.518, pass the move through undamped but make no tail change." L=7 =
> **0.519813 ≥ 0.519**, so the **second** branch fires. Full pass-through means holding `p_true` fixed at
> last week's **0.368424** and letting the ratio absorb the whole `CFR_obs` move:
> ratio = 0.368424/0.519 = **0.709873** [0.519 × 0.7 = 0.363300; 0.368424 − 0.363300 = 0.005124;
> 0.005124/0.519 = 0.009873; back-check 0.519 × 0.709873 = 0.363300 + 0.005124 = 0.368424 ✓] → **0.710** at
> 3 dp, i.e. **−0.004** from 0.714. **And the cases low tail is lengthened by 0.005**, as prescribed.
> *Step 2, Signal F.* Test (b)'s **full favourable branch** prescribes **no ratio return**, only a 0.003
> shortening of the cases low tail. So nothing is added back to the ratio here.
> *Step 3, test (h) does NOT fire.* At ratio 0.710 (r_c = 0.802 × 0.710 = 0.56942 → **0.569**) the
> joint-accounting fatality among never-detected cases is p_m = **0.1417** (worked in §4.4), **below** the
> pre-registered ceiling of ~0.145. No ratio correction. (Last week it fired at 0.1457; the ceiling has
> released, which is itself the check that last week's −0.002 trim was correctly sized and not structural.)

p_true = CFR_obs × ratio = 0.519 × 0.710 = **0.368490**
[0.5 × 0.710 = 0.355000; 0.019 × 0.710 = 0.013490; sum = 0.368490 ✓]. (Prior 0.368424 → **+0.000066**, a
0.02% move — which is precisely what an undamped pass-through is supposed to produce.)

r_c = r_d × ratio = 0.802 × 0.710 = **0.569420**
[0.8 × 0.710 = 0.568000; plus 0.002 × 0.710 = 0.001420; = 0.569420 ✓].
Equivalently via the identity: r_c = 0.802 × 0.368490 / 0.519.
0.802 × 0.368490 = 0.368490 × 0.8 + 0.368490 × 0.002 = 0.2947920 + 0.0007370 = **0.2955290**;
0.2955290/0.519 = **0.569324** [0.519 × 0.569 = 0.295311; 0.2955290 − 0.295311 = 0.000218; 0.000218/0.519 =
0.000420; → 0.569420... to 3 dp **0.569**]. Both routes give **0.569** at 3 dp (the 0.0001 difference is the
3-dp rounding of the ratio).
Adopted **r_c = 0.569** (prior 0.570).

Sensitivity to `p_true`, holding r_d = 0.802 and CFR_obs = 0.519:

| p_true | r_c = 0.802·p_true/0.519 | factor |
|---|---|---|
| 0.30 | 0.240600/0.519 = **0.464** | 2.16 |
| 0.35 | 0.280700/0.519 = **0.541** | 1.85 |
| **0.368490** | **0.569** | **1.76** |
| 0.45 | 0.360900/0.519 = **0.695** | 1.44 |
| 0.519 | **0.802** | 1.25 |

[0.519 × 0.463584 = 0.240600 ✓; 0.519 × 0.540848 = 0.280700 ✓; 0.519 × 0.695376 = 0.360900 ✓]

Sensitivity to `CFR_obs`, holding r_d = 0.802 and p_true = 0.368490 (numerator 0.295529):
CFR_obs = 0.485 → r_c = 0.295529/0.485 = **0.609** (factor 1.64); CFR_obs = 0.553 → r_c = **0.534**
(factor 1.87). [0.485 × 0.609339 = 0.295529 ✓; 0.553 × 0.534411 = 0.295529 ✓] Span **0.075**, essentially
unchanged, because the `CFR_obs` range is still ±6.6%.

Adopted median **r_c = 0.569** — a care/access multiplier of 0.368490/0.100 = **3.68×** over the Uganda
benchmark CFR (3.68× last week), and 0.368490/0.519 = **0.710** of DRC's own confirmed-case CFR. Both sit
strictly inside the bracket set by the two in-repo anchors.

> **DRC cases: reporting rate r_c median 0.569; 90% [0.370, 0.759].** Factor median **1.76**, 90%
> [1.32, 2.70]. (Prior 0.570 / 1.75, 90% [0.370, 0.762].) **90% width 0.392 → 0.389, tails 0.199 low /
> 0.190 high** (was 0.200/0.192). Reasoning, named, as the net of four terms:
> - **−0.002 on each side — estimator dispersion, half-released.** The flow-vs-cohort bracket narrowed from
>   the record 0.0934 to **0.0678** (−27%) and the de-lagged flow crossed back above the cohort level. Last
>   week's +0.004/side emergency widening is released by half, leaving +0.002/side relative to two weeks ago.
>   Symmetric, because the *level* of `CFR_obs` is better determined in both directions.
> - **+0.005 on the low tail — test (c)'s "rises back" branch**, fired as pre-registered: a cohort CFR that
>   oscillates by ±0.003 while booking swings ±15% carries more downside risk for case ascertainment than a
>   settled one.
> - **−0.003 on the low tail — test (b)'s full favourable branch**, fired as pre-registered (ratio, stock
>   **and** throughput all benign for the first time together).
> - **−0.001 on the low tail — queue feasibility.** At lo90 = 0.370 the implied missed-case count (23840) is
>   **49.65%** of the extrapolated investigation queue (48013, §4.4), just under the "real stretch" half-line
>   the prior identified; without the trim lo90 = 0.369 gives 49.87%, over it. Same rule, same size, as last
>   week.
> Net low tail 0.200 − 0.002 + 0.005 − 0.003 − 0.001 = **0.199**; high tail 0.192 − 0.002 = **0.190**.
> lo90 = 0.569 − 0.199 = **0.370**; hi90 = 0.569 + 0.190 = **0.759**. The dominant uncertainty — `p_true`
> between two bracketing in-repo anchors — remains roughly symmetric in r_c space, which is why the
> asymmetry is small (0.199 vs 0.190).

### 4.3 Why cases and deaths differ, justified from the evidence

The missing cases are overwhelmingly **mild-to-moderate infections that never seek care, never generate an
alert, and survive** — invisible by construction, and entirely outside any channel this repository measures.
A death produces a body and a burial, and in this response is actively hunted: the **direct in-repo proof**
is the 07-22 sweep, which recovered material **1.66× deeper in deaths than in cases** proportionally (18.97%
vs 11.40% of pre-event cumulative) with an internal batch CFR of **0.678** against a running 0.4945
(**1.37×** more death-heavy): a retrospective sweep of fatal/community material. The system retrospectively
recovers missed deaths and publication gaps — it has recovered a blank **death** cell (10-30 = 5058),
absorbed an eight-day backlog, **this week backfilled a whole blank-primaries row (12-19 → 13637/6843)**, has
now confirmed eleven consecutive published anchors, and has booked deaths ahead of the lagged case cohort in
six of the last seven weeks — and it does **not** retrospectively recover missed mild cases. Hence r_d > r_c
by a wide margin throughout. This week's largest booking day (12-20, +72 cases/+36 deaths, batch lethality
0.500, *below* the running 0.611) is the opposite of a fatal-material sweep, which leaves the 07-22 ordering
as the only sweep evidence in the repo.

**The case-side mechanism is the most closed it has been.** The isolation/throughput signature (§3.6) is
inside both thresholds for a fifth week and improved on all three measures at once. What has **not** changed
is the structural asymmetry: ~846–946 suspects held against ~413–453 weekly confirmations is still a
reservoir of potentially unconfirmed infection with **no death-side counterpart** — there is no queue of
bodies awaiting classification in this repository, and the one death-side queue there ever was (suspected
deaths) has been dark for 167 days and is handled separately as r_B.

This week: **r_d − r_c = 0.802 − 0.569 = 0.233** (prior 0.229 — the gap **widened by 0.004**), and
r_d/r_c = 0.802/0.569420 = **1.40852** ≈ CFR_obs/p_true = 0.519/0.368490 = **1.40845** = 1/0.710
[0.368490 × 1.40845 = 0.519000 ✓; 0.569420 × 1.40852 = 0.802000 ✓]. **The gap widened because the
`CFR_obs` rise was passed through undamped and, unlike last week, no test-(h) correction offset it.**

Second, independent reason the two differ in *interval shape*: the deaths distribution has two separately
estimable channels (r_A, r_B) whose pessimistic combination is bounded below by in-repo arithmetic and whose
optimistic combination is bounded above by the p_m floor (§4.4), so it is left-skewed (tails 0.155/0.109);
the cases distribution rests on a single unmeasurable parameter (`p_true`) that is nearly symmetric between
its two in-repo anchors, so it is near-symmetric (tails 0.199/0.190) and much wider.

### 4.4 Joint-accounting check — does the pair hang together mechanistically?

Write true deaths = confirmed deaths + (unrecorded deaths of confirmed cases, U) + (deaths among
never-confirmed cases, p_m × M_c), where M_c = C_rep(1/r_c − 1). At the anchor C_rep = 14001, D_rep = 7066.

- **At the adopted medians (ratio 0.710, r_c 0.569, r_d 0.802, r_A 0.967):** C_true = 14001/0.569 =
  **24606** [0.569 × 24606 = 14000.8 ✓]; M_c = 24606 − 14001 = **10605**. D_true = 7066/0.802 = **8810**
  [0.802 × 8810 = 7065.6 ✓]; missed deaths **1744**. U = 7066(1/0.967 − 1) = 7066 × 0.0341262 = **241**
  [7066/0.967 = 7307.1; 7307 − 7066 = 241 ✓], leaving 1744 − 241 = 1503 deaths among 10605 missed cases →
  **p_m = 1503/10605 = 0.1417** [10605 × 0.1417 = 1502.7 ✓]. **Below the 0.145 ceiling → test (h) does NOT
  fire** (§4.2 step 3). A ~14.2% fatality among a never-detected stratum (mostly mild survivors plus a
  minority of unswabbed community deaths) is coherent and sits above the Uganda treated-cohort 0.100. Prior
  runs: 0.1345, 0.1274, 0.1362, 0.1386, 0.1405, 0.1394, 0.1394, 0.1402, 0.1429, 0.1419, 0.1445 → **0.1417**,
  off the ceiling for the first time in two weeks.
- **At the pessimistic tail** (r_c 0.370, r_d 0.647, r_A 0.929): C_true = 14001/0.370 = **37841**
  [0.370 × 37841 = 14001.2 ✓], M_c = **23840**; D_true = 7066/0.647 = **10921**
  [0.647 × 10921 = 7065.9 ✓], missed deaths 3855; U = 7066 × (0.071/0.929) = 7066 × 0.0764263 = **540**
  [7066/0.929 = 7606.0; 7606 − 7066 = 540 ✓], leaving 3315/23840 → p_m = **0.1391**
  [23840 × 0.1391 = 3316.2 ≈ 3315 ✓].
  *Named note:* as in prior runs this sits **below** the median p_m (0.1417), which is coherent: a scenario
  in which case ascertainment is much worse implies a larger, milder missed stratum, hence a lower fatality
  within it.
- **At the optimistic tail** (r_c 0.759, r_d 0.911, r_A 0.991): C_true = 14001/0.759 = **18447**
  [0.759 × 18447 = 14001.3 ✓], M_c = **4446**; D_true = 7066/0.911 = **7757** [0.911 × 7757 = 7066.6 ✓],
  missed deaths 691; U = 7066 × (0.009/0.991) = 7066 × 0.0090817 = **64**, leaving 627/4446 → p_m =
  **0.1410** [4446 × 0.1410 = 626.9 ✓]. Comfortably above the in-repo floor 0.100.
  *Where would the floor bind?* Set p_m = 0.100 → deaths among missed cases = 0.100 × 4446 = **445**;
  plus U = 64 → missed deaths 509 → D_true = 7066 + 509 = 7575 → r_d = 7066/7575 = **0.9328**
  [7575 × 0.9328 = 7065.9 ✓]. The binding point is r_d hi90 ≈ **0.933**, and this week's **0.911 sits 0.022
  inside it** (0.024 last week). The floor is **not** binding this run.
- **Consistency of `p_true` with the corrected totals:** D_true/C_true = 8810/24606 = **0.358043**
  [24606 × 0.358 = 8808.9; +1.1/24606 = 0.000045 → 0.358045 ✓]; multiplied by the censoring ratio
  CFR_obs/crude = 0.519/0.504678 = **1.028379** [0.504678 × 1.028379 = 0.504678 + 0.014322 = 0.519000 ✓]
  gives 0.358043 × 1.028379 = 0.358043 + 0.010161 = **0.368204** ≈ the adopted p_true **0.368490** (to
  0.0003, the integer-rounding of C_true and D_true) ✓. The corrected totals and the CFR-gap identity are
  mutually consistent.
- **Feasibility against the pending pool (the main brake on the low tail):** 10605 missed cases against the
  last *published* queue of 13393 (08-04) = **79.2%** [13393 × 0.792 = 10607 ≈ 10605 ✓]; against the
  extrapolated queue at the anchor (48013, §3.6) = **22.1%** [48013 × 0.221 = 10611 ≈ 10605 ✓], in family
  with 21.3/21.4/21.5/21.3/21.7/22.1% in prior runs. At the 5th percentile (r_c 0.370): 23840/48013 =
  **49.65%** [48013 × 0.4965 = 23838 ≈ 23840 ✓]; at the 95th (r_c 0.759): 4446/48013 = **9.3%**. Roughly a
  fifth of a pool under active investigation being genuine unconfirmed Ebola is plausible; **just under half
  is a real stretch — which is why lo90 sits at 0.370 and was trimmed by 0.001 rather than extended** (at
  0.369 the share would be 49.87%). The largest group of missed cases (mild infections that never generate
  an alert) never enters the pool at all, which is what makes the median feasible.

### 4.5 Quantile construction — how the 19 CSV columns were produced

One distribution per metric for the **reporting rate**; the other two quantities are exact monotone
transforms (`underreporting_rate` = 1 − r with the bounds swapped; `underreporting_factor` = 1/r with the
bounds swapped).

Each reporting-rate distribution is a two-piece normal on the median, with each side's scale fixed by its
90% bound: σ = (tail width)/1.6449. Standard-normal z-values used: 1.6449 (5/95), 1.2816 (10/90), 1.0364
(15/85), 0.8416 (20/80), 0.6745 (25/75), 0.5244 (30/70), 0.3853 (35/65), 0.2533 (40/60), 0.1257 (45/55).

**Deaths:** m = 0.802; lower tail 0.155 → σ_L = 0.155/1.6449 = **0.0942310**
[1.6449 × 0.094231 = 0.094231 + 0.6449 × 0.094231 (= 0.060770) = 0.155001 ✓]; upper tail 0.109 →
σ_U = 0.109/1.6449 = **0.0662650** [1.6449 × 0.066265 = 0.066265 + 0.042735 = 0.109000 ✓].

Lower offsets (subtracted from 0.802), each worked by hand:
- 1.2816 σ_L = 0.0942310 + 0.0263847 + 0.0001508 = **0.1207665** → 0.802 − 0.120767 = 0.681233 → **0.681**
- 1.0364 σ_L = 0.0942310 + 0.0034300 = **0.0976610** → 0.704339 → **0.704**
- 0.8416 σ_L = 0.0753848 + 0.0037692 + 0.0001508 = **0.0793048** → 0.722695 → **0.723**
- 0.6745 σ_L = 0.0565386 + 0.0065962 + 0.0003769 + 0.0000471 = **0.0635588** → 0.738441 → **0.738**
- 0.5244 σ_L = 0.0471155 + 0.0018846 + 0.0003769 + 0.0000377 = **0.0494147** → 0.752585 → **0.753**
- 0.3853 σ_L = 0.0282693 + 0.0075385 + 0.0004712 + 0.0000283 = **0.0363073** → 0.765693 → **0.766**
- 0.2533 σ_L = 0.0188462 + 0.0047116 + 0.0002827 + 0.0000283 = **0.0238688** → 0.778131 → **0.778**
- 0.1257 σ_L = 0.0094231 + 0.0018846 + 0.0004712 + 0.0000660 = **0.0118449** → 0.790155 → **0.790**
- 1.6449 σ_L = 0.155 → **0.647**

Upper offsets (added to 0.802):
- 0.1257 σ_U = 0.0066265 + 0.0013253 + 0.0003313 + 0.0000464 = **0.0083295** → 0.810330 → **0.810**
- 0.2533 σ_U = 0.0132530 + 0.0033133 + 0.0001988 + 0.0000199 = **0.0167850** → 0.818785 → **0.819**
- 0.3853 σ_U = 0.0198795 + 0.0053012 + 0.0003313 + 0.0000199 = **0.0255319** → 0.827532 → **0.828**
- 0.5244 σ_U = 0.0331325 + 0.0013253 + 0.0002651 + 0.0000265 = **0.0347494** → 0.836749 → **0.837**
- 0.6745 σ_U = 0.0397590 + 0.0046386 + 0.0002651 + 0.0000331 = **0.0446958** → 0.846696 → **0.847**
- 0.8416 σ_U = 0.0530120 + 0.0026506 + 0.0001060 = **0.0557686** → 0.857769 → **0.858**
- 1.0364 σ_U = 0.0662650 + 0.0024120 = **0.0686770** → 0.870677 → **0.871**
- 1.2816 σ_U = 0.0662650 + (0.0185542 + 0.0001060) = **0.0849252** → 0.886925 → **0.887**
- 1.6449 σ_U = 0.109 → **0.911**

**Cases:** m = 0.569; lower tail 0.199 → σ_L = 0.199/1.6449 = **0.1209800**
[1.6449 × 0.12098 = 0.12098 + 0.0780200 = 0.1990000 ✓]; upper tail 0.190 → σ_U = 0.190/1.6449 =
**0.1155090** [1.6449 × 0.115509 = 0.115509 + 0.0744917 = 0.1900007 ≈ 0.190 ✓].

Lower offsets (subtracted from 0.569):
- 1.2816 σ_L = 0.1209800 + (0.0338744 + 0.0001936) = **0.1550480** → 0.569 − 0.155048 = 0.413952 → **0.414**
- 1.0364 σ_L = 0.1209800 + 0.0044037 = **0.1253837** → 0.443616 → **0.444**
- 0.8416 σ_L = 0.0967840 + 0.0048392 + 0.0001936 = **0.1018168** → 0.467183 → **0.467**
- 0.6745 σ_L = 0.0725880 + 0.0084686 + 0.0004839 + 0.0000605 = **0.0816010** → 0.487399 → **0.487**
- 0.5244 σ_L = 0.0604900 + 0.0024196 + 0.0004839 + 0.0000484 = **0.0634419** → 0.505558 → **0.506**
- 0.3853 σ_L = 0.0362940 + 0.0096784 + 0.0006049 + 0.0000363 = **0.0466136** → 0.522386 → **0.522**
- 0.2533 σ_L = 0.0241960 + 0.0060490 + 0.0003629 + 0.0000363 = **0.0306442** → 0.538356 → **0.538**
- 0.1257 σ_L = 0.0120980 + 0.0024196 + 0.0006049 + 0.0000847 = **0.0152072** → 0.553793 → **0.554**
- 1.6449 σ_L = 0.199 → **0.370**

Upper offsets (added to 0.569), σ_U = 0.1155090:
- 0.1257 σ_U = 0.0115509 + 0.0023102 + 0.0005775 + 0.0000809 = **0.0145195** → 0.583520 → **0.584**
- 0.2533 σ_U = 0.0231018 + 0.0057755 + 0.0003465 + 0.0000347 = **0.0292585** → 0.598259 → **0.598**
- 0.3853 σ_U = 0.0346527 + 0.0092407 + 0.0005775 + 0.0000347 = **0.0445056** → 0.613506 → **0.614**
- 0.5244 σ_U = 0.0577545 + 0.0023102 + 0.0004620 + 0.0000462 = **0.0605729** → 0.629573 → **0.630**
- 0.6745 σ_U = 0.0693054 + 0.0080856 + 0.0004620 + 0.0000578 = **0.0779108** → 0.646911 → **0.647**
- 0.8416 σ_U = 0.0924072 + 0.0046204 + 0.0001848 = **0.0972124** → 0.666212 → **0.666**
- 1.0364 σ_U = 0.1155090 + 0.0042045 = **0.1197135** → 0.688714 → **0.689**
- 1.2816 σ_U = 0.1155090 + (0.0323425 + 0.0001848) = **0.1480363** → 0.717036 → **0.717**
- 1.6449 σ_U = 0.190 → **0.759**

Factor values, each computed by hand as 1/r — **deaths**: 1/0.911 = 1.09770 → 1.10; 1/0.887 = 1.12740 →
1.13; 1/0.871 = 1.14811 → 1.15; 1/0.858 = 1.16550 → 1.17; 1/0.847 = 1.18064 → 1.18; 1/0.837 = 1.19474 →
1.19; 1/0.828 = 1.20773 → 1.21; 1/0.819 = 1.22100 → 1.22; 1/0.810 = 1.23457 → 1.23; 1/0.802 = 1.24688 →
1.25; 1/0.790 = 1.26582 → 1.27; 1/0.778 = 1.28535 → 1.29; 1/0.766 = 1.30548 → 1.31; 1/0.753 = 1.32802 →
1.33; 1/0.738 = 1.35501 → 1.36; 1/0.723 = 1.38313 → 1.38; 1/0.704 = 1.42045 → 1.42; 1/0.681 = 1.46843 →
1.47; 1/0.647 = 1.54560 → 1.55.
**Cases**: 1/0.759 = 1.31752 → 1.32; 1/0.717 = 1.39470 → 1.39; 1/0.689 = 1.45138 → 1.45; 1/0.666 = 1.50150
→ 1.50; 1/0.647 = 1.54560 → 1.55; 1/0.630 = 1.58730 → 1.59; 1/0.614 = 1.62866 → 1.63; 1/0.598 = 1.67224 →
1.67; 1/0.584 = 1.71233 → 1.71; 1/0.569 = 1.75747 → 1.76; 1/0.554 = 1.80505 → 1.81; 1/0.538 = 1.85874 →
1.86; 1/0.522 = 1.91571 → 1.92; 1/0.506 = 1.97628 → 1.98; 1/0.487 = 2.05339 → 2.05; 1/0.467 = 2.14133 →
2.14; 1/0.444 = 2.25225 → 2.25; 1/0.414 = 2.41546 → 2.42; 1/0.370 = 2.70270 → 2.70.

[Spot checks of the reciprocals: 0.911 × 1.09770 = 1.00000 ✓; 0.847 × 1.18064 = 1.00000 ✓;
0.802 × 1.24688 = 1.00000 ✓; 0.738 × 1.35501 = 1.00000 ✓; 0.647 × 1.54560 = 1.00000 ✓;
0.759 × 1.31752 = 1.00000 ✓; 0.647 × 1.54560 = 1.00000 ✓; 0.569 × 1.75747 = 1.00000 ✓;
0.506 × 1.97628 = 1.00000 ✓; 0.444 × 2.25225 = 1.00000 ✓; 0.370 × 2.70270 = 1.00000 ✓.]

---

## 5. Implied corrected DRC totals (context only; the CSV reports rates/factors)

- **Cases:** 14001 / 0.569 = **~24,606** (90%: 14001/0.759 = **18,447** to 14001/0.370 = **37,841**)
- **Deaths:** 7066 / 0.802 = **~8,810** (90%: 7066/0.911 = **7,757** to 7066/0.647 = **10,921**)
- Implied crude (still right-censored) true CFR = 8810/24606 = **0.3580**; de-censored × 1.028379 =
  **0.3682** ≈ `p_true` **0.3685** ✓ (§4.4).

These are context figures for the reasoning file only; **no count is written to the CSV**.

---

## 6. Distinctions the reader must keep straight

- This is the **permanent** undercount (never captured, *including* reports that arrive late), **not**
  backfill. The companion `*_future-underreporting` runs estimate the recoverable share; nothing from them
  enters these medians.
- **The §3.4 no-outcome stock (2990 cases, 21.36%) is overwhelmingly *pending*, not *lost*.** The §3.4
  cross-check shows the whole stock is exactly accounted for by expected-but-not-yet-booked outcomes
  (~200 deaths + ~2790 recoveries), so delay is not read as underreporting anywhere in this file.
  Equivalently, the elevated apparent CFR is interpreted only after allowing for deaths among recent cases
  that have not yet occurred or been booked.
- **Death booking resumed running ahead of the lagged case cohort this week** (266 booked vs ~212 expected,
  after last week's small deficit). That restores the catch-up regime; it is the reason the cohort CFR rose
  and the reason the rise is flagged as partly an artefact — handled in the interval, not by damping the
  median, because the prior pre-registered the undamped pass-through.
- **The isolation column is not read as a four-week signal of anything.** It is used here only as evidence
  about *ascertainment*. The pre-registered response (cases low tail −0.003; no ratio return) is taken, and
  no more.
- **The flow-vs-cohort bracket (0.0678) is treated as dispersion, not as level.** Its narrowing releases
  0.002 per side on the cases interval and moves no median.
- **2026-12-26 and 2026-12-27 are in the series but are blank on both confirmed cases and confirmed deaths**,
  because the fallbacks supplied "new today" increments (47/34 and 59/26) that the monotonicity guard
  rejected. Neither can anchor, and nothing below depends on them. 12-27's `recovered` 3963 and `isolation`
  900 are accepted but unused (post-anchor); **12-26's `isolation` 229 is implausible** and is treated as a
  parse defect, not as evidence.
- **2026-12-19, which last week was blank on both primaries, was backfilled to 13637/6843** — equal to the
  rejected fallback's increments added to the 12-18 levels. The guard was conservative, not wrong.
- **2026-11-02 still has no row at all.** This is a missing report date, not a missing value: the cumulative
  levels at 11-03 carry its accrual. It is debited for provenance but changes no level.
- **The seven new parser values for 12-19 … 12-25 (71/43, 72/36, 50/38, 69/38, 47/19, 71/43, 55/45) are
  daily increments, not cumulative totals.** They are used nowhere as levels; they are used only as an
  arithmetic audit of the mirror (§1.1), which **failed once, on 12-24 deaths**. The older parse fragments
  remain dropped or overridden; 10-07/10-08 remain permanently absent from the daily series on both primary
  metrics.
- Signal C (07-22 sweep) measures the **total current** gap, most of which is recoverable; it stays demoted
  to direction-and-ordering, because its linear extrapolation now exceeds 100% on **both** metrics at 156
  days, which is impossible.
- Nothing here is a forecast of counts, of the epidemic regime (the +9.5% case and +8.7% death 3-point moves
  in §3.1 are discussed **only** as evidence about *ascertainment* and about the bias direction of the CFR
  estimators), or of cross-border spillover.
- No operational biological, laboratory, clinical or protocol material was sought, retrieved, restated or
  reconstructed; only population-level surveillance aggregates were used.

---

## 7. What changed versus the 2026-12-22 prior, and why

**Scoring the prior's nine live pre-registered tests** (its §8 item 15; test (i) was retired last week on its
own terms and does not reappear). This week's data resolves all nine.

| prior test | outcome this week | what I did about it |
|---|---|---|
| **(a)** "If the mirror advances past 12-18 and continues to carry **13566/6800** unchanged, take ~+0.001 on r_d and narrow the deaths 90% width to ~0.264; if it revises the 12-18 cases or deaths value, re-derive every level and widen the deaths width back to ~0.295." | **Fires favourably.** Mirror `latest_date` 2026-12-18 → **2026-12-25**; the series still reads 13566/6800 at 12-18; no conflict disputes that cumulative value. Eleventh consecutive confirmed anchor; seventh consecutive mirror-sourced anchor. | **+0.001 taken** (§4.1 item 2) and **deaths width set to 0.264** exactly as prescribed (test (j)'s middle branch prescribes no competing width change, so unlike last week there is nothing to net against). Item 1 raised +0.003 → **+0.004** (seven complete rows, not six; anchor age unchanged at 4 d). |
| **(b)** "If the 3-point per-case ratio stays below ~3.0 **and** the 3-point stock below ~1400 for a fifth consecutive week **and** throughput recovers above ~0.40, shorten the cases low tail a further 0.003 to ~0.197. If the ratio rises above ~3.3 **or** throughput falls below ~0.30, take item 6 to −0.006 and lengthen the cases low tail to ~0.206. If both hold flat, change nothing." | **Full favourable branch fires, fifth consecutive benign week.** Ratio **1.99607** (<3.0, and **−27.6%** w/w); 3-point stock **876.33** and weekly mean **900.43** (both <1400); throughput **0.501846** (**+37.8%**, above 0.40). Adverse clause does **not** fire. | **Cases low tail −0.003** as prescribed; **item 6 held at −0.004** (the pre-registration prescribes no change to it); **no ratio return**. |
| **(c)** "If L=7 **falls a second consecutive week** to ~0.515 or below, pass the whole fall into the ratio undamped **and** shorten the cases low tail by 0.005. If L=7 **rises back** to ~0.519 or above, pass the whole move through undamped **and** lengthen the cases low tail by 0.005. If L=7 lands between ~0.516 and ~0.518, pass the move through undamped but make no tail change." | **Fires on the "rises back" branch.** L=7 = **0.519813** ≥ 0.519 — a rise at every lag (+0.00278 at L=7), more than reversing last week's fall. | **Undamped pass-through and +0.005 on the cases low tail.** `p_true` held at 0.368424 and the whole `CFR_obs` move 0.516 → **0.519** passed into the ratio: 0.368424/0.519 = **0.709873 → 0.710** (−0.004). `CFR_obs` range held at ±6.6% → **[0.485, 0.553]** (narrowing clause missed: bracket 0.0678 ≫ 0.010; de-lagged 0.6392 outside [0.49, 0.53]). |
| **(d)** "If the no-outcome share falls below ~21.0% **and** outcome booking turns positive on both normalisations with the death leg positive, r_A goes to ~0.971 and the bracket narrows to 0–8.0%. If the share rises back above ~22.2% with booking negative on both normalisations for a third consecutive week, r_A falls to ~0.963, the bracket widens to 0–9.0%, and item 5 goes to −0.002." | **Fires on neither branch — intermediate again, but for the opposite reason to last week.** Booking **did** turn positive on both normalisations with the death leg positive ✓, but the share fell only to **21.356%**, not below 21.0%. The adverse branch is nowhere near. | **r_A = 0.967** by the standing placement rule, whose two legs straddle (0.979 − 0.011 = 0.968; bracket midpoint 0.960 + 0.006 = 0.966) → mean **0.967**; bracket **held at 0.929–0.991** (unaccounted bracket 0–8.5%, working centre 3.2%). The un-taken 0.004 improvement is credited at **half weight as item 5 = +0.002**, under the oscillation-damping rule. |
| **(e)** "If 11-02 is backfilled, reduce item 4 to −0.004; if 10-07/10-08 are ever filled, reduce it to −0.003. **If 12-19 is still blank on both primary metrics next week**, move that debit from item 12 to item 4, taking item 4 to −0.006 and item 12 back to −0.002." | **Fires on no branch, and the 12-19 clause fires in its *favourable* direction.** 11-02 not backfilled; 10-07/10-08 still blank (79/78 days); **12-19 WAS backfilled** (13637/6843), so it is not a permanent gap and no debit moves. | **Item 4 held at −0.005.** The new 12-26/12-27 blanks are debited in **item 12** instead, on the same logic the prior applied to 12-19: their cause is the parse regime (fallback read increment cells), not a mirror gap. §8.15(e) carries the clause forward for them. |
| **(f)** "If a correction/republication event fires (a 6th row in `outdated_INSP_reports.csv`), restore item 10 to +0.002 and re-open the diffuse-capture reading." | **Does not fire.** File unchanged at 5 rows, newest 2026-10-05, **81 days** old. | **Item 10 held at 0.000**; the diffuse-capture reading stays closed. |
| **(g)** "If any suspected-case, suspected-death or under-investigation value is published for the first time since July/August, **re-derive r_B from the new data** … If the channel stays dark **and** the stretch exceeds ~1.9×, deepen item 8 to −0.005 and stop narrowing the deaths width." | **Neither clause fires.** Suspected deaths still 07-11 (**167 days**); suspected cases / queue still 08-04 (**143 days**). Stretch **1.583×** — widened back from 1.403× but below 1.9×. | r_B still derived from the frozen July calibration (06-30 = 438 re-verified this run) and **held at 0.807**; the queue feasibility check still uses the +242.1/day extrapolation (**48013**), flagged as extrapolation (§4.4). **Item 8 held at −0.004**; the fact that both sub-signals are adverse is carried into §8.15(g). |
| **(h)** "If p_m at the medians exceeds **~0.145**, lower the ratio by 0.002 rather than raising r_d. (If it fires again next week … raise the ceiling to ~0.150 rather than repeatedly trimming the ratio.)" | **Does NOT fire.** p_m at the adopted medians = **0.1417**, below the ceiling (§4.4). | **No ratio correction.** The ceiling released without intervention, which confirms last week's −0.002 trim was a one-off correction rather than a structural binding — so the ceiling is **not** raised to 0.150. |
| **(j)** "If **all** reconciliations pass **and** no wrong-cell read or rejected-fallback event occurs, restore item 3 to +0.003, item 12 to −0.001, and narrow the deaths width to ~0.258. If **one** reconciliation fails or **one** new defect occurs, hold item 3 at +0.001 and item 12 at −0.003. If **two or more** reconciliations fail, or any failure touches the anchor date, drop item 3 to 0.000, take item 12 to −0.005, and widen the deaths width to ~0.285." | **Fires on the MIDDLE branch.** Exactly **one** reconciliation fails (12-24 deaths, parser 43 vs mirror Δ 47); 13 of 14 pass; **the anchor date 12-25 reconciles on both metrics**; defects (rejected fallbacks, 12-26 isolation 229) are present but the failure count is one. | **Item 3 held at +0.001; item 12 held at −0.003**, exactly as prescribed, and **no width change from this test** — so test (a)'s narrowing to 0.264 is applied unopposed. |

**Were the prior's medians and intervals right?** Both moved slightly: deaths 0.799 → **0.802**, cases
0.570 → **0.569**. **The prior's single biggest named open question — its §8 item 2, "is the `CFR_obs` turn
real or a one-week artefact of the booking slowdown?" — resolved toward the ARTEFACT reading:** the L-scan
rose at every lag, more than reversing the fall; the current-cohort readings it had been converging toward
turned back up (de-lagged flow 0.482 → 0.639); and death booking resumed running ahead of the lagged cohort.
The prior had pre-registered precisely this outcome (test (c), "rises back" branch) and the action to take,
so the rise is passed through in full and the cases low tail lengthened by 0.005 — and because test (h) did
*not* fire this week, the pass-through's effect on r_c was **not** offset, which is why the metric gap
widened.

The thirteen-week r_d track is 0.808 → 0.807 → 0.804 → 0.807 → 0.806 → 0.806 → 0.806 → 0.805 → 0.799 →
**0.802**: last week's −0.006 provenance-driven dip partly retraces, and the retracement is again **wholly
provenance/register-driven** (the two substantive channels did not move at all). The r_c track is 0.584 →
0.584 → 0.580 → 0.581 → 0.581 → 0.576 → 0.570 → **0.569** — remarkably flat for seven weeks despite the
`CFR_obs` oscillation, because r_d and the ratio have moved in opposite directions.

| quantity | prior (anchor 2026-12-18) | this run (anchor 2026-12-25) | dominant reason |
|---|---|---|---|
| Anchor | 12-18, 13566 / 6800, 4 days old, mirror-sourced | **12-25, 14001 / 7066**, **4 days old**, **mirror-sourced (7th week)** | Mirror advanced 7 days; 12-26/12-27 unusable on primaries |
| Data-quality regime | mirror to 12-18; 12-12 carried unchanged; six new conflicts, one (12-13) failing on both metrics, plus a wrong-cell read and a rejected fallback | **mirror to 12-25; 12-18 carried unchanged (11th confirmation); 12-19 BACKFILLED; seven new conflicts, one (12-24) failing on deaths only; anchor date audits clean** | Parse regime still unstable but no worse; content improved |
| Report-date completeness | 6 complete report dates + 1 blank-primaries row | **7 complete report dates (12-19 … 12-25) + 2 blank-primaries rows (12-26, 12-27)** | Fallbacks emitted increments; guard rejected them |
| Epidemic regime (as ascertainment evidence only) | cases −15.8%, deaths −17.4% (3-point) | **cases +9.5%, deaths +8.7%** | Both booking legs recovered |
| DRC `CFR_obs` | 0.516, range [0.482, 0.550] (±6.6%) | **0.519**, range **[0.485, 0.553]** (±6.6% held) | L-scan **rose** +0.00278 at L=7, reversing the fall; test (c) "rises back" branch |
| Flow-vs-cohort bracket | 0.093434 (record); de-lagged flow **below** the cohort level | **0.067830**; de-lagged flow back **above** the cohort level | Death booking +8.7% against the prior week's lower lagged case base |
| L-scan residual vs lag mechanics | +0.000056 | **+0.000037** | Lag model still fits; no lag debit |
| DRC r_A | 0.967, bracket 0.929–0.991 | **0.967**, bracket **0.929–0.991** (both held) | Test (d) fired on neither branch; share 21.356% missed the 21.0% narrowing trigger; placement-rule legs straddle → mean |
| DRC r_B | 0.807 (held) | **0.807** (held) | 7 more dark days (**167**); stretch **1.403× → 1.583×**; nothing published |
| Overlap credit | +0.034 (loss centre 3.3%) | **+0.034** (loss centre 3.3%) | r_A unchanged |
| Net directional push on r_d | −0.015 | **−0.012** | Item 1 +0.001 (seven rows), item 5 +0.002 (register momentum, half weight) |
| DRC deaths r_d | 0.799 (1.25), 90% [0.642, 0.909] | **0.802 (1.25), 90% [0.647, 0.911]** | 0.967 × 0.807 + 0.034 = 0.814369; net directional −0.012 → 0.802369 → **0.802** |
| DRC cases r_c | 0.570 (1.75), 90% [0.370, 0.762] | **0.569 (1.76), 90% [0.370, 0.759]** | Identity r_c = r_d × ratio with the **ratio 0.714 → 0.710 (test c)**; test (h) did not fire. p_true 0.368424 → **0.368490** |
| Metric gap | r_d − r_c = 0.229 | **0.233** (r_d/r_c = **1.4085**) | Undamped `CFR_obs` rise with no offsetting test-(h) trim |
| Intervals | cases 0.392 (0.200/0.192); deaths 0.267 (0.157/0.110) | **cases 0.389 (0.199/0.190); deaths 0.264 (0.155/0.109)** | Cases: −0.002/side dispersion release, +0.005 test (c), −0.003 test (b), −0.001 feasibility. Deaths: test (a) −0.003, test (j) no change. Deaths hi90 0.911 is 0.022 inside the p_m floor (binding ≈ 0.933) |
| Dark-channel clocks | suspected deaths 160 d; queue 136 d; sweep 149 d; corrections 74 d | **167 d / 143 d / 156 d / 81 d** | Seven more days on each |
| p_m (joint-accounting coherence) | 0.1445 (after a 0.002 trim from 0.1457) | **0.1417** | Ceiling released without intervention |
| Isolation per-case 3-point ratio | 2.7557 (+22.3%); throughput 0.3643 (−18.1%) | **1.99607 (−27.6%)**; throughput **0.501846 (+37.8%)**; stock **876.33 (−20.7%)**; max/min **1.1182×** | Level and momentum both benign for the first time together |

**Method discipline.** The core method (de-lagged `CFR_obs` + CFR-gap identity + joint-accounting check +
queue feasibility + two-piece-normal quantiles) is **unchanged** from the twenty-two prior runs, so the
series remains directly comparable. All nine live tests were scored explicitly; three fired with real
consequences (a, b, c) and in each case I took the prescribed action even where it cut against the week's
other evidence — most visibly test (c), which raised `CFR_obs` and cut r_c in a week when every provenance
and capacity signal improved. The oscillation-damping rule was applied explicitly to item 5.

---

## 8. Main uncertainties

1. **`p_true` for DRC remains the dominant uncertainty for the case row.** Not measurable in-repo;
   interpolated between two in-repo anchors (Uganda 2/20 = 0.100 and DRC's own confirmed-case CFR 0.519).
   Everything in the case row scales with it: p_true = 0.30 → factor 2.16; p_true = 0.45 → factor 1.44. The
   implied 90% band on p_true from my paired tails is 0.519 × (0.370/0.647) = **0.297** to
   0.519 × (0.759/0.911) = **0.432** [0.370/0.647 = 0.571870 ✓; 0.759/0.911 = 0.833150 ✓;
   0.519 × 0.571870 = 0.296800 ✓; 0.519 × 0.833150 = 0.432405 ✓]; the two in-repo anchors remain contiguous
   but not overlapping.
2. **The `CFR_obs` level is oscillating, and I cannot yet tell signal from booking artefact.** Over three
   weeks L=7 has gone 0.5181 → 0.5170 → **0.5198** while weekly booking swung −16% then +10%. Both turning
   points coincided with booking regime changes (a slowdown, then a catch-up: deaths booked 266 vs ~212
   expected this week). The cohort estimator is growth-rate-invariant and uses no recoveries, so it should
   not be biased directly — but a *composition* change concentrated in deaths will move it temporarily.
   **This is the single biggest open question in this file**; §8.15(c) registers a two-week test designed to
   settle it rather than re-litigating it weekly.
3. **The flow-vs-cohort bracket is still 0.0678**, second widest of the record, and the de-lagged flow has
   now crossed the cohort level twice in two weeks in opposite directions. The repository cannot distinguish
   a genuine lethality change from a booking-order change, which is why only half of last week's emergency
   dispersion widening was released.
4. **The parse regime remains unstable, and the fallback channel is now unusable for primaries three weeks
   running.** The 12-24 off-by-four is tiny (4 deaths) and misses the anchor, but a pipeline that can
   mis-select cells, feed increments to a cumulative column, and admit an implausible stock value (12-26
   isolation 229) is a standing provenance risk. The mitigating fact is real: the 12-19 hole **closed**
   within a week, which is evidence that the mirror repairs what the fallback cannot supply.
5. **The r_B extrapolation stretch widened back to 1.583×** against a calibration frozen on 2026-07-11 and
   now **167 days** dark. r_B (0.807, span 0.690–0.941) is the widest single input to the deaths interval
   and cannot be re-estimated from anything in this repository.
6. **The register's outcome-recording lag is still lengthening on the robust measure** (vanishing window
   +0.82 d) even as every flow measure improved (booking +14.7%, both legs; direct ratio −1.63 d). The two
   measures now disagree in sign. If outcomes are simply being booked late this is pure delay and does not
   belong here; if the outcome register is structurally slowing, the §3.4 pending/lost split becomes less
   reliable in both directions.
7. **p_m released from its ceiling to 0.1417 without intervention**, which is reassuring, but the five-run
   trend (0.1402, 0.1429, 0.1419, 0.1445, 0.1417) still sits near the top of the historical family. A
   never-detected stratum with ~14% fatality remains a strong assumption about how much community death is
   missed.
8. **Gaps are static rather than growing, and one closed**, but the oldest have not cleared: 10-07/10-08
   carry no cases or deaths 79 days on; 10-15, 10-20, 10-22, 10-23 are permanently parser-only; 11-02 is
   still wholly absent; 12-26 and 12-27 are blank on primaries.
9. **r_A's whole 0.929–0.991 bracket turns on the unobserved mean confirmation→outcome-recording lag:** at
   21 days it implies 11.84% unaccounted, at 28 days 8.88%, at ~46.6 days none.
10. **Three surveillance channels remain dark.** Alert inflow and the investigation queue stop at 08-04
    (**143** days); suspected deaths stop at 07-11 (**167** days). The queue figure used in §4.4's
    feasibility check (48013) is an **extrapolation** at +242.1/day, not an observation — and at the case
    lo90 it implies 49.65% of that pool is genuine unconfirmed Ebola, which is the binding reason lo90 was
    trimmed rather than extended.
11. **The suspected-death column is ambiguous** (non-monotone, so a periodic count). Stock reading → r ≈
    0.941; flow reading → 0.690–0.807. It is the widest single input to the deaths interval (span 0.251) and
    has not been published for 167 days.
12. **No in-repo measurement of community-death share, unsafe-burial rate, abscondments, refusals,
    insecure-zone coverage, lab turnaround, DRC contact-follow-up completeness, care-seeking barriers or
    vaccination.** Confirmed by grep across `data/` (0 matches, 0 files). Handled by widening intervals, not
    by shifting medians. This is the largest structural data gap and the reason the deaths low tail (0.155)
    is longer than its high tail (0.109).
13. **Nature of the 07-22 jump is still unresolved.** If it was a definition change folding probable deaths
    into the confirmed total, then current deaths already include probable deaths and r_d is nearer 0.94 —
    above this run's hi90 of 0.911 and just above the p_m-floor binding point of 0.933.
14. **The Uganda benchmark is coarse and 150 days stale** (as-of 2026-07-28; 154 days to `forecast_date`).
    With n = 20 it gives only a floor for `p_true`, and it is derived from a treated,
    15/20-imported/screen-detected cohort, so it understates community lethality by an unknown amount. It is
    **not binding** this run (deaths hi90 0.911 against a binding point of 0.933).
15. **Stated tests for next week.**
    (a) If the mirror advances past 12-25 and continues to carry **14001/7066** unchanged, take ~+0.001 on
    r_d and narrow the deaths 90% width to ~0.261; **if it revises the 12-25 cases or deaths value,
    re-derive every level and widen the deaths width back to ~0.292.**
    (b) **Isolation.** If the 3-point per-case ratio stays below ~2.5 **and** the 3-point stock below ~1000
    **and** throughput stays above ~0.45 for a sixth consecutive week, shorten the cases low tail a further
    0.003 and raise item 6 to −0.002 (five benign weeks plus a sixth at the *improved* levels is enough to
    stop treating capacity as a live risk). If the ratio rises above ~3.0 **or** throughput falls below
    ~0.35, take item 6 to −0.006 and lengthen the cases low tail by 0.004. If both hold flat, change nothing.
    (c) **The `CFR_obs` oscillation test — the decisive one, re-specified as a two-week test.** The last
    three L=7 readings are 0.5181 / 0.5170 / 0.5198. Next week: if L=7 lands **above ~0.521** (a second
    consecutive rise, confirming a genuine level shift), pass it through undamped and **shorten** the cases
    low tail by 0.004, since the oscillation hypothesis is then rejected. If L=7 lands **below ~0.516** (a
    second reversal in three weeks), pass it through undamped and **hold** the tails, and from that point
    use the **two-week mean of L=7** rather than the single-week value as `CFR_obs`'s base, because the
    weekly value will have demonstrated itself to be booking-driven noise. If L=7 lands in [0.516, 0.521],
    pass the move through undamped, make no tail change, and **still switch to the two-week mean** — a third
    week inside a ±0.003 band is itself the oscillation finding.
    (d) If the no-outcome share falls below ~21.0% **and** outcome booking stays positive on both
    normalisations with the death leg positive, r_A goes to ~0.971, the bracket narrows to 0–8.0%, and item 5
    returns to 0.000 (the improvement would then be in r_A, not a directional add-on). If the share rises
    back above ~22.0% with booking negative on both normalisations, r_A falls to ~0.963, the bracket widens
    to 0–9.0%, and item 5 goes to −0.002.
    (e) **Gap test.** If 11-02 is backfilled, reduce item 4 to −0.004; if 10-07/10-08 are ever filled, reduce
    it to −0.003. **If 12-26 and 12-27 are still blank on both primary metrics next week** (i.e. the mirror
    never carried them), move that debit from item 12 to item 4, taking item 4 to −0.006 and item 12 to
    −0.002, since they would then be permanent gaps rather than transient parse failures. **If the mirror
    backfills them (as it did 12-19), take item 12 to −0.002.**
    (f) If a correction/republication event fires (a 6th row in `outdated_INSP_reports.csv`), restore item 10
    to +0.002 and re-open the diffuse-capture reading.
    (g) If any suspected-case, suspected-death or under-investigation value is published for the first time
    since July/August, **re-derive r_B from the new data rather than from the frozen July calibration**, and
    re-set the queue feasibility check on the observed value instead of the +242.1/day extrapolation. If the
    channel stays dark **and** the stretch exceeds ~1.9× (it is 1.583× and rising again), deepen item 8 to
    −0.005 and stop narrowing the deaths width.
    (h) If p_m at the medians exceeds **~0.145**, lower the ratio by 0.002 rather than raising r_d. It
    released on its own this week (0.1445 → 0.1417), so the ceiling stays at 0.145 and is **not** raised.
    (j) **Parse-regime test (carried forward unchanged, since the middle branch fired).** If **all**
    reconciliations pass for the whole week **and** no wrong-cell read or rejected-fallback event occurs,
    restore item 3 to +0.003, item 12 to −0.001, and narrow the deaths width by a further 0.006. If **one**
    reconciliation fails or **one** new defect occurs, hold item 3 at +0.001 and item 12 at −0.003. If
    **two or more** reconciliations fail, or any failure touches the anchor date, drop item 3 to 0.000, take
    item 12 to −0.005, and widen the deaths width to ~0.285.

---

## 9. Self-check performed

- **Ranges.** Every row: `reporting_rate` ∈ (0,1] (min 0.370, max 0.911); `underreporting_rate` ∈ [0,1)
  (min 0.089, max 0.630); `underreporting_factor` ≥ 1 (min 1.10, max 2.70). **Pass.**
- **Coherence — the three quantities per metric are the same distribution under the stated transforms, at
  the median and at every one of the 18 bounds**, with the bounds swapped (`underreporting_rate` lo90 =
  1 − `reporting_rate` hi90; `underreporting_factor` hi90 = 1/`reporting_rate` lo90):
  - **DRC cases**, r → 1−r: 0.759→0.241, 0.717→0.283, 0.689→0.311, 0.666→0.334, 0.647→0.353, 0.630→0.370,
    0.614→0.386, 0.598→0.402, 0.584→0.416, **0.569→0.431**, 0.554→0.446, 0.538→0.462, 0.522→0.478,
    0.506→0.494, 0.487→0.513, 0.467→0.533, 0.444→0.556, 0.414→0.586, 0.370→0.630 ✓
    r → 1/r (2 dp): 1.32, 1.39, 1.45, 1.50, 1.55, 1.59, 1.63, 1.67, 1.71, **1.76**, 1.81, 1.86, 1.92, 1.98,
    2.05, 2.14, 2.25, 2.42, 2.70 — each verified by hand in §4.5 ✓
  - **DRC deaths**, r → 1−r: 0.911→0.089, 0.887→0.113, 0.871→0.129, 0.858→0.142, 0.847→0.153, 0.837→0.163,
    0.828→0.172, 0.819→0.181, 0.810→0.190, **0.802→0.198**, 0.790→0.210, 0.778→0.222, 0.766→0.234,
    0.753→0.247, 0.738→0.262, 0.723→0.277, 0.704→0.296, 0.681→0.319, 0.647→0.353 ✓
    r → 1/r (2 dp): 1.10, 1.13, 1.15, 1.17, 1.18, 1.19, 1.21, 1.22, 1.23, **1.25**, 1.27, 1.29, 1.31, 1.33,
    1.36, 1.38, 1.42, 1.47, 1.55 — each verified by hand in §4.5 ✓
  **Pass** (within 2-dp / 3-dp rounding).
- **Ordering** `lo90 ≤ lo80 ≤ lo70 ≤ lo60 ≤ lo50 ≤ lo40 ≤ lo30 ≤ lo20 ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90`
  checked on all 6 rows in each quantity's own orientation. **Pass.**
- **Case/death differences justified from the evidence** — §4.3: the 07-22 sweep is 1.66× deeper in deaths
  than cases and 1.37× more death-heavy internally; the correction machinery recovers deaths and publication
  gaps (a blank death cell, an eight-day backlog, **a whole blank-primaries row backfilled this week**,
  eleven consecutive confirmed anchors, death booking ahead of the lagged cohort in six of seven weeks) and
  does not recover mild cases; missing cases are mild survivors outside every measured channel; and the
  case-side isolation queue (~846–946 suspects held against ~413–453 weekly confirmations) has no death-side
  counterpart. r_d − r_c = 0.233; the interval *shapes* also differ (deaths left-skewed on two bounded
  channels with a p_m-floor cap above; cases near-symmetric on one unmeasurable parameter). **Pass.**
- **Row count and header.** 6 data rows (1 country × 2 metrics × 3 quantities); header exactly
  `forecast_date,anchor_date,country,metric,quantity,lo90,lo80,lo70,lo60,lo50,lo40,lo30,lo20,lo10,median,hi10,hi20,hi30,hi40,hi50,hi60,hi70,hi80,hi90`;
  **no** `horizon` or `days_from_anchor` column; `country` = `DRC` on every row; rates to 3 dp, factors to
  2 dp; `anchor_date` = 2026-12-25 on every row; `forecast_date` = 2026-12-29. **Pass.**
- **Traceability.** Every CSV value traces to §4.1 (deaths median and width), §4.2 (cases median and width)
  and §4.5 (quantile construction, all offsets and reciprocals worked by hand). Every current-outbreak figure
  traces to `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`,
  `data/processed/outdated_INSP_reports.csv`,
  `data/processed/uganda/numerical_data_uganda_numerical_values.csv` (benchmark only), or the in-repo prior
  reasoning file. The DRC series in `data/processed/` is the reference for all counts; the in-repo figures
  that disagree with it (the seven new daily-increment parser reads, the 12-26/12-27 rejected fallback
  values, and the retained earlier parser values) are identified in §1.1 and §6, resolved in favour of the
  series, and used nowhere as levels. No external or remembered outbreak number is used; the only CFR
  benchmark is derived in-repo and labelled in §4.2. **Pass.**
- **No code executed; all arithmetic done by hand and shown inline.** **Pass.**
- **No file overwritten:** `forecasts/underreporting/2026-12-29.csv` and
  `reasoning/2026-12-29_underreporting.md` did not previously exist (glob verified twice), so no `_v2` suffix
  was required. No other file was created or modified. **Pass.**
- **Safety boundary:** only population-level surveillance aggregates and epidemiological summaries were read;
  no laboratory, diagnostic, sample-handling, pathogen-handling, clinical-treatment, dosing or
  experimental-protocol content was sought, used, restated or reconstructed, and none was supplied from
  memory or analogy. **Pass.**
