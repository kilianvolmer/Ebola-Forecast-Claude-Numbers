# Current-underreporting nowcast — 2026 Bundibugyo Ebola outbreak, **DRC only**

**forecast_date:** 2026-12-15 (pipeline runtime contract)
**Information cutoff:** 2026-12-15T06:08Z — nothing published after this is used.
**Type:** present-state nowcast of the **permanent** undercount — true cases (by symptom onset) and true
deaths (by date of death) occurring up to `anchor_date` that are **never** reported as confirmed, *including*
reports that arrive after the anchor. Reports still pending are **not** underreporting here; those belong to
the late-reporting task. This is **not** a +1..+4 forecast of counts, regime or spillover.
**Country scope:** `country` = **DRC** only. Uganda enters solely as an in-repo *benchmark* for the
true-infection CFR (§4.2); no Uganda row is written.
**Output CSV:** `forecasts/underreporting/2026-12-15.csv` (6 data rows = 1 country × 2 metrics × 3
quantities, full 19-column quantile grid). No `_v2` suffix: `forecasts/underreporting/` previously held only
2026-07-28 … 2026-12-08 (glob verified); no 2026-12-15 file existed.
**Prior:** no `prior_forecasts/` mount this run. Per the runtime contract the in-repo prior round is
`forecasts/underreporting/2026-12-08.csv` + `reasoning/2026-12-08_underreporting.md` (r_c 0.581 / r_d 0.806).
It is a **prior, not a template**: every number below is re-derived from the data files. §7 scores it,
including its nine explicit pre-registered tests.

---

## 1. Sources actually read (all in-repo; no internet, no code execution; all arithmetic by hand)

| File (path under repo root) | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily national cumulative **confirmed** cases / deaths / recovered, plus `national_suspected_cases_in_isolation` and the (stale) suspected-case / suspected-death / under-investigation columns; 2026-05-14 → **2026-12-12**. **Seven** new dated rows since last week (12-06 … 12-12), every one with non-blank cases, deaths, recovered and isolation — **complete date coverage for a third consecutive week**. **2026-11-02 still has no row at all** (series jumps 11-01 → 11-03); **2026-10-07 and 2026-10-08 remain blank** on cases and deaths; 10-25 still carries no isolation value. Rows re-read directly this run: all of 2026-10-01 … 10-31, 2026-11-01 … 12-12, plus 06-29/06-30, the July suspected-death rows 07-01 … 07-11, and the 07-17 … 07-27 flank around the 07-22 sweep. **Last week's anchor row 12-05 still reads 12758 / 6332 / 3596 / 1019, unrevised; 11-29 still reads 12366 / 6082 / 3421 / 1194.** |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance = INSP (Institut National de Santé Publique, RDC) sitreps via the `INRB-UMIE/BDBV2026-Data` mirror plus a direct parse of the INSP sitrep PDF grid. **Mirror advanced 2026-12-05 → `latest_date` 2026-12-12** on all four live indicators: cases **13210**, deaths **6598**, recovered **3721**, isolation **1082** — the anchor is mirror-sourced for a **fifth** consecutive week. `github_parser_conflicts` **jumped 11 → 18 entries**: seven new ones, dated 12-06, 12-07, 12-08, 12-09, 12-10, 12-11, 12-12 (§1.1 — this is the week's dominant data-quality event). `insp_gap_fallbacks` in the recent window still lists only 10-07, 10-08, 10-15, 10-20, 10-22, 10-23 — **unchanged**. `insp_fallback` names 2026-12-12 / sitrep **N°212** with `needed: true` but **`values: {}`** — the same empty-valued pattern as the last four weeks: the fallback fired and supplied nothing because the mirror already carried the date; the four grid indicators are listed as found, the three dark ones as missing. (The 12-11 PDF filename again contains `corrige_VF`; a filename string only, **no published value in the series changed**, and nothing below depends on it.) Suspected cases / under-investigation still `latest_date` **2026-08-04** (270 / 13393); `national_cumulative_suspected_deaths` still **2026-07-11**, value **91**. |
| `data/processed/outdated_INSP_reports.csv` | **Unchanged — still 5 rows**, newest `moved_at` 2026-10-05T00:19Z (N°140 → N°141), now **68 days** old at the anchor (10-05 → 12-12 = 26 + 30 + 12). **Tenth consecutive week with no republication/correction event.** |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Benchmark only: the fully-resolved cohort **20 confirmed cases / 2 deaths / 18 recoveries**, `total_persons_tested` 3525, `contacts_completed_21_day_follow_up` 821 of `contacts_listed_all_time` 831, as-of **2026-07-28** (byte-identical for a sixteenth week; **137** days stale at the anchor, 140 at `forecast_date`). Used **solely** as the in-repo floor for DRC's true-infection CFR (§4.2); the contact-follow-up figure is **Uganda's** and is not transferred to DRC. |
| `data/processed/uganda/numerical_data_uganda_cases.csv`, `.../numerical_data_uganda_metadata.json` | Listed, not used (Uganda line-level roster / provenance; outside DRC scope). |
| `data/processed/README_bdbv2026_mobility_data.md` | Listed at the inventory level, **not used**: the mobility mirror is OD travel-time / displacement / CDR relocation data only. No case-ascertainment, burial, alert-outcome or testing-coverage measurement. |
| `reasoning/2026-12-08_underreporting.md`, `forecasts/underreporting/2026-12-08.csv` | Prior (r_c 0.581 / r_d 0.806), its `CFR_obs` 0.513, L=7 cohort mean 0.513708, `p_true` 0.369873, ratio 0.721, r_A 0.968, r_B 0.807, its method, and its **nine** pre-registered tests (§8 item 14 a–i), all scored in §7. |

### 1.1 Data-quality events this week

**The week's dominant event: seven new `github_parser_conflicts`, and they reconcile exactly.**
`github_parser_conflicts` jumped from 11 to **18** entries — one for each new date 12-06 … 12-12, on both
cases and deaths, every one resolved `github_retained`. The parser values are *not* rival cumulative totals:
on all seven dates and both metrics the parser value equals the mirror's **day-over-day increment**, i.e. the
parser has started reading the sitrep's "new today" cell instead of the cumulative cell. Verified by hand,
14 of 14:

| date | mirror cases | Δ cases | parser cases | mirror deaths | Δ deaths | parser deaths |
|---|---|---|---|---|---|---|
| 12-06 | 12840 | 12840 − 12758 = **82** | **82** ✓ | 6384 | 6384 − 6332 = **52** | **52** ✓ |
| 12-07 | 12888 | **48** | **48** ✓ | 6416 | **32** | **32** ✓ |
| 12-08 | 12956 | **68** | **68** ✓ | 6445 | **29** | **29** ✓ |
| 12-09 | 13037 | **81** | **81** ✓ | 6495 | **50** | **50** ✓ |
| 12-10 | 13105 | **68** | **68** ✓ | 6545 | **50** | **50** ✓ |
| 12-11 | 13158 | **53** | **53** ✓ | 6575 | **30** | **30** ✓ |
| 12-12 | 13210 | **52** | **52** ✓ | 6598 | **23** | **23** ✓ |

This cuts two ways and is scored both ways in §4.1:
- **Favourable (item 3).** An *independent* parse of the same PDFs produces daily increments that match the
  mirror's cumulative differences **exactly on every date and both metrics**. That is a direct check that the
  mirror's cumulative series over the whole anchor window contains **no silent step-correction, rebasing or
  interpolation** — a check that has never before been available on a whole week at once.
- **Adverse (item 12).** The parse regime changed silently mid-series. A pipeline whose cell-selection can
  shift without notice is a provenance warning even when this instance is benign.

**Fifth consecutive mirror-sourced anchor, and the previous anchor held again.** `latest_date` moved
2026-12-05 → **2026-12-12** on all four published indicators. Last week's anchor **12-05 (12758/6332) is
still carried unchanged**, with no conflict entry disputing its *cumulative* value — the **ninth**
consecutive confirmation of a previously-published anchor. This is the prior's pre-registered test (a)
firing in its favourable branch.

**Complete date coverage in the new window, seven report dates.** Seven dated rows 12-06 … 12-12, each with
non-blank cases, deaths, recovered and isolation. Seven calendar days and **seven report dates**, so
per-calendar-day and per-report-date normalisations coincide exactly again this week.

**The anchor is 3 days old** (12-12 → 12-15), the same as last week (prior rounds: 4, 2, 3, 3).

> **Disagreement with the series.** `data/processed/DRC_numerical_data_daily.csv` is the reference for all
> counts. The only in-repo figures that disagree with it are the **parser values retained in
> `github_parser_conflicts`**: the seven new daily-increment reads above (82/52, 48/32, 68/29, 81/50, 68/50,
> 53/30, 52/23 — these are increments, not cumulative totals, and are used nowhere as levels), plus the
> standing earlier ones (10-30 deaths 5372 vs series 5058; 11-06 cases 10879 vs 10878 and recovered 2935 vs
> 2919; 10-27 isolation 36 vs 936; 10-11 cases 9065 vs 9066; 08-02 under-investigation 14466 vs 14050; the
> 10-01/10-04/10-05/10-06 "4"/"2" fragments). In every case the series value is adopted, except the two
> standing `parser_preferred_override` dates (2026-08-08 cases 4209→**4294**, deaths 1916→**1960**;
> 2026-08-25 deaths 2755→**2744**).

**What did not improve.**
- **2026-11-02 was NOT backfilled.** The series still jumps 11-01 → 11-03. No second whole date went missing
  (12-06 … 12-12 all present), so the prior's test (e) fires on neither branch.
- **10-07 and 10-08 still carry no cases or deaths**, now 66 and 65 days on. Permanently absent.
- **10-15, 10-20, 10-22 and 10-23 remain parser-only** (`insp_gap_fallbacks`), count unchanged at four.
- **No correction/republication event for a tenth week** (`outdated_INSP_reports.csv` unchanged at 5 rows,
  newest 2026-10-05, **68 days** old).
- **Dark channels, darker still.** `national_cumulative_suspected_cases` / `..._under_investigation` stop at
  **2026-08-04** (270 / 13393): 08-04 → 12-12 = 27 (Aug 5–31) + 30 + 31 + 30 + 12 = **130 days** stale (was
  123). `national_cumulative_suspected_deaths` stops at **2026-07-11**, value 91: 20 d (to 07-31) + 31 + 30 +
  31 + 30 + 12 = **154 days** stale (was 147). Twentieth consecutive dark week.

**What turned favourable this week.**
- **The flow-vs-cohort bracket collapsed** from 0.066274 to **0.011529** and the sign reverted to its normal
  orientation (contemporaneous 0.586761 above de-lagged 0.575232). The CFR estimator family re-converged
  (§3.1).
- **The r_B extrapolation stretch narrowed** from 1.736× to **1.583×** (§3.5), unwinding most of last week's
  jump.
- **The isolation column is at its calmest of the whole record** (§3.6): per-case ratio **2.2539** (−9.2%),
  3-point stock **1072.67** (flat), throughput **0.4445** (+10.0%), within-week max/min **1.116×**. Third
  consecutive benign week.
- **The 14-of-14 parser/mirror increment reconciliation** described above.
- **Ninth consecutive confirmed anchor, fifth consecutive mirror-sourced anchor, seven complete dated rows.**

**What turned adverse this week.**
- **`CFR_obs` rose for a fifth consecutive week, and by twice last week's amount.** The L=7 cohort mean moved
  0.513708 → **0.518116** (+0.00441), above the prior's pre-registered 0.516 threshold. Test (c) fires on its
  "fifth consecutive rise" branch: undamped pass-through **and** a 0.005 lengthening of the cases low tail.
- **Register momentum reversed hard (§3.4).** Total outcome booking fell **−21.1%** (70.833 → 55.857/day)
  with **both legs negative** (deaths −8.8%, recoveries **−38.8%**) against confirmations −1.2%; the
  no-outcome **stock rose** 2830 → **2891** (+2.16%) after last week's first absolute fall; the vanishing
  window lengthened 42.41 → **44.42 days** (+2.01 d) and the direct stock/rate ratio 43.32 → **44.77 d**
  (+1.45 d). Both lag measures agree adversely this week.
- **Seven new parse conflicts** — benign in content, a warning in form.
- **Dark clocks +7 days each** (suspected deaths **154 d**, queue **130 d**, sweep **143 d**, corrections
  **68 d**).

### 1.2 Source-agreement / authority check

DRC has one authoritative provenance chain (INSP, the national MoH institute) reaching the repo two ways: the
per-indicator mirror CSVs and a direct parse of the INSP sitrep PDF grid. The "conflicts" are
parser-vs-mirror *rendering/cell-selection* disputes on the **same national source**, not WHO/MoH-vs-
aggregator authority disputes — and this week they are demonstrably a cell-selection change, since the
parser's numbers are exactly the mirror's increments. Standing resolutions re-checked and undisturbed
(§1.1). **The DRC series in `data/processed/` is the reference for all counts in this file.**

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

`anchor_date` = the latest date on or before the 2026-12-15T06:08Z cutoff on which the DRC series reports
either cumulative confirmed cases or deaths = **2026-12-12** (last row of
`data/processed/DRC_numerical_data_daily.csv`; both metrics present).

> **Anchor: 2026-12-12 — confirmed cases C = 13210, confirmed deaths D = 6598.** Three days before
> `forecast_date`. Auxiliary indicators current at the same date: `recovered` **3721**, `isolation`
> **1082**. All of cases/deaths/recovered monotone; no reconstruction or quarantine needed. Source channel:
> **the mirror** (`latest_date` 2026-12-12 on all four indicator files), corroborated by INSP sitrep N°212
> and, this week uniquely, by the parser's exact-increment reads (§1.1).

*Why 12-12 and not 12-11.* Both metrics are present at both dates; 12-12 is strictly later and is the
series' last row. There is no 12-13 or 12-14 row.

Older auxiliaries, used only where labelled: suspected cases / under-investigation at 2026-08-04; suspected
deaths at 2026-07-11.

*Target-definition note.* The series is indexed by report date, not by onset or death date. The quantity
nowcast is keyed to onset/death date up to the anchor, and includes reports that arrive later. The bridge
between the two is handled by (i) the lag-invariant de-lagged cohort CFR (§3.2) and (ii) the explicit
pending-vs-lost guard (§3.4), which prevents right-censoring from being read as underreporting.

---

## 3. Signals: value, arithmetic, direction, magnitude

### 3.0 Base quantities and the new window

**At the anchor (2026-12-12):**
- Crude cumulative CFR = 6598 / 13210 = **0.499470**
  [13210 × 0.4994 = 6597.074; 6598 − 6597.074 = 0.926; 0.926/13210 = 0.0000701 → 0.4994701 ✓]
  (Prior anchor 12-05: 6332/12758 = 0.496316, so crude **rose** by 0.003154 in seven days =
  **+0.000451/day**, against +0.000747/day last week.)

**Increments since the prior anchor (12-05 → 12-12, 7 calendar days, 7 report dates):** cases **+452**
(64.571/day), deaths **+266** (38.000/day), recoveries **+125** (17.857/day). Incremental CFR = 266/452 =
**0.588496** [452 × 0.5 = 226; 452 × 0.088496 = 40.0; sum 266.0 ✓]. Against the prior window (11-29 → 12-05,
6 d) at 65.333 cases/day, 41.667 deaths/day, 29.167 recoveries/day → cases **−1.2%**
(64.571/65.333 = 0.98834), deaths **−8.8%** (38.000/41.667 = 0.91200), recoveries **−38.8%**
(17.857/29.167 = 0.61225) [65.333 × 0.98834 = 64.571 ✓; 41.667 × 0.91200 = 38.000 ✓;
29.167 × 0.61225 = 17.857 ✓]. **Case booking held, death booking eased, recovery booking collapsed — the
register stopped clearing.**

**Published increments in the new window** (all values as published; none reconstructed):

| date | cases | Δ cases | deaths | Δ deaths | recovered | Δ rec | isolation |
|---|---|---|---|---|---|---|---|
| 12-05 (prior anchor) | 12758 | — | 6332 | — | 3596 | — | 1019 |
| 12-06 | 12840 | +82 | 6384 | +52 | 3612 | +16 | 970 |
| 12-07 | 12888 | +48 | 6416 | +32 | 3637 | +25 | 1013 |
| 12-08 | 12956 | +68 | 6445 | +29 | 3658 | +21 | 1073 |
| 12-09 | 13037 | +81 | 6495 | +50 | 3671 | +13 | 1082 |
| 12-10 | 13105 | +68 | 6545 | +50 | 3683 | +12 | 1053 |
| 12-11 | 13158 | +53 | 6575 | +30 | 3715 | +32 | 1083 |
| **12-12 (anchor)** | **13210** | **+52** | **6598** | **+23** | **3721** | **+6** | **1082** |

[Case increments 82+48+68+81+68+53+52 = **452** = 13210 − 12758 ✓ (82+48=130; +68=198; +81=279; +68=347;
+53=400; +52=452). Death increments 52+32+29+50+50+30+23 = **266** = 6598 − 6332 ✓ (52+32=84; +29=113;
+50=163; +50=213; +30=243; +23=266). Recovered 16+25+21+13+12+32+6 = **125** = 3721 − 3596 ✓ (16+25=41;
+21=62; +13=75; +12=87; +32=119; +6=125).]

**Is there a reconciliation dump in this window?** No. The largest daily case booking is 82 (12-06) against
the window mean 64.571 = **1.270×**, with internal batch lethality 52/82 = **0.634**, only a little above the
running incremental CFR 0.588. The largest daily death booking is also 52 (12-06) against 38.000 =
**1.368×**. Compare the 07-22 sweep's **4.59×** case multiple (§3.3): nothing here is a retrospective sweep.
Cases and deaths carry an unbroken run of dated rows from 11-03 to 12-12 (**40 of 40 dates**); the only
absent date in the recent record remains 11-02.

### 3.1 Signal A — the flow CFR, and the de-lagged estimator

Trailing 7-day increments, cases(T) − cases(T−7) and deaths(T) − deaths(T−7). **No interpolation is used**;
only published date pairs enter. Every T−7 needed this week (11-29 … 12-05) exists.

| 7-day window ending | T−7 | new confirmed cases | new confirmed deaths | incremental CFR |
|---|---|---|---|---|
| 12-06 | 11-29 | 12840 − 12366 = **474** | 6384 − 6082 = **302** | 302/474 = **0.637131** |
| 12-07 | 11-30 | 12888 − 12426 = **462** | 6416 − 6122 = **294** | 294/462 = **0.636364** |
| 12-08 | 12-01 | 12956 − 12484 = **472** | 6445 − 6162 = **283** | 283/472 = **0.599576** |
| 12-09 | 12-02 | 13037 − 12550 = **487** | 6495 − 6209 = **286** | 286/487 = **0.587269** |
| 12-10 | 12-03 | 13105 − 12617 = **488** | 6545 − 6258 = **287** | 287/488 = **0.588115** |
| 12-11 | 12-04 | 13158 − 12668 = **490** | 6575 − 6289 = **286** | 286/490 = **0.583673** |
| **12-12 (anchor)** | 12-05 | 13210 − 12758 = **452** | 6598 − 6332 = **266** | 266/452 = **0.588496** |

[Checks: 474 × 0.637131 = 302.0 ✓; 462 × 0.636364 = 294.0 ✓ (= 7/11); 472 × 0.6 = 283.2, less 0.2 → 283 ✓;
487 × 0.587269 = 286.0 ✓; 488 × 0.588115 = 287.0 ✓; 490 × 0.583673 = 286.0 ✓; 452 × 0.588496 = 266.0 ✓.]

Three-point means, anchor end (12-10, 12-11, 12-12) vs the prior anchor's triple (12-03, 12-04, 12-05):
- **Cases:** (488 + 490 + 452)/3 = 1430/3 = **476.667/week = 68.095/day**, vs 1295/3 = **431.667** →
  **+10.4%** (476.667/431.667 = 1.10425) [431.667 × 1.10425 = 476.67 ✓].
- **Deaths:** (287 + 286 + 266)/3 = 839/3 = **279.667/week = 39.952/day**, vs 820/3 = **273.333** →
  **+2.3%** (279.667/273.333 = 1.02317) [273.333 × 1.02317 = 279.67 ✓].
- **Incremental CFR:** (0.588115 + 0.583673 + 0.588496)/3 = 1.760284/3 = **0.586761**, vs 0.633292 →
  **−7.3%**.

**Direction-of-bias check (de-lagged flow: deaths in a window vs cases in a same-length window shifted back
7 days), published dates only:**
- deaths 12-05…12-12 (7 d, **266**) vs cases 11-28…12-05 (7 d, 12758 − 12318 = **440**) → 266/440 =
  **0.604545** [440 × 0.604545 = 266.0 ✓]
- deaths 12-06…12-12 (6 d, 6598 − 6384 = **214**) vs cases 11-29…12-05 (6 d, 12758 − 12366 = **392**) →
  214/392 = **0.545918** [392 × 0.545918 = 214.0 ✓]

Mean **0.575232** [(0.604545 + 0.545918)/2 = 1.150463/2 ✓]. Contemporaneous 3-point **0.586761**; de-lagged
**0.575232**; **bracket width 0.011529** (0.066274 last week, 0.039034 before that). **The bracket collapsed
to a sixth of last week's and the sign reverted to its normal orientation** — the mechanical consequence of
case booking recovering +10.4% while death booking rose only +2.3%.

Two-week check: deaths 11-28…12-12 = 6598 − 6056 = **542** against lagged cases 11-21…12-05 =
12758 − 11821 = **937** → 542/937 = **0.578442** [937 × 0.578442 = 542.0 ✓], i.e. **0.060 above** the cohort
level (0.518116, §3.2), against 0.040 above a week ago. **Fourth consecutive week with the de-lagged reading
≥0.035 above the cohort level**, which is the trigger condition of the prior's corrected test (i); it is
scored in §7 and answered in §4.2.

Consequence here: no separate median move on this account (§4.1 item 11 = 0.000, to avoid double-counting
with item 5 and with the undamped `CFR_obs` pass-through). The `CFR_obs` **range is held** at ±6.6%: the
prior's narrowing clause required the bracket below ~0.010 **and** the de-lagged CFR in [0.49, 0.53]. The
bracket is **0.0115 — narrowly above the 0.010 threshold** — and the de-lagged reading 0.5752 is far outside
[0.49, 0.53], so the clause fails on both counts (the first only just). I do not narrow on a near-miss.

### 3.2 Signal B — the de-lagged cohort CFR (the level estimator)

De-lagged cohort CFR = cumulative deaths by T+L ÷ cumulative cases by T. Under a pure lag-L model this
identity holds independently of the growth rate, which is why every prior run used it for the *level*.
Computed at three lags on the newest data, using only published date pairs. The construction holds the four
**numerators** fixed (D at 12-09, 12-10, 12-11, 12-12) and shifts the **denominators**.

| lag | cohorts used (T → T+L) | values | mean |
|---|---|---|---|
| L = 6 | 12-03→12-09, 12-04→12-10, 12-05→12-11, 12-06→12-12 | 6495/12617 = 0.514782; 6545/12668 = 0.516656; 6575/12758 = 0.515363; 6598/12840 = 0.513863 | **0.515166** |
| **L = 7** | 12-02→12-09, 12-03→12-10, 12-04→12-11, 12-05→12-12 | 6495/12550 = 0.517530; 6545/12617 = 0.518745; 6575/12668 = 0.519024; 6598/12758 = 0.517166 | **0.518116** |
| L = 8 | 12-01→12-09, 12-02→12-10, 12-03→12-11, 12-04→12-12 | 6495/12484 = 0.520266; 6545/12550 = 0.521514; 6575/12617 = 0.521122; 6598/12668 = 0.520840 | **0.520936** |

[L=6: 12617 × 0.51 = 6434.67, 60.33/12617 = 0.004782 → 0.514782 ✓. 12668 × 0.51 = 6460.68, 84.32/12668 =
0.006656 → 0.516656 ✓. 12758 × 0.51 = 6506.58, 68.42/12758 = 0.005363 → 0.515363 ✓. 12840 × 0.51 = 6548.40,
49.60/12840 = 0.003863 → 0.513863 ✓. Sum 0.514782+0.516656 = 1.031438; +0.515363 = 1.546801;
+0.513863 = 2.060664; /4 = **0.515166** ✓.
L=7: 12550 × 0.51 = 6400.50, 94.50/12550 = 0.007530 → 0.517530 ✓. 12617 × 0.51 = 6434.67, 110.33/12617 =
0.008745 → 0.518745 ✓. 12668 × 0.51 = 6460.68, 114.32/12668 = 0.009024 → 0.519024 ✓. 12758 × 0.51 = 6506.58,
91.42/12758 = 0.007166 → 0.517166 ✓. Sum 0.517530+0.518745 = 1.036275; +0.519024 = 1.555299;
+0.517166 = 2.072465; /4 = **0.518116** ✓.
L=8: 12484 × 0.52 = 6491.68, 3.32/12484 = 0.000266 → 0.520266 ✓. 12550 × 0.52 = 6526.00, 19.00/12550 =
0.001514 → 0.521514 ✓. 12617 × 0.52 = 6560.84, 14.16/12617 = 0.001122 → 0.521122 ✓. 12668 × 0.52 = 6587.36,
10.64/12668 = 0.000840 → 0.520840 ✓. Sum 0.520266+0.521514 = 1.041780; +0.521122 = 1.562902;
+0.520840 = 2.083742; /4 = **0.520936** ✓.]

> **Week-over-week the L-scan rose at every lag, for a fifth consecutive week and by twice last week's
> move:** L=6 0.510808 → **0.515166** (+0.004358); L=7 0.513708 → **0.518116** (+0.004408); L=8 0.516853 →
> **0.520936** (+0.004083). **The level has drifted up by ~0.0044 and is now above the 0.516 threshold the
> prior pre-registered in its test (c) fifth-rise branch.**
> The **L=6→L=8 spread is 0.520936 − 0.515166 = 0.005770**. Because this scan holds numerators fixed and
> shifts denominators, the mechanically exact prediction is CFR × (mean denominator shift)/(mean L=6
> denominator). Mean denominator shift per pair: C(12-03)−C(12-01) = 12617 − 12484 = 133;
> C(12-04)−C(12-02) = 12668 − 12550 = 118; C(12-05)−C(12-03) = 12758 − 12617 = 141; C(12-06)−C(12-04) =
> 12840 − 12668 = 172 → (133+118+141+172)/4 = 564/4 = **141.0** (= 2 days at 70.5 cases/day). Mean L=6
> denominator = (12617+12668+12758+12840)/4 = 50883/4 = **12720.75**.
> Prediction = 0.515166 × 141.0/12720.75 = 0.515166 × 0.0110843 = **0.005710**
> [12720.75 × 0.011 = 139.928, remainder 1.072, 1.072/12720.75 = 0.0000843 → 0.0110843 ✓;
> 0.5 × 0.0110843 = 0.0055422, 0.015166 × 0.0110843 = 0.0001681, sum 0.0057103].
> **Residual = 0.005770 − 0.005710 = +0.000060**, i.e. essentially zero. **The lag model fits the spread;
> there is no lag-length signal from the scan's internal geometry. No lag debit** (§4.1 item 7 = 0.000).
> Internal scatter: L=7 span 0.001858, L=8 span **0.001248 (tightest this week)**, L=6 span 0.002793. L=7 is
> retained as the primary family, as in all twenty prior runs; that L=8 is marginally tighter this week is
> noted and is *not* treated as evidence for re-basing (§4.2, test (i)).

**Other CFR readings at the anchor, for triangulation:**
- Crude at anchor **0.499470**; drift since 12-05 = **+0.000451/day**.
- 7-day incremental **0.588496**; contemporaneous 3-point flow **0.586761**; de-lagged flow **0.575232**;
  two-week de-lagged **0.578442**.
- **14-day smoothed** 11-28 → 12-12: cases 13210 − 12318 = **892**, deaths 6598 − 6056 = **542**, ratio
  542/892 = **0.607623** [892 × 0.607623 = 542.0 ✓]. Preceding 14 days (11-14 → 11-28): cases
  12318 − 11376 = **942**, deaths 6056 − 5568 = **488**, ratio 488/942 = **0.518047**
  [942 × 0.518047 = 488.0 ✓] → **+17.3%** (0.607623/0.518047 = 1.17291). The 14-day family moved up sharply
  and now sits ~0.090 above the cohort level.
- Flow resolved-outcome CFR 12-05 → 12-12 (7 d): deaths **266**, recoveries **125** → 266/391 =
  **0.680307** [391 × 0.680307 = 266.0 ✓], **up from 0.588235**, because recovery booking collapsed to
  125/7 = **17.857/day** (−38.8%) while death booking fell only 8.8%.
- Pooled resolved-outcome CFR at 12-12 (known biased **up**) = 6598/(6598 + 3721) = 6598/10319 =
  **0.639403** [10319 × 0.639 = 6593.84; 4.16/10319 = 0.000403 → 0.639403 ✓]. Its ten-reading track:
  0.6435 → 0.6445 → 0.6437 → 0.6442 → 0.6436 → 0.6406 → 0.6400 → 0.6378 → **0.6394** — an uptick after three
  downticks, driven entirely by the recovery-booking collapse.

> **Adopted `CFR_obs` (confirmed-case CFR, DRC, current) = 0.517**, plausible range **[0.483, 0.551]**.
> Placed by the standing rule used in all twenty prior runs — at/just below the L=7 cohort mean, between
> L=6 and L=7: 0.518116 − 0.0009 = 0.517216 → **0.517** at 3 dp, the same 0.0009 offset every prior run
> used. This is a **+0.004 rise** from 0.513, the mechanical consequence of the L-scan's fifth consecutive
> and largest rise. 0.517 lies strictly between L=6 (0.515166) and L=7 (0.518116) ✓.
> **The range is held at ±6.6%** (0.517 × 0.066 = 0.034122 → [0.482878, 0.551122] → **[0.483, 0.551]**).
>
> *Why the cohort estimator remains the level, and why its rise is now read as real.* D(T+L)/C(T) is
> growth-rate-invariant by construction, is computed on the full cumulative stock, its internal scatter is
> 0.0012–0.0028, and its spread across L matches the exact denominator-shift mechanics to 6 parts in
> 100,000. Critically, it **does not use recoveries at all**, so this week's recovery-booking collapse —
> which inflated the flow resolved-outcome CFR to 0.680 and the pooled reading to 0.639 — cannot have caused
> the L-scan's rise. The L-scan rise is driven by deaths booked against the case cohort seven days earlier.
>
> *The mechanism, named.* The current-cohort lethality (deaths ÷ lagged cases) has sat at 0.55–0.60 for
> several weeks while the cumulative cohort ratio is only 0.518. A cumulative ratio converges upward toward
> a higher current-cohort ratio; five consecutive weekly rises of 0.0018, 0.0021, 0.0022, 0.0022, 0.0044 are
> exactly that convergence, not noise. **This is the honest level signal and I pass the whole of it
> through** (test (c), §4.2).
>
> *Named caveat.* Last week part of the rise was attributed to a one-off backlog drawdown. That explanation
> is weaker this week — the no-outcome stock **rose** (+61) rather than fell — but the deaths leg still
> booked ~38 above the lagged-cohort expectation (§3.4), so some catch-up persists. The reversal test is
> re-registered in §8.14(c).

### 3.3 Signal C — count-harmonisation sweeps: direction and metric-ordering only; clock at 143 days

The 2026-07-22 event, **re-derived from the CSV this run** (rows 06-29, 06-30 and 07-17 … 07-27 read
directly). Baseline from the nine non-dump flanking days 07-18…07-21 and 07-23…07-27:
- cases: 77 + 79 + 50 + 63 + 68 + 102 + 125 + 62 + 98 = **724**; 724/9 = **80.44/day**
  [77+79=156; +50=206; +63=269; +68=337; +102=439; +125=564; +62=626; +98=724 ✓]
- deaths: 37 + 37 + 32 + 34 + 40 + 45 + 51 + 32 + 50 = **358**; 358/9 = **39.78/day**
  [37+37=74; +32=106; +34=140; +40=180; +45=225; +51=276; +32=308; +50=358 ✓]

Booked on 07-22: cases 2905 − 2536 = **369**; deaths 1269 − 1033 = **236**. Excess = 369 − 80 = **289 cases**,
236 − 40 = **196 deaths**. Recovered moved only 506 → 519 = **+13** that day.

Two readings of its depth, both showing deaths deeper than cases (**the durable content of this signal**):
- **Share of pre-event cumulative:** 289/2536 = **11.40%** of cases vs 196/1033 = **18.97%** of deaths →
  deaths **18.97/11.40 = 1.66×** as deep proportionally [2536 × 0.1140 = 289.1 ✓; 1033 × 0.1897 = 195.96 ✓].
- **Batch lethality** 196/289 = **0.678** against the contemporaneous non-dump incremental CFR
  358/724 = **0.4945** → the sweep was **1.37×** more death-heavy than the running series: a retrospective
  sweep of fatal/community material, not a general data migration.

**Sweep clock: 07-22 → 12-12 = 143 days** (9 d to 07-31 + 31 Aug + 30 Sep + 31 Oct + 30 Nov + 12 Dec) against
a visible inter-sweep cadence of 32 / 7 / 16 days. Linear pro-rating of the last full interval would imply
143/16 × 11.40% = **101.9%** of cases and 143/16 × 18.97% = **169.5%** held-but-unprinted
[8.9375 × 11.40 = 101.89; 8.9375 × 18.97 = 169.54 ✓]. **Both are now impossible (>100%)**, against a window
whose largest death-booking multiple is 1.368×. **Signal C therefore contributes direction and metric
ordering only (deaths ~1.66× more under-ascertained than cases in depth) and no magnitude.** The debit for
the lengthening clock is held at −0.004 (§4.1 item 9) and not increased, because the mirror continues to
demonstrate that held material reaches print (five consecutive mirror-sourced anchors; nine consecutive
confirmed anchors), which bounds the *permanent* share of the gap — and permanence is what this file
measures.

### 3.4 Signal D — within-register death recording (r_A): momentum reversed

Computed **at the anchor**: C = 13210, D = 6598, R = 3721.
- Resolved outcomes = 6598 + 3721 = **10319**; cases with no recorded outcome = 13210 − 10319 = **2891**;
  share = 2891/13210 = **21.885%** [13210 × 0.218 = 2879.78; 11.22/13210 = 0.000849 → 0.218849 ✓].
- **Fifth consecutive fall, but the smallest since the run resumed falling:** 25.456% → 25.462% → 25.126% →
  24.619% → 24.267% → 24.331% → 23.954% → 23.355% → 23.152% → 22.182% (12-05) → **21.885% (12-12)**, i.e.
  **−0.297 pp in 7 days (−0.0424 pp/day)**, against −0.162 pp/day last week.
- **The no-outcome stock rose again in absolute terms:** 2830 → **2891** (**+2.16%**) after last week's
  first-ever absolute fall, while cumulative cases rose 12758 → 13210 (**+3.54%**, 452/12758 = 0.035429) and
  resolved outcomes rose 9928 → 10319 (**+3.94%**, 391/9928 = 0.039383) [2830 × 1.02156 = 2891.0 ✓]. **The
  register is clearing only 0.40 pp faster than new work arrives, against 5.6 pp last week.**

Under perfect outcome recording the no-outcome stock should equal the cases confirmed within the last
~(mean confirmation→outcome-recording lag) days. Cases confirmed in trailing windows to 12-12:

| trailing window (to 12-12) | cases confirmed | share of 13210 | excess over the observed 21.885% |
|---|---|---|---|
| 21 d (11-21 → 12-12) | 13210 − 11821 = 1389 | **10.515%** | **11.37 pp** |
| 28 d (11-14 → 12-12) | 13210 − 11376 = 1834 | **13.883%** | **8.00 pp** |
| 35 d (11-07 → 12-12) | 13210 − 10920 = 2290 | **17.335%** | **4.55 pp** |
| 42 d (10-31 → 12-12) | 13210 − 10467 = 2743 | **20.765%** | **1.12 pp** |
| 43 d (10-30 → 12-12) | 13210 − 10414 = 2796 | **21.166%** | **0.72 pp** |
| 44 d (10-29 → 12-12) | 13210 − 10351 = 2859 | **21.643%** | **0.24 pp** |
| **~44.42 d** | **≈ 2891** | **≈ 21.885%** | **0 (vanishes)** |
| 45 d (10-28 → 12-12) | 13210 − 10274 = 2936 | **22.226%** | −0.34 pp (none) |

[13210 × 0.10515 = 1389.0 ✓; × 0.13883 = 1833.9 ≈ 1834 ✓; × 0.17335 = 2290.0 ✓; × 0.20765 = 2743.1 ✓;
× 0.21166 = 2796.0 ✓; × 0.21643 = 2859.0 ✓; × 0.22226 = 2936.0 ✓. Interpolation between 44 d and 45 d:
(21.885 − 21.643)/(22.226 − 21.643) = 0.242/0.583 = 0.4151 → 44 + 0.42 ≈ **44.42 d**.]

**The vanishing window moved 40.23 → 40.58 → 42.50 → 42.41 → 44.42 days**, i.e. it **lengthened by 2.01 d
while the anchor moved +7 d (+0.287 d/d)**, against −0.015 d/d last week. The direct ratio check agrees:
2891/64.571 = **44.77 days** of confirmations held without outcome [64.571 × 44.77 = 2891.0 ✓], against
2863/67.111 = 42.66 and 2830/65.333 = 43.32 in the two prior runs — i.e. **+1.45 d**. **Unlike last week,
both measures agree, and both are adverse.**

**Supporting quality signals, this week adverse:**
- Total outcome booking 12-05 → 12-12 (7 calendar days, **7 report dates**): deaths 266 (**38.000/day**) +
  recoveries 125 (**17.857/day**) = 391 = **55.857/day**, against 11-29 → 12-05's 425 = 70.833/day →
  **−21.1%** (55.857/70.833 = 0.78857) [70.833 × 0.78857 = 55.86 ✓], against **−1.2%** on confirmations.
  *Normalisation note:* both windows have report dates = calendar days (6/6 last week, 7/7 this week), so
  **per-calendar-day and per-report-date normalisations coincide exactly** and both are adverse.
- Composition: **both legs negative** — deaths 41.667 → **38.000/day** (**−8.8%**), recoveries
  29.167 → **17.857/day** (**−38.8%**). The recovery leg carries most of the damage.
- Pooled resolved-outcome CFR rose 0.637792 → **0.639403**, an uptick after three downticks — a mechanical
  consequence of the recovery collapse, not of extra deaths.

*Does the recovery collapse mean deaths are better captured?* No — it means **recoveries** are being booked
more slowly. It inflates every resolved-outcome ratio (which is why those are not used for the level) and it
holds the no-outcome stock up. It says little directly about death ascertainment. What *does* bear on deaths
is that deaths booked (266) still exceeded the lagged-cohort expectation (440 × 0.517 ≈ 228) by ~38 — a
**fifth** consecutive week of catch-up (prior weeks ~5, ~18, ~28, ~28, now ~38). That remains delay being
resolved, which this file must not read as underreporting; but five consecutive weeks of it is also part of
why the cohort CFR level is being allowed to rise undamped (§3.2).

I therefore **hold the unaccounted bracket at 0–8.0%** (the 28-day reading, from 7.8% — slightly wider,
tracking the worsened excess at every window: 28 d 7.78 → 8.00 pp; 35 d 4.23 → 4.55 pp; 42 d 0.28 → 1.12 pp)
and **hold the working centre at 3.2%**. Named judgement: the *level* measure (no-outcome share) improved for
a fifth week and argues for a lower centre; the *window-excess and lag* measures worsened and argue for a
higher one. They offset; the centre holds and the bracket widens by 0.2 pp on the pessimistic side only.

Converting to missed deaths (at 12-12, C = 13210, D = 6598), with the share of the truly-lost who died set
at 25/33/45%:

| unaccounted share | count (of 13210) | died share | missed deaths | implied r_A |
|---|---|---|---|---|
| 1.8% | 238 | 25% | 59 | 6598/6657 = **0.991** [6657 × 0.99114 = 6598.0 ✓] |
| 3.2% | 423 | 33% | 140 | 6598/6738 = **0.979** [6738 × 0.97922 = 6598.0 ✓] |
| 8.0% | 1057 | 45% | 476 | 6598/7074 = **0.933** [7074 × 0.93272 = 6598.1 ✓] |

[13210 × 0.018 = 237.8 → 238; 238 × 0.25 = 59.5 → 59. 13210 × 0.032 = 422.7 → 423; 423 × 0.33 = 139.6 → 140.
13210 × 0.080 = 1056.8 → 1057; 1057 × 0.45 = 475.65 → 476.]

*Cross-check that the register does not force a loss (the formal pending-vs-lost guard).* At
`CFR_obs` = 0.517, expected eventual deaths among the 13210 confirmed by 12-12 = 13210 × 0.517 = **6830**
[13210 × 0.5 = 6605; × 0.017 = 224.57; sum = 6829.57 ✓] (recorded 6598 = 96.60%
[6830 × 0.96603 = 6598.0 ✓]), and expected eventual recoveries = 13210 − 6830 = **6380** (recorded 3721 =
58.32% [6380 × 0.58323 = 3721.0 ✓]); pending = (6830 − 6598) + (6380 − 3721) = 232 + 2659 = **2891** =
exactly the observed no-outcome stock ✓. **Deaths booked this week (266) against the lagged-cohort
expectation 440 × 0.517 ≈ 228 is an excess of ~38, drawn well inside the 232-death pending allowance**
(which rose 213 → 232 as the case base and `CFR_obs` both grew). This is the guard the task requires against
reading *delay* as underreporting, and it passes exactly at the anchor for the twenty-first consecutive run.

> **r_A ("within-register death recording") bracket 0.933–0.991, adopted centre 0.968** (prior 0.968,
> bracket 0.934–0.991; span 0.057 → **0.058**). Standing placement rule: ~0.011 below the working point
> (0.979 − 0.011 = 0.968) and ~0.006 above the bracket midpoint ((0.933 + 0.991)/2 = 0.962;
> 0.962 + 0.006 = 0.968) → both legs give **0.968** exactly. The prior's pre-registered test (d) specified
> ~0.971 if the share fell below 21.5% with booking positive on both normalisations and the death leg
> positive, and ~0.965 if booking turned negative on both normalisations **and** the share rose back above
> 22.6%. **Neither branch fires**: the share fell but only to 21.885% (not < 21.5%), and booking turned
> negative on both normalisations but the share did **not** rise above 22.6%. In that explicitly
> intermediate case the placement rule governs, and it holds r_A at **0.968** with the bracket 0.001 wider.

### 3.5 Signal E — the suspected-death channel (deaths only), now dark for **154 days**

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
- The channel is 7 days darker still (**154 days**) — un-narrowable. *Adverse.*
- The extrapolation stretch from the frozen July calibration **narrowed** to 38.000/24.0 = **1.583×**
  (1.736× last week). Track: 1.600, 1.797, 1.396, 1.172, 1.243, 1.333, 1.385, 1.660, 1.560, 1.310, 1.458,
  1.438, 1.421, 1.736, **1.583**. On the smoother 3-point death flow (39.952/day) the stretch is 1.665×.
  *Favourable relative to last week; still wide.* The prior's test (g) adverse clause (stretch > ~1.9×) does
  **not** fire.

> **r_B held at 0.807** (prior 0.807, held for a seventh week). Named judgement: a channel that published
> nothing new should not move the level in either direction; staleness and extrapolation stretch are
> arguments about **uncertainty**, not level. The bracket is **not narrowed** — 154 days of darkness is the
> binding reason. r_B remains the **widest single input** to the deaths interval (0.690–0.941, span
> **0.251**) and the single largest reason the deaths low tail is long.

### 3.6 Signal F — capacity / isolation: the calmest week of the record

`national_suspected_cases_in_isolation`, at and around the anchor (all mirror-sourced; every T−7 needed
exists this week):

| date | isolation stock | cases in prior 7 d | suspects isolated per weekly confirmed case | check |
|---|---|---|---|---|
| 12-06 | 970 | 474 | 2.0464 | 474 × 2.0464 = 970.0 ✓ |
| 12-07 | 1013 | 462 | 2.1926 | 462 × 2.1926 = 1013.0 ✓ |
| 12-08 | 1073 | 472 | 2.2733 | 472 × 2.2733 = 1073.0 ✓ |
| 12-09 | 1082 | 487 | 2.2218 | 487 × 2.2218 = 1082.0 ✓ |
| 12-10 | 1053 | 488 | **2.1578** | 488 × 2.1578 = 1053.0 ✓ |
| 12-11 | 1083 | 490 | **2.2102** | 490 × 2.2102 = 1083.0 ✓ |
| **12-12 (anchor)** | **1082** | **452** | **2.3938** | 452 × 2.3938 = 1082.0 ✓ |

Three-point mean at the anchor (12-10, 12-11, 12-12) = (2.1578 + 2.2102 + 2.3938)/3 = 6.7618/3 =
**2.2539**, against last week's **2.4810** → **−9.2%** (2.2539/2.4810 = 0.90847) — a further fall, far below
the 3.0 threshold. Absolute stock, three-point = (1053 + 1083 + 1082)/3 = 3218/3 = **1072.67**, against
1070.00 → **+0.2%**, flat and far below the 1400 threshold.

**Throughput signal (confirmations per unit of isolation stock), 7-day cases ÷ same-day stock:** 12-10,
488/1053 = **0.463438**; 12-11, 490/1083 = **0.452447**; 12-12, 452/1082 = **0.417745**
[1053 × 0.463438 = 488.0 ✓; 1083 × 0.452447 = 490.0 ✓; 1082 × 0.417745 = 452.0 ✓]. Three-point mean
(0.463438 + 0.452447 + 0.417745)/3 = 1.333630/3 = **0.444543**, against 0.404026 last week → **+10.0%** —
well above the 0.36 threshold and well above the pre-escalation 0.3266.

**Level down, volatility at its lowest of the record.** Weekly mean stock 12-06…12-12 =
(970+1013+1073+1082+1053+1083+1082)/7 = 7356/7 = **1050.86**, against 1148.43 → **−8.5%**
[1148.43 × 0.91504 = 1050.9 ✓]. Within-week **max/min = 1083/970 = 1.116×**, against 1.221× last week and
2.58× five weeks ago — **the calmest week of the whole record.**

**Reading.** Third consecutive week at the settled low level on every dimension: stock 1072.67 three-point
(pre-escalation 1425), per-case ratio 2.2539 (pre-escalation 3.17), conversion 0.4445 (pre-escalation
0.3266). The prior's test (b) third-week benign branch fires: "make no further return (the full 0.005 notch
is already back) but shorten the cases low tail a further 0.003 to ~0.195." Response: **no ratio return**,
**item 6 held at −0.004** (§4.1), **cases low tail −0.003** (§4.2, where it is netted against test (c)'s
+0.005).

**The investigation-queue channel is dark for 130 days** (13393 at 08-04). Computing it against the anchor
gives 13393/13210 = 1.014, an **artefact** of a frozen numerator over a growing denominator, not evidence.
Last measured queue growth: 12010 (07-25) → 14673 (08-05) = +2663/11 d = **+242.1/day**; extrapolated 130
days from 08-04 gives 13393 + 130 × 242.1 = 13393 + 31473 = **44866** [242.1 × 130 = 31473 ✓] (used only
for the feasibility check in §4.4, flagged as extrapolation, not observation).

### 3.7 Signal G — reporting-system state, net

Positives: the mirror advanced **12-05 → 12-12** and **supplies the anchor for a fifth consecutive week**;
**12-05's 12758/6332 is carried unchanged**, the ninth consecutive confirmation of a published anchor; the
series extended **seven** dated rows with **complete date coverage** for a third week; no published value was
withdrawn or revised; **the parser's seven new daily-increment reads reconcile exactly to the mirror's
cumulative differences on 14 of 14 (7 dates × 2 metrics)**, an independent whole-week audit of the mirror's
arithmetic that has never been available before; the isolation column is at its calmest of the record; the
flow-vs-cohort bracket collapsed to 0.0115; and the r_B stretch narrowed to 1.583×.

Negatives: **seven new `github_parser_conflicts`** mean the parse regime changed silently (11 → 18 entries);
the anchor is **3 days** old; **11-02 was not backfilled** and remains a wholly absent date; **10-07 and
10-08 remain blank** on cases and deaths (66/65 days); **10-15, 10-20, 10-22 and 10-23 remain permanently
parser-only**; **no republication/correction event for a tenth week** (68 days); `suspected deaths` **154
days** dark; `suspected cases` / investigation queue **130 days** dark; the harmonisation clock is at **143
days**; **register momentum reversed** (outcome booking −21.1%, both legs negative, stock up, lag +1.5 to
+2.0 d); and `CFR_obs` rose for a fifth consecutive week, the largest move of the five.

Net: **provenance is the strongest it has ever been (a whole-week independent arithmetic audit) and the
case-side queue is at its calmest; the register's outcome-booking momentum and the rising CFR level are the
two live adverse readings.** The provenance gain is credited; the register reversal removes last week's
momentum credit.

### 3.8 Signal H — what this repository cannot measure (widen only, never shift)

`Grep` across `data/` for `burial|community.?death|abscond|refus|turnaround|distrust|vaccin|insecur|
probable|case.?fatality|contact.?trac` (case-insensitive) returns **0 matches in 0 files**, re-run this week.
The task lists community-death share and unsafe burials, contact-follow-up gaps, suspected cases never
tested, and care-seeking/access barriers (distrust, mild presentation, abscondments, insecurity/access gaps)
among the signals to triangulate. For DRC **this repository contains no measurement of any of them**:

| task signal | in-repo measurement for DRC? | handled how |
|---|---|---|
| observed vs expected CFR | **yes** — §3.1, §3.2, §4.2 | drives both medians |
| deaths among recent cases not yet occurred/reported (delay guard) | **yes** — §3.4 cross-check; a fifth week of catch-up (+38 deaths) absorbed inside a 232-death pending allowance | prevents delay being read as underreporting |
| community-death share / unsafe burials | **no** | widen; deaths low tail |
| contact-follow-up gaps | **no for DRC** (Uganda's 821/831 = 98.8% is a *Uganda* figure and is not transferred) | widen |
| suspected cases never tested | **partial only** — queue 130 days stale; isolation stock live but is a queue, not an outcome, and has now held below its pre-escalation level for three weeks with conversion restored | §3.6 direction (median), §4.4 feasibility (caps the case low tail) |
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
| **A** | deaths of confirmed cases never recorded | no-outcome-share test at the anchor, bracket 0–8.0% of cases, working centre 3.2%, × 25–45% dying (§3.4) | r_A ≈ 0.933–0.991, centre **0.968** (held) |
| **B** | deaths of people never confirmed as cases | suspected-death pool, stock and flow readings (§3.5); July-calibration stretch now **1.583×** | r_B ≈ 0.690–0.941, centre **0.807** (held) |
| 1 | anchor **3 days** old (same as last week); series extended **7** dated rows (was 6) with complete coverage; **anchor row mirror-sourced for a fifth consecutive week** (§1.1, §2) | provenance strong, timeliness unchanged, volume one notch better | **+0.005** (was +0.004) |
| 2 | **mirror reached 12-12 and still carries 12-05's 12758/6332 unchanged**; ninth consecutive confirmation (§1.1) | the prior's pre-registered test (a), which specified **~+0.001** for exactly this outcome | **+0.001** (honouring the pre-registration) |
| 3 | the mirror carried the week cleanly, filled no blank cell, **and the parser's seven new increment reads reconcile exactly to the mirror's cumulative differences on 14 of 14** (§1.1) | delay-not-loss evidence renewed **and** independently audited across a whole week for the first time | **+0.003** (was +0.001) |
| 4 | **10-07/10-08 still blank** (66/65 days); **10-15, 10-20, 10-22, 10-23 still parser-only** (four, unchanged); **11-02 still absent and NOT backfilled**, but no second date went missing (§1.1) | the prior's test (e) fires on neither branch | **−0.005** (held) |
| 5 | no-outcome share fell a fifth week to **21.885%** (−0.297 pp) but the **stock rose absolutely** (+2.16%); outcome booking **−21.1%** on both normalisations with **both legs negative**; vanishing window +2.01 d; direct stock/rate ratio +1.45 d (§3.4) | momentum reversed; the prior's test (d) fires on neither branch | **0.000** (was +0.003) — the credit is withdrawn, **not** turned negative (see the damping note) |
| 6 | isolation 3-point stock **1072.67** (+0.2%), per-case ratio **2.2539** (−9.2%, <3.0), throughput **0.4445** (+10.0%, >0.36), weekly mean stock **−8.5%**, max/min **1.116×** (§3.6) | the prior's test (b) third-week benign branch: no further return prescribed | **−0.004** (held) |
| 7 | L=6→L=8 spread **0.005770** vs the exact denominator-shift prediction **0.005710**, residual **+0.000060** (§3.2) | lag model fits; no lag-length signal from the scan geometry | **0.000** (held) |
| 8 | suspected-death indicator dark **154 days** (was 147); stretch **1.736× → 1.583×** (§3.5) | staleness adverse, stretch favourable; they offset | **−0.004** (held) |
| 9 | harmonisation sweeps: **143 days** since 07-22 (was 136); linear model now implies impossible >100% held stock on **both** metrics; no sweep in the window (§3.3) | direction and metric ordering only | **−0.004** (held) |
| 10 | **no new correction event for a tenth week** (`outdated_INSP_reports.csv` unchanged, newest **68 days** old) (§1.1) | too stale to earn credit; the prior's test (f) did not fire | **0.000** (held) |
| 11 | flow-vs-cohort bracket **collapsed to 0.0115** and the sign reverted; the two-week de-lagged reading is **0.060 above** the cohort level (fourth consecutive week ≥0.035); deaths booked 266 vs lagged expectation ~228 (§3.1, §3.4) | the convergence of the flow family is favourable but is already reflected in the undamped `CFR_obs` pass-through; test (i) is answered in §4.2, not here | **0.000** to the median; `CFR_obs` range **held** at ±6.6% (narrowing clause missed: bracket 0.0115 > 0.010) |
| 12 | **seven new parser–mirror conflicts** (count 11 → 18); the parse regime changed cell-selection silently, though the anchor is mirror-sourced and not parser-dependent (§1.1) | benign in content (credited in item 3), a warning in form | **−0.001** (was 0.000) |
| — | community-death share, unsafe burials, insecurity, lab turnaround, DRC contact follow-up, care-seeking barriers, suspected-never-tested (§3.8) | **not in repo** | widen only |

**The oscillation-damping rule (carried over).** I credit at **half weight** any directional item whose sign
flipped relative to the previous run *and* which rests on a single weekly diagnostic that has demonstrably
oscillated. Item 5's diagnostic (weekly outcome booking) has oscillated (+,+,+,−,+,+,+,+,−). This week its
reading is unambiguously adverse (−21.1%, both legs negative, stock up, lag +1.5 to +2.0 d) and would
support a negative push; **the damping is applied by withdrawing the credit to 0.000 rather than going
negative.** Item 12 is a new, directly observed provenance fact, debited at its smallest meaningful size.
Items 1, 2, 3, 4, 10 rest on directly observed provenance facts or pre-registered tests scored explicitly.
No other item flipped sign.

**Arithmetic.** Naive independent product of the two measurable channels:
0.968 × 0.807 = **0.781176** [0.968 × 0.8 = 0.774400; 0.968 × 0.007 = 0.006776; sum = 0.781176 ✓].
That double-counts, because part of the suspected-death pool consists of already-confirmed cases' deaths
(channel A material). The standing overlap credit is **+0.041 at a channel-A loss centre of 4.0%**, scaled
proportionally to this week's loss centre 1 − 0.968 = **3.2%**: 0.041 × (3.2/4.0) = 0.041 × 0.80 =
**0.0328 → +0.033**.
0.781176 + 0.033 = **0.814176**.
Net the directional items:
+0.005 + 0.001 + 0.003 − 0.005 + 0.000 − 0.004 + 0.000 − 0.004 − 0.004 + 0.000 + 0.000 − 0.001 = **−0.009**
[running: 0.005; +0.001 = 0.006; +0.003 = 0.009; −0.005 = 0.004; +0.000 = 0.004; −0.004 = 0.000;
+0.000 = 0.000; −0.004 = −0.004; −0.004 = −0.008; +0.000 = −0.008; +0.000 = −0.008; −0.001 = **−0.009** ✓].
0.814176 − 0.009 = **0.805176** → **0.805** at 3 dp.

**Rounding judgement (named).** The computed value 0.805176 rounds naturally to **0.805**. Adopted
**r_d = 0.805**, one notch below the prior's 0.806.

*Reconciliation with last week:* r_A, r_B and the overlap credit are all unchanged (0.968, 0.807, +0.033), so
the whole move is in the directional net: −0.008 → −0.009 (item 1 +0.001, item 3 +0.002, item 5 −0.003,
item 12 −0.001). 0.806176 − 0.001 = 0.805176 ✓. **The move is small and is a genuine net of larger
offsetting substantive moves, not inertia.**

> **DRC deaths: reporting rate r_d median 0.805; 90% [0.654, 0.912].** Factor median **1.24**, 90%
> [1.10, 1.53]. (Prior 0.806 / 1.24, 90% [0.653, 0.913].) **The interval narrows by 0.002 to 0.258:**
> 90% width 0.260 → **0.258**, low tail 0.153 → **0.151**, high tail 0.107 → **0.107** (tails at the
> standing 0.587/0.413 split: 0.258 × 0.587 = 0.151446 → 0.151; 0.258 × 0.413 = 0.106554 → 0.107;
> 0.151 + 0.107 = 0.258 ✓). The prior pre-registered **0.256** on test (a), which fired in full (ninth
> confirmed anchor, fifth mirror-sourced anchor, seven complete dated rows). **I take a half-step to 0.258,
> not the full step to 0.256**, and name the reason: the r_A bracket **widened** 0.057 → 0.058 and the
> register's outcome-booking momentum reversed on both legs, so the register side did not independently earn
> the full narrowing this week — whereas the flow-family convergence (bracket 0.066 → 0.012), the r_B
> stretch improvement (1.736 → 1.583) and the 14-of-14 provenance audit each earn part of it. The low tail
> stays longer than the high tail for the unmeasurable channels of §3.8. The high tail is checked against the
> joint-accounting floor in §4.4, where it remains **non-binding** (binding point ≈ 0.934 against
> hi90 = 0.912, 0.022 inside).

### 4.2 Cases, via the CFR-gap identity

Every confirmed death is also a confirmed case, so with D_rep = r_d·D_true and C_rep = r_c·C_true,

> CFR_obs = D_rep/C_rep = p_true · (r_d / r_c)  ⇒  **r_c = r_d · p_true / CFR_obs**

with `CFR_obs` = **0.517** (§3.2) and `p_true` = the true CFR among *all* true DRC infections. Two in-repo
anchors bracket `p_true`:
- **Lower anchor (in-repo, small-n, labelled uncertain):** the fully-resolved Uganda cohort, 2/20 = **0.100**
  (`data/processed/uganda/numerical_data_uganda_numerical_values.csv`; 20 confirmed, 2 deaths, 18
  recoveries, all outcomes resolved, 3525 persons tested, as-of 2026-07-28). Same virus, same outbreak,
  near-complete ascertainment — but n = 20 and 15/20 imported/screen-detected. Used **only as a floor**.
- **Upper anchor (in-repo):** DRC's own confirmed-case CFR **0.517**, which is what `p_true` would equal if
  cases and deaths were ascertained equally well (r_c = r_d).

The operative judgement is the **ratio** p_true/CFR_obs = r_c/r_d — how much better cases are ascertained
relative to deaths. Prior runs: 0.727, 0.727, 0.726, 0.728, 0.725, 0.725, 0.726, 0.724, 0.720, 0.721, 0.721.

| direction | evidence this week | strength |
|---|---|---|
| **down** (cases worse relative to deaths) | the cohort L-scan rose **+0.00441** for a **fifth** consecutive week, lifting `CFR_obs` 0.513 → **0.517** and crossing the pre-registered 0.516 threshold; the rise cannot be a recovery-booking artefact because the cohort estimator does not use recoveries (§3.2). A higher confirmed-case CFR with `p_true` broadly unmoved means relatively more missed mild cases | **strong**: five consecutive rises, the largest of the five, and the pre-registered trigger for an undamped pass-through |
| **up** (cases better) | the isolation queue has held **below both thresholds for a third consecutive week** and is at its calmest of the record (ratio **2.2539**, stock **1072.67**, conversion **0.4445**, max/min 1.116×) (§3.6) | **moderate**: the full 0.005 notch has already been returned, so the pre-registration prescribes **no further ratio return** — only a low-tail shortening |
| **up** | provenance at its strongest (fifth mirror-sourced anchor, ninth confirmation, 14-of-14 increment audit, seven complete dated rows) | **weak**: pipeline facts, not case-ascertainment findings; already credited to r_d |
| **neutral / discounted** | de-lagged flow 0.5752, contemporaneous 3-point 0.5868, 7-day incremental 0.5885, 14-day 0.6076, crude 0.4995 | **weak**: used for the *range*, not the level; the family has re-converged but sits well above the cohort |

> **Judgement: ratio 0.721 → 0.715 — the undamped `CFR_obs` pass-through contributes the whole −0.006, and
> there is no offsetting Signal F return this week.**
> *Step 1, test (c) fires on its fifth-rise branch: full pass-through.* The prior pre-registered: "If L=7
> rises a **fifth** consecutive week to ~0.516 or above, pass the whole move through again **and** lengthen
> the cases low tail by 0.005." L=7 = **0.518116** — a fifth consecutive rise, above 0.516. So the rule
> fires. Full pass-through means holding `p_true` fixed at last week's **0.369873** and letting the ratio
> absorb the whole `CFR_obs` move:
> ratio = 0.369873/0.517 = **0.715421** [0.517 × 0.715421 = 0.3577105 + 0.0121622 = 0.3698727 ✓] →
> **0.715** at 3 dp, i.e. **−0.006** from 0.721.
> *(For transparency: the retired half-pass-through rule would have given the midpoint
> (0.715421 + 0.721)/2 = 0.718211 → 0.718, i.e. −0.003. Honouring the pre-registration costs r_c about
> 0.002.)*
> *Step 2, Signal F.* Test (b)'s third-week benign branch explicitly prescribes **no further ratio return**
> (the 0.005 notch was fully returned over the two preceding weeks), only a 0.003 shortening of the cases
> low tail. So nothing is added back here.
> *Test (i) — condition met for a second time, consequence declined again, reasons named.* The prior's
> corrected test reads: "If the two-week de-lagged flow CFR stays ≥0.035 above the L=7 cohort level for a
> **fourth** consecutive week **and** the no-outcome stock *stops falling* (i.e. the backlog-drawdown
> explanation lapses), treat the effective lag as longer than 7 days and re-base `CFR_obs` on the **L=8**
> family — noting that this **raises** `CFR_obs` and **lowers** r_c by roughly 0.003." Both conditions are
> literally met (two-week de-lagged 0.578442 vs L=7 0.518116 = **+0.060326**, fourth consecutive week; the
> no-outcome stock rose +61). **I do not re-base.** Four reasons, named:
> (i) **The scan cannot identify the lag.** The L=6→L=8 spread (0.005770) matches the exact
> denominator-shift prediction (0.005710) to 6 parts in 100,000 — the geometry is pure arithmetic of the
> case-booking rate and contains **no lag-length information at all**. Choosing L=8 over L=7 would be an
> assertion, not a measurement.
> (ii) **A better-fitting explanation exists for the de-lagged gap.** A cumulative cohort ratio converges
> toward the current-cohort ratio from below. With current-cohort lethality at 0.55–0.60 and the cumulative
> ratio at 0.518, the gap is exactly what convergence looks like — and the convergence is **already being
> passed through undamped** by test (c), which this week moved `CFR_obs` +0.004. Re-basing would add the
> same evidence a second time.
> (iii) **The stock's failure to fall is a *recovery*-leg phenomenon, not a death-leg one.** Recoveries
> booked −38.8% against deaths −8.8%; the death leg still booked ~38 **ahead** of the lagged cohort. The
> test's condition was written to detect the lapse of a death-side backlog story, and on the death side the
> catch-up has not lapsed.
> (iv) **Magnitude discipline.** Re-basing on L=8 (0.520936 − 0.0009 → 0.520) on top of the pass-through
> would move the ratio to 0.369873/0.520 = **0.711** — a −0.010 single-week move against a ratio whose
> entire eleven-run range is 0.720–0.728. That is an over-reaction to one week of data on a quantity the
> repository cannot measure.
> A re-specified version with a sharper, death-side trigger is registered in §8.14(i).

p_true = CFR_obs × ratio = 0.517 × 0.715 = **0.369655**
[0.5 × 0.715 = 0.357500; 0.017 × 0.715 = 0.012155; sum = 0.369655 ✓]. (Prior 0.369873 → **−0.000218**, a
0.06% move — essentially unchanged, which is the intended effect of a full pass-through.)

r_c = r_d × ratio = 0.805 × 0.715 = **0.575575**
[0.8 × 0.715 = 0.572000; 0.005 × 0.715 = 0.003575; sum = 0.575575 ✓].
Equivalently via the identity: r_c = 0.805 × 0.369655 / 0.517 = 0.2975723/0.517 = **0.575575**
[0.8 × 0.369655 = 0.2957240; 0.005 × 0.369655 = 0.0018483; sum = 0.2975723;
0.517 × 0.575575 = 0.297572 ✓]. Exact agreement. Adopted **r_c = 0.576** (prior 0.581).

Sensitivity to `p_true`, holding r_d = 0.805 and CFR_obs = 0.517:

| p_true | r_c = 0.805·p_true/0.517 | factor |
|---|---|---|
| 0.30 | 0.241500/0.517 = **0.467** | 2.14 |
| 0.35 | 0.281750/0.517 = **0.545** | 1.83 |
| **0.369655** | **0.576** | **1.74** |
| 0.45 | 0.362250/0.517 = **0.701** | 1.43 |
| 0.517 | **0.805** | 1.24 |

[0.517 × 0.467118 = 0.241500 ✓; 0.517 × 0.544971 = 0.281750 ✓; 0.517 × 0.700677 = 0.362250 ✓]

Sensitivity to `CFR_obs`, holding r_d = 0.805 and p_true = 0.369655 (numerator 0.2975723):
CFR_obs = 0.483 → r_c = 0.2975723/0.483 = **0.616** (factor 1.62); CFR_obs = 0.551 → r_c = **0.540**
(factor 1.85). [0.483 × 0.616092 = 0.297572 ✓; 0.551 × 0.540058 = 0.297572 ✓] Span **0.076**, essentially
unchanged (0.077 last week) because the `CFR_obs` range is still ±6.6%.

Adopted median **r_c = 0.576** — a care/access multiplier of 0.369655/0.100 = **3.70×** over the Uganda
benchmark CFR (3.70× last week), and 0.369655/0.517 = **0.715** of DRC's own confirmed-case CFR. Both sit
strictly inside the bracket set by the two in-repo anchors.

> **DRC cases: reporting rate r_c median 0.576; 90% [0.376, 0.764].** Factor median **1.74**, 90%
> [1.31, 2.66]. (Prior 0.581 / 1.72, 90% [0.383, 0.769].) **90% width 0.386 → 0.388, tails 0.200 low /
> 0.188 high** (was 0.198/0.188). Reasoning, named, as the net of two fired pre-registrations:
> test (c)'s fifth-rise branch **lengthens** the low tail by 0.005 (a sustained CFR rise means mild cases
> are being missed at an increasing rate, so the pessimistic end must open), and test (b)'s third-week
> benign branch **shortens** it by 0.003 (a third week of a settled, calm isolation queue). Net
> 0.198 + 0.005 − 0.003 = **0.200**, giving lo90 = 0.376. The high tail is held at **0.188**: nothing this
> week bears specifically on the upper (near-complete-ascertainment) end, and the `CFR_obs` range was not
> narrowed. The dominant uncertainty — `p_true` between two bracketing in-repo anchors — remains roughly
> symmetric in r_c space, which is why the asymmetry stays small (0.200 vs 0.188).

### 4.3 Why cases and deaths differ, justified from the evidence

The missing cases are overwhelmingly **mild-to-moderate infections that never seek care, never generate an
alert, and survive** — invisible by construction, and entirely outside any channel this repository measures.
A death produces a body and a burial, and in this response is actively hunted: the **direct in-repo proof**
is the 07-22 sweep, which recovered material **1.66× deeper in deaths than in cases** proportionally (18.97%
vs 11.40% of pre-event cumulative) with an internal batch CFR of **0.678** against a running 0.4945
(**1.37×** more death-heavy): a retrospective sweep of fatal/community material. The system retrospectively
recovers missed deaths and publication gaps — it has recovered a blank **death** cell (10-30 = 5058),
absorbed an eight-day backlog, has now confirmed nine consecutive published anchors, and has booked deaths
ahead of the lagged case cohort for five consecutive weeks (this week ~+38) — and it does **not**
retrospectively recover missed mild cases. Hence r_d > r_c by a wide margin throughout. This week's largest
booking day (12-06, +82 cases/+52 deaths, batch lethality 0.634) is not a fatal-material sweep, which leaves
the 07-22 ordering as the only sweep evidence in the repo.

**The case-side mechanism stayed closed this week**: the isolation/throughput signature (§3.6) is at its
calmest of the whole record on every dimension. What has **not** changed is the structural asymmetry:
~1051–1073 suspects held against ~452–490 weekly confirmations is still a reservoir of potentially
unconfirmed infection with **no death-side counterpart** — there is no queue of bodies awaiting
classification in this repository, and the one death-side queue there ever was (suspected deaths) has been
dark for 154 days and is handled separately as r_B.

This week: **r_d − r_c = 0.805 − 0.576 = 0.229** (prior 0.225), and r_d/r_c = 0.805/0.575575 = **1.398601** ≈
CFR_obs/p_true = 0.517/0.369655 = **1.398601** [0.369655 × 1.398601 = 0.517000 ✓]. **The gap widened by
0.004**, driven entirely by the fifth consecutive `CFR_obs` rise with no offsetting isolation return
available (the notch was already fully returned).

Second, independent reason the two differ in *interval shape*: the deaths distribution has two separately
estimable channels (r_A, r_B) whose pessimistic combination is bounded below by in-repo arithmetic and whose
optimistic combination is bounded above by the p_m floor (§4.4), so it is left-skewed (tails 0.151/0.107);
the cases distribution rests on a single unmeasurable parameter (`p_true`) that is nearly symmetric between
its two in-repo anchors, so it is near-symmetric (tails 0.200/0.188) and much wider.

### 4.4 Joint-accounting check — does the pair hang together mechanistically?

Write true deaths = confirmed deaths + (unrecorded deaths of confirmed cases, U) + (deaths among
never-confirmed cases, p_m × M_c), where M_c = C_rep(1/r_c − 1). At the anchor C_rep = 13210, D_rep = 6598.

- **At the medians:** C_true = 13210/0.576 = **22934** [0.576 × 22934 = 12672 + 537.98 = 13209.98 ✓];
  M_c = 22934 − 13210 = **9724**. D_true = 6598/0.805 = **8196** [0.805 × 8196 = 6440 + 157.78 = 6597.78 ✓],
  missed deaths = 1598. With r_A = 0.968, U = 6598(1/0.968 − 1) = 6598 × 0.0330579 = **218**
  [6598/0.968 = 6816.1; 6816 − 6598 = 218 ✓], leaving 1598 − 218 = 1380 deaths among 9724 missed cases →
  **p_m = 1380/9724 = 0.1419** [9724 × 0.1419 = 1379.8 ✓]. A ~14.2% fatality among a never-detected stratum
  (mostly mild survivors plus a minority of unswabbed community deaths) is coherent and sits above the
  Uganda treated-cohort 0.100. Prior runs: 0.137, 0.130, 0.128, 0.128, 0.1235, 0.1345, 0.1274, 0.1362,
  0.1386, 0.1405, 0.1394, 0.1394, 0.1402, 0.1429 — **0.1419 is in family and has eased back off last week's
  top edge.** The prior's test (h) ("if p_m exceeds ~0.145, lower the ratio by 0.002") does **not** fire.
- **At the pessimistic tail** (r_c 0.376, r_d 0.654, r_A 0.933): C_true = 13210/0.376 = **35133**
  [0.376 × 35133 = 13160 + 50.0 = 13210.0 ✓], M_c = **21923**; D_true = 6598/0.654 = **10089**
  [0.654 × 10089 = 6540 + 58.2 = 6598.2 ✓], missed deaths 3491; U = 6598 × (0.067/0.933) =
  6598 × 0.0718114 = **474** [6598/0.933 = 7072.9; 7072.9 − 6598 = 474.9 ✓], leaving 3017/21923 →
  p_m = **0.1376** [21923 × 0.1376 = 3016.6 ✓].
  *Named note:* as in prior runs this sits **below** the median p_m (0.1419), which is coherent: a scenario
  in which case ascertainment is much worse implies a larger, milder missed stratum, hence a lower fatality
  within it.
- **At the optimistic tail** (r_c 0.764, r_d 0.912, r_A 0.991): C_true = 13210/0.764 = **17290**
  [0.764 × 17290 = 13209.6 ✓], M_c = **4080**; D_true = 6598/0.912 = **7235** [0.912 × 7235 = 6598.3 ✓],
  missed deaths 637; U = 6598 × (0.009/0.991) = 6598 × 0.0090817 = **60**, leaving 577/4080 → p_m =
  **0.1414** [4080 × 0.1414 = 576.9 ✓]. Comfortably above the in-repo floor 0.100.
  *Where would the floor bind?* Set p_m = 0.100 → deaths among missed cases = 0.100 × 4080 = **408**;
  plus U = 60 → missed deaths 468 → D_true = 6598 + 468 = 7066 → r_d = 6598/7066 = **0.9338**
  [7066 × 0.9338 = 6598.2 ✓]. The binding point is r_d hi90 ≈ **0.934**, and this week's **0.912 sits 0.022
  inside it** (0.022 last week). The floor is **not** binding this run.
- **Consistency of `p_true` with the corrected totals:** D_true/C_true = 8196/22934 = **0.357374**
  [22934 × 0.3573 = 8194.3; 1.7/22934 = 0.000074 → 0.357374 ✓]; multiplied by the censoring ratio
  CFR_obs/crude = 0.517/0.499470 = **1.035103** [0.499470 × 1.035103 = 0.499470 + 0.017530 = 0.517000 ✓]
  gives 0.357374 × 1.035103 = 0.357374 + 0.012545 = **0.369919** ≈ the adopted p_true **0.369655** (to
  0.00026, the integer-rounding of C_true and D_true) ✓. The corrected totals and the CFR-gap identity are
  mutually consistent.
- **Feasibility against the pending pool (the main brake on the low tail):** 9724 missed cases against the
  last *published* queue of 13393 (08-04) = **72.6%** [13393 × 0.726 = 9723.3 ✓]; against the extrapolated
  queue at the anchor (44866, §3.6) = **21.7%** [44866 × 0.2168 = 9726 ✓], in family with 21.3/21.4/21.5/
  21.3% in prior runs. At the 5th percentile (r_c 0.376): 21923/44866 = **48.9%**
  [44866 × 0.4886 = 21921 ✓]; at the 95th (r_c 0.764): 4080/44866 = **9.1%**. Roughly a fifth of a pool
  under active investigation being genuine unconfirmed Ebola is plausible; **just under half is a real
  stretch — which is why lo90 sits at 0.376 and not lower.** The largest group of missed cases (mild
  infections that never generate an alert) never enters the pool at all, which is what makes the median
  feasible.

### 4.5 Quantile construction — how the 19 CSV columns were produced

One distribution per metric for the **reporting rate**; the other two quantities are exact monotone
transforms (`underreporting_rate` = 1 − r with the bounds swapped; `underreporting_factor` = 1/r with the
bounds swapped).

Each reporting-rate distribution is a two-piece normal on the median, with each side's scale fixed by its
90% bound: σ = (tail width)/1.6449. Standard-normal z-values used: 1.6449 (5/95), 1.2816 (10/90), 1.0364
(15/85), 0.8416 (20/80), 0.6745 (25/75), 0.5244 (30/70), 0.3853 (35/65), 0.2533 (40/60), 0.1257 (45/55).

**Deaths:** m = 0.805; lower tail 0.151 → σ_L = 0.151/1.6449 = **0.0917989**
[1.6449 × 0.0917989 = 0.0917989 + 0.6449 × 0.0917989 (= 0.0592011) = 0.1510000 ✓]; upper tail 0.107 →
σ_U = 0.107/1.6449 = **0.0650496** [1.6449 × 0.0650496 = 0.0650496 + 0.0419505 = 0.1070001 ✓].

Lower offsets (subtracted from 0.805), each worked by hand:
- 1.2816 σ_L = 0.0917989 + 0.0258506 = **0.1176495** → 0.805 − 0.117650 = 0.687350 → **0.687**
- 1.0364 σ_L = 0.0917989 + 0.0033415 = **0.0951404** → 0.709860 → **0.710**
- 0.8416 σ_L = 0.0734391 + 0.0036720 + 0.0001469 = **0.0772580** → 0.727742 → **0.728**
- 0.6745 σ_L = 0.0550793 + 0.0064259 + 0.0003672 + 0.0000459 = **0.0619183** → 0.743082 → **0.743**
- 0.5244 σ_L = 0.0458995 + 0.0018360 + 0.0003672 + 0.0000367 = **0.0481394** → 0.756861 → **0.757**
- 0.3853 σ_L = 0.0275397 + 0.0073439 + 0.0004590 + 0.0000275 = **0.0353701** → 0.769630 → **0.770**
- 0.2533 σ_L = 0.0229497 + 0.0002754 + 0.0000275 = **0.0232526** → 0.781747 → **0.782**
- 0.1257 σ_L = 0.0091799 + 0.0018360 + 0.0004590 + 0.0000643 = **0.0115392** → 0.793461 → **0.793**
- 1.6449 σ_L = 0.151 → **0.654**

Upper offsets (added to 0.805) — σ_U is unchanged from the prior run, so these nine products were
re-verified rather than re-derived:
- 0.1257 σ_U = 0.0065050 + 0.0013010 + 0.0003252 + 0.0000455 = **0.0081767** → 0.813177 → **0.813**
- 0.2533 σ_U = 0.0162624 + 0.0001951 + 0.0000195 = **0.0164770** → 0.821477 → **0.821**
- 0.3853 σ_U = 0.0195149 + 0.0052040 + 0.0003252 + 0.0000195 = **0.0250636** → 0.830064 → **0.830**
- 0.5244 σ_U = 0.0325248 + 0.0013010 + 0.0002602 + 0.0000260 = **0.0341120** → 0.839112 → **0.839**
- 0.6745 σ_U = 0.0390298 + 0.0045535 + 0.0002602 + 0.0000325 = **0.0438760** → 0.848876 → **0.849**
- 0.8416 σ_U = 0.0520397 + 0.0026020 + 0.0001041 = **0.0547458** → 0.859746 → **0.860**
- 1.0364 σ_U = 0.0650496 + 0.0023678 = **0.0674174** → 0.872417 → **0.872**
- 1.2816 σ_U = 0.0650496 + 0.0183180 = **0.0833676** → 0.888368 → **0.888**
- 1.6449 σ_U = 0.107 → **0.912**

**Cases:** m = 0.576; lower tail 0.200 → σ_L = 0.200/1.6449 = **0.121588**
[1.6449 × 0.121588 = 0.121588 + 0.6449 × 0.121588 (= 0.0784121) = 0.2000001 ✓]; upper tail 0.188 →
σ_U = 0.188/1.6449 = **0.114293** [1.6449 × 0.114293 = 0.114293 + 0.0737076 = 0.1880006 ✓].

Lower offsets (subtracted from 0.576):
- 1.2816 σ_L = 0.121588 + 0.0342392 = **0.1558272** → 0.576 − 0.155827 = 0.420173 → **0.420**
- 1.0364 σ_L = 0.121588 + 0.0044258 = **0.1260138** → 0.449986 → **0.450**
- 0.8416 σ_L = 0.0972704 + 0.0048635 + 0.0001945 = **0.1023284** → 0.473672 → **0.474**
- 0.6745 σ_L = 0.0729528 + 0.0085112 + 0.0004864 + 0.0000608 = **0.0820112** → 0.493989 → **0.494**
- 0.5244 σ_L = 0.0607940 + 0.0024318 + 0.0004864 + 0.0000486 = **0.0637608** → 0.512239 → **0.512**
- 0.3853 σ_L = 0.0364764 + 0.0097270 + 0.0006079 + 0.0000365 = **0.0468478** → 0.529152 → **0.529**
- 0.2533 σ_L = 0.0303970 + 0.0003648 + 0.0000365 = **0.0307983** → 0.545202 → **0.545**
- 0.1257 σ_L = 0.0121588 + 0.0024318 + 0.0006079 + 0.0000851 = **0.0152836** → 0.560716 → **0.561**
- 1.6449 σ_L = 0.200 → **0.376**

Upper offsets (added to 0.576) — σ_U unchanged from the prior run, re-verified:
- 0.1257 σ_U = 0.0114293 + 0.0022859 + 0.0005715 + 0.0000800 = **0.0143667** → 0.590367 → **0.590**
- 0.2533 σ_U = 0.0285733 + 0.0003429 + 0.0000343 = **0.0289505** → 0.604951 → **0.605**
- 0.3853 σ_U = 0.0342879 + 0.0091434 + 0.0005715 + 0.0000343 = **0.0440371** → 0.620037 → **0.620**
- 0.5244 σ_U = 0.0571465 + 0.0022859 + 0.0004572 + 0.0000457 = **0.0599353** → 0.635935 → **0.636**
- 0.6745 σ_U = 0.0685758 + 0.0080005 + 0.0004572 + 0.0000571 = **0.0770906** → 0.653091 → **0.653**
- 0.8416 σ_U = 0.0914344 + 0.0045717 + 0.0001829 = **0.0961890** → 0.672189 → **0.672**
- 1.0364 σ_U = 0.114293 + 0.0041603 = **0.1184533** → 0.694453 → **0.694**
- 1.2816 σ_U = 0.114293 + 0.0321849 = **0.1464779** → 0.722478 → **0.722**
- 1.6449 σ_U = 0.188 → **0.764**

Factor values, each computed by hand as 1/r — **deaths**: 1/0.912 = 1.09649 → 1.10; 1/0.888 = 1.12613 →
1.13; 1/0.872 = 1.14679 → 1.15; 1/0.860 = 1.16279 → 1.16; 1/0.849 = 1.17786 → 1.18; 1/0.839 = 1.19189 →
1.19; 1/0.830 = 1.20482 → 1.20; 1/0.821 = 1.21803 → 1.22; 1/0.813 = 1.23001 → 1.23; 1/0.805 = 1.24224 →
1.24; 1/0.793 = 1.26103 → 1.26; 1/0.782 = 1.27877 → 1.28; 1/0.770 = 1.29870 → 1.30; 1/0.757 = 1.32100 →
1.32; 1/0.743 = 1.34589 → 1.35; 1/0.728 = 1.37363 → 1.37; 1/0.710 = 1.40845 → 1.41; 1/0.687 = 1.45560 →
1.46; 1/0.654 = 1.52905 → 1.53.
**Cases**: 1/0.764 = 1.30890 → 1.31; 1/0.722 = 1.38504 → 1.39; 1/0.694 = 1.44092 → 1.44; 1/0.672 = 1.48810
→ 1.49; 1/0.653 = 1.53140 → 1.53; 1/0.636 = 1.57233 → 1.57; 1/0.620 = 1.61290 → 1.61; 1/0.605 = 1.65289 →
1.65; 1/0.590 = 1.69492 → 1.69; 1/0.576 = 1.73611 → 1.74; 1/0.561 = 1.78253 → 1.78; 1/0.545 = 1.83486 →
1.83; 1/0.529 = 1.89036 → 1.89; 1/0.512 = 1.95313 → 1.95; 1/0.494 = 2.02429 → 2.02; 1/0.474 = 2.10970 →
2.11; 1/0.450 = 2.22222 → 2.22; 1/0.420 = 2.38095 → 2.38; 1/0.376 = 2.65957 → 2.66.

[Spot checks of the reciprocals: 0.912 × 1.09649 = 1.00000 ✓; 0.872 × 1.14679 = 1.00000 ✓;
0.805 × 1.24224 = 1.00000 ✓; 0.743 × 1.34589 = 1.00000 ✓; 0.654 × 1.52905 = 1.00000 ✓;
0.764 × 1.30890 = 1.00000 ✓; 0.653 × 1.53140 = 1.00000 ✓; 0.576 × 1.73611 = 1.00000 ✓;
0.512 × 1.95313 = 1.00000 ✓; 0.450 × 2.22222 = 1.00000 ✓; 0.376 × 2.65957 = 1.00000 ✓.]

---

## 5. Implied corrected DRC totals (context only; the CSV reports rates/factors)

- **Cases:** 13210 / 0.576 = **~22,934** (90%: 13210/0.764 = **17,290** to 13210/0.376 = **35,133**)
- **Deaths:** 6598 / 0.805 = **~8,196** (90%: 6598/0.912 = **7,235** to 6598/0.654 = **10,089**)
- Implied crude (still right-censored) true CFR = 8196/22934 = **0.3574**; de-censored × 1.035103 =
  **0.3699** ≈ `p_true` **0.3697** ✓ (§4.4).

These are context figures for the reasoning file only; **no count is written to the CSV**.

---

## 6. Distinctions the reader must keep straight

- This is the **permanent** undercount (never captured, *including* reports that arrive late), **not**
  backfill. The companion `*_future-underreporting` runs estimate the recoverable share; nothing from them
  enters these medians.
- **The §3.4 no-outcome stock (2891 cases, 21.89%) is overwhelmingly *pending*, not *lost*.** The §3.4
  cross-check shows the whole stock is exactly accounted for by expected-but-not-yet-booked outcomes
  (232 deaths + 2659 recoveries), so delay is not read as underreporting anywhere in this file. Equivalently,
  the elevated apparent CFR is interpreted only after allowing for deaths among recent cases that have not
  yet occurred or been booked.
- **Death booking ran *ahead* of the lagged case cohort for a fifth week** (266 booked vs ~228 expected;
  de-lagged flow 0.5752 and two-week 0.5784 against a cohort level 0.5181). Inside the 232-death pending
  allowance this is catch-up on delay, not evidence about permanent loss. It is, however, also the
  mechanism by which the cumulative cohort CFR is converging upward — which *is* read as a level signal
  (§3.2) and passed through undamped (§4.2).
- **This week's resolved-outcome CFRs (flow 0.680, pooled 0.639) are inflated by the recovery-booking
  collapse (−38.8%) and are not used for the level.** The cohort estimator used for `CFR_obs` does not
  involve recoveries at all.
- **The isolation column is not read as a four-week signal of anything.** It is used here only as evidence
  about *ascertainment*: a small, calm pool of held-but-unconfirmed suspects per confirmed case with
  restored conversion, holding for a third week. The pre-registered response (no further ratio return;
  cases low tail −0.003) is taken, and no more.
- **2026-11-02 still has no row at all.** This is a missing report date, not a missing value: the cumulative
  levels at 11-03 carry its accrual. It is debited for provenance but changes no level, and it removes no
  window from this week's diagnostics (all T−7 pairs needed exist).
- **The seven new parser values for 12-06 … 12-12 (82/52, 48/32, 68/29, 81/50, 68/50, 53/30, 52/23) are
  daily increments, not cumulative totals.** They are used nowhere as levels; they are used only as an
  arithmetic audit of the mirror's cumulative differences (§1.1). The older parse fragments ("4"/"2" on
  N°146/N°147, "36" on N°166, 5372 at 10-30, 9065 at 10-11, 14466 at 08-02, 10879/2935 at 11-06) remain
  dropped or overridden; 10-07/10-08 remain permanently absent from the daily series on both primary
  metrics.
- **The 12-11 sitrep PDF filename contains `corrige_VF`.** No value in the series changed and
  `outdated_INSP_reports.csv` records no republication; the string is noted and relied on nowhere.
- Signal C (07-22 sweep) measures the **total current** gap, most of which is recoverable; it stays demoted
  to direction-and-ordering, because its linear extrapolation now exceeds 100% on **both** metrics at 143
  days, which is impossible.
- Nothing here is a forecast of counts, of the epidemic regime (the +10.4% case and +2.3% death 3-point
  moves in §3.1 are discussed **only** as evidence about *ascertainment* and about the bias direction of the
  CFR estimators), or of cross-border spillover.
- No operational biological, laboratory, clinical or protocol material was sought, retrieved, restated or
  reconstructed; only population-level surveillance aggregates were used.

---

## 7. What changed versus the 2026-12-08 prior, and why

**Scoring the prior's nine pre-registered tests** (its §8 item 14). This week's data resolves all nine.

| prior test | outcome this week | what I did about it |
|---|---|---|
| **(a)** "If the mirror advances past 12-05 and continues to carry **12758/6332** unchanged, take ~+0.001 on r_d and narrow the deaths 90% width to ~0.256; if it revises the 12-05 cases or deaths value, re-derive every level and widen the deaths width back to ~0.290." | **Fires favourably.** Mirror `latest_date` 2026-12-05 → **2026-12-12**; the series still reads 12758/6332 at 12-05; no conflict disputes that cumulative value. Ninth consecutive confirmed anchor; fifth consecutive mirror-sourced anchor. | **+0.001 taken** (§4.1 item 2). **Deaths 90% width 0.260 → 0.258 — a half-step, not the full step to 0.256.** Named reason: the r_A bracket *widened* (0.057 → 0.058) and outcome booking reversed on both legs, so the register side did not independently earn the full narrowing; the flow-family convergence, the r_B stretch improvement and the 14-of-14 audit earn half of it. Item 1 raised +0.004 → **+0.005** (seven dated rows vs six; anchor age unchanged at 3 d). |
| **(b)** "If the 3-point per-case ratio stays below ~3.0 **and** the 3-point stock below ~1400 for a third consecutive week, make no further return (the full 0.005 notch is already back) but shorten the cases low tail a further 0.003 to ~0.195. If the ratio returns above ~4.0 **and** throughput falls below ~0.25, re-open the bottleneck reading." | **Benign branch fires, both clauses, third consecutive week.** Ratio **2.2539** (< 3.0, −9.2% w/w); 3-point stock **1072.67** and weekly mean **1050.86** (both < 1400). Throughput **0.4445** (+10.0%), far above 0.25. Within-week max/min **1.116×**, calmest of the record. | **No further ratio return** (as prescribed); **item 6 held at −0.004**; **cases low tail −0.003**, applied as part of the net with test (c)'s +0.005 → final low tail **0.200** (see §4.2). |
| **(c)** "If L=7 **falls back** to ~0.511 or below, pass the whole fall into the ratio undamped. If L=7 rises a **fifth** consecutive week to ~0.516 or above, pass the whole move through again **and** lengthen the cases low tail by 0.005. If L=7 lands between ~0.512 and ~0.515, resume the half-pass-through rule." | **Fires on the fifth-rise branch.** L=7 = **0.518116** — a fifth consecutive rise, above 0.516, and the largest of the five (+0.00441). | **Undamped pass-through.** `p_true` held at 0.369873 and the whole `CFR_obs` move 0.513 → **0.517** passed into the ratio: 0.369873/0.517 = **0.715421 → 0.715** (−0.006, vs −0.003 under the retired damping). **Cases low tail lengthened +0.005** as pre-registered. `CFR_obs` range held at ±6.6% → **[0.483, 0.551]** (narrowing clause missed: bracket 0.0115 > 0.010; de-lagged 0.5752 outside [0.49, 0.53]). |
| **(d)** "If the no-outcome share falls below ~21.5% with outcome booking positive on both normalisations and the death leg positive, r_A goes to ~0.971. If booking turns negative on both normalisations **and** the share rises back above ~22.6%, r_A returns to ~0.965 and item 5 to 0.000." | **Fires on neither branch — explicitly intermediate.** Share **21.885%** (fell, but not below 21.5%); booking **−21.1%**, negative on both normalisations with both legs negative — but the share did **not** rise above 22.6%. | **r_A held at 0.968** by the standing placement rule (0.979 − 0.011 = 0.968; bracket midpoint 0.962 + 0.006 = 0.968 — both legs agree exactly), bracket **0.934–0.991 → 0.933–0.991** (unaccounted bracket 0–7.8% → 0–8.0%, working centre held at 3.2%). **Momentum item 5 withdrawn +0.003 → 0.000** — the test's adverse branch did not fire in full, so the credit is removed rather than reversed. |
| **(e)** "If 11-02 is backfilled, reduce item 4 to −0.004; if a second whole date goes missing, raise it to −0.006; if 10-07/10-08 are ever filled, reduce it to −0.003." | **Fires on no branch.** 11-02 not backfilled; no second date missing (7 of 7 present); 10-07/10-08 still blank (66/65 days). | **Item 4 held at −0.005.** |
| **(f)** "If a correction/republication event fires (a 6th row in `outdated_INSP_reports.csv`), restore item 10 to +0.002 and re-open the diffuse-capture reading." | **Does not fire.** File unchanged at 5 rows, newest 2026-10-05, **68 days** old. (The `corrige_VF` string in the 12-11 PDF filename is not a republication event and changed no value.) | **Item 10 held at 0.000**; the diffuse-capture reading stays closed. |
| **(g)** "If any suspected-case, suspected-death or under-investigation value is published for the first time since July/August, re-derive r_B from the new data … If the channel stays dark **and** the stretch exceeds ~1.9×, deepen item 8 to −0.005 and stop narrowing the deaths width." | **Neither clause fires.** Suspected deaths still 07-11 (**154 days**); suspected cases / queue still 08-04 (**130 days**). Stretch **1.583×**, below 1.9× and *improved* from 1.736×. | r_B still derived from the frozen July calibration (06-30 = 438 re-verified this run) and **held at 0.807**; the queue feasibility check still uses the +242.1/day extrapolation (**44866**), flagged as extrapolation (§4.4). **Item 8 held at −0.004** (7 days more staleness offset by the stretch improvement). The deaths width was allowed to narrow by a half-step, which this clause permits. |
| **(h)** "If p_m at the medians exceeds ~0.145, lower the ratio by 0.002 rather than raising r_d." | **Does not fire, and eased back.** p_m at the medians = **0.1419** (was 0.1429), 0.0031 below 0.145. | No action; re-registered in §8.14(h). |
| **(i)** "If the two-week de-lagged flow CFR stays ≥0.035 above the L=7 cohort level for a **fourth** consecutive week **and** the no-outcome stock *stops falling*, re-base `CFR_obs` on the **L=8** family (raising `CFR_obs`, lowering r_c by ~0.003)." | **Both conditions literally met** (two-week de-lagged 0.578442 vs L=7 0.518116 = **+0.060326**, fourth consecutive week; no-outcome stock rose 2830 → 2891). | **Declined, with four named reasons** (§4.2): (i) the L-scan geometry carries **no** lag-length information (residual +0.000060 against the exact denominator-shift prediction); (ii) the gap is better explained by a cumulative ratio converging toward a higher current-cohort ratio — which test (c) is **already** passing through undamped, so re-basing double-counts; (iii) the stock's failure to fall is a **recovery**-leg phenomenon (−38.8%) while the **death** leg still booked ~38 ahead of the lagged cohort, so the death-side backlog story has not lapsed; (iv) combined with (c) it would move the ratio to 0.711, a −0.010 single-week move on a quantity whose entire eleven-run range is 0.720–0.728. A sharper, death-side version is re-registered in §8.14(i). |

**Were the prior's medians and intervals right?** Both moved by one notch: deaths 0.806 → **0.805**, cases
0.581 → **0.576**. **The prior's single biggest named open question — its §8 item 2, "how much of this week's
`CFR_obs` rise is transient?" — resolved against the transient reading:** the L-scan rose again, and by
twice as much, in a week when the no-outcome stock *rose* rather than fell, so the backlog-release
explanation for the rise lost most of its force. That is why the whole move is passed through and why r_c
takes its largest single-week fall of the run.

The eleven-week r_d track is 0.819 → 0.808 → 0.807 → 0.804 → 0.807 → 0.806 → 0.806 → 0.806 → **0.805**: a
slow, small-amplitude drift with no trend. The r_c track is 0.585 → 0.584 → 0.584 → 0.580 → 0.581 → 0.581 →
**0.576**: the −0.005 move this week is the largest of the run and is wholly attributable to the fifth
consecutive `CFR_obs` rise under an undamped pass-through with no offsetting isolation return available.

| quantity | prior (anchor 2026-12-05) | this run (anchor 2026-12-12) | dominant reason |
|---|---|---|---|
| Anchor | 12-05, 12758 / 6332, 3 days old, mirror-sourced | **12-12, 13210 / 6598**, **3 days old**, **mirror-sourced (5th week)** | Mirror advanced 7 days |
| Data-quality regime | mirror to 12-05; 11-29 carried unchanged; no new conflict | **mirror to 12-12; 12-05 carried unchanged (9th confirmation); SEVEN new conflicts, all exact increment reads; 11-02 still absent** | Parser cell-selection changed; content reconciles 14/14 |
| Report-date completeness | 6 report dates (11-30 … 12-05), complete | **7 report dates (12-06 … 12-12), complete** | Third consecutive clean window |
| Epidemic regime (as ascertainment evidence only) | cases −11.8%, deaths +9.9% (3-point) | **cases +10.4%, deaths +2.3%** | Case booking recovered; death booking flattened |
| DRC `CFR_obs` | 0.513, range [0.479, 0.547] (±6.6%) | **0.517**, range **[0.483, 0.551]** (±6.6% held) | L-scan rose +0.00441 at L=7 for a fifth week, above the 0.516 trigger; test (c) fired on its fifth-rise branch |
| Flow-vs-cohort bracket | 0.066274 (sign flipped) | **0.011529** (sign reverted to normal) | Case booking +10.4% vs death booking +2.3% |
| L-scan residual vs lag mechanics | +0.000075 | **+0.000060** (exact denominator-shift form) | Lag model still fits; no lag debit; no identification of L |
| DRC r_A | 0.968, bracket 0.934–0.991 | **0.968** (held), bracket **0.933–0.991** | Test (d) fired on neither branch: share 21.885% (improved) vs booking −21.1% and lag +1.5–2.0 d (worsened) |
| DRC r_B | 0.807 (held) | **0.807** (held) | 7 more dark days (**154**); stretch **1.736× → 1.583×**; nothing published |
| Overlap credit | +0.033 (loss centre 3.2%) | **+0.033** (loss centre 3.2%) | r_A unchanged |
| Net directional push on r_d | −0.008 | **−0.009** | Item 1 +0.001, item 3 +0.002, item 5 −0.003, item 12 −0.001 |
| DRC deaths r_d | 0.806 (1.24), 90% [0.653, 0.913] | **0.805 (1.24), 90% [0.654, 0.912]** | 0.968 × 0.807 + 0.033 = 0.814176; net directional −0.009 → 0.805176 → **0.805** |
| DRC cases r_c | 0.581 (1.72), 90% [0.383, 0.769] | **0.576 (1.74), 90% [0.376, 0.764]** | Identity r_c = r_d × ratio with the **ratio 0.721 → 0.715** (undamped −0.006 on the `CFR_obs` rise; no Signal F return available). p_true 0.369873 → **0.369655** |
| Metric gap | r_d − r_c = 0.225 | **0.229** (r_d/r_c = **1.3986**) | Fifth `CFR_obs` rise with the isolation notch already fully returned |
| Intervals | cases 0.386 (0.198/0.188); deaths 0.260 (0.153/0.107) | **cases 0.388 (0.200/0.188); deaths 0.258 (0.151/0.107)** | Cases: test (c) +0.005 net of test (b) −0.003 on the low tail. Deaths: a **half**-step of the pre-registered narrowing, because the r_A bracket widened and booking reversed. Deaths hi90 0.912 is 0.022 inside the p_m floor (binding ≈ 0.934) |
| Dark-channel clocks | suspected deaths 147 d; queue 123 d; sweep 136 d; corrections 61 d | **154 d / 130 d / 143 d / 68 d** | Seven more days on each |
| p_m (joint-accounting coherence) | 0.1429 | **0.1419** | Eased back off the family's top edge (family 0.1235 … 0.1429) |
| Isolation per-case 3-point ratio | 2.4810 (+1.9%); throughput 0.4040 (−1.7%) | **2.2539 (−9.2%)**; throughput **0.4445 (+10.0%)**; stock **1072.67 (+0.2%)**; max/min **1.116×** | Calmest week of the record — third benign week |

**Method discipline.** The core method (de-lagged `CFR_obs` + CFR-gap identity + joint-accounting check +
queue feasibility + two-piece-normal quantiles) is **unchanged** from the twenty prior runs, so the series
remains directly comparable. No methodological change was made this week: the half-pass-through rule stays
suspended under test (c), as the prior pre-registered. The oscillation-damping rule was checked and bit once
(item 5, withdrawn to 0.000 rather than reversed). All nine pre-registered tests were scored explicitly,
including one (i) whose stated consequence I declined with four reasons given — the second consecutive week
I have declined it, which is itself flagged in §8 as a reason to re-specify rather than re-register
unchanged.

---

## 8. Main uncertainties

1. **`p_true` for DRC remains the dominant uncertainty for the case row.** Not measurable in-repo;
   interpolated between two in-repo anchors (Uganda 2/20 = 0.100 and DRC's own confirmed-case CFR 0.517).
   Everything in the case row scales with it: p_true = 0.30 → factor 2.14; p_true = 0.45 → factor 1.43. The
   implied 90% band on p_true from my paired tails is 0.517 × (0.376/0.654) = **0.297** to
   0.517 × (0.764/0.912) = **0.433** [0.376/0.654 = 0.574924 ✓; 0.764/0.912 = 0.837719 ✓;
   0.517 × 0.574924 = 0.297236 ✓; 0.517 × 0.837719 = 0.433101 ✓]; the two in-repo anchors remain contiguous
   but not overlapping.
2. **Is the `CFR_obs` climb a level shift or a long catch-up?** Five consecutive weekly rises
   (+0.0018, +0.0021, +0.0022, +0.0022, **+0.0044**) with current-cohort lethality at 0.55–0.60 against a
   cumulative 0.518. I now read it as genuine convergence and pass it through undamped — but a fifth
   consecutive week of death booking above the lagged cohort (~+38) means part of it may still be catch-up.
   **This remains the single biggest open question in this file**; §8.14(c) registers a symmetric reversal
   test.
3. **Twice now I have declined pre-registered test (i).** The test's trigger (de-lagged flow far above the
   cohort) fires reliably whenever a cumulative ratio is converging upward, which is not the same thing as a
   longer lag. The test as written is not discriminating. §8.14(i) re-specifies it around a death-side,
   lag-identifying condition instead; if that version also fails to discriminate next week, the test should
   be retired rather than carried.
4. **The register's outcome-recording lag lengthened ~1.5–2.0 days**, with the recovery leg down 38.8% and
   the no-outcome stock up 2.16%. If recoveries are simply being booked late this is pure delay and does not
   belong here; if the recovery register is degrading, the §3.4 pending/lost split becomes less reliable in
   both directions. The repository shows the *what* and nothing of the *why*.
5. **The r_B extrapolation stretch is 1.583×** against a calibration frozen on 2026-07-11 and now **154
   days** dark. r_B (0.807, span 0.690–0.941) is the widest single input to the deaths interval and cannot
   be re-estimated from anything in this repository.
6. **The parse regime changed silently.** Seven new conflicts, all benign (exact increment reads), but a
   pipeline whose cell-selection can shift without notice could shift again less benignly. The anchor is
   mirror-sourced and the 14-of-14 reconciliation is strong evidence *this* week; it is not a guarantee.
7. **Gaps are static rather than growing, but none have cleared.** 10-07/10-08 carry no cases or deaths 66
   days on; 10-15, 10-20, 10-22, 10-23 are permanently parser-only; 11-02 is still wholly absent.
8. **r_A's whole 0.933–0.991 bracket turns on the unobserved mean confirmation→outcome-recording lag:** at
   21 days it implies 11.37% unaccounted, at 28 days 8.00%, at ~44.4 days none.
9. **p_m is in family but high** (0.1419; family 0.1235 … 0.1429). It is comfortably above the Uganda floor
   of 0.100, but a never-detected stratum with ~14.2% fatality is already a strong assumption about how much
   community death is missed. Note the tail inversion in §4.4 (pessimistic-tail p_m 0.1376 below the median
   0.1419).
10. **Three surveillance channels remain dark.** Alert inflow and the investigation queue stop at 08-04
    (**130** days); suspected deaths stop at 07-11 (**154** days). The queue figure used in §4.4's
    feasibility check (44866) is an **extrapolation** at +242.1/day, not an observation — and at the case
    lo90 it implies 48.9% of that pool is genuine unconfirmed Ebola, which is the binding reason lo90 is not
    lower.
11. **The suspected-death column is ambiguous** (non-monotone, so a periodic count). Stock reading → r ≈
    0.941; flow reading → 0.690–0.807. It is the widest single input to the deaths interval (span 0.251) and
    has not been published for 154 days.
12. **No in-repo measurement of community-death share, unsafe-burial rate, abscondments, refusals,
    insecure-zone coverage, lab turnaround, DRC contact-follow-up completeness, care-seeking barriers or
    vaccination.** Confirmed by grep across `data/` (0 matches, 0 files). Handled by widening intervals, not
    by shifting medians. This is the largest structural data gap and the reason the deaths low tail (0.151)
    is longer than its high tail (0.107).
13. **Nature of the 07-22 jump is still unresolved.** If it was a definition change folding probable deaths
    into the confirmed total, then current deaths already include probable deaths and r_d is nearer 0.94 —
    above this run's hi90 of 0.912 and just above the p_m-floor binding point of 0.934.
14. **The Uganda benchmark is coarse and 137 days stale** (as-of 2026-07-28; 140 days to `forecast_date`).
    With n = 20 it gives only a floor for `p_true`, and it is derived from a treated,
    15/20-imported/screen-detected cohort, so it understates community lethality by an unknown amount. It is
    **not binding** this run (deaths hi90 0.912 against a binding point of 0.934).
15. **Stated tests for next week.**
    (a) If the mirror advances past 12-12 and continues to carry **13210/6598** unchanged, take ~+0.001 on
    r_d and narrow the deaths 90% width to ~0.255; **if it revises the 12-12 cases or deaths value,
    re-derive every level and widen the deaths width back to ~0.290.**
    (b) **Isolation, a settled low level.** If the 3-point per-case ratio stays below ~3.0 **and** the
    3-point stock below ~1400 for a fourth consecutive week, shorten the cases low tail a further 0.003 to
    ~0.197. If the ratio returns above ~4.0 **and** throughput falls below ~0.25, re-open the bottleneck
    reading: take 0.003 off the ratio, item 6 to −0.006, and lengthen the cases low tail to ~0.206.
    (c) **The `CFR_obs` reversal test — still the decisive one.** If L=7 **falls back** to ~0.515 or below,
    pass the whole fall into the ratio undamped, symmetrically with this week's rise, and shorten the cases
    low tail by 0.005 (reversing this week's lengthening). If L=7 rises a **sixth** consecutive week to
    ~0.522 or above, pass the whole move through again **and** lengthen the cases low tail by a further
    0.005. If L=7 lands between ~0.516 and ~0.521, pass the move through undamped but make no tail change.
    (d) If the no-outcome share falls below ~21.0% **and** outcome booking turns positive on both
    normalisations with the death leg positive, r_A goes to ~0.971. If the share rises back above ~22.3%
    with booking negative on both normalisations for a second consecutive week, r_A falls to ~0.964 and
    item 5 to −0.002.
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
    now 0.1419.)
    (i) **Re-specified lag-identification test** (replacing the version declined twice). Do **not** trigger
    on the de-lagged-flow gap alone, which fires mechanically whenever the cumulative ratio is converging.
    Trigger only if **both**: (1) the L-scan residual against the exact denominator-shift prediction exceeds
    **±0.0008** (i.e. the scan geometry itself stops being pure arithmetic and starts carrying lag
    information), **and** (2) deaths booked exceed the lagged-cohort expectation while the **death** leg of
    outcome booking is flat or falling (i.e. the excess cannot be catch-up). If both hold, re-base
    `CFR_obs` on the L=8 family, noting this **raises** `CFR_obs` and **lowers** r_c by roughly 0.003. If
    either fails for a second consecutive week, **retire the test** rather than re-register it.
    (j) **Parse-regime test (new).** If the parser's daily-increment reads continue to reconcile exactly to
    the mirror's cumulative differences for a second consecutive week, keep item 3 at +0.003 and treat the
    audit as a standing feature. If any single reconciliation fails, drop item 3 to +0.001, raise item 12 to
    −0.003, and widen the deaths 90% width back to ~0.270 pending resolution.

---

## 9. Self-check performed

- **Ranges.** Every row: `reporting_rate` ∈ (0,1] (min 0.376, max 0.912); `underreporting_rate` ∈ [0,1)
  (min 0.088, max 0.624); `underreporting_factor` ≥ 1 (min 1.10, max 2.66). **Pass.**
- **Coherence — the three quantities per metric are the same distribution under the stated transforms, at
  the median and at every one of the 18 bounds**, with the bounds swapped (`underreporting_rate` lo90 =
  1 − `reporting_rate` hi90; `underreporting_factor` hi90 = 1/`reporting_rate` lo90):
  - **DRC cases**, r → 1−r: 0.764→0.236, 0.722→0.278, 0.694→0.306, 0.672→0.328, 0.653→0.347, 0.636→0.364,
    0.620→0.380, 0.605→0.395, 0.590→0.410, **0.576→0.424**, 0.561→0.439, 0.545→0.455, 0.529→0.471,
    0.512→0.488, 0.494→0.506, 0.474→0.526, 0.450→0.550, 0.420→0.580, 0.376→0.624 ✓
    r → 1/r (2 dp): 1.31, 1.39, 1.44, 1.49, 1.53, 1.57, 1.61, 1.65, 1.69, **1.74**, 1.78, 1.83, 1.89, 1.95,
    2.02, 2.11, 2.22, 2.38, 2.66 — each verified by hand in §4.5 ✓
  - **DRC deaths**, r → 1−r: 0.912→0.088, 0.888→0.112, 0.872→0.128, 0.860→0.140, 0.849→0.151, 0.839→0.161,
    0.830→0.170, 0.821→0.179, 0.813→0.187, **0.805→0.195**, 0.793→0.207, 0.782→0.218, 0.770→0.230,
    0.757→0.243, 0.743→0.257, 0.728→0.272, 0.710→0.290, 0.687→0.313, 0.654→0.346 ✓
    r → 1/r (2 dp): 1.10, 1.13, 1.15, 1.16, 1.18, 1.19, 1.20, 1.22, 1.23, **1.24**, 1.26, 1.28, 1.30, 1.32,
    1.35, 1.37, 1.41, 1.46, 1.53 — each verified by hand in §4.5 ✓
  **Pass** (within 2-dp / 3-dp rounding).
- **Ordering** `lo90 ≤ lo80 ≤ lo70 ≤ lo60 ≤ lo50 ≤ lo40 ≤ lo30 ≤ lo20 ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90`
  checked on all 6 rows in each quantity's own orientation. **Pass.**
- **Case/death differences justified from the evidence** — §4.3: the 07-22 sweep is 1.66× deeper in deaths
  than cases and 1.37× more death-heavy internally; the correction machinery recovers deaths and publication
  gaps (a blank death cell, an eight-day backlog, nine consecutive confirmed anchors, five consecutive weeks
  of death booking ahead of the lagged cohort) and does not recover mild cases; missing cases are mild
  survivors outside every measured channel; and the case-side isolation queue (~1051–1073 suspects held
  against ~452–490 weekly confirmations) has no death-side counterpart. r_d − r_c = 0.229; the interval
  *shapes* also differ (deaths left-skewed on two bounded channels with a p_m-floor cap above; cases
  near-symmetric on one unmeasurable parameter). **Pass.**
- **Row count and header.** 6 data rows (1 country × 2 metrics × 3 quantities); header exactly
  `forecast_date,anchor_date,country,metric,quantity,lo90,lo80,lo70,lo60,lo50,lo40,lo30,lo20,lo10,median,hi10,hi20,hi30,hi40,hi50,hi60,hi70,hi80,hi90`;
  **no** `horizon` or `days_from_anchor` column; `country` = `DRC` on every row; rates to 3 dp, factors to
  2 dp; `anchor_date` = 2026-12-12 on every row; `forecast_date` = 2026-12-15. **Pass.**
- **Traceability.** Every CSV value traces to §4.1 (deaths median), §4.2 (cases median) and §4.5 (quantile
  construction, all offsets and reciprocals worked by hand). Every current-outbreak figure traces to
  `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`,
  `data/processed/outdated_INSP_reports.csv`,
  `data/processed/uganda/numerical_data_uganda_numerical_values.csv` (benchmark only), or the in-repo prior
  reasoning file. The DRC series in `data/processed/` is the reference for all counts; the in-repo figures
  that disagree with it (the seven new daily-increment parser reads and the retained earlier parser values)
  are identified in §1.1 and §6, resolved in favour of the series, and used nowhere as levels. No external
  or remembered outbreak number is used; the only CFR benchmark is derived in-repo and labelled in §4.2.
  **Pass.**
- **No code executed; all arithmetic done by hand and shown inline.** **Pass.**
- **No file overwritten:** `forecasts/underreporting/2026-12-15.csv` and
  `reasoning/2026-12-15_underreporting.md` did not previously exist (glob verified), so no `_v2` suffix was
  required. No other file was created or modified. **Pass.**
- **Safety boundary:** only population-level surveillance aggregates and epidemiological summaries were read;
  no laboratory, diagnostic, sample-handling, pathogen-handling, clinical-treatment, dosing or
  experimental-protocol content was sought, used, restated or reconstructed, and none was supplied from
  memory or analogy. **Pass.**
