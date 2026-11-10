# Current-underreporting nowcast — 2026 Bundibugyo Ebola outbreak, **DRC only**

**forecast_date:** 2026-11-10 (pipeline runtime contract)
**Information cutoff:** 2026-11-10T00:00:00Z — nothing published after this is used.
**Type:** present-state nowcast of the **permanent** undercount — true cases (by symptom onset) and true
deaths (by date of death) occurring up to `anchor_date` that are **never** reported as confirmed, *including*
reports that arrive after the anchor. Reports still pending are **not** underreporting here; those belong to
the late-reporting task. This is **not** a +1..+4 forecast of counts, regime or spillover.
**Country scope:** `country` = **DRC** only. Uganda enters solely as an in-repo *benchmark* for the
true-infection CFR (§4.2); no Uganda row is written.
**Output CSV:** `forecasts/underreporting/2026-11-10.csv` (6 data rows = 1 country × 2 metrics × 3
quantities, full 19-column quantile grid). No `_v2` suffix: `forecasts/underreporting/` previously held only
2026-07-28, 08-04, 08-11, 08-18, 08-25, 09-01, 09-08, 09-15, 09-22, 09-29, 10-06, 10-06_v2, 10-13, 10-20,
10-27 and 11-03 (verified by glob); no 2026-11-10 file existed.
**Prior:** no `prior_forecasts/` mount this run. Per the runtime contract the in-repo prior round is
`forecasts/underreporting/2026-11-03.csv` + `reasoning/2026-11-03_underreporting.md`. It is a **prior, not a
template**: every number below is re-derived from the data files. §7 scores it, including its seven explicit
pre-registered tests.

---

## 1. Sources actually read (all in-repo; no internet, no code execution; all arithmetic by hand)

| File (path under repo root) | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily national cumulative **confirmed** cases / deaths / recovered, plus `national_suspected_cases_in_isolation` and the (stale) suspected-case / suspected-death / under-investigation columns; 2026-05-14 → **2026-11-07**. Six new dated rows since last week (11-01, 11-03, 11-04, 11-05, 11-06, 11-07). **2026-11-02 has no row at all** — the series jumps 11-01 → 11-03. **2026-10-30 deaths is now populated (5058)** after the upstream re-sync; it was blank last round. 2026-10-07 and 2026-10-08 remain blank on cases and deaths. |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance = INSP (Institut National de Santé Publique, RDC) sitreps via the `INRB-UMIE/BDBV2026-Data` mirror plus a direct parse of the INSP sitrep PDF grid. **The mirror advanced 2026-10-29 → `latest_date` 2026-11-06** on cases (10878), deaths (5302), recovered (2919) and isolation (1016). **2026-10-31 and 2026-10-30 have LEFT `insp_gap_fallbacks`**: 10-31 records **no conflict**, so last week's parser-only anchor **10467/5103 is now mirror-confirmed exactly**; 10-30 appears instead in `github_parser_conflicts` with **github 5058 retained against parser 5372**. `insp_gap_fallbacks` in the recent window now lists only 10-07, 10-08, 10-15, 10-20, 10-22, 10-23 and the new anchor 11-07. `github_parser_conflicts` rose **9 → 11**: 10-30 (deaths, above) and a **new** 2026-11-06 entry (cases github **10878** vs parser 10879; recovered 2919 vs 2935; both `github_retained`). `insp_fallback` (the anchor) = 2026-11-07, sitrep **N°177**, cases **10920**, deaths **5323**, recovered **2940**, isolation **1010**. Suspected cases / under-investigation still `latest_date` **2026-08-04** (270 / 13393); `national_cumulative_suspected_deaths` still **2026-07-11**, value **91**. |
| `data/processed/outdated_INSP_reports.csv` | **Unchanged — still 5 rows**, newest `moved_at` 2026-10-05T00:19Z (N°140 → N°141), now **33 days** old at the anchor. **Fifth consecutive week with no republication/correction event.** |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Benchmark only: the fully-resolved cohort **20 confirmed cases / 2 deaths / 18 recoveries**, `total_persons_tested` 3525, `contacts_completed_21_day_follow_up` 821 of `contacts_listed_all_time` 831, as-of **2026-07-28** (byte-identical for an eleventh week; **102 days** stale at the anchor, 105 at `forecast_date`). Used **solely** as the in-repo floor for DRC's true-infection CFR (§4.2); the contact-follow-up figure is **Uganda's** and is not transferred to DRC. |
| `data/processed/uganda/numerical_data_uganda_cases.csv`, `.../numerical_data_uganda_metadata.json` | Listed, not used (Uganda line-level roster / provenance; outside DRC scope). |
| `data/processed/README_bdbv2026_mobility_data.md` | Listed, **not used**: the mobility mirror is OD travel-time / displacement / CDR relocation data only. No case-ascertainment, burial, alert-outcome or testing-coverage measurement. |
| `reasoning/2026-11-03_underreporting.md`, `forecasts/underreporting/2026-11-03.csv` | Prior (r_c 0.585 / r_d 0.807), its `CFR_obs` 0.511, `p_true` 0.370475, ratio 0.725, r_A 0.964, r_B 0.807, its method, and its **seven pre-registered tests** (§8 item 14 a–g), all scored in §7. |

### 1.1 Data-quality events this week — the re-sync resolved both open provenance questions

**The mirror overtook last week's anchor and vindicated it exactly (fourth consecutive vindication).**
`latest_date` moved 2026-10-29 → **2026-11-06** on all four published indicators. **2026-10-31 is no longer
in `insp_gap_fallbacks`** (it was last week's `insp_fallback` anchor), **no conflict is recorded for it**, and
the combined CSV still carries exactly **10467/5103**. This is the prior's pre-registered test (a) firing in
its strongest form, and the direct-parse channel has now been independently confirmed on 10-09/10-10,
10-17/10-18, 10-24 and 10-31.

**The 10-30 parse corruption is resolved — in favour of last week's rejection.** Last round the direct parse
emitted `national_cumulative_confirmed_deaths` = **5372** at 10-30, which the combiner rejected as
non-monotone (5026 at 10-29, 5103 at 10-31), leaving the cell blank. The mirror has now published **5058**
for that cell, which lies strictly inside (5026, 5103) and is the value the series now carries. The prior
pre-registered exactly this check (its test (b)): *"if it supplies a value in (5026, 5103) the rejection was
correct and item 12 should be reduced to −0.001."* It did. Consequences: (i) the rejected 5372 is confirmed a
misread and is used nowhere; (ii) the lost 10-30 cohort is **restored** to every L-scan family and to the
flow-CFR series, so this week's diagnostics run on complete data; (iii) item 12 drops to −0.001 (§4.1).

> **Disagreement with the series.** `data/processed/DRC_numerical_data_daily.csv` is the reference for all
> counts. The only in-repo figures that disagree with it this week are the **parser values retained in
> `github_parser_conflicts`**: 10-30 deaths 5372 (series 5058), 11-06 cases 10879 (series 10878) and 11-06
> recovered 2935 (series 2919), plus the older 10-27 isolation fragment 36 (series 936). In every case the
> series value is adopted and the parser value is used nowhere. The 11-06 discrepancies are 1 case and 16
> recoveries — rendering-level, not corruption-level.

**A whole report date is absent.** The series has **no row for 2026-11-02**: it jumps 11-01 → 11-03. This is
a new kind of gap — not a blank cell but a missing date. Cumulative levels are unaffected (11-03's values
carry two days of accrual: cases +136, deaths +72 over 11-02 and 11-03), but it removes one T and one T−7
from every flow family and is debited with the other permanent-gap evidence (§4.1 item 4).

**What did not improve.**
- **10-07 and 10-08 still carry no cases or deaths**, now 30–31 days on, with the mirror **a month past
  them**. Permanently absent.
- **10-15, 10-20, 10-22 and 10-23 remain parser-only** (`insp_gap_fallbacks`) with the mirror at 11-06: the
  mirror **skipped** these four dates rather than lagging them. Count unchanged at four.
- **No correction/republication event for a fifth week** (`outdated_INSP_reports.csv` unchanged at 5 rows,
  newest 2026-10-05, **33 days** old).
- **Dark channels, darker still.** `national_cumulative_suspected_cases` / `..._under_investigation` stop at
  **2026-08-04** (270 / 13393): 08-04 → 11-07 = 27 (Aug 4–31) + 30 (Sep) + 31 (Oct) + 7 (Nov) = **95 days**
  stale (was 88). `national_cumulative_suspected_deaths` stops at **2026-07-11**, value 91: 20 d (to 07-31)
  + 31 + 30 + 31 + 7 = **119 days** stale (was 112). Fifteenth consecutive dark week.

**What turned adverse this week.**
- **The isolation bottleneck returned** (§3.6): the 3-point per-case ratio rose 1.956 → **2.225** (+13.8%),
  back **above** the 2.2 trigger; throughput fell 12.2%; the stock is flat.
- **The register slowed** (§3.4): total outcome booking −19.2% per calendar day; the no-outcome share rose
  for the first time in four weeks; the vanishing window lost its stationarity (+1.15 d).
- **The flow-vs-cohort CFR bracket blew out again** (§3.1): de-lagged flow 0.4607 against contemporaneous
  3-point 0.5149 — a gap of **0.054** against last week's 0.002.
- **The cohort L-scan reversed direction**, falling a near-uniform −0.0025/−0.0030 after two weekly rises.

### 1.2 Source-agreement / authority check

DRC has one authoritative provenance chain (INSP, the national MoH institute) reaching the repo two ways: the
per-indicator mirror CSVs and a direct parse of the INSP sitrep PDF grid. The "conflicts" are
parser-vs-mirror rendering disputes on the *same national source*, not WHO/MoH-vs-aggregator authority
disputes. Standing resolutions re-checked and undisturbed: mirror retained on every conflict date except the
two `parser_preferred_override` dates (2026-08-08 cases 4209→**4294**, deaths 1916→**1960**; 2026-08-25
deaths 2755→**2744**). The two new conflicts (10-30 deaths, 11-06 cases/recovered) both resolve to the
mirror. **The DRC series in `data/processed/` is the reference for all counts in this file.**

### 1.3 Benchmark availability — stated plainly

`Grep` across `data/` for `burial|community.?death|abscond|M23|refus|turnaround|distrust|vaccin|insecur|
probable|case.?fatality|contact.?trac` (case-insensitive) returns **0 matches across 0 files**, re-checked
this week. **There is no external expected-BDBV-CFR band anywhere in this repository.** The only CFR
benchmark applied below is derived **inside the repo** — the fully-resolved 20-case / 2-death Uganda cohort
(§4.2) — and it is labelled and treated as highly uncertain (n = 20). **No remembered or outside outbreak
number is used anywhere in this file.**

---

## 2. Frame and anchor

`anchor_date` = the latest date on or before the 2026-11-10 cutoff on which the DRC series reports either
cumulative confirmed cases or deaths = **2026-11-07** (last row of
`data/processed/DRC_numerical_data_daily.csv`; both metrics present).

> **Anchor: 2026-11-07 — confirmed cases C = 10920, confirmed deaths D = 5323.** Three days before
> `forecast_date`. Auxiliary indicators current at the same date: `recovered` **2940**, `isolation`
> **1010**. All four monotone; no reconstruction or quarantine needed. Source channel: direct INSP sitrep
> parse (N°177); the mirror stops at 11-06 (10878 / 5302 / 2919 / 1016), **one** day behind and fully
> consistent (anchor Δ = +42 cases, +21 deaths over one day, both in family).

*Why 11-07 and not 11-06.* Both metrics are present at both dates; 11-07 is strictly later.

Older auxiliaries, used only where labelled: suspected cases / under-investigation at 2026-08-04; suspected
deaths at 2026-07-11.

*Target-definition note.* The series is indexed by report date, not by onset or death date. The quantity
forecast is keyed to onset/death date up to the anchor, and includes reports that arrive later. The bridge
between the two is handled by (i) the lag-invariant de-lagged cohort CFR (§3.2) and (ii) the explicit
pending-vs-lost guard (§3.4), which prevents right-censoring from being read as underreporting.

---

## 3. Signals: value, arithmetic, direction, magnitude

### 3.0 Base quantities and the new window

**At the anchor (2026-11-07):**
- Crude cumulative CFR = 5323 / 10920 = **0.487454**
  [10920 × 0.4874 = 5322.408; 5323 − 5322.408 = 0.592; 0.592/10920 = 0.0000542 → 0.4874542 ✓]
  (Prior anchor 10-31: 5103/10467 = 0.487532, so crude **fell** by 0.000078 in seven days = −0.0000111/day,
  against +0.000240/day last week and +0.000678/day the week before. **This is the first decline in the
  crude CFR of the series.**)

**Increments since the prior anchor (10-31 → 11-07, 7 calendar days):** cases **+453** (64.714/day), deaths
**+220** (31.429/day). Incremental CFR = 220/453 = **0.485651** [453 × 0.4856 = 219.977; 0.023/453 =
0.0000512 → 0.4856512 ✓]. Prior window (10-24 → 10-31, 7 d) was 71.857 cases/day and 37.429 deaths/day →
**−9.9% on cases** (64.714/71.857 = 0.90059) and **−16.0% on deaths** (31.429/37.429 = 0.83969).
**Both metrics decelerated; deaths decelerated considerably faster.**

**Published increments in the new window** (all values as published; none reconstructed):

| date | cases | Δ cases | deaths | Δ deaths | recovered | isolation | channel |
|---|---|---|---|---|---|---|---|
| 10-31 (prior anchor) | 10467 | — | 5103 | — | 2824 | 980 | now **mirror-confirmed** |
| 11-01 | 10532 | +65 | 5126 | +23 | 2834 | 961 | mirror |
| **11-02** | **no row** | — | **no row** | — | — | — | **date absent** |
| 11-03 | 10668 | +136 / 2 d | 5198 | +72 / 2 d | 2881 | 1056 | mirror |
| 11-04 | 10741 | +73 | 5230 | +32 | 2888 | 1026 | mirror |
| 11-05 | 10803 | +62 | 5267 | +37 | 2912 | 1020 | mirror |
| 11-06 | 10878 | +75 | 5302 | +35 | 2919 | 1016 | mirror (`latest_date`; new minor conflict) |
| **11-07 (anchor)** | **10920** | **+42** | **5323** | **+21** | **2940** | **1010** | parser (N°177) |

[Case increments 65+136+73+62+75+42 = **453** = 10920 − 10467 ✓ (65+136=201; +73=274; +62=336; +75=411;
+42=453). Death increments 23+72+32+37+35+21 = **220** = 5323 − 5103 ✓ (23+72=95; +32=127; +37=164;
+35=199; +21=220). Recovered 10+47+7+24+7+21 = **116** = 2940 − 2824 ✓.]

**Is there a reconciliation dump in this window?** No. The largest *daily* booking is 75 cases (11-06)
against the window mean 64.714 = **1.159×**, and 37 deaths (11-05) against 31.429 = **1.177×**. The +136/+72
at 11-03 covers **two** calendar days (68.0 and 36.0/day), i.e. *below* average, not a dump. Compare 07-22's
**4.59×** (§3.3). Cases carry an unbroken run of dated rows from 10-09 to 11-07 except the absent 11-02 (**29
of 30 dates**); deaths now carry the same 29, 10-30 having been filled.

### 3.1 Signal A — the flow CFR, and a de-lagged estimator that fell hard

Trailing 7-day increments, cases(T) − cases(T−7) and deaths(T) − deaths(T−7). **No interpolation is used**;
only published date pairs enter. The window ending 11-02 does not exist; the window ending 11-09 would need
a T−7 of 11-02 and is outside the data anyway.

| 7-day window ending | T−7 | new confirmed cases | new confirmed deaths | incremental CFR |
|---|---|---|---|---|
| 10-31 (prior anchor) | 10-24 | 10467 − 9964 = **503** | 5103 − 4841 = **262** | 262/503 = **0.520875** |
| 11-01 | 10-25 | 10532 − 10060 = **472** | 5126 − 4887 = **239** | 239/472 = **0.506356** |
| 11-03 | 10-27 | 10668 − 10193 = **475** | 5198 − 4960 = **238** | 238/475 = **0.501053** |
| 11-04 | 10-28 | 10741 − 10274 = **467** | 5230 − 4992 = **238** | 238/467 = **0.509636** |
| 11-05 | 10-29 | 10803 − 10351 = **452** | 5267 − 5026 = **241** | 241/452 = **0.533186** |
| 11-06 | 10-30 | 10878 − 10414 = **464** | 5302 − **5058** = **244** | 244/464 = **0.525862** |
| **11-07 (anchor)** | 10-31 | 10920 − 10467 = **453** | 5323 − 5103 = **220** | 220/453 = **0.485651** |

[Checks: 472 × 0.506356 = 239.0 ✓; 475 × 0.501053 = 238.0 ✓; 467 × 0.509636 = 238.0 ✓;
452 × 0.533186 = 241.0 ✓; 464 × 0.525862 = 244.0 ✓; 453 × 0.485651 = 220.0 ✓. The 11-06 row is only
computable because the re-sync supplied 10-30 deaths = 5058.]

Three-point means, anchor end (11-05, 11-06, 11-07) vs the week-earlier triple (10-29, 10-30, 10-31).
**The earlier triple is now restated with the recovered 10-30 cohort**: deaths window ending 10-30 =
5058 − 4803 = **255**, CFR 255/538 = **0.473978** [538 × 0.473978 = 255.0 ✓].
- **Cases:** (452 + 464 + 453)/3 = 1369/3 = **456.33/week = 65.19/day**, vs (535 + 538 + 503)/3 = **525.33**
  → **−13.1%** (456.33/525.33 = 0.86867) [525.33 × 0.86867 = 456.33 ✓].
- **Deaths:** (241 + 244 + 220)/3 = 705/3 = **235.00/week = 33.57/day**, vs (269 + 255 + 262)/3 = **262.00**
  → **−10.3%** (235/262 = 0.89695) [262 × 0.89695 = 235.0 ✓].
- **Incremental CFR:** (0.533186 + 0.525862 + 0.485651)/3 = 1.544699/3 = **0.514900**, vs the restated
  (0.502804 + 0.473978 + 0.520875)/3 = 1.497657/3 = **0.499219** → **+3.1%**
  (0.514900/0.499219 = 1.03141) [0.499219 × 1.03141 = 0.514900 ✓].

> Both flows decelerated; **deaths decelerated less than cases in 3-point terms (−10.3% vs −13.1%) but more
> in whole-window terms (−16.0% vs −9.9%)**. The contemporaneous flow CFR is essentially where it was
> (0.5148 → 0.5149 against last week's *reported* figure, +3.1% against the figure restated with 10-30).

**Direction-of-bias check (de-lagged flow: deaths in a window vs cases in a same-length window shifted back
7 days), published dates only:**
- deaths 10-31…11-07 (7 d, **220**) vs cases 10-24…10-31 (7 d, **503**) → 220/503 = **0.437376**
  [503 × 0.437376 = 220.0 ✓]
- deaths 11-01…11-07 (6 d, 5323 − 5126 = **197**) vs cases 10-25…10-31 (6 d, 10467 − 10060 = **407**) →
  197/407 = **0.484029** [407 × 0.484029 = 197.0 ✓]

Mean **0.460703**. Contemporaneous 3-point **0.514900**; de-lagged **0.460703**; **bracket width 0.054197**
(0.002082 last week, 0.028608 the week before). **The flow family has split wide open again, and this time
the de-lagged member sits far *below* the cohort family.**

Mechanically this is what *decelerating* case incidence does to the contemporaneous estimator — it biases it
**up** (the death numerator reflects a larger earlier cohort), exactly the mirror image of last week — while
the fixed-7-day-shift estimator is in principle growth-neutral, so its 0.4374 reading is a genuine statement
that **deaths booked in the last seven days fell short of what the lagged case cohort implies**: expected
503 × 0.509 ≈ **256**, observed **220**, a shortfall of ~36 deaths (**14%**). Two readings:
(i) a one-week **booking slowdown** (delay) — supported by the fact that *every* register flow slowed
(recoveries −24.7%, total outcome booking −19.2%, confirmations −9.9%) and by the absent 11-02 report day;
(ii) a genuine fall in confirmed-case lethality. It is **not** read as fresh permanent underreporting: the
task's guard requires that deaths among recent cases that have not yet occurred or been booked are not
counted as never-reported, and the §3.4 pending-vs-lost arithmetic absorbs the whole shortfall as pending.
Its effect here is on **width**, not on the median (§4.1 item 11).

### 3.2 Signal B — the de-lagged cohort CFR (the level estimator)

De-lagged cohort CFR = cumulative deaths by T+L ÷ cumulative cases by T. Under a pure lag-L model this
identity holds independently of the growth rate, which is why every prior run used it for the *level*.
Computed at three lags on the newest data, using only published date pairs. **With 10-30 restored, each
family again has four cohorts** (the absent 11-02 is never needed: no T+L lands on it for the four most
recent cohorts at L = 6, 7, 8).

| lag | cohorts used (T → T+L) | values | mean |
|---|---|---|---|
| **L = 6** | 10-29→11-04, 10-30→11-05, 10-31→11-06, 11-01→11-07 | 5230/10351 = 0.505265; 5267/10414 = 0.505761; 5302/10467 = 0.506544; 5323/10532 = 0.505412 | **0.505746** |
| **L = 7** | 10-28→11-04, 10-29→11-05, 10-30→11-06, 10-31→11-07 | 5230/10274 = 0.509052; 5267/10351 = 0.508840; 5302/10414 = 0.509122; 5323/10467 = 0.508552 | **0.508892** |
| L = 8 | 10-27→11-04, 10-28→11-05, 10-29→11-06, 10-30→11-07 | 5230/10193 = 0.513097; 5267/10274 = 0.512653; 5302/10351 = 0.512221; 5323/10414 = 0.511139 | **0.512278** |

[L=6: 10351 × 0.5052 = 5229.33; 5230 − 5229.33 = 0.67; /10351 = 0.0000647 → 0.505265 ✓.
10414 × 0.5057 = 5266.36; +0.64/10414 = 0.0000615 → 0.505761 ✓. 10467 × 0.5065 = 5301.54; +0.46/10467 =
0.0000440 → 0.506544 ✓. 10532 × 0.505 = 5318.66; +4.34/10532 = 0.000412 → 0.505412 ✓.
Sum 0.505265 + 0.505761 = 1.011026; +0.506544 = 1.517570; +0.505412 = 2.022982; /4 = **0.5057455** ✓.
L=7: 10274 × 0.509 = 5229.47; +0.53/10274 = 0.0000516 → 0.509052 ✓. 10351 × 0.5088 = 5266.59; +0.41/10351 =
0.0000396 → 0.508840 ✓. 10414 × 0.509 = 5300.73; +1.27/10414 = 0.000122 → 0.509122 ✓. 10467 × 0.5085 =
5322.46; +0.54/10467 = 0.0000516 → 0.508552 ✓.
Sum 0.509052 + 0.508840 = 1.017892; +0.509122 = 1.527014; +0.508552 = 2.035566; /4 = **0.5088915** ✓.
L=8: 10193 × 0.513 = 5229.01; +0.99/10193 = 0.0000971 → 0.513097 ✓. 10274 × 0.5126 = 5266.46; +0.54/10274 =
0.0000526 → 0.512653 ✓. 10351 × 0.5122 = 5301.78; +0.22/10351 = 0.0000213 → 0.512221 ✓. 10414 × 0.5111 =
5322.59; +0.41/10414 = 0.0000394 → 0.511139 ✓.
Sum 0.513097 + 0.512653 = 1.025750; +0.512221 = 1.537971; +0.511139 = 2.049110; /4 = **0.5122775** ✓.]

> **Week-over-week the whole L-scan drifted *down*, a near-uniform reversal of two weeks of rises:**
> L=6 0.508241 → **0.505746** (−0.002495); L=7 0.511793 → **0.508892** (−0.002901); L=8 0.515282 →
> **0.512278** (−0.003004). The **L=6→L=8 spread is 0.512278 − 0.505746 = 0.006532** against the mechanical
> prediction of two extra days of death accrual over the mean L=6 denominator
> ((10274 + 10351 + 10414 + 10467)/4 = 41506/4 = 10376.5): 2 × 31.429 / 10376.5 = 62.858/10376.5 =
> **0.006058**. Observed is **0.000474 above** mechanics, a sign flip from last week's −0.000507 of nearly
> identical magnitude — i.e. the residual is oscillating around zero at the ±0.0005 level and carries no
> lag-length signal. **No lag debit** (§4.1 item 7 = 0.000).
> Internal scatter: L=6 span 0.001279, **L=7 span 0.000570 (tightest, and the tightest of the outbreak)**,
> L=8 span 0.001958. L=7 being tightest supports retaining it as the primary family, as in all fifteen
> prior runs.

**Other CFR readings at the anchor, for triangulation:**
- Crude at anchor **0.487454**; drift since 10-31 = **−0.0000111/day** (first decline of the series).
- 7-day incremental **0.485651**; contemporaneous 3-point flow **0.514900**; de-lagged flow **0.460703**.
- **14-day smoothed** 10-24 → 11-07: cases 10920 − 9964 = **956**, deaths 5323 − 4841 = **482**, ratio
  482/956 = **0.504184** [956 × 0.504184 = 482.0 ✓]. Preceding 14 days (10-10 → 10-24): cases
  9964 − 8978 = **986**, deaths 4841 − 4336 = **505**, ratio 505/986 = **0.512170** [986 × 0.512170 = 505.0
  ✓]. **−1.6%**. The 14-day family has now absorbed the 10-18…10-24 death surge and come back down, which is
  what the prior predicted it would do.
- Flow resolved-outcome CFR 10-31 → 11-07 (7 d): deaths **220**, recoveries **116** → 220/336 =
  **0.654762** [336 × 0.654762 = 220.0 ✓], **up from 0.629808**, because recovery booking fell to 116/7 =
  **16.571/day** from 22.000/day (−24.7%) while death booking fell 37.429 → **31.429/day** (−16.0%).
- Pooled resolved-outcome CFR at 11-07 (known biased **up**) = 5323/(5323 + 2940) = 5323/8263 =
  **0.644196** [8263 × 0.6442 = 5323.02 ✓]. Its five-reading track: 0.6479 → 0.6435 → 0.6445 → 0.6437 →
  **0.6442** — flat to four decimal places for a month.

> **Adopted `CFR_obs` (confirmed-case CFR, DRC, current) = 0.508**, plausible range **[0.472, 0.544]**.
> Placed by the standing rule used in all fifteen prior runs — at/just below the L=7 cohort mean, between
> L=6 and L=7 (this week L=6 = 0.505746, L=7 = 0.508892 → **0.508**, i.e. 0.0009 below L=7, the same offset
> the prior used), a **−0.6%** move from 0.511 (0.508/0.511 = 0.99413).
> **The range is widened from ±6.3% back to ±7.0%** (0.508 × 0.070 = 0.03556 → [0.472, 0.544]). The trigger
> is the one the 10-27 run pre-registered for exactly this situation: the flow-vs-cohort bracket has blown
> out from **0.002** to **0.054**, with the de-lagged member now 0.048 *below* the cohort family. I widen by
> the same 0.7 pp step the prior used and withdrew, no more: the cohort family itself remains extremely
> tight internally (L=7 span 0.00057, the tightest of the outbreak) and moved only −0.0029.
>
> *Why the cohort estimator remains the level.* Case incidence is now *decelerating* (−13.1% on the 3-point
> 7-day mean), so every contemporaneous flow CFR is biased **up** and the fixed-shift de-lagged estimator is
> hypersensitive to a single week's death-booking rhythm (it is computed on 220 deaths). D(T+L)/C(T) is
> growth-rate-invariant by construction, is computed on the full cumulative stock, and its internal scatter
> is 0.0006–0.0020. **Its −0.0029 move is the honest level signal; the flow family's ±0.05 swing is not.**

### 3.3 Signal C — count-harmonisation sweeps: direction and metric-ordering only; clock at 108 days

The 2026-07-22 event, **re-derived from the CSV this run**. Baseline from the nine non-dump flanking days
07-18…07-21 and 07-23…07-27:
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

**Sweep clock: 07-22 → 11-07 = 108 days** (9 d to 07-31 + 31 d Aug + 30 d Sep + 31 d Oct + 7 d Nov) against
a visible inter-sweep cadence of 32 / 7 / 16 days. Linear pro-rating of the last full interval would imply
108/16 × 11.40% = **76.95%** of cases and 108/16 × 18.97% = **128.05%** held-but-unprinted
[6.75 × 11.40 = 76.95; 6.75 × 18.97 = 128.0475 ✓]. **A >100% held death stock is impossible**, against a
window whose largest booking multiple is 1.177× (§3.0). **Signal C therefore contributes direction and
metric ordering only (deaths ~1.66× more under-ascertained than cases in depth) and no magnitude.** The debit
for the lengthening clock is held at −0.004 (§4.1 item 9); it is not increased, because this week the mirror
again demonstrated that held material reaches print — it **filled a blank primary-metric cell (10-30 deaths)
for the first time in the series** — which bounds the *permanent* share of the gap, and permanence is what
this file measures.

### 3.4 Signal D — within-register death recording (r_A): three favourable weeks, then a mild re-drift

Computed **at the anchor**: C = 10920, D = 5323, R = 2940.
- Resolved outcomes = 5323 + 2940 = **8263**; cases with no recorded outcome = 10920 − 8263 = **2657**;
  share = 2657/10920 = **24.331%** [10920 × 0.2433 = 2656.84; 0.16/10920 = 0.0000147 → 0.2433147 ✓].
- **The share rose for the first time in four weeks:** 25.456% → 25.462% → 25.126% → 24.619% → 24.267%
  (10-31) → **24.331% (11-07)**, i.e. **+0.064 pp** in 7 days (+0.0091 pp/day, against −0.0503 pp/day last
  week). The no-outcome stock rose 2540 → 2657 = **+4.61%** while cumulative cases rose 10467 → 10920 =
  **+4.33%** and resolved outcomes rose 7927 → 8263 = **+4.24%**. **The stock is now growing slightly faster
  than the register is clearing it.**

Under perfect outcome recording the no-outcome stock should equal the cases confirmed within the last
~(mean confirmation→outcome-recording lag) days. Cases confirmed in trailing windows to 11-07:

| trailing window (to 11-07) | cases confirmed | share of 10920 | excess over the observed 24.331% |
|---|---|---|---|
| 21 d (10-17 → 11-07) | 10920 − 9455 = 1465 | **13.416%** | **10.92 pp** |
| 28 d (10-10 → 11-07) | 10920 − 8978 = 1942 | **17.784%** | **6.55 pp** |
| 32 d (10-06 → 11-07) | 10920 − 8728 = 2192 | **20.073%** | **4.26 pp** |
| 35 d (10-03 → 11-07) | 10920 − 8544 = 2376 | **21.758%** | **2.57 pp** |
| 38 d (09-30 → 11-07) | 10920 − 8300 = 2620 | **23.993%** | **0.34 pp** |
| **~38.49 d** | **≈ 2657** | **≈ 24.331%** | **0 (vanishes)** |
| 39 d (09-29 → 11-07) | 10920 − 8224 = 2696 | **24.689%** | −0.36 pp (none) |

[10920 × 0.134158 = 1465.0 ✓; × 0.177839 = 1942.0 ✓; × 0.200733 = 2192.0 ✓; × 0.217582 = 2376.0 ✓;
× 0.239927 = 2620.0 ✓; × 0.246886 = 2696.0 ✓. The 31-day point is unavailable because 10-07 is blank; 32 d
(10-06) is used in its place and labelled.
Interpolation: (24.331 − 23.993)/(24.689 − 23.993) = 0.338/0.696 = 0.4856 → 38 + 0.49 ≈ **38.49 d**.]

**The vanishing window moved 25 → 27 → 28 → ~30.5 → ~34 → ~36.5 → ~37.45 → ~37.34 → ~38.49 days**, i.e. it
**lengthened by 1.15 d while the anchor moved +7 d** (+0.164 d/d). Last week's stationarity (−0.016 d/d) did
not hold; but the re-drift is well below the earlier rates (+0.44, +0.31, +0.15 d/d).

**Supporting quality signals, adverse on every component this week:**
- Total outcome booking 10-31 → 11-07 (7 calendar days): deaths 220 (**31.429/day**) + recoveries 116
  (**16.571/day**) = 336 = **48.000/day**, against 10-24 → 10-31 (7 d) 416 = **59.429/day** → **−19.2%**,
  against a **−9.9%** fall in confirmations. **The register is now clearing work slower than new work
  arrives.**
  *Normalisation caveat, named.* The window contains **six** report dates, not seven (11-02 absent). Per
  *report date*: outcomes 336/6 = **56.00** vs 416/7 = 59.43 → **−5.7%**; confirmations 453/6 = **75.50** vs
  503/7 = 71.86 → **+5.1%**. The per-calendar-day view (used in every prior run, and the right one for
  epidemiological flow) says −19.2%; the per-report-day view says −5.7%. The honest reading is that roughly
  two-thirds of the apparent collapse is the missing report day. **This is why §4.1 item 5 is −0.001 and not
  −0.003.**
- Composition deteriorated on both legs: recovery booking 22.00 → **16.571/day** (**−24.7%**), death booking
  37.429 → **31.429/day** (**−16.0%**). The recovery side has swung −30.5%, +35.6%, −17.5%, +10.0%,
  **−24.7%** — the falling-amplitude pattern claimed last week has not continued.
- Pooled resolved-outcome CFR ticked up (0.643749 → 0.644196) after three falls.

I therefore **hold** the unaccounted bracket at **0–8.5%** and move the working centre back to **~4.0%**
(from 3.8%), reflecting that the three-week improvement paused but did not reverse materially, and that the
largest single adverse number (−19.2%) is substantially a report-calendar artefact.

Converting to missed deaths (at 11-07, C = 10920, D = 5323), with the share of the truly-lost who died set at
25/33/45%:

| unaccounted share | count (of 10920) | died share | missed deaths | implied r_A |
|---|---|---|---|---|
| 2.0% | 218 | 25% | 55 | 5323/5378 = **0.990** [5378 − 55 = 5323 ✓] |
| 4.0% | 437 | 33% | 144 | 5323/5467 = **0.974** [5467 − 144 = 5323 ✓] |
| 8.5% | 928 | 45% | 418 | 5323/5741 = **0.927** [5741 − 418 = 5323 ✓] |

*Cross-check that the register does not force a loss (the formal pending-vs-lost guard).* At
`CFR_obs` = 0.508, expected eventual deaths among the 10920 confirmed by 11-07 = 10920 × 0.508 = **5547**
[10920 × 0.5 = 5460; 10920 × 0.008 = 87.36; sum = 5547.36 ✓] (recorded 5323 = 95.96%), and expected eventual
recoveries = 10920 − 5547 = **5373** (recorded 2940 = 54.72%); pending = (5547 − 5323) + (5373 − 2940) =
224 + 2433 = **2657** = exactly the observed no-outcome stock ✓. **The ~36-death shortfall that §3.1's
de-lagged flow estimator detected is wholly inside this 224-death pending allowance** — which is precisely
the guard the task requires against reading *delay* as underreporting, and it passes exactly at the anchor.

> **r_A ("within-register death recording") bracket 0.927–0.990, adopted centre 0.963** (prior 0.964,
> bracket 0.927–0.990). Placement rule unchanged: ~0.011 below the working point (0.974 − 0.011 = 0.963) and
> ~0.006 above the bracket midpoint ((0.927 + 0.990)/2 = 0.9585; 0.9585 + 0.006 = 0.9645) → average 0.9638 →
> **0.963**. The prior's pre-registered test (e) required the no-outcome share **below 24% with outcome
> booking positive** before r_A could go to 0.967; the share **rose** to 24.331% and booking fell, so the
> test fails on both clauses and the standing rule governs. The move is **−0.001**, the same step size, in
> the opposite direction, as the last three weeks.

### 3.5 Signal E — the suspected-death channel (deaths only), now dark for **119 days**

`national_cumulative_suspected_deaths` stops at **2026-07-11, value 91**. Because the reported metric is
**confirmed** deaths only, probable Ebola deaths are structurally excluded from the numerator forever unless
a swab is obtained. The column is **non-monotone** (131, 148, 160, 176, 220, 223, 238, 246, 223, 236, … then
64, 49, 54, 35, …), so despite its name it is a periodic count and admits two readings. Both re-computed from
the CSV this run:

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
this week, of **opposite** sign:
- The channel is 7 days darker still (**119 days**) — adverse, and un-narrowable.
- The extrapolation stretch from the frozen July calibration **narrowed sharply** to 31.429/24.0 =
  **1.310×** (1.560× last week) — favourable, because the current death flow has moved substantially back
  toward the regime in which the July calibration was taken. Track: 1.600, 1.797, 1.396, 1.172, 1.243,
  1.333, 1.385, 1.660, 1.560, **1.310** — the closest to the calibration regime since early September.

> **r_B held at 0.807** (prior 0.807, held). Named judgement: the stretch narrowing is the larger of the two
> moves in token terms, but it is an argument about how far the July calibration is being extrapolated —
> i.e. about **uncertainty** — not about the level, exactly as the staleness argument is. A channel that
> published nothing new should not move the level in either direction. What the narrowing *does* buy is that
> the bracket is **not widened** despite seven more dark days. r_B remains the **widest single input** to the
> deaths interval (0.690–0.941, span **0.251**) and the single largest reason the deaths low tail is long.

### 3.6 Signal F — capacity / isolation: the bottleneck signature **returns**

`national_suspected_cases_in_isolation`, at and around the anchor (11-03 … 11-06 mirror-sourced; 11-07
parser-sourced; 11-02 absent):

| date | isolation stock | cases in prior 7 d | suspects isolated per weekly confirmed case | check |
|---|---|---|---|---|
| 10-31 (prior anchor) | 980 | 503 | 1.948 | 503 × 1.94831 = 980.0 ✓ |
| 11-01 | 961 | 472 | 2.036 | 472 × 2.03602 = 961.0 ✓ |
| 11-03 | 1056 | 475 | 2.223 | 475 × 2.22316 = 1056.0 ✓ |
| 11-04 | 1026 | 467 | 2.197 | 467 × 2.19700 = 1026.0 ✓ |
| 11-05 | 1020 | 452 | **2.257** | 452 × 2.25664 = 1020.0 ✓ |
| 11-06 | 1016 | 464 | **2.190** | 464 × 2.18966 = 1016.0 ✓ |
| **11-07 (anchor)** | **1010** | **453** | **2.230** | 453 × 2.22958 = 1010.0 ✓ |

Three-point mean at the anchor (11-05, 11-06, 11-07) = (2.25664 + 2.18966 + 2.22958)/3 = 6.67588/3 =
**2.2253**, against last week's **1.956** → **+13.8%** [1.956 × 1.13768 = 2.2253 ✓]. **This is back above the
2.2 trigger.** Absolute stock, three-point = (1020 + 1016 + 1010)/3 = 3046/3 = **1015.33**, against 1027.67
→ **−1.2%** [1027.67 × 0.98799 = 1015.33 ✓].

**Throughput signal (confirmations per unit of isolation stock), 7-day cases ÷ same-day stock:** 11-05,
452/1020 = **0.443137**; 11-06, 464/1016 = **0.456693**; 11-07, 453/1010 = **0.448515** [1020 × 0.443137 =
452.0 ✓; 1016 × 0.456693 = 464.0 ✓; 1010 × 0.448515 = 453.0 ✓]. Three-point mean
(0.443137 + 0.456693 + 0.448515)/3 = 1.348345/3 = **0.449448**, against 0.512038 last week → **−12.2%**
[0.512038 × 0.87776 = 0.449448 ✓].

**Reading — the escalation's trigger is re-crossed and last week's partial reversal is withdrawn.** The
2026-10-13 threshold is "stock above ~1000 **with the per-case ratio above ~2.2**". The 3-point stock is
**1015.33** and the ratio is **2.2253**: **both clauses now hold**. The prior's pre-registered test (c)
required stock **below** ~1000 *and* throughput **above** ~0.52 to complete the reversal; the data moved the
other way on both. I therefore **restore the full debit −0.004** (§4.1 item 6) and **withdraw the half ratio
notch** restored last week (§4.2). Note the mechanism: the stock barely moved (−1.2%) — the ratio rose
because *confirmations fell 13.1%*. A queue of ~1010–1056 suspects held against ~453 weekly confirmations is
a larger unconfirmed reservoir per confirmed case than last week.

**The investigation-queue channel is dark for 95 days** (13393 at 08-04). Computing it against the anchor
gives 13393/10920 = 1.226, an **artefact** of a frozen numerator over a growing denominator, not evidence.
Last measured queue growth: 12010 (07-25) → 14673 (08-05) = +2663/11 d = **+242.1/day**; extrapolated 95 days
from 08-04 gives 13393 + 95 × 242.1 = 13393 + 23000 = **36393** (used only for the feasibility check in §4.4,
flagged as extrapolation, not observation).

### 3.7 Signal G — reporting-system state, net

Positives — **the strongest provenance week of the outbreak**: the mirror advanced **10-29 → 11-06** (8 days)
and **confirmed the previously parser-only anchor 10-31 (10467/5103) exactly** (10-31 left
`insp_gap_fallbacks`, no conflict recorded), the **fourth** consecutive vindication of the direct parser;
the mirror **filled a previously blank primary-metric cell for the first time in the series** (10-30 deaths
= 5058) and in doing so **confirmed the combiner's rejection of the corrupt 5372**, restoring a cohort to
every diagnostic family; the anchor is now only **one** day beyond the mirror (was two, then three); the
series extended six dated rows; no published value was withdrawn or revised.

Negatives: **a whole report date (11-02) is absent from the series**; **a new parser–mirror conflict at
11-06** (cases 10879 vs 10878, recovered 2935 vs 2919 — rendering-level, github retained); **10-07 and 10-08
remain blank** on cases and deaths with the mirror a month past them; **10-15, 10-20, 10-22 and 10-23 remain
permanently parser-only** (four, unchanged); **no republication/correction event for a fifth week**;
`suspected deaths` **119 days** dark; `suspected cases` / investigation queue **95 days** dark; the
harmonisation clock is at **108 days**; and on the epidemiological side the **isolation bottleneck returned**
and **register throughput fell**.

Net: **pipeline provenance is the best it has been and resolved both of last week's open questions in the
favourable direction; surveillance throughput deteriorated.** The two roughly offset for the *median*, which
moves −0.003, and the provenance gains justify a small further narrowing of the deaths width while the
case-side deterioration justifies holding the cases width.

### 3.8 Signal H — what this repository cannot measure (widen only, never shift)

`Grep` across `data/` for `burial|community.?death|abscond|M23|refus|turnaround|distrust|vaccin|insecur|
probable|case.?fatality|contact.?trac` (case-insensitive) returns **0 matches in 0 files**, re-checked this
week. The task lists community-death share and unsafe burials, contact-follow-up gaps, suspected cases never
tested, and care-seeking/access barriers (distrust, mild presentation, abscondments, insecurity/access gaps)
among the signals to triangulate. For DRC **this repository contains no measurement of any of them**:

| task signal | in-repo measurement for DRC? | handled how |
|---|---|---|
| observed vs expected CFR | **yes** — §3.1, §3.2, §4.2 | drives both medians |
| deaths among recent cases not yet occurred/reported (delay guard) | **yes** — §3.4 cross-check, which absorbs §3.1's 36-death shortfall | prevents delay being read as underreporting |
| community-death share / unsafe burials | **no** | widen; deaths low tail |
| contact-follow-up gaps | **no for DRC** (Uganda's 821/831 = 98.8% is a *Uganda* figure and is not transferred) | widen |
| suspected cases never tested | **partial only** — queue 95 days stale; isolation stock live but is a queue, not an outcome | feasibility (§4.4) and §3.6 direction; caps the case low tail |
| care-seeking / access barriers, abscondments, insecurity | **no** | widen; both low tails |
| count harmonisation | **yes** — §3.3, but direction/ordering only | sets r_d > r_c ordering |
| lab turnaround | **no** — still the single most-missed field; §3.6's throughput fall is the closest proxy and is indirect | widen |

Because the unmeasured channels all point the same way (more loss), the deaths distribution keeps a **longer
low tail than high tail**.

---

## 4. Combining into ONE distribution per metric

### 4.1 Deaths

| # | channel / signal | in-repo basis | implied factor or push |
|---|---|---|---|
| **A** | deaths of confirmed cases never recorded | no-outcome-share test at the anchor, bracket 0–8.5% of cases, working centre 4.0%, × 25–45% dying (§3.4) | r_A ≈ 0.927–0.990, centre **0.963** |
| **B** | deaths of people never confirmed as cases | suspected-death pool, stock and flow readings (§3.5); July-calibration stretch now **1.310×** | r_B ≈ 0.690–0.941, centre **0.807** |
| 1 | anchor **3 days** old; series extended 6 dated rows; anchor **1** day beyond the mirror (was 2); no value withdrawn or revised (§1.1, §3.7) | timeliness best of the outbreak, but one report date absent | **+0.003** (held) |
| 2 | **mirror advanced to 11-06 and confirmed the previously parser-only anchor 10-31 (10467/5103) exactly**; fourth consecutive vindication (§1.1) | the prior's pre-registered test (a), which specified **~+0.002** for exactly this outcome | **+0.002** (honouring the pre-registration) |
| 3 | the mirror's 8-day advance **filled a previously blank primary-metric cell (10-30 deaths = 5058)** — the first time in the series that a blank was converted to data (§1.1) | delay-not-loss evidence **strengthened**, not merely renewed: a cell that had been dark for a week was recovered | **+0.002** (was +0.001) |
| 4 | **10-07/10-08 still blank** with the mirror a month past them; **10-15, 10-20, 10-22, 10-23 still parser-only** (four, unchanged); **plus a brand-new absent date, 11-02** (§1.1) | the permanent-gap pattern neither hardened (no new mirror skips; 10-30 and 10-31 were *filled*) nor cleared (a whole date vanished) | **−0.005** (held) |
| 5 | no-outcome share rose for the first time in four weeks (24.267% → 24.331%); vanishing window lengthened ~1.15 d, losing last week's stationarity; outcome booking **−19.2%** per calendar day against confirmations −9.9% — but only **−5.7%** per *report date*, the window having six (§3.4) | the headline register diagnostic paused and reversed slightly; the largest adverse number is substantially a report-calendar artefact | **−0.001** (was +0.002) |
| 6 | isolation 3-point stock **1015.33** (−1.2%), per-case ratio **2.2253** (+13.8%, **back above the 2.2 trigger**), throughput **0.449** (−12.2%) (§3.6) | both clauses of the 10-13 escalation threshold hold again; the prior's test (c) moved the wrong way on both | **−0.004** (was −0.002): partial reversal withdrawn |
| 7 | L-scan reversed, falling a near-uniform −0.0025/−0.0030; L=6→L=8 spread **0.006532** vs mechanical **0.006058**, residual **+0.000474** against last week's −0.000507 — same magnitude, opposite sign (§3.2) | residual oscillating around zero; no lag-length signal | **0.000** (held) |
| 8 | suspected-death indicator dark **119 days** (was 112); stretch 1.560× → **1.310×** (§3.5) | weaker death channel, un-narrowable; the sharp stretch improvement offsets the extra dark days and buys a non-widened bracket | **−0.003** (held) |
| 9 | harmonisation sweeps: **108 days** since 07-22 (was 101); linear model implies an impossible 128% held death stock; no dump in the window (max 1.177×) (§3.3) | direction and metric ordering only | **−0.004** (held) |
| 10 | **no new correction event for a fifth week** (`outdated_INSP_reports.csv` unchanged, newest **33 days** old) (§1.1) | too stale to earn credit | **0.000** (held) |
| 11 | **NEW context: the de-lagged flow CFR fell to 0.4607**, implying ~36 fewer deaths booked in the last 7 days than the lagged case cohort predicts; but **every** register flow fell (recoveries −24.7%, confirmations −9.9%) and the §3.4 guard shows the whole shortfall (224 pending deaths) is absorbable as delay (§3.1, §3.4) | a one-week death-booking shortfall inside a system-wide booking slowdown is delay, not permanent loss; the repo cannot distinguish it from a genuine lethality fall | **0.000** to the median — carried entirely as **width** via the `CFR_obs` range (±6.3% → ±7.0%) |
| 12 | **the 10-30 parse corruption is resolved**: the mirror supplied **5058** ∈ (5026, 5103), confirming the combiner's rejection of 5372 was correct — exactly as the prior's test (b) pre-specified; a new but **rendering-level** conflict appeared at 11-06 (1 case, 16 recoveries) (§1.1) | the prior's test (b) fires favourably: reduce from −0.002 to −0.001; the residual −0.001 is for the fact that the parse channel *can* corrupt and still supplies the anchor | **−0.001** (was −0.002) |
| — | community-death share, unsafe burials, insecurity, lab turnaround, DRC contact follow-up, care-seeking barriers, suspected-never-tested (§3.8) | **not in repo** | widen only |

**The oscillation-damping rule (carried over).** I credit at **half weight** any directional item whose sign
flipped relative to the previous run *and* which rests on a single weekly diagnostic that has demonstrably
oscillated. **Item 5 qualifies** (the no-outcome/booking family has now gone +, +, +, − and the recovery leg
has swung −30.5%, +35.6%, −17.5%, +10.0%, −24.7%): an undamped reading of this week's register data would
be about −0.003; damped and additionally corrected for the six-report-day window, it is set at **−0.001**.
Item 6's reversal is not damped: it is governed by a pre-registered threshold that was re-crossed on **both**
clauses, and its driver (a 13.1% fall in confirmations against a flat queue) is directly observed. Items 2,
3, 12 rest on pre-registered tests that fired; items 1, 4 on directly observed provenance facts.

**Arithmetic.** Naive independent product of the two measurable channels:
0.963 × 0.807 = **0.777141** [0.963 × 0.8 = 0.770400; 0.963 × 0.007 = 0.006741; sum = 0.777141 ✓].
That double-counts, because part of the suspected-death pool consists of already-confirmed cases' deaths
(channel A material). The standing overlap credit is **+0.041 at a channel-A loss centre of 4.0%**, scaled
proportionally to this week's loss centre 1 − 0.963 = **3.7%**: 0.041 × (3.7/4.0) = 0.041 × 0.925 =
**0.037925 → +0.038**.
0.777141 + 0.038 = **0.815141**.
Net the directional items:
+0.003 + 0.002 + 0.002 − 0.005 − 0.001 − 0.004 + 0.000 − 0.003 − 0.004 + 0.000 + 0.000 − 0.001 = **−0.011**
[running: 0.003; +0.002 = 0.005; +0.002 = 0.007; −0.005 = 0.002; −0.001 = 0.001; −0.004 = −0.003;
+0.000 = −0.003; −0.003 = −0.006; −0.004 = −0.010; +0.000 = −0.010; +0.000 = −0.010; −0.001 = −0.011 ✓].
0.815141 − 0.011 = **0.804141** → **0.804** at 3 dp.

**Rounding judgement (named).** The computed value 0.804141 rounds naturally to **0.804**. No conservatism
toward the prior is applied. Adopted **r_d = 0.804**.

*Reconciliation with last week:* product **−0.000807** (0.777141 vs 0.777948, from r_A −0.001 with r_B held),
overlap **+0.001** (0.038 vs 0.037, because more channel-A material remains to de-double-count), directional
**−0.003** (−0.011 vs −0.008) → net **−0.002807**, i.e. 0.806948 → 0.804141 ✓.

> **DRC deaths: reporting rate r_d median 0.804; 90% [0.643, 0.917].** Factor median **1.24**, 90%
> [1.09, 1.56]. (Prior 0.807 / 1.24, 90% [0.645, 0.921].) The median falls **−0.003**: the week's provenance
> gains (anchor one day from the mirror, fourth vindication, a blank cell recovered, the parse corruption
> resolved in favour of the rejection) are outweighed by the return of the isolation bottleneck above its
> trigger and the pause in the register's improvement. **The interval narrows by 0.002:** 90% width 0.276 →
> **0.274**, low tail 0.162 → **0.161**, high tail 0.114 → **0.113** (tails held at the standing 0.587/0.413
> split: 0.274 × 0.587 = 0.1608 → 0.161; 0.274 × 0.413 = 0.1132 → 0.113; 0.161 + 0.113 = 0.274 ✓). The
> prior pre-registered a narrowing to ~0.270 on test (a); I take **only part of it**, because a genuinely
> new instability appeared in the same week — the flow-vs-cohort CFR bracket blew out from 0.002 to 0.054
> (§3.1) — and because the register diagnostics turned. Taking the full pre-registered narrowing while a
> fresh instability was live would be mechanical. The low tail stays longer than the high tail for the
> unmeasurable channels of §3.8. The high tail is checked against the joint-accounting floor in §4.4, where
> it is **comfortably non-binding** (binding point ≈ 0.936 against hi90 = 0.917, now 0.019 inside).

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
relative to deaths. Prior runs: 0.727, 0.727, 0.726, 0.728, 0.725, 0.725.

| direction | evidence this week | strength |
|---|---|---|
| **down** (cases worse relative to deaths) | the isolation bottleneck **returned above its trigger**: per-case ratio **2.2253** (+13.8%), throughput **−12.2%**, driven by confirmations falling 13.1% against a flat queue (§3.6) | **moderate**: the one mechanism in the repo that hits *cases* specifically has re-tightened, and the queue per confirmed case is the second-highest of the outbreak |
| **up** (cases better) | the lag-invariant cohort L-scan **fell** at all three lags (L=7 0.511793 → **0.508892**, −0.57%), reversing two weeks of rises | **moderate**: at constant `p_true` a falling `CFR_obs` raises the ratio; and because the estimator is growth-invariant, the fall is a genuine level move, not an artefact |
| **neutral / discounted** | 3-point 7-day flow CFR 0.5149 (+3.1% restated); de-lagged flow **0.4607** (−10%); 7-day incremental 0.4857; 14-day smoothed −1.6%; crude CFR fell for the first time | **weak**: under *decelerating* case incidence every contemporaneous flow reading is mechanically biased *up*, and the de-lagged member is computed on one week's 220 deaths; the family's 0.054 internal spread disqualifies it as a level estimator |
| **up** | mirror vindicated the anchor a fourth time; a blank primary cell recovered; the parse corruption resolved | **weak**: register/pipeline facts, not case-ascertainment findings |

> **Judgement: ratio 0.725 → 0.726 — a half-pass-through step up, partly given back by re-imposing the
> Signal F notch.**
> *Step 1, the standing half-pass-through rule.* `CFR_obs` fell 0.511 → 0.508. `p_true` is a slow-moving
> population quantity: it can drift with treatment access and the infected age/comorbidity mix, but not
> materially in seven days. Holding **p_true** fixed at 0.370475 forces the ratio to 0.370475/0.508 =
> **0.729281** [0.508 × 0.729281 = 0.370475 ✓]; holding the **ratio** fixed at 0.725 forces p_true down to
> 0.508 × 0.725 = **0.368300**. Half pass-through: (0.725 + 0.729281)/2 = 1.454281/2 = 0.7271405 →
> **0.727**.
> *Step 2, withdraw last week's half-restoration of the Signal F notch.* The 10-27 run cut the ratio
> 0.727 → 0.725 (a 0.002 notch) for the isolation/throughput bottleneck; the 11-03 run restored half of it
> (+0.001) because the per-case ratio had fallen below 2.2. **This week the ratio is 2.2253, back above the
> trigger, and throughput fell 12.2%** — the condition for the restoration has lapsed, so the restoration is
> withdrawn: 0.727 − 0.001 = **0.726**.
> **The prior's ratio test (d) did not fire — and its premise was refuted.** Test (d) required the L=7
> cohort CFR to rise a **third** consecutive week above ~0.515, in which case `p_true` would move with it on
> **full** pass-through. L=7 **fell** to 0.508892. The two-week rise was therefore not an established level
> trend, which vindicates the half-pass-through caution and retires uncertainty 5 of the prior.

p_true = CFR_obs × ratio = 0.508 × 0.726 = **0.368808**
[0.5 × 0.726 = 0.363000; 0.008 × 0.726 = 0.005808; sum = 0.368808 ✓]. (Prior 0.370475 → **−0.001667**, a
0.45% move: again the point of the half-pass-through rule — a seven-day move in `CFR_obs` moves a structural
population parameter by less than half as much.)

r_c = r_d × ratio = 0.804 × 0.726 = **0.583704**
[0.8 × 0.726 = 0.580800; 0.004 × 0.726 = 0.002904; sum = 0.583704 ✓].
Equivalently via the identity: r_c = 0.804 × 0.368808 / 0.508 = 0.296522/0.508 = **0.583704**
[0.8 × 0.368808 = 0.295046; 0.004 × 0.368808 = 0.001475; sum = 0.296521; 0.508 × 0.583704 = 0.296522 ✓].
Exact agreement. Adopted **r_c = 0.584**.

Sensitivity to `p_true`, holding r_d = 0.804 and CFR_obs = 0.508:

| p_true | r_c = 0.804·p_true/0.508 | factor |
|---|---|---|
| 0.30 | 0.241200/0.508 = **0.475** | 2.11 |
| 0.35 | 0.281400/0.508 = **0.554** | 1.81 |
| **0.368808** | **0.584** | **1.71** |
| 0.45 | 0.361800/0.508 = **0.712** | 1.40 |
| 0.508 | **0.804** | 1.24 |

[0.508 × 0.474803 = 0.241200 ✓; 0.508 × 0.553937 = 0.281400 ✓; 0.508 × 0.712205 = 0.361800 ✓]

Sensitivity to `CFR_obs`, holding r_d = 0.804 and p_true = 0.368808 (numerator 0.296522):
CFR_obs = 0.472 → r_c = 0.296522/0.472 = **0.628** (factor 1.59); CFR_obs = 0.544 → r_c = **0.545**
(factor 1.83). [0.472 × 0.628224 = 0.296522 ✓; 0.544 × 0.545077 = 0.296522 ✓] Span **0.083**, against
0.073 last week — the widened `CFR_obs` range is the main reason the cases width is not narrowed.

Adopted median **r_c = 0.584** — a care/access multiplier of 0.368808/0.100 = **3.69×** over the Uganda
benchmark CFR (3.70× last week), and 0.368808/0.508 = **0.726** of DRC's own confirmed-case CFR. Both sit
strictly inside the bracket set by the two in-repo anchors.

> **DRC cases: reporting rate r_c median 0.584; 90% [0.391, 0.777].** Factor median **1.71**, 90%
> [1.29, 2.56]. (Prior 0.585 / 1.71, 90% [0.392, 0.777].) The **−0.001** on the median nets the r_d flow-
> through (−0.003 × 0.726 = −0.002178) against the +0.001 ratio step (0.807 × 0.001 ≈ +0.000807)
> [0.807 × 0.725 = 0.585075; 0.804 × 0.726 = 0.583704; difference −0.001371 ✓, which rounds 0.585 → 0.584].
> 90% width **held at 0.386**, symmetric (tails 0.193 each): the 0.002 of deaths narrowing that would flow
> through is exactly offset by the re-widened `CFR_obs` range (±6.3% → ±7.0%, which alone widens the
> CFR-sensitivity span from 0.073 to 0.083) and by the re-tightened isolation queue, which enlarges the
> unconfirmed reservoir that sets the low tail. The dominant uncertainty — `p_true` between two bracketing
> in-repo anchors — remains roughly symmetric in r_c space; the low tail is separately capped by the
> queue-feasibility check (§4.4).

### 4.3 Why cases and deaths differ, justified from the evidence

The missing cases are overwhelmingly **mild-to-moderate infections that never seek care, never generate an
alert, and survive** — invisible by construction, and entirely outside any channel this repository measures.
A death produces a body and a burial, and in this response is actively hunted: the **direct in-repo proof**
is the 07-22 sweep, which recovered material **1.66× deeper in deaths than in cases** proportionally (18.97%
vs 11.40% of pre-event cumulative) with an internal batch CFR of **0.678** against a running 0.4945
(**1.37×** more death-heavy). The system retrospectively recovers missed deaths and publication gaps — this
week it recovered a blank **death** cell (10-30 = 5058) and corrected a corrupt parse of the same cell — and
it does **not** retrospectively recover missed mild cases. Hence r_d > r_c by a wide margin throughout.

**This week the live case-side mechanism strengthened again.** The isolation/throughput signature (§3.6) is
back above its trigger: ~1010–1056 suspects held against ~453 weekly confirmations (ratio 2.2253) with
throughput down 12.2%. That reservoir of potentially unconfirmed infection has **no death-side counterpart**:
there is no queue of bodies awaiting classification in this repository, and the one death-side queue there
ever was (suspected deaths) has been dark for 119 days and is handled separately as r_B.

This week: **r_d − r_c = 0.804 − 0.584 = 0.220** (prior 0.222), and r_d/r_c = 0.804/0.584 = **1.376712** ≈
CFR_obs/p_true = 0.508/0.368808 = **1.377412** [0.368808 × 1.377412 = 0.508000 ✓; the 0.05% discrepancy is
the 3-dp rounding of r_c, which is exactly 0.583704 ✓]. The gap is stable in both absolute and ratio terms
for a third week, which is what one expects of a structural differential.

Second, independent reason the two differ in *interval shape*: the deaths distribution has two separately
estimable channels (r_A, r_B) whose pessimistic combination is bounded below by in-repo arithmetic and whose
optimistic combination is bounded above by the p_m floor (§4.4), so it is left-skewed (tails 0.161/0.113);
the cases distribution rests on a single unmeasurable parameter (`p_true`) that is symmetric between its two
in-repo anchors, so it is symmetric (tails 0.193/0.193) and much wider.

### 4.4 Joint-accounting check — does the pair hang together mechanistically?

Write true deaths = confirmed deaths + (unrecorded deaths of confirmed cases, U) + (deaths among
never-confirmed cases, p_m × M_c), where M_c = C_rep(1/r_c − 1). At the anchor C_rep = 10920, D_rep = 5323.

- **At the medians:** C_true = 10920/0.584 = **18699** [0.584 × 18699 = 10920.2 ✓, since 0.584 × 18000 =
  10512 and 0.584 × 699 = 408.22]; M_c = 18699 − 10920 = **7779**. D_true = 5323/0.804 = **6621**
  [0.804 × 6621 = 5323.28 ✓], missed deaths = 1298. With r_A = 0.963, U = 5323(1/0.963 − 1) =
  5323 × 0.0384216 = **205** [5323/0.963 = 5527.5; 5527.5 − 5323 = 204.5 ✓], leaving 1298 − 205 = 1093
  deaths among 7779 missed cases → **p_m = 1093/7779 = 0.1405** [7779 × 0.1405 = 1092.95 ✓]. A ~14.1%
  fatality among a never-detected stratum (mostly mild survivors plus a minority of unswabbed community
  deaths) is coherent and sits above the Uganda treated-cohort 0.100. Prior runs: 0.137, 0.130, 0.128,
  0.128, 0.1235, 0.1345, 0.1274, 0.1362, 0.1386 — **0.1405 is in family**, at its top, and the upward creep
  (0.1362, 0.1386, 0.1405) is flagged as uncertainty 6 below.
- **At the pessimistic tail** (r_c 0.391, r_d 0.643, r_A 0.927): C_true = 10920/0.391 = **27928**
  [0.391 × 27928 = 10919.85 ✓], M_c = **17008**; D_true = 5323/0.643 = **8278** [0.643 × 8278 = 5322.75 ✓],
  missed deaths 2955; U = 5323 × (0.073/0.927) = 5323 × 0.0787487 = **419** [5323/0.927 = 5742.2;
  − 5323 = 419.2 ✓], leaving 2536/17008 → p_m = **0.1491** [17008 × 0.1491 = 2535.9 ✓]. Coherent and
  appropriately above the median p_m.
- **At the optimistic tail** (r_c 0.777, r_d 0.917, r_A 0.990): C_true = 10920/0.777 = **14054**
  [0.777 × 14054 = 10919.96 ✓], M_c = **3134**; D_true = 5323/0.917 = **5805** [0.917 × 5805 = 5323.19 ✓],
  missed deaths 482; U = 5323 × (0.010/0.990) = 5323 × 0.0101010 = **54**, leaving 428/3134 → p_m =
  **0.1366** [3134 × 0.1366 = 428.1 ✓]. Comfortably above the in-repo floor 0.100.
  *Where would the floor bind?* Set p_m = 0.100 → deaths among missed cases = 0.100 × 3134 = **313**;
  plus U = 54 → missed deaths 367 → D_true = 5323 + 367 = 5690 → r_d = 5323/5690 = **0.9355**
  [5690 × 0.9355 = 5323.0 ✓]. The binding point is r_d hi90 ≈ **0.936**, and this week's **0.917 sits 0.019
  inside it** (last week 0.015 inside). The floor is **not** binding this run.
- **Consistency of `p_true` with the corrected totals:** D_true/C_true = 6621/18699 = **0.354086**
  [18699 × 0.354 = 6619.4; +1.6/18699 = 0.0000856 ✓]; multiplied by the censoring ratio CFR_obs/crude =
  0.508/0.487454 = **1.042150** [0.487454 × 1.04215 = 0.487454 + 0.019498 + 0.001048 = 0.508000 ✓] gives
  0.354086 × 1.042150 = 0.354086 + 0.014163 + 0.000761 = **0.369010** ≈ the adopted p_true **0.368808**
  (to 0.0002) ✓. The corrected totals and the CFR-gap identity are mutually consistent.
- **Feasibility against the pending pool (the main brake on the low tail):** 7779 missed cases against the
  last *published* queue of 13393 (08-04) = **58.1%** [13393 × 0.581 = 7781 ✓]; against the extrapolated
  queue at the anchor (36393, §3.6) = **21.4%** [36393 × 0.214 = 7788; exactly 7779/36393 = 0.21375 ✓]. At
  the 5th percentile (r_c 0.391): 17008/36393 = **46.7%** [36393 × 0.467 = 16996 ✓]; at the 95th
  (r_c 0.777): 3134/36393 = **8.6%**. Roughly a fifth of a pool under active investigation being genuine
  unconfirmed Ebola is plausible; **half is a real stretch — which is why lo90 sits at 0.391 and not
  lower.** The largest group of missed cases (mild infections that never generate an alert) never enters
  the pool at all, which is what makes the median feasible. *Qualitative corroboration:* the live isolation
  stock rose from 980 (10-31) to 1010 (11-07) while weekly confirmations fell 13.1% — consistent with a
  modestly *larger* unconfirmed pool than last week, which is why lo90 moved **down** 0.392 → 0.391 rather
  than up.

### 4.5 Quantile construction — how the 19 CSV columns were produced

One distribution per metric for the **reporting rate**; the other two quantities are exact monotone
transforms (`underreporting_rate` = 1 − r with the bounds swapped; `underreporting_factor` = 1/r with the
bounds swapped).

Each reporting-rate distribution is a two-piece normal on the median, with each side's scale fixed by its
90% bound: σ = (tail width)/1.6449. Standard-normal z-values used: 1.6449 (5/95), 1.2816 (10/90), 1.0364
(15/85), 0.8416 (20/80), 0.6745 (25/75), 0.5244 (30/70), 0.3853 (35/65), 0.2533 (40/60), 0.1257 (45/55).

**Deaths:** m = 0.804; lower tail 0.161 → σ_L = 0.161/1.6449 = **0.097878**
[1.6449 × 0.0978 = 0.1608712; 1.6449 × 0.000078 = 0.0001283; sum = 0.1609995 ≈ 0.161 ✓]; upper tail 0.113 →
σ_U = 0.113/1.6449 = **0.068697** [1.6449 × 0.0686 = 0.1128401; 1.6449 × 0.000097 = 0.0001596;
sum = 0.1129997 ≈ 0.113 ✓].

Lower offsets (subtracted from 0.804), each worked by hand:
- 1.2816 σ_L = 0.097878 + 0.097878×0.28 (=0.0274058) + 0.097878×0.0016 (=0.0001566) = **0.1254404**
  → 0.804 − 0.125440 = 0.678560 → **0.679**
- 1.0364 σ_L = 0.097878 + 0.097878×0.0364 (=0.0035628) = **0.1014408** → 0.702559 → **0.703**
- 0.8416 σ_L = 0.0783024 + 0.0039151 + 0.0001566 = **0.0823741** → 0.721626 → **0.722**
- 0.6745 σ_L = 0.0587268 + 0.0068515 + 0.0003915 + 0.0000489 = **0.0660187** → 0.737981 → **0.738**
- 0.5244 σ_L = 0.0489390 + 0.0019576 + 0.0003915 + 0.0000392 = **0.0513273** → 0.752673 → **0.753**
- 0.3853 σ_L = 0.0293634 + 0.0078302 + 0.0004894 + 0.0000294 = **0.0377124** → 0.766288 → **0.766**
- 0.2533 σ_L = 0.0244695 + 0.0002936 + 0.0000294 = **0.0247925** → 0.779207 → **0.779**
- 0.1257 σ_L = 0.0097878 + 0.0019576 + 0.0004894 + 0.0000685 = **0.0123033** → 0.791697 → **0.792**
- 1.6449 σ_L = 0.161 → **0.643**

Upper offsets (added to 0.804):
- 0.1257 σ_U = 0.0068697 + 0.0013739 + 0.0003435 + 0.0000481 = **0.0086352** → 0.812635 → **0.813**
- 0.2533 σ_U = 0.0171743 + 0.0002061 + 0.0000206 = **0.0174010** → 0.821401 → **0.821**
- 0.3853 σ_U = 0.0206091 + 0.0054958 + 0.0003435 + 0.0000206 = **0.0264690** → 0.830469 → **0.830**
- 0.5244 σ_U = 0.0343485 + 0.0013739 + 0.0002748 + 0.0000275 = **0.0360247** → 0.840025 → **0.840**
- 0.6745 σ_U = 0.0412182 + 0.0048088 + 0.0002748 + 0.0000343 = **0.0463361** → 0.850336 → **0.850**
- 0.8416 σ_U = 0.0549576 + 0.0027479 + 0.0001099 = **0.0578154** → 0.861815 → **0.862**
- 1.0364 σ_U = 0.068697 + 0.0025006 = **0.0711976** → 0.875198 → **0.875**
- 1.2816 σ_U = 0.068697 + 0.0192352 + 0.0001099 = **0.0880421** → 0.892042 → **0.892**
- 1.6449 σ_U = 0.113 → **0.917**

**Cases:** m = 0.584, symmetric with tail 0.193 → σ = 0.193/1.6449 = **0.117332**
[1.6449 × 0.117 = 0.1924533; 1.6449 × 0.000332 = 0.0005461; sum = 0.1929994 ≈ 0.193 ✓]. Offsets and the
resulting lo/hi pairs:
- 1.2816σ = 0.117332 + 0.0328530 + 0.0001877 = **0.1503727** → 0.433627 / 0.734373 → **0.434 / 0.734**
- 1.0364σ = 0.117332 + 0.0042709 = **0.1216029** → 0.462397 / 0.705603 → **0.462 / 0.706**
- 0.8416σ = 0.0938656 + 0.0046933 + 0.0001877 = **0.0987466** → 0.485253 / 0.682747 → **0.485 / 0.683**
- 0.6745σ = 0.0703992 + 0.0082132 + 0.0004693 + 0.0000587 = **0.0791404** → 0.504860 / 0.663140 →
  **0.505 / 0.663**
- 0.5244σ = 0.0586660 + 0.0023466 + 0.0004693 + 0.0000469 = **0.0615288** → 0.522471 / 0.645529 →
  **0.522 / 0.646**
- 0.3853σ = 0.0351996 + 0.0093866 + 0.0005867 + 0.0000352 = **0.0452081** → 0.538792 / 0.629208 →
  **0.539 / 0.629**
- 0.2533σ = 0.0293330 + 0.0003520 + 0.0000352 = **0.0297202** → 0.554280 / 0.613720 → **0.554 / 0.614**
- 0.1257σ = 0.0117332 + 0.0023466 + 0.0005867 + 0.0000821 = **0.0147486** → 0.569251 / 0.598749 →
  **0.569 / 0.599**
- 1.6449σ = 0.193 → **0.391 / 0.777**

Factor values, each computed by hand as 1/r — **deaths**: 1/0.917 = 1.09051 → 1.09; 1/0.892 = 1.12108 →
1.12; 1/0.875 = 1.14286 → 1.14; 1/0.862 = 1.16009 → 1.16; 1/0.850 = 1.17647 → 1.18; 1/0.840 = 1.19048 →
1.19; 1/0.830 = 1.20482 → 1.20; 1/0.821 = 1.21803 → 1.22; 1/0.813 = 1.23001 → 1.23; 1/0.804 = 1.24378 →
1.24; 1/0.792 = 1.26263 → 1.26; 1/0.779 = 1.28370 → 1.28; 1/0.766 = 1.30548 → 1.31; 1/0.753 = 1.32802 →
1.33; 1/0.738 = 1.35501 → 1.36; 1/0.722 = 1.38504 → 1.39; 1/0.703 = 1.42248 → 1.42; 1/0.679 = 1.47275 →
1.47; 1/0.643 = 1.55521 → 1.56.
**Cases**: 1/0.777 = 1.28700 → 1.29; 1/0.734 = 1.36240 → 1.36; 1/0.706 = 1.41643 → 1.42; 1/0.683 = 1.46413
→ 1.46; 1/0.663 = 1.50830 → 1.51; 1/0.646 = 1.54799 → 1.55; 1/0.629 = 1.58983 → 1.59; 1/0.614 = 1.62866 →
1.63; 1/0.599 = 1.66945 → 1.67; 1/0.584 = 1.71233 → 1.71; 1/0.569 = 1.75747 → 1.76; 1/0.554 = 1.80505 →
1.81; 1/0.539 = 1.85529 → 1.86; 1/0.522 = 1.91571 → 1.92; 1/0.505 = 1.98020 → 1.98; 1/0.485 = 2.06186 →
2.06; 1/0.462 = 2.16450 → 2.16; 1/0.434 = 2.30415 → 2.30; 1/0.391 = 2.55754 → 2.56.

---

## 5. Implied corrected DRC totals (context only; the CSV reports rates/factors)

- **Cases:** 10920 / 0.584 = **~18,699** (90%: 10920/0.777 = **14,054** to 10920/0.391 = **27,928**)
- **Deaths:** 5323 / 0.804 = **~6,621** (90%: 5323/0.917 = **5,805** to 5323/0.643 = **8,278**)
- Implied crude (still right-censored) true CFR = 6621/18699 = **0.3541**; de-censored × 1.042150 =
  **0.3690** ≈ `p_true` **0.368808** ✓ (§4.4).

These are context figures for the reasoning file only; **no count is written to the CSV**.

---

## 6. Distinctions the reader must keep straight

- This is the **permanent** undercount (never captured, *including* reports that arrive late), **not**
  backfill. The companion `*_future-underreporting` runs estimate the recoverable share; nothing from them
  enters these medians.
- **The §3.4 no-outcome stock (2657 cases, 24.33%) is overwhelmingly *pending*, not *lost*.** The §3.4
  cross-check shows the whole stock is exactly accounted for by expected-but-not-yet-booked outcomes
  (224 deaths + 2433 recoveries), so delay is not read as underreporting anywhere in this file. Equivalently,
  the elevated apparent CFR is interpreted only after allowing for deaths among recent cases that have not
  yet occurred or been booked.
- **This week's 14% death-booking shortfall against the lagged case cohort (§3.1) is read as delay, not
  loss.** It is 36 deaths against a 224-death pending allowance, it coincides with a system-wide booking
  slowdown (recoveries −24.7%, confirmations −9.9%) and with an absent report date, and the growth-invariant
  cohort estimator moved only −0.0029. It therefore widens the `CFR_obs` range rather than lowering r_d.
- **The 10-30 parsed deaths value 5372 was a misread, and that is now settled by data, not inference.** The
  mirror published **5058** for that cell, inside the monotone interval (5026, 5103) that the combiner's
  guard implied. The series value 5058 is used throughout; 5372 is used nowhere.
- **The "4" and "2" on sitreps N°146/N°147 (10-07, 10-08), the "36" on N°166 (10-27), and the 11-06 parser
  values 10879/2935, are parse fragments or rendering differences, not data points.** They were dropped or
  overridden; 10-07/10-08 remain permanently absent from the daily series on both primary metrics.
- **2026-11-02 has no row at all.** This is a missing report date, not a missing value: the cumulative levels
  at 11-03 carry its accrual. It is debited for provenance but changes no level.
- **The anchor's parser-only provenance is now a small and well-evidenced concern.** The mirror has confirmed
  the same parser's 10-09/10-10, 10-17/10-18, 10-24 and 10-31 output exactly, and has corrected its one
  corruption. The anchor is one day beyond the mirror, monotone, and consistent with it.
- Signal C (07-22 sweep) measures the **total current** gap, most of which is recoverable; it stays demoted
  to direction-and-ordering, because its linear extrapolation (128% of the death stock held at 108 days) is
  impossible against a window whose largest booking multiple is 1.177×.
- Nothing here is a forecast of counts, of the epidemic regime (the −13.1% case and −10.3% death moves in
  §3.1 are discussed **only** as evidence about *ascertainment* and about the bias direction of the CFR
  estimators), or of cross-border spillover.
- No operational biological, laboratory, clinical or protocol material was sought, retrieved, restated or
  reconstructed; only population-level surveillance aggregates were used.

---

## 7. What changed versus the 2026-11-03 prior, and why

**Scoring the prior's seven pre-registered tests** (its §8 item 14). This week's data resolves six of seven.

| prior test | outcome this week | what I did about it |
|---|---|---|
| **(a)** "If the mirror reaches 10-31 and confirms **10467/5103**, take ~+0.002 on r_d and narrow the deaths 90% width to ~0.270; if it shows a different 10-31 deaths value, re-derive every level and widen to ~0.290." | **Triggers, favourably and in full.** Mirror `latest_date` 2026-10-29 → **2026-11-06**; 10-31 **left** `insp_gap_fallbacks`; no conflict recorded; the CSV still carries **10467/5103**. | **+0.002 taken** (§4.1 item 2). Width narrowed 0.276 → **0.274**, i.e. only **part** of the pre-registered 0.270, because a new instability (the flow-vs-cohort bracket blowing out from 0.002 to **0.054**) appeared in the same week and the register diagnostics turned. Named and justified in §4.1. |
| **(b)** "If the mirror publishes a 10-30 deaths value: if it confirms 5372 the whole L-scan must be recomputed; if it supplies a value in (5026, 5103) the rejection was correct and item 12 should be reduced to −0.001." | **Triggers on the favourable branch.** The mirror published **5058**, inside (5026, 5103). | **Item 12 reduced −0.002 → −0.001** (§4.1). The restored cohort was added back to all three L-scan families and to the 11-06 flow window, and last week's 3-point flow CFR was **restated** from 0.514769 to **0.499219** (§3.1). |
| **(c)** "If the isolation 3-point stock falls below ~1000 **and** throughput rises above ~0.52, complete the reversal: item 6 to −0.001 and restore the remaining half of the ratio notch." | **Fails on both clauses, in the opposite direction.** Stock 3-point **1015.33** (rose relative to confirmations); throughput **0.449** (fell 12.2%); per-case ratio **2.2253**, back above the 2.2 trigger. | **Reversal withdrawn, not completed.** Item 6 −0.002 → **−0.004**; the half ratio notch restored last week is withdrawn (§4.2 step 2), 0.727 → **0.726**. |
| **(d)** "If the L=7 cohort CFR rises a **third** consecutive week to above ~0.515, treat it as an established level trend and move `p_true` with it on **full** pass-through." | **Fails — and its premise is refuted.** L=7 **fell** 0.511793 → **0.508892**. | **Half pass-through retained** (0.725 → 0.727), then the test-(c) withdrawal to **0.726**. The prior's uncertainty 5 ("the cohort CFR has risen two weeks running") is **retired**: it was not an established trend. |
| **(e)** "If the no-outcome share falls below 24% with outcome booking positive, r_A goes to ~0.967." | **Fails on both clauses.** Share **rose** to **24.331%** (first rise in four weeks); outcome booking **−19.2%** per calendar day (−5.7% per report date). | **r_A moved by the standing placement rule only**, 0.964 → **0.963**. Item 5's credit went +0.002 → **−0.001**, damped (§4.1 damping note). |
| **(f)** "If a correction/republication event finally fires (a 6th row in `outdated_INSP_reports.csv`), restore item 10 to +0.002 **and** re-open the diffuse-capture reading." | **Does not fire.** File unchanged at 5 rows, newest 2026-10-05, **33 days** old. | **Item 10 held at 0.000**; the diffuse-capture reading stays closed. |
| **(g)** "If a second primary-metric parse corruption occurs, raise item 12 to −0.004 and stop narrowing the deaths width." | **Ambiguous, resolved as not firing.** A new parser–mirror conflict did appear at 11-06 on a primary metric — but the discrepancy is **1 case** (10879 vs 10878) and 16 recoveries, i.e. rendering-level, nothing like 5372's +269/−346 non-monotonicity. | **Item 12 not raised.** But the deaths width was narrowed only 0.002 of the pre-registered 0.006, which honours the spirit of (g). |

**Were the prior's medians and intervals right?** This week's medians sit close to last week's: deaths 0.804
vs 0.807 (the ~44th percentile of the prior deaths distribution), cases 0.584 vs 0.585 (the ~50th).
**The prior's two most consequential judgement calls were again vindicated.** (i) It kept the
growth-invariant cohort estimator as the arbiter and attributed the flow family's swings to the mechanical
growth-rate bias; this week cases *decelerated* and the contemporaneous flow CFR duly rose while the
de-lagged member collapsed — a ±0.05 swing in one week that the cohort family did not share (−0.003). (ii) It
applied the half-pass-through rule rather than chasing the two-week rise in L=7; L=7 fell this week, so a
full pass-through would have left `p_true` needing a reversal. Conversely, **the prior's claim that the
no-outcome vanishing window had "reached stationarity" was premature** — it lengthened 1.15 d this week — and
its half-restoration of the Signal F notch lasted exactly one week before the bottleneck re-crossed its
trigger. Both are corrected here, and both were explicitly flagged as provisional by the prior.

The six-week r_d track is 0.805 → 0.819 → 0.808 → 0.807 → **0.804**: a slow, small-amplitude drift, which is
the behaviour expected of a converging estimate of a slowly-evolving structural quantity.

| quantity | prior (anchor 2026-10-31) | this run (anchor 2026-11-07) | dominant reason |
|---|---|---|---|
| Anchor | 10-31, 10467 / 5103, 3 days old, parser-only, mirror 2 days behind | **11-07, 10920 / 5323**, 3 days old, parser-only, mirror **1** day behind (11-06, consistent) | Series extended 6 dated rows (11-02 absent) |
| Data-quality regime | mirror to 10-29, confirmed 10-24; corrupt 10-30 deaths rejected; new 10-27 isolation conflict | **mirror to 11-06; confirmed 10-31 exactly; FILLED 10-30 deaths (5058), confirming the rejection of 5372**; new rendering-level conflict at 11-06; **11-02 absent entirely** | Both of last week's open provenance questions resolved favourably |
| Epidemic regime (as ascertainment evidence only) | cases +9.6%, deaths +0.25% | **cases −13.1%, deaths −10.3%** (3-point) | Both flows decelerated |
| DRC `CFR_obs` | 0.511, range [0.479, 0.543] (±6.3%) | **0.508**, range **[0.472, 0.544]** (±7.0%) | L-scan reversed down a uniform −0.0029 (L=7 0.51179 → **0.50889**); range **re-widened** because the flow-vs-cohort bracket blew out |
| Flow-vs-cohort gap | contemporaneous +0.003, de-lagged +0.001 | **+0.006 / −0.048** | Decelerating cases bias contemporaneous flow **up**; the de-lagged member is hypersensitive to one week's death booking |
| Flow-vs-de-lagged bracket | 0.002082 | **0.054197** | Re-divergence |
| DRC r_A | 0.964, bracket 0.927–0.990 | **0.963**, bracket **0.927–0.990** | No-outcome share rose +0.064 pp (first rise in four weeks); vanishing window +1.15 d; booking −19.2%/day (−5.7%/report) |
| DRC r_B | 0.807 (held) | **0.807** (held) | 7 more dark days (**119**) offset by the stretch narrowing 1.560× → **1.310×** |
| Overlap credit | +0.037 (loss centre 3.6%) | **+0.038** (loss centre 3.7%, scaled 0.925×) | r_A slipped |
| Net directional push on r_d | −0.008 | **−0.011** | Item 6 back to −0.004 and item 5 to −0.001, against items 3 (+0.002) and 12 (−0.001) improving |
| DRC deaths r_d | 0.807 (1.24), 90% [0.645, 0.921] | **0.804 (1.24), 90% [0.643, 0.917]** | 0.963 × 0.807 + 0.038 = 0.815141; net directional −0.011 → 0.804141 → **0.804** |
| DRC cases r_c | 0.585 (1.71), 90% [0.392, 0.778] | **0.584 (1.71), 90% [0.391, 0.777]** | Identity r_c = r_d × ratio with the **ratio 0.725 → 0.726** (+0.002 half pass-through, −0.001 notch re-imposed). p_true 0.370475 → **0.368808** |
| Metric gap | r_d − r_c = 0.222 | **0.220** (r_d/r_c = **1.377**) | Essentially unchanged for a third week |
| Intervals | cases 90% width 0.386; deaths 0.276 | **cases 0.386 (held); deaths 0.274** | Deaths narrowing taken only in part (new flow instability); cases narrowing fully offset by the re-widened `CFR_obs` range. Deaths hi90 0.917 is 0.019 inside the p_m floor (binding ≈ 0.936) |
| Dark-channel clocks | suspected deaths 112 d; queue 88 d; sweep 101 d | **119 d / 95 d / 108 d** | Seven more days on each |
| p_m (joint-accounting coherence) | 0.1386 | **0.1405** | In family (0.137 … 0.1362, 0.1386), at its top; upward creep flagged |

**Method discipline.** The core method (de-lagged `CFR_obs` + CFR-gap identity + joint-accounting check +
queue feasibility + two-piece-normal quantiles) is **unchanged** from the fifteen prior runs, so the series
remains directly comparable. The half-pass-through rule is applied for the fifth time. The
oscillation-damping rule was applied to item 5. No diagnostic was removed or added; the one judgement notch
in play (the Signal F ratio notch) returned to its full value on its own pre-registered terms. All seven
pre-registered tests were scored explicitly, including the two whose favourable branches fired.

---

## 8. Main uncertainties

1. **`p_true` for DRC remains the dominant uncertainty for the case row.** Not measurable in-repo;
   interpolated between two in-repo anchors (Uganda 2/20 = 0.100 and DRC's own confirmed-case CFR 0.508).
   Everything in the case row scales with it: p_true = 0.30 → factor 2.11; p_true = 0.45 → factor 1.40. The
   implied 90% band on p_true from my paired tails is 0.508 × (0.391/0.643) = **0.309** to
   0.508 × (0.777/0.917) = **0.430** [0.391/0.643 = 0.608087 ✓; 0.777/0.917 = 0.847328 ✓]; its lower edge
   sits above the Uganda benchmark's plausible upper range, so the two in-repo anchors are contiguous but
   not overlapping — the same mild tension flagged in every prior run.
2. **The flow CFR family has split wide open (bracket 0.054) and the de-lagged member implies ~36 fewer
   deaths than the lagged case cohort predicts.** I read this as a one-week booking slowdown absorbed by the
   224-death pending allowance, because every register flow fell together and a report date is missing. If
   instead it is the start of a genuine fall in confirmed-case lethality, `CFR_obs` will keep falling and
   `p_true` should eventually follow; if it is a *permanent* death-ascertainment deterioration, r_d is nearer
   0.78. **This is the single biggest reason the deaths width was not narrowed to the pre-registered 0.270.**
3. **The anchor is parser-only, one day beyond the mirror.** 10920/5323 at 11-07 rests on the direct INSP
   sitrep parse (N°177). The channel's record is now four exact mirror confirmations and one corruption that
   the guard caught and the mirror corrected — materially better than a week ago, but not perfect.
4. **Gaps keep taking new forms.** 10-07/10-08 carry no cases or deaths (a month on); 10-15, 10-20, 10-22,
   10-23 are permanently parser-only; and now a whole date, 11-02, is absent. No cumulative level is
   affected, but a reporting system that silently drops days and a mirror that silently skips them are
   systems that can drop other things.
5. **The register's three-week improvement paused.** The no-outcome share rose, the vanishing window
   lengthened 1.15 d, and booking fell 19.2% per calendar day — but only 5.7% per *report date*, and the
   window had six report dates rather than seven. Whether the underlying trend is still improving will not
   be decidable until a seven-report-date week arrives. The whole of r_A's 0.927–0.990 bracket turns on the
   unobserved mean confirmation→outcome-recording lag: at 21 days it implies 10.9% unaccounted, at 28 days
   6.6%, at ~38.5 days none.
6. **p_m has crept up three weeks running** (0.1362 → 0.1386 → **0.1405**). It is still inside the family and
   comfortably above the Uganda floor of 0.100, but a continued rise would mean the median pair is implying
   an increasingly lethal never-detected stratum, which would argue for lowering r_c (more mild missed
   cases) rather than r_d.
7. **Signal F oscillated across its threshold in consecutive weeks** (2.201 → 1.956 → 2.225). Both the
   item-6 debit and the ratio notch have now moved twice on this one diagnostic. If it crosses back next
   week the notch should be treated as noise and retired rather than toggled a third time.
8. **Three surveillance channels remain dark.** Alert inflow and the investigation queue stop at 08-04
   (**95** days); suspected deaths stop at 07-11 (**119** days). The queue figure used in §4.4's feasibility
   check (36393) is an **extrapolation** at +242.1/day, not an observation — and at the case lo90 it implies
   46.7% of that pool is genuine unconfirmed Ebola, which is the binding reason lo90 is not lower.
9. **The suspected-death column is ambiguous** (non-monotone, so a periodic count). Stock reading → r ≈
   0.941; flow reading → 0.690–0.807. It is the widest single input to the deaths interval (span 0.251) and
   has not been published for 119 days.
10. **No in-repo measurement of community-death share, unsafe-burial rate, abscondments, refusals,
    insecure-zone coverage, lab turnaround, DRC contact-follow-up completeness, care-seeking barriers or
    vaccination.** Confirmed by grep across `data/` (0 matches, 0 files). Handled by widening intervals, not
    by shifting medians. This is the largest structural data gap and the reason the deaths low tail (0.161)
    is longer than its high tail (0.113).
11. **Nature of the 07-22 jump is still unresolved.** If it was a definition change folding probable deaths
    into the confirmed total, then current deaths already include probable deaths and r_d is nearer 0.94 —
    above this run's hi90 of 0.917 and just above the p_m-floor binding point of 0.936.
12. **The Uganda benchmark is coarse and 102 days stale** (as-of 2026-07-28; 3 + 31 + 30 + 31 + 7 = 102 days
    to the anchor, 105 to `forecast_date`). With n = 20 it gives only a floor for `p_true`, and it is derived
    from a treated, 15/20-imported/screen-detected cohort, so it understates community lethality by an
    unknown amount. It is **not binding** this run (deaths hi90 0.917 against a binding point of 0.936).
13. **Stated tests for next week.** (a) If the mirror reaches 11-07 and confirms **10920/5323**, take ~+0.002
    on r_d and narrow the deaths 90% width to ~0.268; **if it shows a different 11-07 deaths value,
    re-derive every level and widen the deaths 90% width back to ~0.290.** (b) If the flow-vs-cohort bracket
    returns below ~0.010 **and** the de-lagged flow CFR recovers above ~0.49, treat this week's shortfall as
    confirmed delay, narrow the `CFR_obs` range back to ±6.3% and narrow the cases 90% width to ~0.380. If
    instead the de-lagged flow CFR falls further (below ~0.44) for a second week **while** the L=7 cohort CFR
    also falls below ~0.505, stop treating it as delay: cut r_d by ~0.006 and widen the deaths width to
    ~0.285. (c) If the isolation per-case 3-point ratio crosses back below 2.2 for a second time, **retire**
    the Signal F ratio notch as noise (hold the ratio flat) rather than toggling it; item 6 goes to −0.003
    either way. (d) If the no-outcome share falls below 24% **in a seven-report-date week** with outcome
    booking positive, r_A goes to ~0.966. (e) If 11-02 is backfilled as a dated row, reduce item 4 to
    −0.004; if a second whole date goes missing, raise it to −0.006. (f) If a correction/republication event
    fires (a 6th row in `outdated_INSP_reports.csv`), restore item 10 to +0.002 and re-open the
    diffuse-capture reading. (g) If p_m exceeds ~0.145 at the medians, lower the ratio by 0.002 (more mild
    missed cases) rather than raising r_d.

---

## 9. Self-check performed

- **Ranges.** Every row: `reporting_rate` ∈ (0,1] (min 0.391, max 0.917); `underreporting_rate` ∈ [0,1)
  (min 0.083, max 0.609); `underreporting_factor` ≥ 1 (min 1.09, max 2.56). **Pass.**
- **Coherence — the three quantities per metric are the same distribution under the stated transforms, at
  the median and at every one of the 18 bounds**, with the bounds swapped (`underreporting_rate` lo90 =
  1 − `reporting_rate` hi90; `underreporting_factor` hi90 = 1/`reporting_rate` lo90):
  - **DRC cases**, r → 1−r: 0.777→0.223, 0.734→0.266, 0.706→0.294, 0.683→0.317, 0.663→0.337, 0.646→0.354,
    0.629→0.371, 0.614→0.386, 0.599→0.401, **0.584→0.416**, 0.569→0.431, 0.554→0.446, 0.539→0.461,
    0.522→0.478, 0.505→0.495, 0.485→0.515, 0.462→0.538, 0.434→0.566, 0.391→0.609 ✓
    r → 1/r (2 dp): 1.29, 1.36, 1.42, 1.46, 1.51, 1.55, 1.59, 1.63, 1.67, **1.71**, 1.76, 1.81, 1.86, 1.92,
    1.98, 2.06, 2.16, 2.30, 2.56 — each verified by hand in §4.5 ✓
  - **DRC deaths**, r → 1−r: 0.917→0.083, 0.892→0.108, 0.875→0.125, 0.862→0.138, 0.850→0.150, 0.840→0.160,
    0.830→0.170, 0.821→0.179, 0.813→0.187, **0.804→0.196**, 0.792→0.208, 0.779→0.221, 0.766→0.234,
    0.753→0.247, 0.738→0.262, 0.722→0.278, 0.703→0.297, 0.679→0.321, 0.643→0.357 ✓
    r → 1/r (2 dp): 1.09, 1.12, 1.14, 1.16, 1.18, 1.19, 1.20, 1.22, 1.23, **1.24**, 1.26, 1.28, 1.31, 1.33,
    1.36, 1.39, 1.42, 1.47, 1.56 — each verified by hand in §4.5 ✓
  **Pass** (within 2-dp / 3-dp rounding).
- **Ordering** `lo90 ≤ lo80 ≤ lo70 ≤ lo60 ≤ lo50 ≤ lo40 ≤ lo30 ≤ lo20 ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90`
  checked on all 6 rows in each quantity's own orientation. **Pass.**
- **Case/death differences justified from the evidence** — §4.3: the 07-22 sweep is 1.66× deeper in deaths
  than cases and 1.37× more death-heavy internally; the correction machinery recovers deaths and publication
  gaps — this week it recovered a blank **death** cell (10-30 = 5058) — and it does not recover mild cases;
  missing cases are mild survivors outside every measured channel; and the case-side isolation queue
  (1010–1056 suspects held against ~453 weekly confirmations, ratio 2.23) has no death-side counterpart.
  r_d − r_c = 0.220; the interval *shapes* also differ (deaths left-skewed on two bounded channels with a
  p_m-floor cap above, cases symmetric on one unmeasurable parameter). **Pass.**
- **Row count and header.** 6 data rows (1 country × 2 metrics × 3 quantities); header exactly
  `forecast_date,anchor_date,country,metric,quantity,lo90,lo80,lo70,lo60,lo50,lo40,lo30,lo20,lo10,median,hi10,hi20,hi30,hi40,hi50,hi60,hi70,hi80,hi90`;
  **no** `horizon` or `days_from_anchor` column; `country` = `DRC` on every row; rates to 3 dp, factors to
  2 dp; `anchor_date` = 2026-11-07 on every row; `forecast_date` = 2026-11-10. **Pass.**
- **Traceability.** Every CSV value traces to §4.1 (deaths median), §4.2 (cases median) and §4.5 (quantile
  construction, all offsets and reciprocals worked by hand). Every current-outbreak figure traces to
  `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`,
  `data/processed/outdated_INSP_reports.csv`,
  `data/processed/uganda/numerical_data_uganda_numerical_values.csv` (benchmark only), or the in-repo prior
  reasoning file. The DRC series in `data/processed/` is the reference for all counts; the in-repo figures
  that disagree with it (the retained parser values 5372 at 10-30, 10879/2935 at 11-06, 36 at 10-27) are
  identified in §1.1 and §6, resolved in favour of the series, and used nowhere. No external or remembered
  outbreak number is used; the only CFR benchmark is derived in-repo and labelled in §4.2. **Pass.**
- **No code executed; all arithmetic done by hand and shown inline.** **Pass.**
- **No file overwritten:** `forecasts/underreporting/2026-11-10.csv` and
  `reasoning/2026-11-10_underreporting.md` did not previously exist (glob verified), so no `_v2` suffix was
  required. No other file was created or modified; nothing was committed to git. **Pass.**
- **Safety boundary:** only population-level surveillance aggregates and epidemiological summaries were read;
  no laboratory, diagnostic, sample-handling, clinical-treatment, dosing or experimental-protocol content was
  sought, used, restated or reconstructed. The one file that could plausibly have contained operational
  detail (`README_bdbv2026_mobility_data.md`) was checked at the descriptive level only and not used.
  **Pass.**
