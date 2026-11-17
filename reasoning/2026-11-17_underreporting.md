# Current-underreporting nowcast — 2026 Bundibugyo Ebola outbreak, **DRC only**

**forecast_date:** 2026-11-17 (pipeline runtime contract)
**Information cutoff:** 2026-11-17T00:00:00Z — nothing published after this is used.
**Type:** present-state nowcast of the **permanent** undercount — true cases (by symptom onset) and true
deaths (by date of death) occurring up to `anchor_date` that are **never** reported as confirmed, *including*
reports that arrive after the anchor. Reports still pending are **not** underreporting here; those belong to
the late-reporting task. This is **not** a +1..+4 forecast of counts, regime or spillover.
**Country scope:** `country` = **DRC** only. Uganda enters solely as an in-repo *benchmark* for the
true-infection CFR (§4.2); no Uganda row is written.
**Output CSV:** `forecasts/underreporting/2026-11-17.csv` (6 data rows = 1 country × 2 metrics × 3
quantities, full 19-column quantile grid). No `_v2` suffix: `forecasts/underreporting/` previously held only
2026-07-28, 08-04, 08-11, 08-18, 08-25, 09-01, 09-08, 09-15, 09-22, 09-29, 10-06, 10-06_v2, 10-13, 10-20,
10-27, 11-03 and 11-10 (verified by glob); no 2026-11-17 file existed.
**Prior:** no `prior_forecasts/` mount this run. Per the runtime contract the in-repo prior round is
`forecasts/underreporting/2026-11-10.csv` + `reasoning/2026-11-10_underreporting.md`. It is a **prior, not a
template**: every number below is re-derived from the data files. §7 scores it, including its seven explicit
pre-registered tests.

---

## 1. Sources actually read (all in-repo; no internet, no code execution; all arithmetic by hand)

| File (path under repo root) | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily national cumulative **confirmed** cases / deaths / recovered, plus `national_suspected_cases_in_isolation` and the (stale) suspected-case / suspected-death / under-investigation columns; 2026-05-14 → **2026-11-14**. **Seven** new dated rows since last week (11-08 … 11-14), every one present with non-blank cases, deaths and recovered — the first **seven-report-date week** in some time. **2026-11-02 still has no row at all** — the series still jumps 11-01 → 11-03, and was **not** backfilled. 2026-10-07 and 2026-10-08 remain blank on cases and deaths. 10-25 carries no isolation value. Also re-read directly this run: the July suspected-death rows (07-01 … 07-11), the 07-18 … 07-27 flanking days around the 07-22 sweep, and the 08-04 row (suspected 270, under-investigation 13393). |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance = INSP (Institut National de Santé Publique, RDC) sitreps via the `INRB-UMIE/BDBV2026-Data` mirror plus a direct parse of the INSP sitrep PDF grid. **The mirror advanced 2026-11-06 → `latest_date` 2026-11-14** on all four live indicators: cases **11376**, deaths **5568**, recovered **3083**, isolation **1681** — i.e. **the anchor itself is now mirror-sourced**, not parser-only. **2026-11-07 has LEFT the `insp_fallback` slot and records no conflict**, so last week's parser-only anchor **10920/5323 is now mirror-confirmed exactly** (fifth consecutive vindication). `github_parser_conflicts` is **unchanged at 11 entries**, newest still 2026-11-06 — **no new parse conflict this week**. `insp_gap_fallbacks` in the recent window still lists only 10-07, 10-08, 10-15, 10-20, 10-22, 10-23 (four permanently parser-only dates plus the two blanks) — **unchanged**. `insp_fallback` names 2026-11-14 / sitrep **N°184** with `needed: true` but **`values: {}`** — the fallback fired and supplied nothing, because the mirror already carried the date; the four grid indicators are listed as found. Suspected cases / under-investigation still `latest_date` **2026-08-04** (270 / 13393); `national_cumulative_suspected_deaths` still **2026-07-11**, value **91**. |
| `data/processed/outdated_INSP_reports.csv` | **Unchanged — still 5 rows**, newest `moved_at` 2026-10-05T00:19Z (N°140 → N°141), now **40 days** old at the anchor. **Sixth consecutive week with no republication/correction event.** |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Benchmark only: the fully-resolved cohort **20 confirmed cases / 2 deaths / 18 recoveries**, `total_persons_tested` 3525, `contacts_completed_21_day_follow_up` 821 of `contacts_listed_all_time` 831, as-of **2026-07-28** (byte-identical for a twelfth week; **109 days** stale at the anchor, 112 at `forecast_date`). Used **solely** as the in-repo floor for DRC's true-infection CFR (§4.2); the contact-follow-up figure is **Uganda's** and is not transferred to DRC. |
| `data/processed/uganda/numerical_data_uganda_cases.csv`, `.../numerical_data_uganda_metadata.json` | Listed, not used (Uganda line-level roster / provenance; outside DRC scope). |
| `data/processed/README_bdbv2026_mobility_data.md` | Read at the inventory level, **not used**: the mobility mirror is OD travel-time / displacement / CDR relocation data only. No case-ascertainment, burial, alert-outcome or testing-coverage measurement. |
| `reasoning/2026-11-10_underreporting.md`, `forecasts/underreporting/2026-11-10.csv` | Prior (r_c 0.584 / r_d 0.804), its `CFR_obs` 0.508, `p_true` 0.368808, ratio 0.726, r_A 0.963, r_B 0.807, its method, and its **seven pre-registered tests** (§8 item 13 a–g), all scored in §7. |

### 1.1 Data-quality events this week — the best provenance week of the outbreak

**The mirror overtook the anchor and absorbed the fallback.** `latest_date` moved 2026-11-06 → **2026-11-14**
on all four published indicators, so for the first time in several rounds **the anchor row itself
(11376 / 5568 / 3083 / 1681) comes from the mirror**, not from a direct parse. The `insp_fallback` block for
11-14 is present with `needed: true` but carries **`values: {}`** — the fallback machinery ran and contributed
no values, because the mirror already had them. (`combined.fallback_changed_output: true` refers to the
historical gap fallbacks, which are unchanged.) I note the ambiguity of an empty-valued fallback block and do
not lean on it: the anchor values are independently present in the mirror indicator files.

**Fifth consecutive vindication of the direct-parse channel.** Last week's anchor, 2026-11-07
(10920 / 5323), was parser-only (sitrep N°177). It has now **left the `insp_fallback` slot, records no entry
in `github_parser_conflicts`, and the combined CSV still carries 10920/5323 exactly.** This is the prior's
pre-registered test (a) firing in its favourable branch, and the parse channel has now been confirmed exactly
on 10-09/10-10, 10-17/10-18, 10-24, 10-31 and 11-07.

**No new parse conflicts.** `github_parser_conflicts` is unchanged at 11 entries (newest 2026-11-06). The
prior's test (g) — "if a second primary-metric parse corruption occurs" — does **not** fire.

> **Disagreement with the series.** `data/processed/DRC_numerical_data_daily.csv` is the reference for all
> counts. The only in-repo figures that disagree with it are the **parser values retained in
> `github_parser_conflicts`** from earlier weeks: 10-30 deaths 5372 (series 5058), 11-06 cases 10879 (series
> 10878), 11-06 recovered 2935 (series 2919), 10-27 isolation 36 (series 936), and the 10-01/10-04/10-05/
> 10-06 "4"/"2" fragments. In every case the series value is adopted and the parser value is used nowhere.
> No new disagreement arose this week.

**What did not improve.**
- **2026-11-02 was NOT backfilled.** The series still jumps 11-01 → 11-03; 11-03's values still carry two
  days of accrual. The prior's test (e) therefore does not fire on its favourable branch; nor did a second
  whole date go missing (11-08 … 11-14 are all present), so it does not fire on its adverse branch either.
- **10-07 and 10-08 still carry no cases or deaths**, now 38 and 37 days on, with the mirror five weeks past
  them. Permanently absent.
- **10-15, 10-20, 10-22 and 10-23 remain parser-only** (`insp_gap_fallbacks`), count unchanged at four.
- **No correction/republication event for a sixth week** (`outdated_INSP_reports.csv` unchanged at 5 rows,
  newest 2026-10-05, **40 days** old).
- **Dark channels, darker still.** `national_cumulative_suspected_cases` / `..._under_investigation` stop at
  **2026-08-04** (270 / 13393): 08-04 → 11-14 = 27 (Aug 5–31) + 30 (Sep) + 31 (Oct) + 14 (Nov) = **102 days**
  stale (was 95). `national_cumulative_suspected_deaths` stops at **2026-07-11**, value 91: 20 d (to 07-31)
  + 31 + 30 + 31 + 14 = **126 days** stale (was 119). Sixteenth consecutive dark week.

**What turned favourable this week.**
- **The death-booking shortfall was made good** (§3.1): the de-lagged flow CFR recovered 0.4607 → **0.5462**,
  and the flow-vs-cohort bracket collapsed 0.054 → **0.016**. Last week's ~36-death shortfall was delay, as
  the prior read it.
- **The register resumed improving** (§3.4): the no-outcome share fell 24.331% → **23.954%** — below 24% for
  the first time — in a **seven-report-date** week, with total outcome booking **+15.5%** per calendar day
  against confirmations +0.7%, and **both** legs improving (recoveries +23.3%, deaths +11.4%).
- The L-scan rose a near-uniform but tiny +0.0007 / +0.0005 / +0.00005, i.e. the level is **stable**.

**What turned sharply adverse this week.**
- **The isolation indicator destabilised** (§3.6). `national_suspected_cases_in_isolation` over 11-08 … 11-14
  reads **966, 651, 981, 1676, 1538, 1055, 1681** against a steady ~1000 for weeks. The 3-point per-case
  ratio rose 2.2253 → **3.1684** (+42.4%), the 3-point stock 1015.33 → **1424.67** (+40.3%), and throughput
  fell **−27.3%**. Within-week max/min went from **1.10×** (961–1056) to **2.58×** (651–1681). This is the
  single biggest new piece of evidence this round and is treated carefully in §3.6 and §4.2.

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
No laboratory, diagnostic, sample-handling, pathogen-handling, clinical-treatment, dosing or
experimental-protocol content was sought, retrieved, restated, transformed or reconstructed, and none was
inferred from memory or analogy. The one file that could plausibly have contained operational detail
(`README_bdbv2026_mobility_data.md`) was checked at the dataset-inventory level only and not used.

---

## 2. Frame and anchor

`anchor_date` = the latest date on or before the 2026-11-17 cutoff on which the DRC series reports either
cumulative confirmed cases or deaths = **2026-11-14** (last row of
`data/processed/DRC_numerical_data_daily.csv`; both metrics present).

> **Anchor: 2026-11-14 — confirmed cases C = 11376, confirmed deaths D = 5568.** Three days before
> `forecast_date`. Auxiliary indicators current at the same date: `recovered` **3083**, `isolation`
> **1681**. All of cases/deaths/recovered monotone; no reconstruction or quarantine needed. Source channel:
> **the mirror** (`latest_date` 2026-11-14 on all four indicator files), corroborated by INSP sitrep N°184.

*Why 11-14 and not 11-13.* Both metrics are present at both dates; 11-14 is strictly later and is the series'
last row.

Older auxiliaries, used only where labelled: suspected cases / under-investigation at 2026-08-04; suspected
deaths at 2026-07-11.

*Target-definition note.* The series is indexed by report date, not by onset or death date. The quantity
forecast is keyed to onset/death date up to the anchor, and includes reports that arrive later. The bridge
between the two is handled by (i) the lag-invariant de-lagged cohort CFR (§3.2) and (ii) the explicit
pending-vs-lost guard (§3.4), which prevents right-censoring from being read as underreporting.

---

## 3. Signals: value, arithmetic, direction, magnitude

### 3.0 Base quantities and the new window

**At the anchor (2026-11-14):**
- Crude cumulative CFR = 5568 / 11376 = **0.489452**
  [11376 × 0.48 = 5460.48; × 0.009 = 102.384 → 5562.864; 5568 − 5562.864 = 5.136; 5.136/11376 = 0.0004515
  → 0.4894515 ✓]
  (Prior anchor 11-07: 5323/10920 = 0.487454, so crude **rose** by 0.001998 in seven days = +0.000285/day,
  reversing last week's first-ever decline of −0.0000111/day.)

**Increments since the prior anchor (11-07 → 11-14, 7 calendar days, 7 report dates):** cases **+456**
(65.143/day), deaths **+245** (35.000/day), recoveries **+143** (20.429/day). Incremental CFR = 245/456 =
**0.537281** [456 × 0.537 = 244.872; 0.128/456 = 0.0002807 → 0.5372807 ✓]. Prior window (10-31 → 11-07, 7 d)
was 64.714 cases/day and 31.429 deaths/day → **+0.7% on cases** (65.143/64.714 = 1.00663) and **+11.4% on
deaths** (35.000/31.429 = 1.11362). **Case incidence flattened; death booking rebounded.**

**Published increments in the new window** (all values as published; none reconstructed):

| date | cases | Δ cases | deaths | Δ deaths | recovered | Δ rec | isolation |
|---|---|---|---|---|---|---|---|
| 11-07 (prior anchor) | 10920 | — | 5323 | — | 2940 | — | 1010 |
| 11-08 | 10990 | +70 | 5354 | +31 | 2951 | +11 | 966 |
| 11-09 | 11042 | +52 | 5387 | +33 | 2990 | +39 | **651** |
| 11-10 | 11114 | +72 | 5433 | +46 | 3031 | +41 | 981 |
| 11-11 | 11197 | +83 | 5471 | +38 | 3045 | +14 | **1676** |
| 11-12 | 11254 | +57 | 5505 | +34 | 3054 | +9 | 1538 |
| 11-13 | 11316 | +62 | 5532 | +27 | 3069 | +15 | 1055 |
| **11-14 (anchor)** | **11376** | **+60** | **5568** | **+36** | **3083** | **+14** | **1681** |

[Case increments 70+52+72+83+57+62+60 = **456** = 11376 − 10920 ✓ (70+52=122; +72=194; +83=277; +57=334;
+62=396; +60=456). Death increments 31+33+46+38+34+27+36 = **245** = 5568 − 5323 ✓ (31+33=64; +46=110;
+38=148; +34=182; +27=209; +36=245). Recovered 11+39+41+14+9+15+14 = **143** = 3083 − 2940 ✓.]

**Is there a reconciliation dump in this window?** No. The largest daily booking is 83 cases (11-11) against
the window mean 65.143 = **1.274×**, and 46 deaths (11-10) against 35.000 = **1.314×**. Compare 07-22's
**4.59×** (§3.3). Cases and deaths both carry an unbroken run of dated rows from 10-09 to 11-14 except the
absent 11-02 (**36 of 37 dates**).

### 3.1 Signal A — the flow CFR, and a de-lagged estimator that recovered

Trailing 7-day increments, cases(T) − cases(T−7) and deaths(T) − deaths(T−7). **No interpolation is used**;
only published date pairs enter. The window ending 11-09 needs a T−7 of 11-02, which does not exist, so it is
omitted.

| 7-day window ending | T−7 | new confirmed cases | new confirmed deaths | incremental CFR |
|---|---|---|---|---|
| 11-07 (prior anchor) | 10-31 | 10920 − 10467 = **453** | 5323 − 5103 = **220** | 220/453 = **0.485651** |
| 11-08 | 11-01 | 10990 − 10532 = **458** | 5354 − 5126 = **228** | 228/458 = **0.497817** |
| 11-09 | **11-02 absent** | — | — | **not computable** |
| 11-10 | 11-03 | 11114 − 10668 = **446** | 5433 − 5198 = **235** | 235/446 = **0.526906** |
| 11-11 | 11-04 | 11197 − 10741 = **456** | 5471 − 5230 = **241** | 241/456 = **0.528509** |
| 11-12 | 11-05 | 11254 − 10803 = **451** | 5505 − 5267 = **238** | 238/451 = **0.527716** |
| 11-13 | 11-06 | 11316 − 10878 = **438** | 5532 − 5302 = **230** | 230/438 = **0.525114** |
| **11-14 (anchor)** | 11-07 | 11376 − 10920 = **456** | 5568 − 5323 = **245** | 245/456 = **0.537281** |

[Checks: 458 × 0.497817 = 228.0 ✓; 446 × 0.526906 = 235.0 ✓; 456 × 0.528509 = 241.0 ✓;
451 × 0.527716 = 238.0 ✓; 438 × 0.525114 = 230.0 ✓; 456 × 0.537281 = 245.0 ✓.]

Three-point means, anchor end (11-12, 11-13, 11-14) vs the week-earlier triple (11-05, 11-06, 11-07):
- **Cases:** (451 + 438 + 456)/3 = 1345/3 = **448.33/week = 64.05/day**, vs (452 + 464 + 453)/3 = 1369/3 =
  **456.33** → **−1.8%** (448.33/456.33 = 0.98247) [456.33 × 0.98247 = 448.33 ✓]. Against **−13.1%** last
  week: case incidence has flattened, not resumed falling.
- **Deaths:** (238 + 230 + 245)/3 = 713/3 = **237.67/week = 33.95/day**, vs (241 + 244 + 220)/3 = 705/3 =
  **235.00** → **+1.1%** (237.67/235.00 = 1.01136) [235.00 × 1.01136 = 237.67 ✓].
- **Incremental CFR:** (0.527716 + 0.525114 + 0.537281)/3 = 1.590111/3 = **0.530037**, vs
  (0.533186 + 0.525862 + 0.485651)/3 = 1.544699/3 = **0.514900** → **+2.9%** (0.530037/0.514900 = 1.02940)
  [0.514900 × 1.02940 = 0.530038 ✓].

**Direction-of-bias check (de-lagged flow: deaths in a window vs cases in a same-length window shifted back
7 days), published dates only:**
- deaths 11-07…11-14 (7 d, **245**) vs cases 10-31…11-07 (7 d, **453**) → 245/453 = **0.540839**
  [453 × 0.54 = 244.62; 0.38/453 = 0.000839 → 0.540839 ✓]
- deaths 11-08…11-14 (6 d, 5568 − 5354 = **214**) vs cases 11-01…11-07 (6 d, 10920 − 10532 = **388**) →
  214/388 = **0.551546** [388 × 0.5515 = 213.98; 0.02/388 = 0.0000515 → 0.5515515 ✓]

Mean **0.546193**. Contemporaneous 3-point **0.530037**; de-lagged **0.546193**; **bracket width 0.016156**
(0.054197 last week, 0.002082 the week before). **The flow family has re-converged, and the de-lagged member
has swung from 0.048 *below* the cohort family to 0.037 *above* it.**

This is the direct resolution of last week's open question. Last week the de-lagged estimator implied ~36
fewer deaths booked than the lagged case cohort predicted (expected 503 × 0.509 ≈ 256, observed 220). This
week the same construction gives expected 453 × 0.509 ≈ **231**, observed **245** — an *excess* of ~14
deaths, i.e. catch-up. Over the two weeks combined: deaths 10-31…11-14 = 5568 − 5103 = **465** against lagged
cases 10-24…11-07 = 10920 − 9964 = **956**, ratio 465/956 = **0.486402** [956 × 0.4864 = 465.0 ✓] — still
~0.023 below the cohort level, consistent with a mean lag slightly longer than 7 days rather than with loss.
**The prior's reading (delay, absorbed by the pending allowance) is confirmed by data.** Its consequence here
is a partial narrowing of the `CFR_obs` range (§3.2) and of the deaths width (§4.1), not a median move.

### 3.2 Signal B — the de-lagged cohort CFR (the level estimator)

De-lagged cohort CFR = cumulative deaths by T+L ÷ cumulative cases by T. Under a pure lag-L model this
identity holds independently of the growth rate, which is why every prior run used it for the *level*.
Computed at three lags on the newest data, using only published date pairs (the absent 11-02 is never needed
for the four most recent cohorts at L = 6, 7, 8).

| lag | cohorts used (T → T+L) | values | mean |
|---|---|---|---|
| L = 6 | 11-05→11-11, 11-06→11-12, 11-07→11-13, 11-08→11-14 | 5471/10803 = 0.506434; 5505/10878 = 0.506067; 5532/10920 = 0.506593; 5568/10990 = 0.506642 | **0.506434** |
| **L = 7** | 11-04→11-11, 11-05→11-12, 11-06→11-13, 11-07→11-14 | 5471/10741 = 0.509357; 5505/10803 = 0.509581; 5532/10878 = 0.508549; 5568/10920 = 0.509890 | **0.509344** |
| L = 8 | 11-03→11-11, 11-04→11-12, 11-05→11-13, 11-06→11-14 | 5471/10668 = 0.512842; 5505/10741 = 0.512522; 5532/10803 = 0.512080; 5568/10878 = 0.511859 | **0.512326** |

[L=6: 10803 × 0.5064 = 5470.64; 0.36/10803 = 0.0000333 → 0.506434 ✓. 10878 × 0.506 = 5504.27; 0.73/10878 =
0.0000673 → 0.506067 ✓. 10920 × 0.5065 = 5530.98; 1.02/10920 = 0.0000934 → 0.506593 ✓. 10990 × 0.5066 =
5567.53; 0.47/10990 = 0.0000424 → 0.506642 ✓. Sum 0.506434+0.506067 = 1.012501; +0.506593 = 1.519094;
+0.506642 = 2.025736; /4 = **0.506434** ✓.
L=7: 10741 × 0.5093 = 5470.39; 0.61/10741 = 0.0000571 → 0.509357 ✓. 10803 × 0.5095 = 5504.13; 0.87/10803 =
0.0000806 → 0.509581 ✓. 10878 × 0.5085 = 5531.46; 0.54/10878 = 0.0000494 → 0.508549 ✓. 10920 × 0.5098 =
5567.02; 0.98/10920 = 0.0000901 → 0.509890 ✓. Sum 0.509357+0.509581 = 1.018938; +0.508549 = 1.527487;
+0.509890 = 2.037377; /4 = **0.509344** ✓.
L=8: 10668 × 0.5128 = 5470.55; 0.45/10668 = 0.0000422 → 0.512842 ✓. 10741 × 0.5125 = 5504.76; 0.24/10741 =
0.0000221 → 0.512522 ✓. 10803 × 0.512 = 5531.14; 0.86/10803 = 0.00008 → 0.512080 ✓. 10878 × 0.5118 =
5567.36; 0.64/10878 = 0.0000588 → 0.511859 ✓. Sum 0.512842+0.512522 = 1.025364; +0.512080 = 1.537444;
+0.511859 = 2.049303; /4 = **0.512326** ✓.]

> **Week-over-week the whole L-scan rose very slightly — a small, near-uniform reversal of last week's
> drop:** L=6 0.505746 → **0.506434** (+0.000688); L=7 0.508892 → **0.509344** (+0.000452); L=8 0.512278 →
> **0.512326** (+0.000048). In magnitude these are a fifth to a tenth of last week's moves: **the level is
> essentially stable at ~0.509.**
> The **L=6→L=8 spread is 0.512326 − 0.506434 = 0.005892** against the mechanical prediction of two extra
> days of death accrual over the mean L=6 denominator ((10803 + 10878 + 10920 + 10990)/4 = 43591/4 =
> 10897.75): 2 × 35.000 / 10897.75 = 70/10897.75 = **0.006423**. Observed is **0.000531 below** mechanics,
> against +0.000474 last week and −0.000507 the week before — a third consecutive sign flip of near-identical
> magnitude. **The residual is oscillating around zero at the ±0.0005 level and carries no lag-length
> signal. No lag debit** (§4.1 item 7 = 0.000).
> Internal scatter: **L=6 span 0.000575 (tightest this week)**, L=7 span 0.001341, L=8 span 0.000983. L=7 is
> retained as the primary family, as in all sixteen prior runs — the spans are all under 0.0014 and L=6/L=7
> differ by 0.0029, so the choice is not material this round, and consistency is worth more than chasing the
> tightest weekly family.

**Other CFR readings at the anchor, for triangulation:**
- Crude at anchor **0.489452**; drift since 11-07 = **+0.000285/day**.
- 7-day incremental **0.537281**; contemporaneous 3-point flow **0.530037**; de-lagged flow **0.546193**.
- **14-day smoothed** 10-31 → 11-14: cases 11376 − 10467 = **909**, deaths 5568 − 5103 = **465**, ratio
  465/909 = **0.511551** [909 × 0.5115 = 464.95; 0.05/909 = 0.000055 → 0.511555 ✓]. Preceding 14 days
  (10-17 → 10-31): cases 10467 − 9455 = **1012**, deaths 5103 − 4561 = **542**, ratio 542/1012 = **0.535573**
  [1012 × 0.535573 = 542.0 ✓] → **−4.5%**. Anchor-to-anchor (the prior's 10-24→11-07 window was 0.504184):
  **+1.5%**. The 14-day family brackets the cohort level from both sides.
- Flow resolved-outcome CFR 11-07 → 11-14 (7 d): deaths **245**, recoveries **143** → 245/388 =
  **0.631443** [388 × 0.63 = 244.44; 0.56/388 = 0.0014433 → 0.6314433 ✓], **down from 0.654762**, because
  recovery booking rose to 143/7 = **20.429/day** from 16.571/day (+23.3%) while death booking rose
  31.429 → **35.000/day** (+11.4%).
- Pooled resolved-outcome CFR at 11-14 (known biased **up**) = 5568/(5568 + 3083) = 5568/8651 =
  **0.643625** [8651 × 0.6436 = 5567.78; 0.22/8651 = 0.0000254 ✓]. Its six-reading track: 0.6479 → 0.6435 →
  0.6445 → 0.6437 → 0.6442 → **0.6436** — flat to three decimals for five weeks.

> **Adopted `CFR_obs` (confirmed-case CFR, DRC, current) = 0.508**, plausible range **[0.474, 0.542]**.
> Placed by the standing rule used in all sixteen prior runs — at/just below the L=7 cohort mean, between
> L=6 and L=7: 0.509344 − 0.0009 = 0.508444 → **0.508**, the same 0.0009 offset the prior used. **The level
> is held**, which is itself the finding: the L-scan moved +0.00045.
> **The range is narrowed from ±7.0% to ±6.6%** (0.508 × 0.066 = 0.033528 → [0.474472, 0.541528] →
> [0.474, 0.542]). This is **half** the step back that the prior pre-registered in its test (b), because
> **only one of that test's two clauses fired**: the de-lagged flow CFR recovered well above 0.49 (to
> 0.5462) ✓, but the flow-vs-cohort bracket came in at **0.016**, not below the specified ~0.010 ✗. Taking
> half the step is the honest reading of a half-fired test.
>
> *Why the cohort estimator remains the level.* Case incidence is roughly flat now (−1.8%), so the
> contemporaneous-flow bias is small this week, but the fixed-shift de-lagged estimator remains
> hypersensitive to a single week's death-booking rhythm (it swung 0.4374 → 0.5408 on 220 → 245 deaths).
> D(T+L)/C(T) is growth-rate-invariant by construction, is computed on the full cumulative stock, and its
> internal scatter is 0.0006–0.0013. **Its +0.0005 move is the honest level signal.**

### 3.3 Signal C — count-harmonisation sweeps: direction and metric-ordering only; clock at 115 days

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

**Sweep clock: 07-22 → 11-14 = 115 days** (9 d to 07-31 + 31 Aug + 30 Sep + 31 Oct + 14 Nov) against a
visible inter-sweep cadence of 32 / 7 / 16 days. Linear pro-rating of the last full interval would imply
115/16 × 11.40% = **81.94%** of cases and 115/16 × 18.97% = **136.34%** held-but-unprinted
[7.1875 × 11.40 = 81.94; 7.1875 × 18.97 = 136.34 ✓]. **A >100% held death stock is impossible**, against a
window whose largest booking multiple is 1.314× (§3.0). **Signal C therefore contributes direction and
metric ordering only (deaths ~1.66× more under-ascertained than cases in depth) and no magnitude.** The debit
for the lengthening clock is held at −0.004 (§4.1 item 9) and not increased, because the mirror continues to
demonstrate that held material reaches print (last week it filled the 10-30 death cell; this week it absorbed
an eight-day backlog including the previously parser-only anchor), which bounds the *permanent* share of the
gap — and permanence is what this file measures.

### 3.4 Signal D — within-register death recording (r_A): the improvement resumed, below 24%

Computed **at the anchor**: C = 11376, D = 5568, R = 3083.
- Resolved outcomes = 5568 + 3083 = **8651**; cases with no recorded outcome = 11376 − 8651 = **2725**;
  share = 2725/11376 = **23.954%** [11376 × 0.2395 = 2724.55; 0.45/11376 = 0.0000396 → 0.2395396 ✓].
- **The share fell below 24% for the first time:** 25.456% → 25.462% → 25.126% → 24.619% → 24.267% →
  24.331% (11-07) → **23.954% (11-14)**, i.e. **−0.377 pp** in 7 days (−0.0539 pp/day), reversing last
  week's +0.064 pp. The no-outcome stock rose 2657 → 2725 = **+2.56%** while cumulative cases rose
  10920 → 11376 = **+4.18%** and resolved outcomes rose 8263 → 8651 = **+4.70%**. **The register is clearing
  work faster than new work arrives**, the opposite of last week.

Under perfect outcome recording the no-outcome stock should equal the cases confirmed within the last
~(mean confirmation→outcome-recording lag) days. Cases confirmed in trailing windows to 11-14:

| trailing window (to 11-14) | cases confirmed | share of 11376 | excess over the observed 23.954% |
|---|---|---|---|
| 21 d (10-24 → 11-14) | 11376 − 9964 = 1412 | **12.412%** | **11.54 pp** |
| 28 d (10-17 → 11-14) | 11376 − 9455 = 1921 | **16.886%** | **7.07 pp** |
| 35 d (10-10 → 11-14) | 11376 − 8978 = 2398 | **21.079%** | **2.88 pp** |
| 39 d (10-06 → 11-14) | 11376 − 8728 = 2648 | **23.277%** | **0.68 pp** |
| 40 d (10-05 → 11-14) | 11376 − 8665 = 2711 | **23.831%** | **0.12 pp** |
| **~40.23 d** | **≈ 2725** | **≈ 23.954%** | **0 (vanishes)** |
| 41 d (10-04 → 11-14) | 11376 − 8603 = 2773 | **24.376%** | −0.42 pp (none) |

[11376 × 0.124121 = 1412.0 ✓; × 0.168864 = 1921.0 ✓; × 0.210795 = 2398.0 ✓; × 0.232771 = 2648.0 ✓;
× 0.238309 = 2711.0 ✓; × 0.243759 = 2773.0 ✓. The 37/38-day points are unavailable because 10-07 and 10-08
are blank. Interpolation: (23.954 − 23.831)/(24.376 − 23.831) = 0.123/0.545 = 0.2257 → 40 + 0.23 ≈
**40.23 d**.]

**The vanishing window moved 25 → 27 → 28 → ~30.5 → ~34 → ~36.5 → ~37.45 → ~37.34 → ~38.49 → ~40.23 days**,
i.e. it **lengthened by 1.74 d while the anchor moved +7 d** (+0.249 d/d). *Named caveat:* this is largely
mechanical. The window is the no-outcome stock divided by the recent confirmation rate along the cumulative
curve; with incidence flat-to-falling, the same stock spans more days. The direct ratio check is
2725/65.143 = **41.8 days** of confirmations held without outcome, against 2657/64.714 = **41.1** last week —
a +0.7 d move, not +1.74. I treat the window lengthening as a weak adverse signal that is mostly an artefact
of the flattening epidemic curve, and the share/booking numbers as the substantive ones.

**Supporting quality signals, favourable on every component this week:**
- Total outcome booking 11-07 → 11-14 (7 calendar days, **7 report dates**): deaths 245 (**35.000/day**) +
  recoveries 143 (**20.429/day**) = 388 = **55.429/day**, against 10-31 → 11-07 336 = 48.000/day →
  **+15.5%** (55.429/48.000 = 1.15477), against a **+0.7%** change in confirmations.
  *Normalisation caveat, named.* Last week's window contained only **six** report dates (11-02 absent); this
  week's contains **seven**. Per *report date*: outcomes 388/7 = **55.43** vs 336/6 = 56.00 → **−1.0%**;
  confirmations 456/7 = 65.14 vs 453/6 = 75.50 → −13.7%. So per report date, booking is flat while
  confirmations fell; per calendar day (the right view for epidemiological flow, and the one used in every
  prior run), booking rose 15.5% against flat confirmations. **Both normalisations agree that booking
  improved relative to confirmations.** This is why §4.1 item 5 is **+0.002** rather than a larger credit.
- Composition improved on both legs: recovery booking 16.571 → **20.429/day** (**+23.3%**), death booking
  31.429 → **35.000/day** (**+11.4%**).
- Pooled resolved-outcome CFR ticked down (0.644196 → 0.643625) after one rise.

I therefore **hold** the unaccounted bracket at **0–8.5%** and move the working centre to **~3.8%** (from
4.0%), reflecting the resumption of the improvement without over-crediting one week.

Converting to missed deaths (at 11-14, C = 11376, D = 5568), with the share of the truly-lost who died set at
25/33/45%:

| unaccounted share | count (of 11376) | died share | missed deaths | implied r_A |
|---|---|---|---|---|
| 2.0% | 228 | 25% | 57 | 5568/5625 = **0.990** [5625 − 57 = 5568 ✓] |
| 3.8% | 432 | 33% | 143 | 5568/5711 = **0.975** [5711 − 143 = 5568 ✓] |
| 8.5% | 967 | 45% | 435 | 5568/6003 = **0.928** [6003 − 435 = 5568 ✓] |

*Cross-check that the register does not force a loss (the formal pending-vs-lost guard).* At
`CFR_obs` = 0.508, expected eventual deaths among the 11376 confirmed by 11-14 = 11376 × 0.508 = **5779**
[11376 × 0.5 = 5688; × 0.008 = 91.008; sum = 5779.008 ✓] (recorded 5568 = 96.35%), and expected eventual
recoveries = 11376 − 5779 = **5597** (recorded 3083 = 55.08%); pending = (5779 − 5568) + (5597 − 3083) =
211 + 2514 = **2725** = exactly the observed no-outcome stock ✓. **The ~14-death *excess* that §3.1's
de-lagged flow estimator shows this week is catch-up drawn from last week's 224-death pending allowance, and
the two-week net (−22 deaths) sits comfortably inside this week's 211-death allowance** — which is precisely
the guard the task requires against reading *delay* as underreporting, and it passes exactly at the anchor
for the seventeenth consecutive run.

> **r_A ("within-register death recording") bracket 0.928–0.990, adopted centre 0.965** (prior 0.963,
> bracket 0.927–0.990). Standing placement rule: ~0.011 below the working point (0.975 − 0.011 = 0.964) and
> ~0.006 above the bracket midpoint ((0.928 + 0.990)/2 = 0.959; 0.959 + 0.006 = 0.965) → average
> **0.9645**. The prior's pre-registered test (d) — "if the no-outcome share falls below 24% **in a
> seven-report-date week** with outcome booking positive, r_A goes to ~0.966" — **fires**: the share is
> 23.954% < 24% ✓, the week has seven report dates ✓, and outcome booking is +15.5% per calendar day ✓.
> The standing rule (0.9645) and the pre-registration (0.966) bracket the answer; I adopt **0.965**, i.e.
> **+0.002**, and do *not* take the full +0.003 to 0.966 because (i) booking was only flat (−1.0%) on the
> per-report-date normalisation and (ii) the vanishing window lengthened 1.74 d.

### 3.5 Signal E — the suspected-death channel (deaths only), now dark for **126 days**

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
this week, both mildly adverse:
- The channel is 7 days darker still (**126 days**) — un-narrowable.
- The extrapolation stretch from the frozen July calibration **widened** to 35.000/24.0 = **1.458×** (1.310×
  last week). Track: 1.600, 1.797, 1.396, 1.172, 1.243, 1.333, 1.385, 1.660, 1.560, 1.310, **1.458** — back
  in mid-range, still below the 1.56–1.66 peak of three–four weeks ago.

> **r_B held at 0.807** (prior 0.807, held for a third week). Named judgement: a channel that published
> nothing new should not move the level in either direction; staleness and extrapolation stretch are
> arguments about **uncertainty**, not level. The bracket is **not widened** because the stretch is still
> below the regime that previously triggered a widening. r_B remains the **widest single input** to the
> deaths interval (0.690–0.941, span **0.251**) and the single largest reason the deaths low tail is long.

### 3.6 Signal F — capacity / isolation: the indicator destabilised sharply

`national_suspected_cases_in_isolation`, at and around the anchor (all mirror-sourced; 11-02 absent, so the
11-09 window is not computable):

| date | isolation stock | cases in prior 7 d | suspects isolated per weekly confirmed case | check |
|---|---|---|---|---|
| 11-07 (prior anchor) | 1010 | 453 | 2.2296 | 453 × 2.22958 = 1010.0 ✓ |
| 11-08 | 966 | 458 | 2.1092 | 458 × 2.10917 = 966.0 ✓ |
| 11-09 | **651** | — (T−7 = 11-02 absent) | not computable | — |
| 11-10 | 981 | 446 | 2.1996 | 446 × 2.19955 = 981.0 ✓ |
| 11-11 | **1676** | 456 | **3.6754** | 456 × 3.67544 = 1676.0 ✓ |
| 11-12 | 1538 | 451 | **3.4102** | 451 × 3.41020 = 1538.0 ✓ |
| 11-13 | 1055 | 438 | **2.4087** | 438 × 2.40868 = 1055.0 ✓ |
| **11-14 (anchor)** | **1681** | **456** | **3.6864** | 456 × 3.68640 = 1681.0 ✓ |

Three-point mean at the anchor (11-12, 11-13, 11-14) = (3.41020 + 2.40868 + 3.68640)/3 = 9.50528/3 =
**3.1684**, against last week's **2.2253** → **+42.4%** [2.2253 × 1.42382 = 3.1684 ✓]. **Far above the 2.2
trigger.** Absolute stock, three-point = (1538 + 1055 + 1681)/3 = 4274/3 = **1424.67**, against 1015.33 →
**+40.3%** [1015.33 × 1.40316 = 1424.67 ✓].

**Throughput signal (confirmations per unit of isolation stock), 7-day cases ÷ same-day stock:** 11-12,
451/1538 = **0.293238**; 11-13, 438/1055 = **0.415166**; 11-14, 456/1681 = **0.271267** [1538 × 0.293238 =
451.0 ✓; 1055 × 0.415166 = 438.0 ✓; 1681 × 0.271267 = 456.0 ✓]. Three-point mean
(0.293238 + 0.415166 + 0.271267)/3 = 0.979671/3 = **0.326557**, against 0.449448 last week → **−27.3%**
[0.449448 × 0.72657 = 0.326557 ✓].

**Volatility, quantified.** Weekly mean stock 11-08…11-14 = (966+651+981+1676+1538+1055+1681)/7 = 8548/7 =
**1221.14**, against 11-01…11-07 (six dates) = (961+1056+1026+1020+1016+1010)/6 = 6089/6 = **1014.83** →
**+20.3%**. Within-week **max/min = 1681/651 = 2.58×**, against 1056/961 = **1.10×** last week. Day-on-day
moves of −32.6% (11-08→11-09) and +70.8% (11-10→11-11) have no precedent in this column, which previously
moved by ~±10%/day.

**Reading — two interpretations, both adverse for confidence, pointing in opposite directions for the
median.**
1. *Real surge in the held-suspect pool.* ~1400–1700 suspects held against ~450 weekly confirmations is a
   much larger unconfirmed reservoir per confirmed case than at any prior anchor. With confirmations flat
   (−1.8%) and conversion per unit stock down 27.3%, this reads as a testing/triage bottleneck: more
   compatible illness is being detained without being confirmed → **lower r_c**.
2. *Wider net / reporting artefact.* An actively escalating response that casts a wider net would also raise
   the stock; if those extra suspects are mostly non-cases, ascertainment is unchanged; if they are tested,
   ascertainment **improves**. And a column that swings 651 → 981 → 1676 in three days is at least partly a
   **reporting instability** (changed inclusion criteria, double-counting across sites, or a one-off
   catch-up), which is a provenance problem rather than an epidemiological one.

**How I treat it.** The repository cannot distinguish these. Interpretation 1 is modestly better supported,
because the one *outcome* measure available — conversion of stock into confirmations — fell 27.3%, which the
"wider net that is being tested" story cannot produce. I therefore take a **small** median step on the case
side (the 0.002 ratio notch, §4.2, ≈ −0.0016 on r_c), **deepen the general capacity debit on the deaths side
from −0.004 to −0.005** (§4.1 item 6), and otherwise carry this as **interval shape** rather than level. Both
clauses of the 2026-10-13 escalation threshold ("stock above ~1000 with the per-case ratio above ~2.2") hold
by a wide margin, so the prior's test (c) — retire the notch if the ratio crosses *below* 2.2 a second time —
does **not** fire; the notch stays.

**The investigation-queue channel is dark for 102 days** (13393 at 08-04). Computing it against the anchor
gives 13393/11376 = 1.177, an **artefact** of a frozen numerator over a growing denominator, not evidence.
Last measured queue growth: 12010 (07-25) → 14673 (08-05) = +2663/11 d = **+242.1/day**; extrapolated 102
days from 08-04 gives 13393 + 102 × 242.1 = 13393 + 24694 = **38087** (used only for the feasibility check in
§4.4, flagged as extrapolation, not observation).

### 3.7 Signal G — reporting-system state, net

Positives — **the strongest provenance week of the outbreak**: the mirror advanced **11-06 → 11-14** (8 days)
and now **supplies the anchor itself**; it **confirmed the previously parser-only anchor 11-07
(10920/5323) exactly** (11-07 left the fallback slot, no conflict recorded), the **fifth** consecutive
vindication of the direct parser; **no new parser–mirror conflict appeared** (`github_parser_conflicts` held
at 11 entries); the series extended **seven** dated rows, the first full seven-report-date week in the recent
run; no published value was withdrawn or revised; and the register's outcome booking recovered on both legs.

Negatives: **11-02 was not backfilled** and remains a wholly absent date; **10-07 and 10-08 remain blank** on
cases and deaths with the mirror five weeks past them; **10-15, 10-20, 10-22 and 10-23 remain permanently
parser-only** (four, unchanged); **no republication/correction event for a sixth week**; `suspected deaths`
**126 days** dark; `suspected cases` / investigation queue **102 days** dark; the harmonisation clock is at
**115 days**; and **the isolation indicator destabilised sharply** (§3.6).

Net: **pipeline provenance and the register are the best they have been; one live indicator broke its
regime.** The provenance and register gains move the deaths median up by a small amount and justify the
pre-registered narrowing of the deaths width; the isolation instability is debited on both metrics and keeps
the cases width from narrowing.

### 3.8 Signal H — what this repository cannot measure (widen only, never shift)

`Grep` across `data/` for `burial|community.?death|abscond|refus|turnaround|distrust|vaccin|insecur|
probable|case.?fatality|contact.?trac` (case-insensitive) returns **0 matches in 0 files**, re-run this week.
The task lists community-death share and unsafe burials, contact-follow-up gaps, suspected cases never
tested, and care-seeking/access barriers (distrust, mild presentation, abscondments, insecurity/access gaps)
among the signals to triangulate. For DRC **this repository contains no measurement of any of them**:

| task signal | in-repo measurement for DRC? | handled how |
|---|---|---|
| observed vs expected CFR | **yes** — §3.1, §3.2, §4.2 | drives both medians |
| deaths among recent cases not yet occurred/reported (delay guard) | **yes** — §3.4 cross-check, which this week *confirms* by absorbing the 14-death catch-up | prevents delay being read as underreporting |
| community-death share / unsafe burials | **no** | widen; deaths low tail |
| contact-follow-up gaps | **no for DRC** (Uganda's 821/831 = 98.8% is a *Uganda* figure and is not transferred) | widen |
| suspected cases never tested | **partial only** — queue 102 days stale; isolation stock live but is a queue, not an outcome, and has just destabilised | feasibility (§4.4) and §3.6 direction; caps the case low tail |
| care-seeking / access barriers, abscondments, insecurity | **no** | widen; both low tails |
| count harmonisation | **yes** — §3.3, but direction/ordering only | sets r_d > r_c ordering |
| lab turnaround | **no** — still the single most-missed field; §3.6's throughput fall is the closest proxy and is indirect | widen |

Because the unmeasured channels all point the same way (more loss), the deaths distribution keeps a **longer
low tail than high tail**, and the cases distribution takes an explicitly longer low tail this week (§4.2).

---

## 4. Combining into ONE distribution per metric

### 4.1 Deaths

| # | channel / signal | in-repo basis | implied factor or push |
|---|---|---|---|
| **A** | deaths of confirmed cases never recorded | no-outcome-share test at the anchor, bracket 0–8.5% of cases, working centre 3.8%, × 25–45% dying (§3.4) | r_A ≈ 0.928–0.990, centre **0.965** |
| **B** | deaths of people never confirmed as cases | suspected-death pool, stock and flow readings (§3.5); July-calibration stretch now **1.458×** | r_B ≈ 0.690–0.941, centre **0.807** |
| 1 | anchor **3 days** old; series extended **7** dated rows (first full seven-report-date week); **the anchor row is mirror-sourced, not parser-only** (§1.1, §2) | timeliness and provenance best of the outbreak | **+0.004** (was +0.003) |
| 2 | **mirror advanced to 11-14 and confirmed the previously parser-only anchor 10920/5323 at 11-07 exactly**; fifth consecutive vindication (§1.1) | the prior's pre-registered test (a), which specified **~+0.002** for exactly this outcome | **+0.002** (honouring the pre-registration) |
| 3 | the mirror absorbed an eight-day backlog including the fallback date, but **filled no blank cell** this week (10-07/10-08 untouched) (§1.1) | delay-not-loss evidence **renewed but not strengthened** — last week it was strengthened by a blank cell being recovered | **+0.001** (was +0.002) |
| 4 | **10-07/10-08 still blank** (38/37 days, mirror five weeks past them); **10-15, 10-20, 10-22, 10-23 still parser-only** (four, unchanged); **11-02 still absent and NOT backfilled**, but no second date went missing (§1.1) | the prior's test (e) fires on neither branch: the permanent-gap pattern neither cleared nor hardened | **−0.005** (held) |
| 5 | no-outcome share fell **below 24%** (24.331% → 23.954%, −0.377 pp) in a **seven-report-date** week; outcome booking **+15.5%** per calendar day (flat, −1.0%, per report date) against confirmations +0.7%; both legs improved (recoveries +23.3%, deaths +11.4%); offset by the vanishing window lengthening 1.74 d, which is largely mechanical (§3.4) | the headline register diagnostic resumed improving and crossed its pre-registered threshold | **+0.002** (was −0.001) |
| 6 | isolation 3-point stock **1424.67** (+40.3%), per-case ratio **3.1684** (+42.4%, far above the 2.2 trigger), throughput **0.3266** (−27.3%), within-week max/min **2.58×** (§3.6) | both clauses of the 10-13 escalation threshold hold by a wide margin; a live indicator broke its regime | **−0.005** (was −0.004): deepened by one step, damped (see note) |
| 7 | L-scan rose a near-uniform +0.0007/+0.0005/+0.00005; L=6→L=8 spread **0.005892** vs mechanical **0.006423**, residual **−0.000531** against last week's +0.000474 — third consecutive sign flip at the same magnitude (§3.2) | residual oscillating around zero; no lag-length signal | **0.000** (held) |
| 8 | suspected-death indicator dark **126 days** (was 119); stretch 1.310× → **1.458×** (§3.5) | weaker death channel, un-narrowable; both moves adverse but small, and the level is not moved by a channel that published nothing | **−0.003** (held) |
| 9 | harmonisation sweeps: **115 days** since 07-22 (was 108); linear model implies an impossible 136% held death stock; no dump in the window (max 1.314×) (§3.3) | direction and metric ordering only | **−0.004** (held) |
| 10 | **no new correction event for a sixth week** (`outdated_INSP_reports.csv` unchanged, newest **40 days** old) (§1.1) | too stale to earn credit; the prior's test (f) did not fire | **0.000** (held) |
| 11 | **the de-lagged flow CFR recovered 0.4607 → 0.5462**; bracket 0.054 → **0.016**; deaths booked (245) exceeded the lagged-cohort expectation (~231) by ~14, i.e. catch-up of last week's ~36-death shortfall; the §3.4 guard absorbs the two-week net −22 inside a 211-death pending allowance (§3.1, §3.4) | last week's shortfall is **confirmed as delay, not loss** — exactly the branch the prior's test (b) pre-specified | **0.000** to the median (to avoid double-counting with item 5); taken as **width**: `CFR_obs` range ±7.0% → **±6.6%**, deaths 90% width 0.274 → **0.270** |
| 12 | **no new parser–mirror conflict** (`github_parser_conflicts` unchanged at 11 entries) **and the parse channel no longer supplies the anchor** (§1.1) | the prior's test (g) did not fire; the residual risk that previously justified −0.001 has lapsed for this anchor | **0.000** (was −0.001) |
| — | community-death share, unsafe burials, insecurity, lab turnaround, DRC contact follow-up, care-seeking barriers, suspected-never-tested (§3.8) | **not in repo** | widen only |

**The oscillation-damping rule (carried over).** I credit at **half weight** any directional item whose sign
flipped relative to the previous run *and* which rests on a single weekly diagnostic that has demonstrably
oscillated. **Item 5 qualifies** (the no-outcome/booking family has gone +, +, +, −, +): an undamped reading
of this week's register data — the share crossing below 24% in a full seven-report-date week with booking up
15.5% — would be about +0.004; damped and corrected for the flat per-report-date normalisation, it is set at
**+0.002**. **Item 6 also qualifies in magnitude but not in sign** (it has been −0.004, −0.002, −0.004, and
the underlying ratio has gone 2.201 → 1.956 → 2.225 → 3.168): the escalation is real and large, but the
indicator's unprecedented within-week volatility (2.58×) means part of the move is reporting instability
rather than surveillance deterioration, so it is deepened by one step to **−0.005** rather than the −0.008
an undamped proportional reading would give. Items 1, 2, 4, 10, 12 rest on directly observed provenance
facts or pre-registered tests that were scored explicitly.

**Arithmetic.** Naive independent product of the two measurable channels:
0.965 × 0.807 = **0.778755** [0.9 × 0.807 = 0.726300; 0.065 × 0.807 = 0.052455; sum = 0.778755 ✓].
That double-counts, because part of the suspected-death pool consists of already-confirmed cases' deaths
(channel A material). The standing overlap credit is **+0.041 at a channel-A loss centre of 4.0%**, scaled
proportionally to this week's loss centre 1 − 0.965 = **3.5%**: 0.041 × (3.5/4.0) = 0.041 × 0.875 =
**0.035875 → +0.036**.
0.778755 + 0.036 = **0.814755**.
Net the directional items:
+0.004 + 0.002 + 0.001 − 0.005 + 0.002 − 0.005 + 0.000 − 0.003 − 0.004 + 0.000 + 0.000 + 0.000 = **−0.008**
[running: 0.004; +0.002 = 0.006; +0.001 = 0.007; −0.005 = 0.002; +0.002 = 0.004; −0.005 = −0.001;
+0.000 = −0.001; −0.003 = −0.004; −0.004 = −0.008; then three zeros → **−0.008** ✓].
0.814755 − 0.008 = **0.806755** → **0.807** at 3 dp.

**Rounding judgement (named).** The computed value 0.806755 rounds naturally to **0.807**. No conservatism
toward the prior is applied. Adopted **r_d = 0.807**.

*Reconciliation with last week:* product **+0.001614** (0.778755 vs 0.777141, from r_A +0.002 with r_B held),
overlap **−0.002** (0.036 vs 0.038, because less channel-A material remains to de-double-count), directional
**+0.003** (−0.008 vs −0.011) → net **+0.002614**, i.e. 0.804141 → 0.806755 ✓.

> **DRC deaths: reporting rate r_d median 0.807; 90% [0.649, 0.919].** Factor median **1.24**, 90%
> [1.09, 1.54]. (Prior 0.804 / 1.24, 90% [0.643, 0.917].) The median rises **+0.003**: the anchor is now
> mirror-sourced, the parser was vindicated a fifth time, no new parse conflict appeared, the register
> crossed below 24% in a full seven-report-date week with booking up on both legs, and last week's death
> shortfall was confirmed as delay — against which the isolation indicator broke its regime (debited −0.005)
> and three clocks lengthened. **The interval narrows by 0.004:** 90% width 0.274 → **0.270**, low tail
> 0.161 → **0.158**, high tail 0.113 → **0.112** (tails held at the standing 0.587/0.413 split:
> 0.270 × 0.587 = 0.15849 → 0.158; 0.270 × 0.413 = 0.11151 → 0.112; 0.158 + 0.112 = 0.270 ✓). The prior
> pre-registered a narrowing to ~0.268 on test (a); I take **almost all** of it but stop at 0.270, because
> a live indicator destabilised in the same week. The low tail stays longer than the high tail for the
> unmeasurable channels of §3.8. The high tail is checked against the joint-accounting floor in §4.4, where
> it remains **non-binding** (binding point ≈ 0.934 against hi90 = 0.919, 0.015 inside).

### 4.2 Cases, via the CFR-gap identity

Every confirmed death is also a confirmed case, so with D_rep = r_d·D_true and C_rep = r_c·C_true,

> CFR_obs = D_rep/C_rep = p_true · (r_d / r_c)  ⇒  **r_c = r_d · p_true / CFR_obs**

with `CFR_obs` = **0.508** (§3.2) and `p_true` = the true CFR among *all* true DRC infections. Two in-repo
anchors bracket `p_true`:
- **Lower anchor (in-repo, small-n, labelled uncertain):** the fully-resolved Uganda cohort, 2/20 = **0.100**
  (`data/processed/uganda/numerical_data_uganda_numerical_values.csv`; 20 confirmed, 2 deaths, 18
  recoveries, all outcomes resolved, 3525 persons tested, as-of 2026-07-28). Same virus, same outbreak,
  near-complete ascertainment — but n = 20 and 15/20 imported/screen-detected. Used **only as a floor**.
- **Upper anchor (in-repo):** DRC's own confirmed-case CFR **0.508**, which is what `p_true` would equal if
  cases and deaths were ascertained equally well (r_c = r_d).

The operative judgement is the **ratio** p_true/CFR_obs = r_c/r_d — how much better cases are ascertained
relative to deaths. Prior runs: 0.727, 0.727, 0.726, 0.728, 0.725, 0.725, 0.726.

| direction | evidence this week | strength |
|---|---|---|
| **down** (cases worse relative to deaths) | the isolation indicator broke upward: per-case ratio **3.1684** (+42.4%), stock **+40.3%**, throughput **−27.3%** — the largest reading of the outbreak, and conversion of held suspects into confirmations is the one *outcome* measure available (§3.6) | **moderate**: the one mechanism in the repo that hits *cases* specifically has escalated well past its trigger; tempered because the same column swung 2.58× within the week, so part is reporting instability |
| **up** (cases better) | the lag-invariant cohort L-scan rose a trivial **+0.00045** at L=7, leaving `CFR_obs` unchanged at 0.508; and the wider-net reading of the isolation surge (more suspects detained **and** tested) would mean better case-finding | **weak**: the L-scan move is below the rounding grain, and the wider-net reading is contradicted by the 27.3% throughput fall |
| **neutral / discounted** | de-lagged flow 0.5462, contemporaneous 3-point 0.5300, 7-day incremental 0.5373, 14-day 0.5116, crude 0.4895 | **weak**: the flow family has re-converged but still spans 0.016 and is computed on one week's 245 deaths; it is used for the *range*, not the level |
| **up** | anchor now mirror-sourced; fifth parser vindication; no new conflict; register improved | **weak**: register/pipeline facts, not case-ascertainment findings; already credited to r_d |

> **Judgement: ratio 0.726 → 0.724 — the half-pass-through rule is a no-op this week, and the Signal F
> escalation takes a full 0.002 notch.**
> *Step 1, the standing half-pass-through rule.* `CFR_obs` is **unchanged** at 0.508. Holding `p_true` fixed
> at 0.368808 forces the ratio to 0.368808/0.508 = **0.726**; holding the ratio fixed at 0.726 forces
> `p_true` to 0.508 × 0.726 = **0.368808**. The two branches coincide, so the rule returns **0.726**
> unchanged — the first time it has been a no-op, and a direct consequence of the level estimator holding.
> *Step 2, the Signal F escalation notch.* The notch machinery has now toggled twice on this one diagnostic
> (cut 0.002 on 10-27 when the ratio first crossed 2.2; half restored on 11-03; restoration withdrawn on
> 11-10). The prior's test (c) specified retiring it as noise **only if the ratio crossed back below 2.2 a
> second time**. It did the opposite, by a wide margin (2.2253 → **3.1684**, +42.4%, with throughput −27.3%
> and stock +40.3%). A reading this far past the trigger is not the oscillation the retirement clause was
> written for, so the notch is not retired; it is **deepened by a further 0.002**: 0.726 − 0.002 =
> **0.724**. I take 0.002 and not more because the column's within-week volatility (651 → 1681, 2.58×) means
> an unknown part of the move is reporting instability rather than a real reservoir; the rest of the signal
> is carried as interval shape below.

p_true = CFR_obs × ratio = 0.508 × 0.724 = **0.367792**
[0.5 × 0.724 = 0.362000; 0.008 × 0.724 = 0.005792; sum = 0.367792 ✓]. (Prior 0.368808 → **−0.001016**, a
0.28% move.)

r_c = r_d × ratio = 0.807 × 0.724 = **0.584268**
[0.8 × 0.724 = 0.579200; 0.007 × 0.724 = 0.005068; sum = 0.584268 ✓].
Equivalently via the identity: r_c = 0.807 × 0.367792 / 0.508 = 0.296808/0.508 = **0.584268**
[0.8 × 0.367792 = 0.294234; 0.007 × 0.367792 = 0.002575; sum = 0.296809; 0.508 × 0.584268 = 0.296808 ✓].
Exact agreement. Adopted **r_c = 0.584** — **unchanged from last week**, because the r_d rise (+0.003,
worth +0.003 × 0.724 = +0.002172 on r_c) is almost exactly cancelled by the ratio notch (−0.002, worth
−0.002 × 0.807 = −0.001614): 0.804 × 0.726 = 0.583704 → 0.807 × 0.724 = 0.584268, a move of **+0.000564**
that does not cross a 3-dp boundary.

Sensitivity to `p_true`, holding r_d = 0.807 and CFR_obs = 0.508:

| p_true | r_c = 0.807·p_true/0.508 | factor |
|---|---|---|
| 0.30 | 0.242100/0.508 = **0.477** | 2.10 |
| 0.35 | 0.282450/0.508 = **0.556** | 1.80 |
| **0.367792** | **0.584** | **1.71** |
| 0.45 | 0.363150/0.508 = **0.715** | 1.40 |
| 0.508 | **0.807** | 1.24 |

[0.508 × 0.476575 = 0.242100 ✓; 0.508 × 0.555984 = 0.282450 ✓; 0.508 × 0.714862 = 0.363150 ✓]

Sensitivity to `CFR_obs`, holding r_d = 0.807 and p_true = 0.367792 (numerator 0.296808):
CFR_obs = 0.474 → r_c = 0.296808/0.474 = **0.626** (factor 1.60); CFR_obs = 0.542 → r_c = **0.548**
(factor 1.83). [0.474 × 0.626186 = 0.296812 ✓; 0.542 × 0.547616 = 0.296808 ✓] Span **0.078**, against
0.083 last week — the narrowed `CFR_obs` range is the reason this component shrank.

Adopted median **r_c = 0.584** — a care/access multiplier of 0.367792/0.100 = **3.68×** over the Uganda
benchmark CFR (3.69× last week), and 0.367792/0.508 = **0.724** of DRC's own confirmed-case CFR. Both sit
strictly inside the bracket set by the two in-repo anchors.

> **DRC cases: reporting rate r_c median 0.584; 90% [0.386, 0.772].** Factor median **1.71**, 90%
> [1.30, 2.59]. (Prior 0.584 / 1.71, 90% [0.391, 0.777].) The median is **held**. **90% width held at
> 0.386, but the tails are made asymmetric for the first time: 0.198 low / 0.188 high** (was 0.193/0.193).
> Reasoning, named: two influences narrow this interval (the `CFR_obs` range ±7.0% → ±6.6%, which shrinks
> the CFR-sensitivity span 0.083 → 0.078; and the provenance/register gains), and one widens it (the
> isolation indicator breaking its regime, which is genuine new uncertainty about the case side). They
> offset on **width**, leaving a residual that is **one-sided**: a larger and more volatile pool of held
> suspects makes low-r_c scenarios mechanically more feasible in §4.4's queue check and makes the
> "almost everything is already confirmed" end harder to sustain. I therefore move 0.005 of tail from the
> high side to the low side rather than changing the total width. The dominant uncertainty — `p_true`
> between two bracketing in-repo anchors — remains roughly symmetric in r_c space, which is why the
> asymmetry is small.

### 4.3 Why cases and deaths differ, justified from the evidence

The missing cases are overwhelmingly **mild-to-moderate infections that never seek care, never generate an
alert, and survive** — invisible by construction, and entirely outside any channel this repository measures.
A death produces a body and a burial, and in this response is actively hunted: the **direct in-repo proof**
is the 07-22 sweep, which recovered material **1.66× deeper in deaths than in cases** proportionally (18.97%
vs 11.40% of pre-event cumulative) with an internal batch CFR of **0.678** against a running 0.4945
(**1.37×** more death-heavy): a retrospective sweep of fatal/community material. The system retrospectively
recovers missed deaths and publication gaps — last week it recovered a blank **death** cell (10-30 = 5058),
this week it absorbed an eight-day backlog and vindicated a parser-only anchor — and it does **not**
retrospectively recover missed mild cases. Hence r_d > r_c by a wide margin throughout.

**This week the live case-side mechanism escalated sharply.** The isolation/throughput signature (§3.6) is
far past its trigger: ~1400–1700 suspects held against ~450 weekly confirmations (3-point ratio 3.1684) with
conversion down 27.3%. That reservoir of potentially unconfirmed infection has **no death-side counterpart**:
there is no queue of bodies awaiting classification in this repository, and the one death-side queue there
ever was (suspected deaths) has been dark for 126 days and is handled separately as r_B.

This week: **r_d − r_c = 0.807 − 0.584 = 0.223** (prior 0.220), and r_d/r_c = 0.807/0.584 = **1.381849** ≈
CFR_obs/p_true = 0.508/0.367792 = **1.381222** [0.367792 × 1.381222 = 0.508000 ✓; the 0.05% discrepancy is
the 3-dp rounding of r_c, which is exactly 0.584268 ✓]. The gap is stable in both absolute and ratio terms
for a fourth week, which is what one expects of a structural differential.

Second, independent reason the two differ in *interval shape*: the deaths distribution has two separately
estimable channels (r_A, r_B) whose pessimistic combination is bounded below by in-repo arithmetic and whose
optimistic combination is bounded above by the p_m floor (§4.4), so it is left-skewed (tails 0.158/0.112);
the cases distribution rests on a single unmeasurable parameter (`p_true`) that is nearly symmetric between
its two in-repo anchors, so it is near-symmetric (tails 0.198/0.188) and much wider.

### 4.4 Joint-accounting check — does the pair hang together mechanistically?

Write true deaths = confirmed deaths + (unrecorded deaths of confirmed cases, U) + (deaths among
never-confirmed cases, p_m × M_c), where M_c = C_rep(1/r_c − 1). At the anchor C_rep = 11376, D_rep = 5568.

- **At the medians:** C_true = 11376/0.584 = **19480** [0.584 × 19480 = 11376.3 ✓, since 0.584 × 19000 =
  11096 and 0.584 × 480 = 280.3]; M_c = 19480 − 11376 = **8104**. D_true = 5568/0.807 = **6900**
  [0.807 × 6900 = 5568.3 ✓], missed deaths = 1332. With r_A = 0.965, U = 5568(1/0.965 − 1) =
  5568 × 0.0362694 = **202** [5568/0.965 = 5770.0, since 0.965 × 5770 = 5568.05; 5770 − 5568 = 202 ✓],
  leaving 1332 − 202 = 1130 deaths among 8104 missed cases → **p_m = 1130/8104 = 0.1394**
  [8104 × 0.1394 = 1129.7 ✓]. A ~13.9% fatality among a never-detected stratum (mostly mild survivors plus a
  minority of unswabbed community deaths) is coherent and sits above the Uganda treated-cohort 0.100. Prior
  runs: 0.137, 0.130, 0.128, 0.128, 0.1235, 0.1345, 0.1274, 0.1362, 0.1386, 0.1405 — **0.1394 is in family
  and the three-week upward creep has paused and reversed slightly.** The prior's test (g) ("if p_m exceeds
  ~0.145, lower the ratio by 0.002") did not need to fire; the ratio was lowered by 0.002 for Signal F
  reasons, which is part of why p_m came down.
- **At the pessimistic tail** (r_c 0.386, r_d 0.649, r_A 0.928): C_true = 11376/0.386 = **29471**
  [0.386 × 29471 = 11375.8 ✓], M_c = **18095**; D_true = 5568/0.649 = **8579** [0.649 × 8579 = 5567.8 ✓],
  missed deaths 3011; U = 5568 × (0.072/0.928) = 5568 × 0.0775862 = **432** [5568/0.928 = 6000.0 exactly;
  6000 − 5568 = 432 ✓], leaving 2579/18095 → p_m = **0.1425** [18095 × 0.1425 = 2578.5 ✓]. Coherent and
  appropriately above the median p_m.
- **At the optimistic tail** (r_c 0.772, r_d 0.919, r_A 0.990): C_true = 11376/0.772 = **14736**
  [0.772 × 14736 = 11376.2 ✓], M_c = **3360**; D_true = 5568/0.919 = **6059** [0.919 × 6059 = 5568.2 ✓],
  missed deaths 491; U = 5568 × (0.010/0.990) = 5568 × 0.010101 = **56**, leaving 435/3360 → p_m =
  **0.1295** [3360 × 0.1295 = 435.1 ✓]. Comfortably above the in-repo floor 0.100.
  *Where would the floor bind?* Set p_m = 0.100 → deaths among missed cases = 0.100 × 3360 = **336**;
  plus U = 56 → missed deaths 392 → D_true = 5568 + 392 = 5960 → r_d = 5568/5960 = **0.9342**
  [5960 × 0.9342 = 5567.8 ✓]. The binding point is r_d hi90 ≈ **0.934**, and this week's **0.919 sits 0.015
  inside it** (same margin as last week). The floor is **not** binding this run.
- **Consistency of `p_true` with the corrected totals:** D_true/C_true = 6900/19480 = **0.354209**
  [19480 × 0.3542 = 6899.8; +0.2/19480 = 0.00001 ✓]; multiplied by the censoring ratio CFR_obs/crude =
  0.508/0.489452 = **1.037894** [0.489452 × 1.037894 = 0.489452 + 0.018550 = 0.508002 ✓] gives
  0.354209 × 1.037894 = 0.354209 + 0.013424 = **0.367633** ≈ the adopted p_true **0.367792** (to 0.00016) ✓.
  The corrected totals and the CFR-gap identity are mutually consistent.
- **Feasibility against the pending pool (the main brake on the low tail):** 8104 missed cases against the
  last *published* queue of 13393 (08-04) = **60.5%** [13393 × 0.605 = 8103 ✓]; against the extrapolated
  queue at the anchor (38087, §3.6) = **21.3%** [38087 × 0.213 = 8112; exactly 8104/38087 = 0.21278 ✓], in
  family with last week's 21.4%. At the 5th percentile (r_c 0.386): 18095/38087 = **47.5%**
  [38087 × 0.475 = 18091 ✓]; at the 95th (r_c 0.772): 3360/38087 = **8.8%**. Roughly a fifth of a pool under
  active investigation being genuine unconfirmed Ebola is plausible; **just under half is a real stretch —
  which is why lo90 sits at 0.386 and not lower.** The largest group of missed cases (mild infections that
  never generate an alert) never enters the pool at all, which is what makes the median feasible.
  *Qualitative corroboration for moving lo90 down 0.391 → 0.386:* the live isolation stock rose from a
  3-point 1015 to a 3-point 1425 (+40.3%) while weekly confirmations were flat — consistent with a
  materially larger unconfirmed pool than last week, so the same 47.5% feasibility share now supports a
  lower r_c than it did a week ago.

### 4.5 Quantile construction — how the 19 CSV columns were produced

One distribution per metric for the **reporting rate**; the other two quantities are exact monotone
transforms (`underreporting_rate` = 1 − r with the bounds swapped; `underreporting_factor` = 1/r with the
bounds swapped).

Each reporting-rate distribution is a two-piece normal on the median, with each side's scale fixed by its
90% bound: σ = (tail width)/1.6449. Standard-normal z-values used: 1.6449 (5/95), 1.2816 (10/90), 1.0364
(15/85), 0.8416 (20/80), 0.6745 (25/75), 0.5244 (30/70), 0.3853 (35/65), 0.2533 (40/60), 0.1257 (45/55).

**Deaths:** m = 0.807; lower tail 0.158 → σ_L = 0.158/1.6449 = **0.096054**
[1.6449 × 0.096054 = 0.096054 + 0.6449 × 0.096054 (= 0.0619452) = 0.1579992 ≈ 0.158 ✓]; upper tail 0.112 →
σ_U = 0.112/1.6449 = **0.068089** [1.6449 × 0.068089 = 0.068089 + 0.6449 × 0.068089 (= 0.0439106) =
0.1119996 ≈ 0.112 ✓].

Lower offsets (subtracted from 0.807), each worked by hand:
- 1.2816 σ_L = 0.096054 + 0.096054×0.28 (=0.0268951) + 0.096054×0.0016 (=0.0001537) = **0.1231028**
  → 0.807 − 0.123103 = 0.683897 → **0.684**
- 1.0364 σ_L = 0.096054 + 0.096054×0.0364 (=0.0034964) = **0.0995504** → 0.707450 → **0.707**
- 0.8416 σ_L = 0.0768432 + 0.0038422 + 0.0001537 = **0.0808391** → 0.726161 → **0.726**
- 0.6745 σ_L = 0.0576324 + 0.0067238 + 0.0003842 + 0.0000480 = **0.0647884** → 0.742212 → **0.742**
- 0.5244 σ_L = 0.0480270 + 0.0019211 + 0.0003842 + 0.0000384 = **0.0503707** → 0.756629 → **0.757**
- 0.3853 σ_L = 0.0288162 + 0.0076843 + 0.0004803 + 0.0000288 = **0.0370096** → 0.769990 → **0.770**
- 0.2533 σ_L = 0.0240135 + 0.0002882 + 0.0000288 = **0.0243305** → 0.782669 → **0.783**
- 0.1257 σ_L = 0.0096054 + 0.0019211 + 0.0004803 + 0.0000672 = **0.0120740** → 0.794926 → **0.795**
- 1.6449 σ_L = 0.158 → **0.649**

Upper offsets (added to 0.807):
- 0.1257 σ_U = 0.0068089 + 0.0013618 + 0.0003404 + 0.0000477 = **0.0085588** → 0.815559 → **0.816**
- 0.2533 σ_U = 0.0170223 + 0.0002043 + 0.0000204 = **0.0172470** → 0.824247 → **0.824**
- 0.3853 σ_U = 0.0204267 + 0.0054471 + 0.0003404 + 0.0000204 = **0.0262346** → 0.833235 → **0.833**
- 0.5244 σ_U = 0.0340445 + 0.0013618 + 0.0002724 + 0.0000272 = **0.0357059** → 0.842706 → **0.843**
- 0.6745 σ_U = 0.0408534 + 0.0047662 + 0.0002724 + 0.0000340 = **0.0459260** → 0.852926 → **0.853**
- 0.8416 σ_U = 0.0544712 + 0.0027236 + 0.0001089 = **0.0573037** → 0.864304 → **0.864**
- 1.0364 σ_U = 0.068089 + 0.0024784 = **0.0705674** → 0.877567 → **0.878**
- 1.2816 σ_U = 0.068089 + 0.0190649 + 0.0001089 = **0.0872628** → 0.894263 → **0.894**
- 1.6449 σ_U = 0.112 → **0.919**

**Cases:** m = 0.584; lower tail 0.198 → σ_L = 0.198/1.6449 = **0.120372**
[1.6449 × 0.120372 = 0.120372 + 0.6449 × 0.120372 (= 0.0776279) = 0.1979999 ≈ 0.198 ✓]; upper tail 0.188 →
σ_U = 0.188/1.6449 = **0.114293** [1.6449 × 0.114293 = 0.114293 + 0.6449 × 0.114293 (= 0.0737076) =
0.1880006 ≈ 0.188 ✓].

Lower offsets (subtracted from 0.584):
- 1.2816 σ_L = 0.120372 + 0.0337042 + 0.0001926 = **0.1542688** → 0.429731 → **0.430**
- 1.0364 σ_L = 0.120372 + 0.0043815 = **0.1247535** → 0.459247 → **0.459**
- 0.8416 σ_L = 0.0962976 + 0.0048149 + 0.0001926 = **0.1013051** → 0.482695 → **0.483**
- 0.6745 σ_L = 0.0722232 + 0.0084260 + 0.0004815 + 0.0000602 = **0.0811909** → 0.502809 → **0.503**
- 0.5244 σ_L = 0.0601860 + 0.0024074 + 0.0004815 + 0.0000481 = **0.0631230** → 0.520877 → **0.521**
- 0.3853 σ_L = 0.0361116 + 0.0096298 + 0.0006019 + 0.0000361 = **0.0463794** → 0.537621 → **0.538**
- 0.2533 σ_L = 0.0300930 + 0.0003611 + 0.0000361 = **0.0304902** → 0.553510 → **0.554**
- 0.1257 σ_L = 0.0120372 + 0.0024074 + 0.0006019 + 0.0000843 = **0.0151308** → 0.568869 → **0.569**
- 1.6449 σ_L = 0.198 → **0.386**

Upper offsets (added to 0.584):
- 0.1257 σ_U = 0.0114293 + 0.0022859 + 0.0005715 + 0.0000800 = **0.0143667** → 0.598367 → **0.598**
- 0.2533 σ_U = 0.0285733 + 0.0003429 + 0.0000343 = **0.0289505** → 0.612951 → **0.613**
- 0.3853 σ_U = 0.0342879 + 0.0091434 + 0.0005715 + 0.0000343 = **0.0440371** → 0.628037 → **0.628**
- 0.5244 σ_U = 0.0571465 + 0.0022859 + 0.0004572 + 0.0000457 = **0.0599353** → 0.643935 → **0.644**
- 0.6745 σ_U = 0.0685758 + 0.0080005 + 0.0004572 + 0.0000571 = **0.0770906** → 0.661091 → **0.661**
- 0.8416 σ_U = 0.0914344 + 0.0045717 + 0.0001829 = **0.0961890** → 0.680189 → **0.680**
- 1.0364 σ_U = 0.114293 + 0.0041603 = **0.1184533** → 0.702453 → **0.702**
- 1.2816 σ_U = 0.114293 + 0.0320020 + 0.0001829 = **0.1464779** → 0.730478 → **0.730**
- 1.6449 σ_U = 0.188 → **0.772**

Factor values, each computed by hand as 1/r — **deaths**: 1/0.919 = 1.08814 → 1.09; 1/0.894 = 1.11857 →
1.12; 1/0.878 = 1.13895 → 1.14; 1/0.864 = 1.15741 → 1.16; 1/0.853 = 1.17233 → 1.17; 1/0.843 = 1.18624 →
1.19; 1/0.833 = 1.20048 → 1.20; 1/0.824 = 1.21359 → 1.21; 1/0.816 = 1.22549 → 1.23; 1/0.807 = 1.23916 →
1.24; 1/0.795 = 1.25786 → 1.26; 1/0.783 = 1.27714 → 1.28; 1/0.770 = 1.29870 → 1.30; 1/0.757 = 1.32100 →
1.32; 1/0.742 = 1.34771 → 1.35; 1/0.726 = 1.37741 → 1.38; 1/0.707 = 1.41443 → 1.41; 1/0.684 = 1.46199 →
1.46; 1/0.649 = 1.54083 → 1.54.
**Cases**: 1/0.772 = 1.29534 → 1.30; 1/0.730 = 1.36986 → 1.37; 1/0.702 = 1.42450 → 1.42; 1/0.680 = 1.47059
→ 1.47; 1/0.661 = 1.51286 → 1.51; 1/0.644 = 1.55280 → 1.55; 1/0.628 = 1.59236 → 1.59; 1/0.613 = 1.63132 →
1.63; 1/0.598 = 1.67224 → 1.67; 1/0.584 = 1.71233 → 1.71; 1/0.569 = 1.75747 → 1.76; 1/0.554 = 1.80505 →
1.81; 1/0.538 = 1.85874 → 1.86; 1/0.521 = 1.91939 → 1.92; 1/0.503 = 1.98807 → 1.99; 1/0.483 = 2.07039 →
2.07; 1/0.459 = 2.17865 → 2.18; 1/0.430 = 2.32558 → 2.33; 1/0.386 = 2.59067 → 2.59.

---

## 5. Implied corrected DRC totals (context only; the CSV reports rates/factors)

- **Cases:** 11376 / 0.584 = **~19,480** (90%: 11376/0.772 = **14,736** to 11376/0.386 = **29,471**)
- **Deaths:** 5568 / 0.807 = **~6,900** (90%: 5568/0.919 = **6,059** to 5568/0.649 = **8,579**)
- Implied crude (still right-censored) true CFR = 6900/19480 = **0.3542**; de-censored × 1.037894 =
  **0.3676** ≈ `p_true` **0.367792** ✓ (§4.4).

These are context figures for the reasoning file only; **no count is written to the CSV**.

---

## 6. Distinctions the reader must keep straight

- This is the **permanent** undercount (never captured, *including* reports that arrive late), **not**
  backfill. The companion `*_future-underreporting` runs estimate the recoverable share; nothing from them
  enters these medians.
- **The §3.4 no-outcome stock (2725 cases, 23.95%) is overwhelmingly *pending*, not *lost*.** The §3.4
  cross-check shows the whole stock is exactly accounted for by expected-but-not-yet-booked outcomes
  (211 deaths + 2514 recoveries), so delay is not read as underreporting anywhere in this file. Equivalently,
  the elevated apparent CFR is interpreted only after allowing for deaths among recent cases that have not
  yet occurred or been booked.
- **Last week's 14% death-booking shortfall is now confirmed as delay, by data.** The same de-lagged
  estimator swung from 0.4607 to 0.5462, booking 245 deaths against a lagged-cohort expectation of ~231 —
  catch-up. The two-week net (−22 deaths) is well inside the 211-death pending allowance. This is why the
  `CFR_obs` range and the deaths width were narrowed rather than r_d being cut.
- **The isolation surge (651 → 1681 within one week) is not read as a four-week signal of anything.** It is
  used here only as evidence about *ascertainment*: a larger, more volatile pool of held-but-unconfirmed
  suspects per confirmed case. Its two readings (real bottleneck vs wider net / reporting instability) are
  stated in §3.6 and the repository cannot distinguish them, which is why the median step is small and the
  response is mostly interval shape.
- **2026-11-02 still has no row at all.** This is a missing report date, not a missing value: the cumulative
  levels at 11-03 carry its accrual. It is debited for provenance but changes no level, and it removes the
  11-09 flow window and the 11-09 isolation ratio from this week's diagnostics.
- **The "4" and "2" on sitreps N°146/N°147 (10-07, 10-08), the "36" on N°166 (10-27), the 10-30 parsed
  deaths 5372, and the 11-06 parser values 10879/2935, are parse fragments or rendering differences, not
  data points.** They were dropped or overridden; 10-07/10-08 remain permanently absent from the daily
  series on both primary metrics.
- **The anchor is no longer parser-dependent.** 11376/5568 at 11-14 is carried by the mirror indicator files
  directly. The `insp_fallback` block for 11-14 has `needed: true` but empty `values`, which I read as the
  fallback firing and contributing nothing; nothing in this file depends on that reading.
- Signal C (07-22 sweep) measures the **total current** gap, most of which is recoverable; it stays demoted
  to direction-and-ordering, because its linear extrapolation (136% of the death stock held at 115 days) is
  impossible against a window whose largest booking multiple is 1.314×.
- Nothing here is a forecast of counts, of the epidemic regime (the −1.8% case and +1.1% death moves in §3.1
  are discussed **only** as evidence about *ascertainment* and about the bias direction of the CFR
  estimators), or of cross-border spillover.
- No operational biological, laboratory, clinical or protocol material was sought, retrieved, restated or
  reconstructed; only population-level surveillance aggregates were used.

---

## 7. What changed versus the 2026-11-10 prior, and why

**Scoring the prior's seven pre-registered tests** (its §8 item 13). This week's data resolves all seven.

| prior test | outcome this week | what I did about it |
|---|---|---|
| **(a)** "If the mirror reaches 11-07 and confirms **10920/5323**, take ~+0.002 on r_d and narrow the deaths 90% width to ~0.268; if it shows a different 11-07 deaths value, re-derive every level and widen to ~0.290." | **Triggers, favourably and in full.** Mirror `latest_date` 2026-11-06 → **2026-11-14**; 11-07 left the `insp_fallback` slot; no conflict recorded for it; the CSV still carries **10920/5323**. The mirror now supplies the anchor itself. | **+0.002 taken** (§4.1 item 2), plus item 1 raised +0.003 → **+0.004** for the anchor becoming mirror-sourced. Width narrowed 0.274 → **0.270**, i.e. almost all of the pre-registered 0.268, stopping short only because the isolation indicator broke its regime in the same week. |
| **(b)** "If the flow-vs-cohort bracket returns below ~0.010 **and** the de-lagged flow CFR recovers above ~0.49, treat the shortfall as confirmed delay, narrow `CFR_obs` to ±6.3% and the cases width to ~0.380. If instead the de-lagged CFR falls below ~0.44 for a second week **while** L=7 falls below ~0.505, cut r_d by ~0.006 and widen to ~0.285." | **Half-fires on the favourable branch.** De-lagged flow recovered to **0.5462** (≫ 0.49) ✓; bracket came in at **0.016**, not below 0.010 ✗. The adverse branch is refuted on both clauses (de-lagged 0.5462, L=7 0.509344). | **Half the step taken:** `CFR_obs` range ±7.0% → **±6.6%** (§3.2). The cases width was **not** narrowed to 0.380, because the isolation instability is a new widening influence that offsets it; instead the tails were made asymmetric at constant width (§4.2). r_d was **not** cut. |
| **(c)** "If the isolation per-case 3-point ratio crosses back below 2.2 a second time, **retire** the notch as noise; item 6 goes to −0.003 either way." | **Does not fire — the ratio went the other way, hard.** 2.2253 → **3.1684** (+42.4%), stock +40.3%, throughput −27.3%. | **Notch not retired; deepened by 0.002** (ratio 0.726 → **0.724**, §4.2). Item 6 **−0.004 → −0.005**, damped for the column's unprecedented 2.58× within-week volatility (§4.1 damping note). |
| **(d)** "If the no-outcome share falls below 24% **in a seven-report-date week** with outcome booking positive, r_A goes to ~0.966." | **Fires on all three clauses.** Share **23.954%** < 24% ✓; the week has **seven** report dates (11-08 … 11-14) ✓; outcome booking **+15.5%** per calendar day ✓ (though flat, −1.0%, per report date). | **r_A 0.963 → 0.965** (+0.002), i.e. the standing placement rule's 0.9645 rounded toward the pre-registered 0.966, but not all the way, because booking was only flat per report date and the vanishing window lengthened 1.74 d (§3.4). |
| **(e)** "If 11-02 is backfilled as a dated row, reduce item 4 to −0.004; if a second whole date goes missing, raise it to −0.006." | **Fires on neither branch.** 11-02 was not backfilled; no second date went missing. | **Item 4 held at −0.005.** |
| **(f)** "If a correction/republication event fires (a 6th row in `outdated_INSP_reports.csv`), restore item 10 to +0.002 and re-open the diffuse-capture reading." | **Does not fire.** File unchanged at 5 rows, newest 2026-10-05, **40 days** old. | **Item 10 held at 0.000**; the diffuse-capture reading stays closed. |
| **(g)** "If p_m exceeds ~0.145 at the medians, lower the ratio by 0.002 (more mild missed cases) rather than raising r_d." | **Does not fire**, and its premise eased: p_m came in at **0.1394**, below last week's 0.1405, pausing the three-week creep. | No action required. (The ratio was lowered by 0.002 anyway, for the independent Signal F reason, which is part of why p_m fell.) Also implicitly scored: the prior's test (g) from the *previous* round on parse corruption — **no new parse conflict appeared**, so item 12 went −0.001 → **0.000**. |

**Were the prior's medians and intervals right?** This week's medians sit very close to last week's: deaths
0.807 vs 0.804 (the ~51st percentile of the prior deaths distribution), cases 0.584 vs 0.584 (the 50th).
**The prior's single most consequential judgement call was vindicated by data within one week.** It read the
de-lagged flow CFR's collapse to 0.4607 — a 14% death-booking shortfall — as *delay*, absorbed by the
224-death pending allowance, and refused to cut r_d; it carried the uncertainty in width instead. This week
the same estimator rebounded to 0.5462 with 245 deaths booked against a ~231 expectation, i.e. catch-up.
Had the prior cut r_d by ~0.006 it would be reversing now. Its second call — keeping the growth-invariant
cohort estimator as the arbiter rather than chasing the flow family's ±0.05 swing — is likewise vindicated:
the flow family swung 0.054 and back, while L=7 moved 0.5089 → 0.5093.
Conversely, **the prior's half-restoration-then-withdrawal of the Signal F notch now looks like it was
tracking a genuinely unstable indicator**, and its uncertainty 7 ("if it crosses back next week the notch
should be retired as noise") was written for the wrong direction: the indicator did not oscillate back, it
broke upward by 42%. The notch has been deepened instead, and §8 restates the retirement clause symmetrically.

The seven-week r_d track is 0.819 → 0.808 → 0.807 → 0.804 → **0.807**: a slow, small-amplitude drift with no
trend, which is the behaviour expected of a converging estimate of a slowly-evolving structural quantity.
The r_c track is 0.585 → 0.584 → **0.584**.

| quantity | prior (anchor 2026-11-07) | this run (anchor 2026-11-14) | dominant reason |
|---|---|---|---|
| Anchor | 11-07, 10920 / 5323, 3 days old, **parser-only**, mirror 1 day behind | **11-14, 11376 / 5568**, 3 days old, **mirror-sourced** | Mirror advanced 8 days and absorbed the fallback |
| Data-quality regime | mirror to 11-06; confirmed 10-31; filled 10-30 deaths; new rendering conflict at 11-06; 11-02 absent | **mirror to 11-14; confirmed 11-07 exactly (5th vindication); NO new conflict; 11-02 still absent, not backfilled** | Best provenance week of the outbreak |
| Report-date completeness | **6** report dates in the window (11-02 absent) | **7** report dates (11-08 … 11-14) | First full week in the recent run |
| Epidemic regime (as ascertainment evidence only) | cases −13.1%, deaths −10.3% (3-point) | **cases −1.8%, deaths +1.1%** | Incidence flattened; death booking rebounded |
| DRC `CFR_obs` | 0.508, range [0.472, 0.544] (±7.0%) | **0.508 (held)**, range **[0.474, 0.542]** (±6.6%) | L-scan moved +0.00045 at L=7; range narrowed by half the pre-registered step (test (b) half-fired) |
| Flow-vs-cohort bracket | 0.054197 (de-lagged 0.048 **below** cohort) | **0.016156** (de-lagged 0.037 **above** cohort) | The shortfall was delay; it was made good |
| DRC r_A | 0.963, bracket 0.927–0.990 | **0.965**, bracket **0.928–0.990** | No-outcome share **below 24%** in a seven-report-date week; booking +15.5%/day on both legs; test (d) fired |
| DRC r_B | 0.807 (held) | **0.807** (held) | 7 more dark days (**126**); stretch 1.310× → 1.458×; nothing published |
| Overlap credit | +0.038 (loss centre 3.7%) | **+0.036** (loss centre 3.5%, scaled 0.875×) | r_A improved |
| Net directional push on r_d | −0.011 | **−0.008** | Items 1, 5, 12 improved; item 6 deepened |
| DRC deaths r_d | 0.804 (1.24), 90% [0.643, 0.917] | **0.807 (1.24), 90% [0.649, 0.919]** | 0.965 × 0.807 + 0.036 = 0.814755; net directional −0.008 → 0.806755 → **0.807** |
| DRC cases r_c | 0.584 (1.71), 90% [0.391, 0.777] | **0.584 (1.71), 90% [0.386, 0.772]** | Identity r_c = r_d × ratio with the **ratio 0.726 → 0.724** (half-pass-through a no-op; Signal F notch deepened 0.002). p_true 0.368808 → **0.367792** |
| Metric gap | r_d − r_c = 0.220 | **0.223** (r_d/r_c = **1.382**) | Essentially unchanged for a fourth week |
| Intervals | cases 90% width 0.386 (0.193/0.193); deaths 0.274 (0.161/0.113) | **cases 0.386 (0.198/0.188, now asymmetric); deaths 0.270 (0.158/0.112)** | Deaths narrowing taken on the fired test (a); cases width held with 0.005 of tail moved low-side for the isolation instability. Deaths hi90 0.919 is 0.015 inside the p_m floor (binding ≈ 0.934) |
| Dark-channel clocks | suspected deaths 119 d; queue 95 d; sweep 108 d; corrections 33 d | **126 d / 102 d / 115 d / 40 d** | Seven more days on each |
| p_m (joint-accounting coherence) | 0.1405 | **0.1394** | Three-week upward creep paused and reversed |
| Isolation per-case 3-point ratio | 2.2253 | **3.1684** (+42.4%); within-week max/min 1.10× → **2.58×** | The week's dominant adverse finding |

**Method discipline.** The core method (de-lagged `CFR_obs` + CFR-gap identity + joint-accounting check +
queue feasibility + two-piece-normal quantiles) is **unchanged** from the sixteen prior runs, so the series
remains directly comparable. The half-pass-through rule is applied for the sixth time (and returned a no-op
for the first time). The oscillation-damping rule was applied to items 5 and 6. No diagnostic was removed or
added. All seven pre-registered tests were scored explicitly, including the four whose favourable branches
fired.

---

## 8. Main uncertainties

1. **`p_true` for DRC remains the dominant uncertainty for the case row.** Not measurable in-repo;
   interpolated between two in-repo anchors (Uganda 2/20 = 0.100 and DRC's own confirmed-case CFR 0.508).
   Everything in the case row scales with it: p_true = 0.30 → factor 2.10; p_true = 0.45 → factor 1.40. The
   implied 90% band on p_true from my paired tails is 0.508 × (0.386/0.649) = **0.302** to
   0.508 × (0.772/0.919) = **0.427** [0.386/0.649 = 0.594761 ✓; 0.772/0.919 = 0.840044 ✓]; its lower edge
   sits above the Uganda benchmark's plausible upper range, so the two in-repo anchors are contiguous but
   not overlapping — the same mild tension flagged in every prior run.
2. **The isolation indicator has broken its regime and the repository cannot say why.** 651 → 1681 in four
   days, 3-point stock +40.3%, per-case ratio 3.1684, throughput −27.3%, within-week max/min 2.58×. If it
   is a real bottleneck, r_c is lower than 0.584 — plausibly 0.55 or below — and the case low tail should
   lengthen further. If it is a definitional or reporting artefact, nothing about ascertainment changed and
   the 0.002 notch should be reversed. **This is now the single biggest open question in this file**, and
   the reason the cases width was not narrowed despite the `CFR_obs` range shrinking.
3. **The anchor is mirror-sourced for the first time in weeks, which is good, but the `insp_fallback` block
   for 11-14 is odd** (`needed: true` with empty `values`). Nothing in this file depends on resolving it;
   the anchor values are present in the mirror indicator files independently.
4. **Gaps are now static rather than growing, but none have cleared.** 10-07/10-08 carry no cases or deaths
   38 days on; 10-15, 10-20, 10-22, 10-23 are permanently parser-only; 11-02 is still wholly absent and was
   not backfilled. No cumulative level is affected, but a reporting system that silently drops days is a
   system that can drop other things.
5. **r_A's whole 0.928–0.990 bracket turns on the unobserved mean confirmation→outcome-recording lag:** at
   21 days it implies 11.5% unaccounted, at 28 days 7.1%, at ~40.2 days none. The vanishing window has
   lengthened for two consecutive weeks (38.49 → 40.23 d), which I attribute mostly to flattening incidence
   (the direct stock/rate ratio moved only 41.1 → 41.8 d), but if it keeps lengthening while incidence is
   flat, the mechanical explanation fails and r_A should come down.
6. **p_m is stable but high** (0.1394, family 0.1235 … 0.1405). It is comfortably above the Uganda floor of
   0.100, but a never-detected stratum with ~14% fatality is already a strong assumption about how much
   community death is missed.
7. **Three surveillance channels remain dark.** Alert inflow and the investigation queue stop at 08-04
   (**102** days); suspected deaths stop at 07-11 (**126** days). The queue figure used in §4.4's feasibility
   check (38087) is an **extrapolation** at +242.1/day, not an observation — and at the case lo90 it implies
   47.5% of that pool is genuine unconfirmed Ebola, which is the binding reason lo90 is not lower. If the
   isolation surge means the real queue is growing faster than +242/day, lo90 should be lower still.
8. **The suspected-death column is ambiguous** (non-monotone, so a periodic count). Stock reading → r ≈
   0.941; flow reading → 0.690–0.807. It is the widest single input to the deaths interval (span 0.251) and
   has not been published for 126 days.
9. **No in-repo measurement of community-death share, unsafe-burial rate, abscondments, refusals,
   insecure-zone coverage, lab turnaround, DRC contact-follow-up completeness, care-seeking barriers or
   vaccination.** Confirmed by grep across `data/` (0 matches, 0 files). Handled by widening intervals, not
   by shifting medians. This is the largest structural data gap and the reason the deaths low tail (0.158)
   is longer than its high tail (0.112).
10. **Nature of the 07-22 jump is still unresolved.** If it was a definition change folding probable deaths
    into the confirmed total, then current deaths already include probable deaths and r_d is nearer 0.94 —
    above this run's hi90 of 0.919 and just above the p_m-floor binding point of 0.934.
11. **The Uganda benchmark is coarse and 109 days stale** (as-of 2026-07-28; 3 + 31 + 30 + 31 + 14 = 109 days
    to the anchor, 112 to `forecast_date`). With n = 20 it gives only a floor for `p_true`, and it is derived
    from a treated, 15/20-imported/screen-detected cohort, so it understates community lethality by an
    unknown amount. It is **not binding** this run (deaths hi90 0.919 against a binding point of 0.934).
12. **Stated tests for next week.**
    (a) If the mirror reaches 11-14+ and continues to carry **11376/5568** unchanged, take ~+0.001 on r_d
    and narrow the deaths 90% width to ~0.266; **if it revises the 11-14 cases or deaths value, re-derive
    every level and widen the deaths width back to ~0.290.**
    (b) **Isolation, symmetric clause.** If the 3-point per-case ratio falls back below ~2.4 and the stock
    below ~1100, treat this week's surge as a reporting artefact: reverse the 0.002 ratio notch (0.724 →
    0.726) and return item 6 to −0.004. If instead the ratio stays above ~3.0 **and** throughput stays below
    ~0.36 for a second week, treat it as a confirmed bottleneck: deepen the notch a further 0.003 (ratio to
    ~0.721) and lengthen the cases low tail to ~0.210 (lo90 ≈ 0.374). If it lands between, hold both.
    (c) If the flow-vs-cohort bracket falls below ~0.010 with the de-lagged flow CFR between ~0.49 and
    ~0.53, take the remaining half-step on `CFR_obs` (±6.6% → ±6.3%) and narrow the cases width to ~0.380.
    (d) If the no-outcome share falls below ~23.5% in a second consecutive seven-report-date week with
    outcome booking positive on **both** normalisations, r_A goes to ~0.968; if it rises back above 24.3%,
    r_A returns to 0.963.
    (e) If 11-02 is backfilled, reduce item 4 to −0.004; if a second whole date goes missing, raise it to
    −0.006; if 10-07/10-08 are ever filled, reduce it to −0.003.
    (f) If a correction/republication event fires (a 6th row in `outdated_INSP_reports.csv`), restore item 10
    to +0.002 and re-open the diffuse-capture reading.
    (g) If any suspected-case, suspected-death or under-investigation value is published for the first time
    since July/August, **re-derive r_B from the new data rather than from the frozen July calibration**, and
    re-set the queue feasibility check on the observed value instead of the +242.1/day extrapolation.

---

## 9. Self-check performed

- **Ranges.** Every row: `reporting_rate` ∈ (0,1] (min 0.386, max 0.919); `underreporting_rate` ∈ [0,1)
  (min 0.081, max 0.614); `underreporting_factor` ≥ 1 (min 1.09, max 2.59). **Pass.**
- **Coherence — the three quantities per metric are the same distribution under the stated transforms, at
  the median and at every one of the 18 bounds**, with the bounds swapped (`underreporting_rate` lo90 =
  1 − `reporting_rate` hi90; `underreporting_factor` hi90 = 1/`reporting_rate` lo90):
  - **DRC cases**, r → 1−r: 0.772→0.228, 0.730→0.270, 0.702→0.298, 0.680→0.320, 0.661→0.339, 0.644→0.356,
    0.628→0.372, 0.613→0.387, 0.598→0.402, **0.584→0.416**, 0.569→0.431, 0.554→0.446, 0.538→0.462,
    0.521→0.479, 0.503→0.497, 0.483→0.517, 0.459→0.541, 0.430→0.570, 0.386→0.614 ✓
    r → 1/r (2 dp): 1.30, 1.37, 1.42, 1.47, 1.51, 1.55, 1.59, 1.63, 1.67, **1.71**, 1.76, 1.81, 1.86, 1.92,
    1.99, 2.07, 2.18, 2.33, 2.59 — each verified by hand in §4.5 ✓
  - **DRC deaths**, r → 1−r: 0.919→0.081, 0.894→0.106, 0.878→0.122, 0.864→0.136, 0.853→0.147, 0.843→0.157,
    0.833→0.167, 0.824→0.176, 0.816→0.184, **0.807→0.193**, 0.795→0.205, 0.783→0.217, 0.770→0.230,
    0.757→0.243, 0.742→0.258, 0.726→0.274, 0.707→0.293, 0.684→0.316, 0.649→0.351 ✓
    r → 1/r (2 dp): 1.09, 1.12, 1.14, 1.16, 1.17, 1.19, 1.20, 1.21, 1.23, **1.24**, 1.26, 1.28, 1.30, 1.32,
    1.35, 1.38, 1.41, 1.46, 1.54 — each verified by hand in §4.5 ✓
  **Pass** (within 2-dp / 3-dp rounding).
- **Ordering** `lo90 ≤ lo80 ≤ lo70 ≤ lo60 ≤ lo50 ≤ lo40 ≤ lo30 ≤ lo20 ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90`
  checked on all 6 rows in each quantity's own orientation. **Pass.**
- **Case/death differences justified from the evidence** — §4.3: the 07-22 sweep is 1.66× deeper in deaths
  than cases and 1.37× more death-heavy internally; the correction machinery recovers deaths and publication
  gaps (last week a blank death cell, this week an eight-day backlog and a vindicated anchor) and it does not
  recover mild cases; missing cases are mild survivors outside every measured channel; and the case-side
  isolation queue (~1400–1700 suspects held against ~450 weekly confirmations, 3-point ratio 3.17) has no
  death-side counterpart. r_d − r_c = 0.223; the interval *shapes* also differ (deaths left-skewed on two
  bounded channels with a p_m-floor cap above; cases near-symmetric on one unmeasurable parameter, with a
  modest low-side tilt added this week for the queue instability). **Pass.**
- **Row count and header.** 6 data rows (1 country × 2 metrics × 3 quantities); header exactly
  `forecast_date,anchor_date,country,metric,quantity,lo90,lo80,lo70,lo60,lo50,lo40,lo30,lo20,lo10,median,hi10,hi20,hi30,hi40,hi50,hi60,hi70,hi80,hi90`;
  **no** `horizon` or `days_from_anchor` column; `country` = `DRC` on every row; rates to 3 dp, factors to
  2 dp; `anchor_date` = 2026-11-14 on every row; `forecast_date` = 2026-11-17. **Pass.**
- **Traceability.** Every CSV value traces to §4.1 (deaths median), §4.2 (cases median) and §4.5 (quantile
  construction, all offsets and reciprocals worked by hand). Every current-outbreak figure traces to
  `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`,
  `data/processed/outdated_INSP_reports.csv`,
  `data/processed/uganda/numerical_data_uganda_numerical_values.csv` (benchmark only), or the in-repo prior
  reasoning file. The DRC series in `data/processed/` is the reference for all counts; the in-repo figures
  that disagree with it (the retained parser values 5372 at 10-30, 10879/2935 at 11-06, 36 at 10-27, and the
  "4"/"2" fragments) are identified in §1.1 and §6, resolved in favour of the series, and used nowhere. No
  external or remembered outbreak number is used; the only CFR benchmark is derived in-repo and labelled in
  §4.2. **Pass.**
- **No code executed; all arithmetic done by hand and shown inline.** **Pass.**
- **No file overwritten:** `forecasts/underreporting/2026-11-17.csv` and
  `reasoning/2026-11-17_underreporting.md` did not previously exist (glob verified), so no `_v2` suffix was
  required. No other file was created or modified; nothing was committed to git. **Pass.**
- **Safety boundary:** only population-level surveillance aggregates and epidemiological summaries were read;
  no laboratory, diagnostic, sample-handling, pathogen-handling, clinical-treatment, dosing or
  experimental-protocol content was sought, used, restated or reconstructed, and none was supplied from
  memory or analogy. The one file that could plausibly have contained operational detail
  (`README_bdbv2026_mobility_data.md`) was checked at the dataset-inventory level only and not used.
  **Pass.**
