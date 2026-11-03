# Current-underreporting nowcast — 2026 Bundibugyo Ebola outbreak, **DRC only**

**forecast_date:** 2026-11-03 (pipeline runtime contract)
**Information cutoff:** 2026-11-03T00:00:00Z — nothing published after this is used.
**Type:** present-state nowcast of the **permanent** undercount — true cases (by symptom onset) and true deaths
(by date of death) occurring up to `anchor_date` that are **never** reported as confirmed, *including* reports
that arrive after the anchor. Reports still pending are **not** underreporting here; those belong to the
late-reporting task. This is **not** a +1..+4 forecast of counts, regime or spillover.
**Country scope:** `country` = **DRC** only. Uganda enters solely as an in-repo *benchmark* for the
true-infection CFR (§4.2); no Uganda row is written.
**Output CSV:** `forecasts/underreporting/2026-11-03.csv` (6 data rows = 1 country × 2 metrics × 3 quantities,
full 19-column quantile grid). No `_v2` suffix: `forecasts/underreporting/` previously held only 2026-07-28,
08-04, 08-11, 08-18, 08-25, 09-01, 09-08, 09-15, 09-22, 09-29, 10-06, 10-06_v2, 10-13, 10-20 and 10-27
(verified by glob); no 2026-11-03 file existed.
**Prior:** no `prior_forecasts/` mount this run. Per the runtime contract the in-repo prior round is
`forecasts/underreporting/2026-10-27.csv` + `reasoning/2026-10-27_underreporting.md`. It is a **prior, not a
template**: every number below is re-derived from the data files. §7 scores it, including its six explicit
pre-registered tests.

---

## 1. Sources actually read (all in-repo; no internet, no code execution; all arithmetic by hand)

| File (path under repo root) | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily national cumulative **confirmed** cases / deaths / recovered, plus `national_suspected_cases_in_isolation` and the (stale) suspected-case / suspected-death / under-investigation columns; 2026-05-14 → **2026-10-31** (163 dated rows). Seven new dated rows since last week (10-25 … 10-31). **2026-10-07 and 2026-10-08 remain blank on cases and deaths**; **new this week, 2026-10-30 is blank on deaths** (cases 10414, recovered 2803, isolation 1002 all present). 10-25 is blank on isolation only. |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance = INSP (Institut National de Santé Publique, RDC) sitreps via the `INRB-UMIE/BDBV2026-Data` mirror plus a direct parse of the INSP sitrep PDF grid. **The mirror advanced 2026-10-21 → `latest_date` 2026-10-29** on cases (10351), deaths (5026), recovered (2788) and isolation (1101) — all four exactly matching the combined CSV at 10-29. Decisively, **2026-10-24 has LEFT `insp_gap_fallbacks`** and records **no conflict**, so last week's parser-only anchor 9964/4841 is now **mirror-confirmed exactly**. `insp_gap_fallbacks` (parser-only dates) in the recent window now lists 10-07, 10-08, 10-15, 10-20, 10-22, 10-23, **10-30, 10-31**. `github_parser_conflicts` rose **8 → 9 entries**: a **new** conflict at **2026-10-27** (`national_suspected_cases_in_isolation`, github 936 vs parser **36**, `github_retained`) — a parse fragment, isolation only, no primary metric touched. `insp_fallback` (the anchor) = 2026-10-31, sitrep **N°170**, cases **10467**, deaths **5103**, recovered **2824**, isolation **980**. Suspected cases / under-investigation still `latest_date` **2026-08-04** (270 / 13393); `national_cumulative_suspected_deaths` still **2026-07-11**, value **91**. |
| `data/processed/outdated_INSP_reports.csv` | **Unchanged — still 5 rows**, newest `moved_at` 2026-10-05T00:19Z (N°140 → N°141), now **26 days** old. **Fourth consecutive week with no republication/correction event.** |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Benchmark only: the fully-resolved cohort **20 confirmed cases / 2 deaths / 18 recoveries**, `total_persons_tested` 3525, `contacts_completed_21_day_follow_up` 821 of `contacts_listed_all_time` 831, as-of **2026-07-28** (byte-identical for a tenth week; **95 days** stale at the anchor, 98 at `forecast_date`). Used **solely** as the in-repo floor for DRC's true-infection CFR (§4.2); the contact-follow-up figure is **Uganda's** and is not transferred to DRC. |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Listed, not used (Uganda line-level roster; outside DRC scope). |
| `data/processed/README_bdbv2026_mobility_data.md` | Listed, **not used**: the mobility mirror is OD travel-time / displacement / CDR relocation data only. No case-ascertainment, burial, alert-outcome or testing-coverage measurement. |
| `reasoning/2026-10-27_underreporting.md`, `forecasts/underreporting/2026-10-27.csv` | Prior (r_c 0.586 / r_d 0.808), its `CFR_obs` 0.510, `p_true` 0.36975, ratio 0.725, r_A 0.962, r_B 0.807, its method, and its **six pre-registered tests** (§8 item 14 a–f), all scored in §7. |

### 1.1 Data-quality events this week

**The mirror overtook last week's anchor and vindicated it exactly.** `latest_date` moved 2026-10-21 →
**2026-10-29** on all four published indicators (cases 10351, deaths 5026, recovered 2788, isolation 1101 —
identical to the combined CSV at 10-29). **2026-10-24 is no longer in `insp_gap_fallbacks`** (it was last
week's `insp_fallback` anchor), **no conflict is recorded for it**, and the combined CSV still carries exactly
**9964/4841**. This is the prior's pre-registered test (a) firing in its strongest form, and it is the **third
consecutive week** in which the direct parser's output has been independently vindicated (10-09/10-10, then
10-17/10-18, now 10-24).

**New adverse event — a corrupt parsed death value one day before the anchor.** The `insp_gap_fallbacks`
entry for **2026-10-30** (sitrep N°169) reports `national_cumulative_confirmed_deaths` = **5372**. The
combined series at 10-30 carries cases 10414, recovered 2803, isolation 1002 — but **deaths blank**. 5372 is
**non-monotone**: deaths are 5026 at 10-29 and 5103 at 10-31, so 5372 would require +346 then −269 in a
cumulative series. The combiner's monotonicity guard correctly rejected it.

> **Disagreement with the series, and how it is resolved.** The task directs that
> `data/processed/DRC_numerical_data_daily.csv` is the reference for all counts. The metadata fallback entry
> for 10-30 **disagrees** with the series (5372 vs blank). I resolve in favour of the series: 10-30 deaths is
> treated as **missing**, 5372 is treated as a grid misread, and no death level anywhere in this file uses
> it. This is the only in-repo disagreement with the series this week.

Consequences carried below: (i) one lost diagnostic point on the death side (every L-scan family loses one of
its four cohorts, §3.2); (ii) a concrete demonstration that the **direct-parse channel — the same channel
that supplies the anchor, N°170, two days beyond the mirror — can emit a corrupt death level**. The anchor's
own 5103 is monotone and in family (5026 → 5103 = +77 over two days = 38.5/day, against a 7-day mean of
37.43/day), so it is retained; but the event is debited (§4.1 item 12) and carried in the deaths width.

**A new parser–mirror conflict, the first in three weeks.** `github_parser_conflicts` 8 → **9**: 2026-10-27,
isolation, github 936 vs parser **36**, github retained. Same family as the "4"/"2" fragments of early
October. Isolation only; cases and deaths untouched.

**What did not improve.**
- **10-07 and 10-08 still carry no cases or deaths**, now 23–24 days on, with the mirror **three weeks past
  them**. Permanently absent.
- **10-15, 10-20, 10-22 and 10-23 are all still parser-only** (`insp_gap_fallbacks`) even though the mirror
  has run to 10-29: the mirror **skipped** these dates rather than lagging them. Four permanent mirror gaps,
  up from one. **This fires the prior's pre-registered test (f)** → −0.001 (§4.1 item 4).
- **No correction/republication event for a fourth week** (`outdated_INSP_reports.csv` unchanged at 5 rows,
  newest 2026-10-05, 26 days old).
- **Dark channels, darker still.** `national_cumulative_suspected_cases` / `..._under_investigation` stop at
  **2026-08-04** (270 / 13393): 08-04 → 10-31 = 27 (Aug 4–31) + 30 (Sep) + 31 (Oct) = **88 days** stale
  (was 81). `national_cumulative_suspected_deaths` stops at **2026-07-11**, value 91: 07-11 → 07-31 = 20 d;
  +31 d Aug = 51; +30 d Sep = 81; +31 d Oct = **112 days** stale (was 105). Fourteenth consecutive dark week.

**What improved materially.**
- **The isolation bottleneck eased** (§3.6): 3-point per-case ratio 2.201 → **1.956** (−11.1%), back below
  the 2.2 threshold that triggered last week's escalation; throughput +12.0%; stock −2.3%.
- **The flow and cohort CFR families re-converged** (§3.1, §3.2). Last week's sign flip — the central
  interpretive problem of the 10-27 run — has resolved: the contemporaneous/cohort gap fell from **+0.042**
  to **+0.003** and the de-lagged/cohort gap from +0.071 to +0.001.
- **The no-outcome share fell a third week and its vanishing window reached stationarity** (§3.4).

### 1.2 Source-agreement / authority check

DRC has one authoritative provenance chain (INSP, the national MoH institute) reaching the repo two ways: the
per-indicator mirror CSVs and a direct parse of the INSP sitrep PDF grid. The "conflicts" are
parser-vs-mirror rendering disputes on the *same national source*, not WHO/MoH-vs-aggregator authority
disputes. Standing resolutions re-checked and undisturbed: mirror retained on every conflict date except the
two `parser_preferred_override` dates (2026-08-08 cases 4209→**4294**, deaths 1916→**1960**; 2026-08-25
deaths 2755→**2744**). One new conflict (10-27, isolation) resolved to the mirror. **The DRC series in
`data/processed/` is the reference for all counts in this file; the single in-repo figure that disagrees with
it (10-30 deaths 5372 in the metadata fallback) is identified, rejected, and used nowhere (§1.1).**

### 1.3 Benchmark availability — stated plainly

`Grep` across `data/` for `burial|community.?death|abscond|M23|refus|turnaround|distrust|vaccin|insecur|
probable|case.?fatality|contact.?trac` (case-insensitive) returns **0 matches across 0 files**, re-run this
week. **There is no external expected-BDBV-CFR band anywhere in this repository.** The only CFR benchmark
applied below is derived **inside the repo** — the fully-resolved 20-case / 2-death Uganda cohort (§4.2) — and
it is labelled and treated as highly uncertain (n = 20). **No remembered or outside outbreak number is used
anywhere in this file.**

---

## 2. Frame and anchor

`anchor_date` = the latest date on or before the 2026-11-03 cutoff on which the DRC series reports either
cumulative confirmed cases or deaths = **2026-10-31** (last row of
`data/processed/DRC_numerical_data_daily.csv`; both metrics present).

> **Anchor: 2026-10-31 — confirmed cases C = 10467, confirmed deaths D = 5103.** Three days before
> `forecast_date`. Auxiliary indicators current at the same date: `recovered` **2824**, `isolation`
> **980**. All four monotone; no reconstruction or quarantine needed. Source channel: direct INSP sitrep
> parse (N°170); the mirror stops at 10-29 (10351 / 5026 / 2788 / 1101), two days behind and fully
> consistent.

*Why 10-31 and not 10-30.* Both metrics are present at 10-31; 10-30 is blank on deaths. 10-31 is strictly
later and carries both, so it is the anchor on either reading of the rule.

Older auxiliaries, used only where labelled: suspected cases / under-investigation at 2026-08-04; suspected
deaths at 2026-07-11.

*Target-definition note.* The series is indexed by report date, not by onset or death date. The quantity
forecast is keyed to onset/death date up to the anchor, and includes reports that arrive later. The bridge
between the two is handled by (i) the lag-invariant de-lagged cohort CFR (§3.2) and (ii) the explicit
pending-vs-lost guard (§3.4), which prevents right-censoring from being read as underreporting.

---

## 3. Signals: value, arithmetic, direction, magnitude

### 3.0 Base quantities and the new window

**At the anchor (2026-10-31):**
- Crude cumulative CFR = 5103 / 10467 = **0.487532**
  [10467 × 0.4875 = 5102.6625; 5103 − 5102.6625 = 0.3375; 0.3375/10467 = 0.0000322 → 0.4875322 ✓]
  (Prior anchor 10-24: 4841/9964 = 0.485849, so crude rose **+0.001683** in seven days = **+0.000240/day**,
  against last week's +0.000678/day. Still rising, but the rise has **slowed to roughly a third**.)

**Increments since the prior anchor (10-24 → 10-31, 7 days):** cases **+503** (71.857/day), deaths **+262**
(37.429/day). Incremental CFR = 262/503 = **0.520875** [503 × 0.52 = 261.56; 0.44/503 = 0.000875 ✓].
Prior window (10-18 → 10-24, 6 d) was 68.667 cases/day and 39.833 deaths/day → **+4.6% on cases**
(71.857/68.667 = 1.04646) and **−6.0% on deaths** (37.429/39.833 = 0.93964). **The lead has changed hands
back: after one week of deaths outpacing cases, cases are growing again and deaths have fallen back.**

**Published increments in the new window** (all values as published; none reconstructed):

| date | cases | Δ cases | deaths | Δ deaths | recovered | isolation | channel |
|---|---|---|---|---|---|---|---|
| 10-24 (prior anchor) | 9964 | — | 4841 | — | 2670 | 1008 | now **mirror-confirmed** |
| 10-25 | 10060 | +96 | 4887 | +46 | 2684 | — | mirror |
| 10-26 | 10141 | +81 | 4928 | +41 | 2708 | 999 | mirror |
| 10-27 | 10193 | +52 | 4960 | +32 | 2749 | 936 | mirror (new conflict on isolation) |
| 10-28 | 10274 | +81 | 4992 | +32 | 2766 | 1052 | mirror |
| 10-29 | 10351 | +77 | 5026 | +34 | 2788 | 1101 | mirror (`latest_date`) |
| 10-30 | 10414 | +63 | **—** | — | 2803 | 1002 | parser (N°169); **deaths rejected, §1.1** |
| **10-31 (anchor)** | **10467** | **+53** | **5103** | **+77 / 2 d** | **2824** | **980** | parser (N°170) |

[Case increments 96+81+52+81+77+63+53 = **503** = 10467 − 9964 ✓ (96+81=177; +52=229; +81=310; +77=387;
+63=450; +53=503). Death increments to 10-29: 46+41+32+32+34 = **185** = 5026 − 4841 ✓; then
5103 − 5026 = **77** over two days; total **262** = 5103 − 4841 ✓. Recovered 14+24+41+17+22+15+21 = **154**
= 2824 − 2670 ✓.]

**Is there a reconciliation dump in this window?** No. Largest single day: cases **96** on 10-25 against the
window mean 71.857 = **1.336×**; deaths **46** on 10-25 against 37.429 = **1.229×**. Compare 07-22's
**4.59×** (§3.3). Cases carry an unbroken run of dated rows from 10-09 to 10-31 (**21 rows**); deaths carry
20 of those 21 (10-30 excepted). The death *decline* is likewise spread evenly (46, 41, 32, 32, 34, 38.5/day
implied) with no outlier.

### 3.1 Signal A — the flow CFR falls back into line

Trailing 7-day increments, cases(T) − cases(T−7) and deaths(T) − deaths(T−7). **No interpolation is used**;
every T−7 in the anchor window (10-18 … 10-24) is published. 10-30 is omitted on deaths.

| 7-day window ending | T−7 | new confirmed cases | new confirmed deaths | incremental CFR |
|---|---|---|---|---|
| 10-24 (prior anchor) | 10-17 | 9964 − 9455 = **509** | 4841 − 4561 = **280** | 280/509 = **0.550098** |
| 10-25 | 10-18 | 10060 − 9552 = **508** | 4887 − 4602 = **285** | 285/508 = **0.561024** |
| 10-26 | 10-19 | 10141 − 9637 = **504** | 4928 − 4646 = **282** | 282/504 = **0.559524** |
| 10-27 | 10-20 | 10193 − 9704 = **489** | 4960 − 4687 = **273** | 273/489 = **0.558282** |
| 10-28 | 10-21 | 10274 − 9765 = **509** | 4992 − 4727 = **265** | 265/509 = **0.520629** |
| 10-29 | 10-22 | 10351 − 9816 = **535** | 5026 − 4757 = **269** | 269/535 = **0.502804** |
| 10-30 | 10-23 | 10414 − 9876 = **538** | — | — |
| **10-31 (anchor)** | 10-24 | 10467 − 9964 = **503** | 5103 − 4841 = **262** | 262/503 = **0.520875** |

[Checks: 508 × 0.561024 = 285.0 ✓; 504 × 0.559524 = 282.0 ✓; 489 × 0.558282 = 273.0 ✓;
509 × 0.520629 = 265.0 ✓; 535 × 0.502804 = 269.0 ✓; 503 × 0.520875 = 262.0 ✓.]

Three-point means, anchor end vs the week-earlier triple (10-22, 10-23, 10-24). Cases use (10-29, 10-30,
10-31); deaths use the last three **available** days (10-28, 10-29, 10-31), 10-30 being blank.
- **Cases:** (535 + 538 + 503)/3 = 1576/3 = **525.33/week = 75.05/day**, vs **479.33/week** →
  **+9.6%** (525.33/479.33 = 1.09597) [479.33 × 1.09597 = 525.33 ✓].
- **Deaths:** (265 + 269 + 262)/3 = 796/3 = **265.33/week = 37.90/day**, vs **264.67/week** →
  **+0.25%** (265.33/264.67 = 1.00249) [264.67 × 1.00249 = 265.33 ✓].
- **Incremental CFR:** (0.520629 + 0.502804 + 0.520875)/3 = 1.544308/3 = **0.514769**, vs **0.552350** →
  **−6.8%** (0.514769/0.552350 = 0.93197) [0.552350 × 0.93197 = 0.514768 ✓].

> The 7-day case count rose from 509 to 503 with a peak of 538 — net **+9.6%** on the 3-point mean, reversing
> last week's −1.8%. The 7-day death count fell 280 → 262, net **+0.25%** on the 3-point mean (i.e. flat).
> **The death surge of 10-18…10-24 did not persist.**

**Direction-of-bias check (de-lagged flow: deaths in a window vs cases in a same-length window shifted back
6–7 days), published dates only:**
- deaths 10-24…10-31 (7 d, **262**) vs cases 10-17…10-24 (7 d, 9964 − 9455 = **509**) → 262/509 =
  **0.514735** [509 × 0.514735 = 262.0 ✓]
- deaths 10-25…10-31 (6 d, 5103 − 4887 = **216**) vs cases 10-19…10-25 (6 d, 10060 − 9637 = **423**) →
  216/423 = **0.510638** [423 × 0.510638 = 216.0 ✓]

Mean **0.512687**. Contemporaneous 3-point **0.514769**; de-lagged **0.512687**; bracket width **0.002082**
(0.028608 last week, 0.029158 the week before). **The two flow estimators are now within 0.002 of each
other and within 0.003 of the cohort family (§3.2).** Last week's sign flip — the flow family having crossed
*above* the cohort family — has resolved. That matters for two reasons: it removes the main reason last week
widened the `CFR_obs` range, and it is exactly what the mechanical-bias account predicted (flow estimators
are biased **down** under *accelerating* case incidence, and cases accelerated +9.6% this week).

### 3.2 Signal B — the de-lagged cohort CFR (the level estimator)

De-lagged cohort CFR = cumulative deaths by T+L ÷ cumulative cases by T. Under a pure lag-L model this
identity holds independently of the growth rate, which is why every prior run used it for the *level*.
Computed at three lags on the newest data, using only published date pairs. **Each family loses its 10-30
cohort** because 10-30 deaths is blank (§1.1), so each has three members instead of four.

| lag | cohorts used (T) | values | mean |
|---|---|---|---|
| **L = 6** | 10-22, 10-23, 10-25 | 4992/9816 = 0.508557; 5026/9876 = 0.508910; 5103/10060 = 0.507257 | **0.508241** |
| **L = 7** | 10-21, 10-22, 10-24 | 4992/9765 = 0.511214; 5026/9816 = 0.512021; 5103/9964 = 0.512144 | **0.511793** |
| L = 8 | 10-20, 10-21, 10-23 | 4992/9704 = 0.514427; 5026/9765 = 0.514794; 5103/9876 = 0.516626 | **0.515282** |

[L=6: 9816 × 0.508 = 4986.528; 4992 − 4986.528 = 5.472; /9816 = 0.000557 → 0.508557 ✓.
9876 × 0.508 = 5017.008; 5026 − 5017.008 = 8.992; /9876 = 0.000910 → 0.508910 ✓.
10060 × 0.507 = 5100.42; 5103 − 5100.42 = 2.58; /10060 = 0.000257 → 0.507257 ✓.
Sum 0.508557 + 0.508910 = 1.017467; + 0.507257 = 1.524724; /3 = **0.508241** ✓.
L=7: 9765 × 0.511 = 4989.915; +2.085/9765 = 0.000214 → 0.511214 ✓. 9816 × 0.512 = 5025.792; +0.208/9816 =
0.000021 → 0.512021 ✓. 9964 × 0.512 = 5101.568; +1.432/9964 = 0.000144 → 0.512144 ✓.
Sum 1.023235 + 0.512144 = 1.535379; /3 = **0.511793** ✓.
L=8: 9704 × 0.514 = 4987.856; +4.144/9704 = 0.000427 → 0.514427 ✓. 9765 × 0.5147 = 5025.086; +0.914/9765 =
0.000094 → 0.514794 ✓. 9876 × 0.5166 = 5102.74; +0.26/9876 = 0.000026 → 0.516626 ✓.
Sum 1.029221 + 0.516626 = 1.545847; /3 = **0.515282** ✓.]

> **Week-over-week the whole L-scan drifted *up* again, a near-uniform second step:**
> L=6 0.506430 → **0.508241** (+0.00181); L=7 0.510142 → **0.511793** (+0.00165); L=8 0.513472 →
> **0.515282** (+0.00181). The **L=6→L=8 spread is 0.515282 − 0.508241 = 0.007041** against the mechanical
> prediction of two extra days of death accrual over the mean L=6 denominator
> ((9816 + 9876 + 10060)/3 = 29752/3 = 9917.33): 2 × 37.429 / 9917.33 = 74.858/9917.33 = **0.007548**.
> Observed is **0.000507 below** mechanics, against −0.0014 last week — i.e. **converging back toward
> mechanics**, so last week's faint hint of lag shortening has faded. **No lag debit** (§4.1 item 7 = 0.000).
> Internal scatter: L=6 span 0.001653, **L=7 span 0.000930 (tightest)**, L=8 span 0.002199. L=7 being
> tightest supports retaining it as the primary family, as in all fourteen prior runs.

**Other CFR readings at the anchor, for triangulation:**
- Crude at anchor **0.487532**; drift since 10-24 = **+0.000240/day** (a third of last week's).
- 7-day incremental **0.520875**; contemporaneous 3-point flow **0.514769**; de-lagged flow **0.512687**.
- **14-day smoothed** 10-17 → 10-31: cases 10467 − 9455 = **1012**, deaths 5103 − 4561 = **542**, ratio
  542/1012 = **0.535573** [1012 × 0.535573 = 542.0 ✓]. Preceding 14 days (10-03 → 10-17): cases
  9455 − 8544 = **911**, deaths 4561 − 4114 = **447**, ratio 447/911 = **0.490670** [911 × 0.490670 = 447.0
  ✓]. **+9.1%**. *Read with care:* this window wholly contains the 10-18…10-24 death surge and lags the
  7-day family by construction; it is the slowest estimator in the file and has not yet absorbed the
  reversion.
- Flow resolved-outcome CFR 10-24 → 10-31 (7 d): deaths **262**, recoveries **154** → 262/416 =
  **0.629808** [416 × 0.629808 = 262.0 ✓], **down from 0.665738**, because recovery booking rose to 154/7 =
  **22.000/day** from 20.000/day (+10.0%) while death booking fell 39.833 → **37.429/day** (−6.0%).
- Pooled resolved-outcome CFR at 10-31 (known biased **up**) = 5103/(5103 + 2824) = 5103/7927 =
  **0.643749** [7927 × 0.6437 = 5102.61; +0.39/7927 = 0.000049 ✓]. Its fall **resumed**:
  0.6595 → 0.6483 → 0.6479 → 0.6435 → 0.6445 → **0.6437**.

> **Adopted `CFR_obs` (confirmed-case CFR, DRC, current) = 0.511**, plausible range **[0.479, 0.543]**.
> Placed by the standing rule used in all fourteen prior runs — at/just below the L=7 cohort mean, between
> L=6 and L=7 (this week L=6 = 0.508241, L=7 = 0.511793 → **0.511**), a **+0.2%** move from 0.510
> (0.511/0.510 = 1.00196).
> **The range is narrowed from ±7.0% back to ±6.3%** (0.511 × 0.063 = 0.032193 → [0.479, 0.543]), the
> pre-flip width. The sole reason the 10-27 run widened to ±7.0% was the sign flip of the flow-vs-cohort
> gap; that flip has resolved (gap +0.042 → **+0.003** contemporaneous, +0.071 → **+0.001** de-lagged), so
> the widening is withdrawn. I do **not** narrow below ±6.3%: the 10-30 parse corruption (§1.1) is a fresh,
> different instability on the death side, and one L-scan cohort was lost in every family.
>
> *Why the cohort estimator remains the level.* Case incidence is now *accelerating* (+9.6% on the 3-point
> 7-day mean) while deaths are flat. Under accelerating case incidence every contemporaneous flow CFR is
> biased **down** (the death numerator reflects a smaller earlier cohort) — and the flow family duly fell
> 6.8%. Last week, under decelerating cases, it rose 21.2%. D(T+L)/C(T) is growth-rate-invariant by
> construction and its internal scatter is 0.0009–0.0022. **Crucially, the cohort estimator drifted up in
> both weeks, in opposite growth regimes** — so its rise is a genuine level move, not a growth artefact.
> It remains the arbiter.

### 3.3 Signal C — count-harmonisation sweeps: direction and metric-ordering only; clock at 101 days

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

**Sweep clock: 07-22 → 10-31 = 101 days** (9 d to 07-31 + 31 d Aug + 30 d Sep + 31 d Oct) against a visible
inter-sweep cadence of 32 / 7 / 16 days. Linear pro-rating of the last full interval would imply
101/16 × 11.40% = **71.96%** of cases and 101/16 × 18.97% = **119.75%** held-but-unprinted
[6.3125 × 11.40 = 71.9625; 6.3125 × 18.97 = 119.7496 ✓]. **A >100% held death stock is impossible**, against
a window whose largest booking multiple is 1.336× (§3.0). **Signal C therefore contributes direction and
metric ordering only (deaths ~1.66× more under-ascertained than cases in depth) and no magnitude.** The debit
for the lengthening clock is held at −0.004 (§4.1 item 9); it is not increased, because the 10-03 backfill
and the mirror's repeated retrospective fills remain standing in-repo evidence that held material does reach
print, which bounds the *permanent* share of the gap — and permanence is what this file measures.

*Last week's alternative reading, now largely closed off.* The 10-27 run flagged that the +19.0% death surge,
spread evenly with no single-day outlier, could in principle be a **diffuse** retrospective sweep of
community deaths (which would mean r_d was *rising*). This week the death flow **reverted to flat** and the
flow CFR fell 6.8%, while **no correction/republication event fired for a fourth week**. A genuine
retrospective capture of previously-missed deaths does not revert within one week. The diffuse-sweep reading
is therefore **down-weighted** (§7, §8 item 3) — it is not credited as a positive to r_d, and it is no longer
the dominant interpretive risk.

### 3.4 Signal D — within-register death recording (r_A): the no-outcome-share test reaches stationarity

Computed **at the anchor**: C = 10467, D = 5103, R = 2824.
- Resolved outcomes = 5103 + 2824 = **7927**; cases with no recorded outcome = 10467 − 7927 = **2540**;
  share = 2540/10467 = **24.267%** [10467 × 0.2426 = 2539.30; 0.70/10467 = 0.0000669 → 0.2426669 ✓].
- **The share fell for a third consecutive week:** 27.72% (09-16) → 26.73% → 25.98% → 25.456% → 25.462% →
  25.126% (10-18) → 24.619% (10-24) → **24.267% (10-31)**, i.e. **−0.352 pp** in 7 days (−0.0503 pp/day,
  against −0.0845 pp/day last week). The no-outcome stock rose 2453 → 2540 = **+3.5%** while cumulative
  cases rose 9964 → 10467 = **+5.0%** and resolved outcomes rose 7511 → 7927 = **+5.5%**.

Under perfect outcome recording the no-outcome stock should equal the cases confirmed within the last
~(mean confirmation→outcome-recording lag) days. Cases confirmed in trailing windows to 10-31:

| trailing window (to 10-31) | cases confirmed | share of 10467 | excess over the observed 24.267% |
|---|---|---|---|
| 21 d (10-10 → 10-31) | 10467 − 8978 = 1489 | **14.226%** | **10.04 pp** |
| 28 d (10-03 → 10-31) | 10467 − 8544 = 1923 | **18.372%** | **5.90 pp** |
| 31 d (09-30 → 10-31) | 10467 − 8300 = 2167 | **20.703%** | **3.56 pp** |
| 34 d (09-27 → 10-31) | 10467 − 8116 = 2351 | **22.461%** | **1.81 pp** |
| 37 d (09-24 → 10-31) | 10467 − 7946 = 2521 | **24.085%** | **0.18 pp** |
| **~37.34 d** | **≈ 2540** | **≈ 24.267%** | **0 (vanishes)** |
| 38 d (09-23 → 10-31) | 10467 − 7890 = 2577 | **24.620%** | −0.35 pp (none) |

[10467 × 0.142257 = 1489.0 ✓; × 0.183720 = 1923.0 ✓; × 0.207032 = 2167.0 ✓; × 0.224610 = 2351.0 ✓;
× 0.240853 = 2521.0 ✓; × 0.246202 = 2577.0 ✓.
Interpolation: (24.267 − 24.085)/(24.620 − 24.085) = 0.182/0.535 = 0.3402 → 37 + 0.34 ≈ **37.34 d**.]

**The vanishing window moved 25 → 27 → 28 → ~30.5 → ~34 → ~36.5 → ~37.45 → ~37.34 days**, i.e. it
**shortened by 0.11 d while the anchor moved +7 d**. Against the prior rates (+0.44, +0.31, +0.15 d/d) this
is **stationarity, reached for the first time**. That is the behaviour expected once outcome booking has
fully caught up with the incidence curve, and it is the strongest favourable register signal in the series.

**Supporting quality signals, mixed:**
- Total outcome booking 10-24 → 10-31 (7 d): deaths 262 (**37.429/day**) + recoveries 154 (**22.000/day**)
  = 416 = **59.429/day**, against 10-18 → 10-24 (6 d) 359 = **59.833/day** → **−0.7%** (essentially flat),
  against a **+4.6%** rise in confirmations. **So the register is no longer clearing work faster than new
  work arrives** — it is roughly keeping pace. This is mildly adverse relative to last week and is why the
  item-5 credit is reduced below last week's.
- Composition partly re-balanced: recovery booking 20.00 → **22.00/day** (**+10.0%**), death booking
  39.83 → **37.43/day** (**−6.0%**). The recovery side has now swung −30.5%, +35.6%, −17.5%, **+10.0%** —
  still oscillating, but with falling amplitude.
- Pooled resolved-outcome CFR resumed its fall (0.644521 → 0.643749).

I therefore narrow the unaccounted bracket to **0–8.5%** (from 0–9.0%) with a working centre of **~3.8%**
(from 4.0%), crediting the third consecutive fall in the no-outcome share and, above all, the stationarity of
the vanishing window — while declining to narrow further because the booking rate flattened and the recovery
component still oscillates.

Converting to missed deaths (at 10-31, C = 10467, D = 5103), with the share of the truly-lost who died set at
25/33/45%:

| unaccounted share | count (of 10467) | died share | missed deaths | implied r_A |
|---|---|---|---|---|
| 2.0% | 209 | 25% | 52 | 5103/5155 = **0.990** [5155 − 52 = 5103 ✓] |
| 3.8% | 398 | 33% | 131 | 5103/5234 = **0.975** [5234 − 131 = 5103 ✓] |
| 8.5% | 890 | 45% | 400 | 5103/5503 = **0.927** [5503 − 400 = 5103 ✓] |

*Cross-check that the register does not force a loss (the formal pending-vs-lost guard).* At
`CFR_obs` = 0.511, expected eventual deaths among the 10467 confirmed by 10-31 = 10467 × 0.511 = **5349**
[10467 × 0.5 = 5233.5; 10467 × 0.011 = 115.137; sum = 5348.637 ✓] (recorded 5103 = 95.40%), and expected
eventual recoveries = 10467 − 5349 = **5118** (recorded 2824 = 55.18%); pending = (5349 − 5103) +
(5118 − 2824) = 246 + 2294 = **2540** = exactly the observed no-outcome stock ✓. Deaths precede recoveries,
so the ordering is expected; the point is that the aggregate arithmetic is **fully satisfiable with no lost
outcomes**, so within-register loss must be inferred from quality signals rather than forced. **This is the
guard the task requires against reading *delay* as underreporting, and it passes exactly at the anchor.**

> **r_A ("within-register death recording") bracket 0.927–0.990, adopted centre 0.964** (prior 0.962,
> bracket 0.923–0.990). Placement rule unchanged: ~0.011 below the working point (0.975 − 0.011 = 0.964) and
> ~0.006 above the bracket midpoint ((0.927 + 0.990)/2 = 0.9585; 0.9585 + 0.006 = 0.9645) → **0.964**. The
> prior's pre-registered test (e) required the no-outcome share **below ~24%** before r_A could go to 0.966;
> at **24.267%** it does **not** fire, so the standing placement rule governs and the move is +0.002, the
> same step size as last week.

### 3.5 Signal E — the suspected-death channel (deaths only), now dark for **112 days**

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
- The channel is 7 days darker still (**112 days**) — adverse, and un-narrowable.
- The extrapolation stretch from the frozen July calibration **narrowed** to 37.429/24.0 = **1.560×**
  (1.660× last week) — favourable, because the current death flow has moved back toward the regime in which
  the July calibration was taken. Track: 1.600, 1.797, 1.396, 1.172, 1.243, 1.333, 1.385, 1.660, **1.560**.

> **r_B held at 0.807** (prior 0.807). Named judgement: the two changes are of the same token size
> (−0.001 for seven more dark days, +0.001 for the de-stretched calibration) and cancel. I decline to apply
> a mechanical weekly ratchet on a channel that produced no new information — the staleness of a dark channel
> is primarily an argument about *uncertainty*, not about *level*. r_B remains the **widest single input**
> to the deaths interval (0.690–0.941, span **0.251**) and the single largest reason the deaths low tail is
> long.

### 3.6 Signal F — capacity / isolation: the bottleneck signature **partially reverses**

`national_suspected_cases_in_isolation`, at and around the anchor (10-26 … 10-29 mirror-sourced; 10-30 and
10-31 parser-sourced; 10-25 blank; 10-27's value is the github-retained 936, the parser's 36 being a
rejected fragment, §1.1):

| date | isolation stock | cases in prior 7 d | suspects isolated per weekly confirmed case | check |
|---|---|---|---|---|
| 10-24 (prior anchor) | 1008 | 509 | 1.980 | 509 × 1.98036 = 1008.0 ✓ |
| 10-26 | 999 | 504 | 1.982 | 504 × 1.98214 = 999.0 ✓ |
| 10-27 | 936 | 489 | 1.914 | 489 × 1.91411 = 936.0 ✓ |
| 10-28 | 1052 | 509 | 2.067 | 509 × 2.06680 = 1052.0 ✓ |
| 10-29 | 1101 | 535 | **2.058** | 535 × 2.05794 = 1101.0 ✓ |
| 10-30 | 1002 | 538 | **1.862** | 538 × 1.86245 = 1002.0 ✓ |
| **10-31 (anchor)** | **980** | **503** | **1.948** | 503 × 1.94831 = 980.0 ✓ |

Three-point mean at the anchor (10-29, 10-30, 10-31) = (2.05794 + 1.86245 + 1.94831)/3 = 5.86870/3 =
**1.956**, against last week's **2.201** → **−11.1%** [2.201 × 0.88878 = 1.956 ✓]. Absolute stock, three-point
= (1101 + 1002 + 980)/3 = 3083/3 = **1027.67**, against 1052.00 → **−2.3%** [1052.00 × 0.97687 = 1027.67 ✓].

**Throughput signal (confirmations per unit of isolation stock), 7-day cases ÷ same-day stock:** 10-29,
535/1101 = **0.485922**; 10-30, 538/1002 = **0.536926**; 10-31, 503/980 = **0.513265** [1101 × 0.485922 =
535.0 ✓; 1002 × 0.536926 = 538.0 ✓; 980 × 0.513265 = 503.0 ✓]. Three-point mean
(0.485922 + 0.536926 + 0.513265)/3 = 1.536113/3 = **0.512038**, against 0.457323 last week → **+12.0%**
[0.457323 × 1.11964 = 0.512 ✓].

**Reading — the escalation's own trigger has lapsed, but the prior's full-reversal test did not fire.** The
2026-10-13 threshold honoured last week was "stock above ~1000 **with the per-case ratio above ~2.2**". The
ratio is now **1.956**, clearly below 2.2, so **that clause has lapsed**; throughput recovered +12.0% and the
stock fell 2.3%, with the last two days at 1002 and 980. But the prior's pre-registered test (b) required
**stock 3-point below ~1000 AND throughput above ~0.52** for a full reversal; at **1027.67** and **0.512**
**neither clause is met**, though both are close. I therefore take a **partial** reversal: **debit reduced
from −0.004 to −0.002** (§4.1 item 6) — halfway back, not to the −0.001 that test (b) reserved for a full
reversal. The same logic restores **half** the ratio notch in §4.2.

**The investigation-queue channel is dark for 88 days** (13393 at 08-04). Computing it against the anchor
gives 13393/10467 = 1.280, an **artefact** of a frozen numerator over a growing denominator, not evidence.
Last measured queue growth: 12010 (07-25) → 14673 (08-05) = +2663/11 d = **+242.1/day**; extrapolated 88 days
from 08-04 gives 13393 + 88 × 242.1 = 13393 + 21305 = **34698** (used only for the feasibility check in §4.4,
flagged as extrapolation, not observation).

### 3.7 Signal G — reporting-system state, net

Positives: the mirror **advanced 10-21 → 10-29** (8 days) and **confirmed the previously parser-only anchor
10-24 (9964/4841) exactly** — 10-24 left `insp_gap_fallbacks` with no conflict recorded, the third
consecutive week in which the direct parser has been independently vindicated; the series extended seven
days; **21 consecutive dated rows (10-09 … 10-31) carry cases**, 20 of them deaths; no value was withdrawn or
revised; the no-outcome share fell a third week and its vanishing window reached **stationarity**; the
isolation bottleneck partially reversed; and the flow/cohort CFR families **re-converged** (bracket 0.0021).

Negatives: **a corrupt parsed death level at 10-30 (5372) was emitted by the same direct-parse channel that
supplies the anchor** and had to be rejected, leaving 10-30 deaths blank; **a new parser–mirror conflict at
10-27** (isolation 936 vs 36), the first in three weeks; the anchor is **parser-only, two days beyond the
mirror**; **10-07 and 10-08 remain blank** on cases and deaths with the mirror three weeks past them;
**10-15, 10-20, 10-22 and 10-23 are all permanently parser-only** (the mirror skipped them) — four permanent
mirror gaps, up from one, firing the prior's test (f); **no republication/correction event for a fourth
week**; `suspected deaths` **112 days** dark; `suspected cases` / investigation queue **88 days** dark; the
harmonisation clock is at **101 days**.

Net: **surveillance throughput clearly improved; pipeline provenance mixed — corroboration of levels is at
its best of the outbreak, while the parse channel showed its first primary-metric corruption.** On balance
roughly neutral for the *median* and favourable for the *width*, which is why the medians barely move while
both intervals narrow.

### 3.8 Signal H — what this repository cannot measure (widen only, never shift)

`Grep` across `data/` for `burial|community.?death|abscond|M23|refus|turnaround|distrust|vaccin|insecur|
probable|case.?fatality|contact.?trac` (case-insensitive) returns **0 matches in 0 files**, re-run this week.
The task lists community-death share and unsafe burials, contact-follow-up gaps, suspected cases never
tested, and care-seeking/access barriers (distrust, mild presentation, abscondments, insecurity/access gaps)
among the signals to triangulate. For DRC **this repository contains no measurement of any of them**:

| task signal | in-repo measurement for DRC? | handled how |
|---|---|---|
| observed vs expected CFR | **yes** — §3.1, §3.2, §4.2 | drives both medians |
| deaths among recent cases not yet occurred/reported (delay guard) | **yes** — §3.4 cross-check | prevents delay being read as underreporting |
| community-death share / unsafe burials | **no** | widen; deaths low tail |
| contact-follow-up gaps | **no for DRC** (Uganda's 821/831 = 98.8% is a *Uganda* figure and is not transferred) | widen |
| suspected cases never tested | **partial only** — queue 88 days stale; isolation stock live but is a queue, not an outcome | feasibility (§4.4) and §3.6 direction; caps the case low tail |
| care-seeking / access barriers, abscondments, insecurity | **no** | widen; both low tails |
| count harmonisation | **yes** — §3.3, but direction/ordering only | sets r_d > r_c ordering |
| lab turnaround | **no** — still the single most-missed field; §3.6's throughput recovery is the closest proxy and is indirect | widen |

Because the unmeasured channels all point the same way (more loss), the deaths distribution keeps a **longer
low tail than high tail**.

---

## 4. Combining into ONE distribution per metric

### 4.1 Deaths

| # | channel / signal | in-repo basis | implied factor or push |
|---|---|---|---|
| **A** | deaths of confirmed cases never recorded | no-outcome-share test at the anchor, bracket 0–8.5% of cases, working centre 3.8%, × 25–45% dying (§3.4) | r_A ≈ 0.927–0.990, centre **0.964** |
| **B** | deaths of people never confirmed as cases | suspected-death pool, stock and flow readings (§3.5); July-calibration stretch now **1.560×** | r_B ≈ 0.690–0.941, centre **0.807** |
| 1 | anchor **3 days** old; series extended 7 days; anchor **2** days beyond the mirror (was 3); 21 consecutive rows on cases; no value withdrawn or revised (§1.1, §3.7) | timeliness and continuity, both improved | **+0.003** (was +0.002) |
| 2 | **mirror advanced to 10-29 and confirmed the previously parser-only anchor 10-24 exactly**; third consecutive vindication (§1.1) | the prior's pre-registered test (a), which specified **~+0.002** for exactly this outcome | **+0.002** (honouring the pre-registration) |
| 3 | the mirror's 8-day advance (filling 10-24 … 10-29 after the fact) renews the demonstration that publication gaps are delay, not loss — but 10-07/10-08 were still not filled (§1.1) | delay-not-loss evidence renewed, not strengthened | **+0.001** (held) |
| 4 | **10-07/10-08 still blank** with the mirror three weeks past them; **10-15, 10-20, 10-22, 10-23 all still parser-only** with the mirror at 10-29 — four permanent mirror gaps, up from one (§1.1) | the prior's pre-registered test (f): add a further −0.001 for a hardening pattern of permanent mirror gaps | **−0.005** (was −0.004) |
| 5 | no-outcome share fell a third week (24.619% → 24.267%); **vanishing window reached stationarity** (~37.45 → ~37.34 d over +7 anchor days); **but** outcome booking flat (−0.7%) against confirmations +4.6% (§3.4) | the headline diagnostic reached its strongest state yet, but the booking-rate component turned mildly adverse | **+0.002** (was +0.003) |
| 6 | isolation 3-point stock **1027.67** (−2.3%), per-case ratio **1.956** (−11.1%, **back below the 2.2 trigger**), throughput **0.512** (+12.0%) (§3.6) | the escalation's own trigger lapsed, but the prior's test (b) full-reversal clauses (stock < 1000 **and** throughput > 0.52) did **not** fire | **−0.002** (was −0.004): partial reversal |
| 7 | L-scan drifted up a near-uniform +0.0017/+0.0018 for a second week; L=6→L=8 spread **0.007041** vs mechanical **0.007548**, residual −0.000507, converging from −0.0014 (§3.2) | lag-shortening hint faded | **0.000** |
| 8 | suspected-death indicator dark **112 days** (was 105); stretch 1.660× → **1.560×** (§3.5) | weaker death channel, un-narrowable; stretch improvement offsets the extra dark days | **−0.003** (held) |
| 9 | harmonisation sweeps: **101 days** since 07-22 (was 94); linear model implies an impossible 120% held death stock; no dump in the window (max 1.336×) (§3.3) | direction and metric ordering only | **−0.004** (held) |
| 10 | **no new correction event for a fourth week** (`outdated_INSP_reports.csv` unchanged, newest 26 days old) (§1.1) | too stale to earn credit | **0.000** (held) |
| 11 | the death surge reverted: deaths 3-point 7-day **+0.25%** (flat) vs cases **+9.6%**; flow CFR **−6.8%**; crude drift slowed to +0.000240/day; **no correction event fired** (§3.0, §3.1, §3.3) | last week's "diffuse retrospective death capture" reading loses ground — such a capture does not revert in one week — but the repo still cannot *prove* the alternative | **0.000** — treated as a resolved *uncertainty* (narrowing the width, §4.1 closing note) rather than as a median credit |
| 12 | **NEW: the direct-parse channel emitted a corrupt death level at 10-30 (5372, non-monotone) that had to be rejected; a new parser–mirror conflict at 10-27; the anchor comes from that same channel** (§1.1) | the one primary-metric corruption this week was a **death** value immediately adjacent to the anchor; the combiner's monotonicity guard did catch it, which halves what would otherwise be a −0.004 debit | **−0.002**, with the remainder carried as deaths **width** |
| — | community-death share, unsafe burials, insecurity, lab turnaround, DRC contact follow-up, care-seeking barriers, suspected-never-tested (§3.8) | **not in repo** | widen only |

**The oscillation-damping rule (carried over).** I credit at **half weight** any directional item whose sign
flipped relative to the previous run *and* which rests on a single weekly diagnostic that has demonstrably
oscillated. **No item qualifies this week.** Item 6's move is a *partial* reversal governed by a
pre-registered test that did not fully fire — explicitly sized at half, which is the damping already applied.
Item 5 is reduced on its own merits (booking rate), not damped. Items 1, 2 and 4 rest on pre-registered
thresholds or on directly observed provenance facts.

**Arithmetic.** Naive independent product of the two measurable channels:
0.964 × 0.807 = **0.777948** [0.964 × 0.8 = 0.771200; 0.964 × 0.007 = 0.006748; sum = 0.777948 ✓].
That double-counts, because part of the suspected-death pool consists of already-confirmed cases' deaths
(channel A material). The standing overlap credit is **+0.041 at a channel-A loss centre of 4.0%**, scaled
proportionally to this week's loss centre 1 − 0.964 = **3.6%**: 0.041 × (3.6/4.0) = 0.041 × 0.90 =
**0.03690 → +0.037**.
0.777948 + 0.037 = **0.814948**.
Net the directional items:
+0.003 + 0.002 + 0.001 − 0.005 + 0.002 − 0.002 + 0.000 − 0.003 − 0.004 + 0.000 + 0.000 − 0.002 = **−0.008**
[running: 0.003; +0.002 = 0.005; +0.001 = 0.006; −0.005 = 0.001; +0.002 = 0.003; −0.002 = 0.001;
+0.000 = 0.001; −0.003 = −0.002; −0.004 = −0.006; +0.000 = −0.006; +0.000 = −0.006; −0.002 = −0.008 ✓].
0.814948 − 0.008 = **0.806948** → **0.807** at 3 dp.

**Rounding judgement (named).** The computed value 0.806948 rounds naturally to **0.807**. No conservatism
toward the prior is applied. Adopted **r_d = 0.807**.

*Reconciliation with last week:* product **+0.001614** (0.777948 vs 0.776334, from r_A +0.002 with r_B held),
overlap **−0.002** (0.037 vs 0.039, because less channel-A material remains to de-double-count), directional
**−0.001** (−0.008 vs −0.007) → net **−0.001386**, i.e. 0.808334 → 0.806948 ✓.

> **DRC deaths: reporting rate r_d median 0.807; 90% [0.645, 0.921].** Factor median **1.24**, 90%
> [1.09, 1.55]. (Prior 0.808 / 1.24, 90% [0.642, 0.924].) The median is **essentially unchanged (−0.001)**:
> this week's favourable items (anchor closer to the mirror, third mirror vindication, bottleneck partially
> reversed, r_A up) are almost exactly offset by the hardening permanent-gap pattern and the new parse
> corruption on deaths. **The interval narrows by 0.006:** 90% width 0.282 → **0.276**, low tail
> 0.166 → **0.162**, high tail 0.116 → **0.114**. The narrowing is the prior's pre-registered test (a)
> narrowing (to ~0.278), **taken in full this time** — last week only 0.002 of it was taken because the
> flow-vs-cohort CFR gap had changed sign, and **that instability has now resolved** (§3.1) — plus a further
> 0.002 for the resolution of the death-surge ambiguity (item 11), less a hold-back for the 10-30 parse
> corruption, which is why I stop at 0.276 and not lower. The low tail stays longer than the high tail for
> the unmeasurable channels of §3.8. The high tail is checked against the joint-accounting floor in §4.4,
> where it is **comfortably non-binding** (binding point ≈ 0.936 against hi90 = 0.921).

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
relative to deaths. Prior runs: 0.727, 0.727, 0.726, 0.728, **0.725**.

| direction | evidence this week | strength |
|---|---|---|
| **up** (cases better relative to deaths) | the isolation bottleneck partially reversed: per-case ratio **1.956** (−11.1%, back below the 2.2 trigger), throughput **+12.0%**, stock −2.3%, confirmations **+9.6%** (§3.6) | **moderate**: the one mechanism in the repo that hits *cases* specifically has eased — more suspects cleared, more confirmations produced per unit of held stock |
| **down** (cases worse) | the lag-invariant cohort L-scan drifted **up** at all three lags for a **second** consecutive week (L=7 0.510142 → **0.511793**, +0.32%), and this time in the opposite growth regime | **moderate**: two consecutive rises in the only growth-invariant estimator, across decelerating *and* accelerating case incidence, is a genuine level move; at constant `p_true` it lowers the ratio |
| **neutral / discounted** | 3-point 7-day flow CFR **−6.8%**; 7-day incremental 0.5209; crude drift slowed; 14-day smoothed +9.1% | **weak**: under *accelerating* case incidence every contemporaneous flow reading is mechanically biased *down*, so its fall is largely an artefact; the 14-day figure still contains the death surge |
| **up** | mirror vindicated the anchor a third time; no-outcome share improving | **weak**: register/pipeline facts, not case-ascertainment findings |

> **Judgement: hold the ratio at 0.725 — a half-pass-through step down, offset by a half-restoration of last
> week's Signal F notch.**
> *Step 1, the standing half-pass-through rule.* `CFR_obs` rose 0.510 → 0.511. `p_true` is a slow-moving
> population quantity: it can drift with treatment access and the infected age/comorbidity mix, but not
> materially in seven days. Holding **p_true** fixed at 0.36975 forces the ratio to 0.36975/0.511 =
> **0.723581** [0.511 × 0.723581 = 0.369750 ✓]; holding the **ratio** fixed at 0.725 forces p_true up to
> 0.511 × 0.725 = **0.370475**. Half pass-through: (0.725 + 0.723581)/2 = 1.448581/2 = 0.724291 → **0.724**.
> *Step 2, restore half the Signal F notch.* The 10-27 run cut the ratio 0.727 → 0.725 (a 0.002 notch) for
> the isolation/throughput bottleneck. This week the bottleneck's own trigger (per-case ratio > 2.2) has
> **lapsed** (1.956) and throughput recovered +12.0% — but the prior's pre-registered test (b), which
> demanded stock < 1000 **and** throughput > 0.52 for a full restoration, did **not** fire (1027.67, 0.512).
> I therefore restore **half** the notch: 0.724 + 0.001 = **0.725**.
> **Neither of the prior's two ratio tests fired.** Test (d) required the L=7 cohort CFR **above ~0.516**
> with the flow CFR above 0.54 before cutting to ~0.718 on full pass-through: L=7 is **0.511793** and the
> flow CFR is **0.514769**, so neither clause holds. The 10-20 test for *raising* the ratio to ~0.732
> required L=7 **below ~0.504**: it rose instead. The move made here is the convention plus one stated,
> pre-registered half-restoration.

p_true = CFR_obs × ratio = 0.511 × 0.725 = **0.370475**
[0.5 × 0.725 = 0.362500; 0.011 × 0.725 = 0.007975; sum = 0.370475 ✓]. (Prior 0.36975 → **+0.000725**, a
0.2% move: exactly the point of the half-pass-through rule — a seven-day move in `CFR_obs` should not move a
structural population parameter.)

r_c = r_d × ratio = 0.807 × 0.725 = **0.585075**
[0.8 × 0.725 = 0.580000; 0.007 × 0.725 = 0.005075; sum = 0.585075 ✓].
Equivalently via the identity: r_c = 0.807 × 0.370475 / 0.511 = 0.298973/0.511 = **0.585075**
[0.807 × 0.370475 = 0.296380 + 0.002593 = 0.298973; 0.511 × 0.585075 = 0.298973 ✓]. Exact agreement.
Adopted **r_c = 0.585**.

Sensitivity to `p_true`, holding r_d = 0.807 and CFR_obs = 0.511:

| p_true | r_c = 0.807·p_true/0.511 | factor |
|---|---|---|
| 0.30 | 0.242100/0.511 = **0.474** | 2.11 |
| 0.35 | 0.282450/0.511 = **0.553** | 1.81 |
| **0.370475** | **0.585** | **1.71** |
| 0.45 | 0.363150/0.511 = **0.711** | 1.41 |
| 0.511 | **0.807** | 1.24 |

[0.511 × 0.473777 = 0.242100 ✓; 0.511 × 0.552740 = 0.282450 ✓; 0.511 × 0.710665 = 0.363150 ✓]

Sensitivity to `CFR_obs`, holding r_d = 0.807 and p_true = 0.370475 (numerator 0.298973):
CFR_obs = 0.479 → r_c = 0.298973/0.479 = **0.624** (factor 1.60); CFR_obs = 0.543 → r_c = **0.551**
(factor 1.82). [0.479 × 0.624161 = 0.298973 ✓; 0.543 × 0.550595 = 0.298973 ✓]

Adopted median **r_c = 0.585** — a care/access multiplier of 0.370475/0.100 = **3.70×** over the Uganda
benchmark CFR (unchanged), and 0.370475/0.511 = **0.725** of DRC's own confirmed-case CFR. Both sit strictly
inside the bracket set by the two in-repo anchors.

> **DRC cases: reporting rate r_c median 0.585; 90% [0.392, 0.778].** Factor median **1.71**, 90%
> [1.29, 2.55]. (Prior 0.586 / 1.71, 90% [0.390, 0.782].) The **−0.001** on the median is entirely the
> flow-through from r_d (−0.001 × 0.725 = −0.000725), the ratio being held
> [0.808 × 0.725 = 0.585800; 0.807 × 0.725 = 0.585075; difference −0.000725 ✓]. 90% width 0.392 →
> **0.386**, kept symmetric (tails 0.193 each): the dominant uncertainty — `p_true` between two bracketing
> in-repo anchors — is roughly symmetric in r_c space; the unmeasured downward channels of §3.8 set the
> *width*, and the low tail is separately capped by the queue-feasibility check (§4.4). The −0.006
> narrowing mirrors the deaths narrowing and rests on the same two facts: the `CFR_obs` range came back from
> ±7.0% to ±6.3% because the flow/cohort sign flip resolved, and the mirror vindicated the anchor a third
> time.

### 4.3 Why cases and deaths differ, justified from the evidence

The missing cases are overwhelmingly **mild-to-moderate infections that never seek care, never generate an
alert, and survive** — invisible by construction, and entirely outside any channel this repository measures.
A death produces a body and a burial, and in this response is actively hunted: the **direct in-repo proof**
is the 07-22 sweep, which recovered material **1.66× deeper in deaths than in cases** proportionally (18.97%
vs 11.40% of pre-event cumulative) with an internal batch CFR of **0.678** against a running 0.4945
(**1.37×** more death-heavy). The system retrospectively recovers missed deaths and publication gaps (the
10-03 backfill; the mirror's repeated 8-day retrospective fills) and it does **not** retrospectively recover
missed mild cases. Hence r_d > r_c by a wide margin throughout.

**This week the live case-side mechanism weakened but did not vanish.** The isolation/throughput signature
(§3.6) that appeared last week has partially reversed — the per-case ratio fell back below its 2.2 trigger
and throughput recovered 12.0% — which is why half the ratio notch was restored. But the 3-point stock is
still above 1000 and still near the series high; a queue of ~980–1100 suspects held against ~503 weekly
confirmations remains a reservoir of potentially unconfirmed infection that has no death-side counterpart.

This week: **r_d − r_c = 0.807 − 0.585 = 0.222** (unchanged), and r_d/r_c = 0.807/0.585 = **1.379487** =
CFR_obs/p_true = 0.511/0.370475 = **1.379310** [0.370475 × 1.379310 = 0.511000 ✓; the 0.01% discrepancy is
the 3-dp rounding of r_c ✓]. The gap is stable in both absolute and ratio terms for a second week, which is
what one expects of a structural differential.

Second, independent reason the two differ in *interval shape*: the deaths distribution has two separately
estimable channels (r_A, r_B) whose pessimistic combination is bounded below by in-repo arithmetic and whose
optimistic combination is bounded above by the p_m floor (§4.4), so it is left-skewed (tails 0.162/0.114);
the cases distribution rests on a single unmeasurable parameter (`p_true`) that is symmetric between its two
in-repo anchors, so it is symmetric (tails 0.193/0.193) and much wider.

### 4.4 Joint-accounting check — does the pair hang together mechanistically?

Write true deaths = confirmed deaths + (unrecorded deaths of confirmed cases, U) + (deaths among
never-confirmed cases, p_m × M_c), where M_c = C_rep(1/r_c − 1). At the anchor C_rep = 10467, D_rep = 5103.

- **At the medians:** C_true = 10467/0.585 = **17892** [0.585 × 17892 = 8946 + 1520.82 = 10466.82 ✓];
  M_c = 17892 − 10467 = **7425**. D_true = 5103/0.807 = **6323** [0.807 × 6323 = 5058.4 + 44.26 = 5102.66
  ✓], missed deaths = 1220. With r_A = 0.964, U = 5103(1/0.964 − 1) = 5103 × 0.0373444 = **191**
  [5103/0.964 = 5293.6; 5293.6 − 5103 = 190.6 ✓], leaving 1220 − 191 = 1029 deaths among 7425 missed cases →
  **p_m = 1029/7425 = 0.1386** [7425 × 0.1386 = 1029.1 ✓]. A ~13.9% fatality among a never-detected stratum
  (mostly mild survivors plus a minority of unswabbed community deaths) is coherent and sits above the
  Uganda treated-cohort 0.100. Prior runs: 0.137, 0.130, 0.128, 0.128, 0.1235, 0.1345, 0.1274, 0.1362 —
  **0.1386 is in family**, at the top of it, and consistent with the cohort CFR having drifted up.
- **At the pessimistic tail** (r_c 0.392, r_d 0.645, r_A 0.927): C_true = 10467/0.392 = **26702**
  [0.392 × 26702 = 10680.8 − 213.62 = 10467.18 ✓], M_c = **16235**; D_true = 5103/0.645 = **7912**
  [0.645 × 7912 = 4747.2 + 356.04 = 5103.24 ✓], missed deaths 2809; U = 5103 × (0.073/0.927) =
  5103 × 0.0787487 = **402** [5103/0.927 = 5505.0; 5505.0 − 5103 = 402.0 ✓], leaving 2407/16235 →
  p_m = **0.1483** [16235 × 0.1483 = 2407.6 ✓]. Coherent and appropriately above the median p_m.
- **At the optimistic tail** (r_c 0.778, r_d 0.921, r_A 0.990): C_true = 10467/0.778 = **13454**
  [0.778 × 13454 = 10763.2 − 295.99 = 10467.21 ✓], M_c = **2987**; D_true = 5103/0.921 = **5541**
  [0.921 × 5541 = 4986.9 + 116.36 = 5103.26 ✓], missed deaths 438; U = 5103 × (0.010/0.990) =
  5103 × 0.0101010 = **52**, leaving 386/2987 → p_m = **0.1292** [2987 × 0.1292 = 385.9 ✓]. Comfortably
  above the in-repo floor 0.100.
  *Where would the floor bind?* Set p_m = 0.100 → deaths among missed cases = 0.100 × 2987 = **299**;
  plus U = 52 → missed deaths 351 → D_true = 5103 + 351 = 5454 → r_d = 5103/5454 = **0.9356**
  [5454 × 0.9356 = 5102.76 ✓]. The binding point is r_d hi90 ≈ **0.936**, and this week's **0.921 sits
  0.015 inside it** (last week 0.013 inside). The floor is **not** binding this run.
- **Consistency of `p_true` with the corrected totals:** D_true/C_true = 6323/17892 = **0.353400**
  [17892 × 0.3534 = 6262.2 + 60.83 = 6323.03 ✓]; multiplied by the censoring ratio CFR_obs/crude =
  0.511/0.487532 = **1.048139** [0.487532 × 1.048139 = 0.487532 + 0.023469 = 0.511001 ✓] gives
  0.353400 × 1.048139 = 0.353400 + 0.017013 = **0.370413** [✓] ≈ the adopted p_true **0.370475** (to
  0.00007) ✓. The corrected totals and the CFR-gap identity are mutually consistent.
- **Feasibility against the pending pool (the main brake on the low tail):** 7425 missed cases against the
  last *published* queue of 13393 (08-04) = **55.4%**; against the extrapolated queue at the anchor
  (34698, §3.6) = **21.4%** [34698 × 0.214 = 7425.4 ✓]. At the 5th percentile (r_c 0.392):
  16235/34698 = **46.8%** [34698 × 0.468 = 16238.7 ✓]; at the 95th (r_c 0.778): 2987/34698 = **8.6%**.
  Roughly a fifth of a pool under active investigation being genuine unconfirmed Ebola is plausible; **half
  is a real stretch — which is why lo90 sits at 0.392 and not lower.** The largest group of missed cases
  (mild infections that never generate an alert) never enters the pool at all, which is what makes the
  median feasible. *Qualitative corroboration:* the live isolation stock eased to 980 at the anchor from a
  series high of 1130 nine days earlier — consistent with a modestly smaller unconfirmed pool than last
  week, which is one reason lo90 moved up (0.390 → 0.392) rather than down.

### 4.5 Quantile construction — how the 19 CSV columns were produced

One distribution per metric for the **reporting rate**; the other two quantities are exact monotone
transforms (`underreporting_rate` = 1 − r with the bounds swapped; `underreporting_factor` = 1/r with the
bounds swapped).

Each reporting-rate distribution is a two-piece normal on the median, with each side's scale fixed by its
90% bound: σ = (tail width)/1.6449. Standard-normal z-values used: 1.6449 (5/95), 1.2816 (10/90), 1.0364
(15/85), 0.8416 (20/80), 0.6745 (25/75), 0.5244 (30/70), 0.3853 (35/65), 0.2533 (40/60), 0.1257 (45/55).

**Deaths:** m = 0.807; lower tail 0.162 → σ_L = 0.162/1.6449 = **0.0984860**
[1.6449 × 0.098 = 0.1612002; 1.6449 × 0.000486 = 0.0007994; sum = 0.1619996 ≈ 0.162 ✓]; upper tail 0.114 →
σ_U = 0.114/1.6449 = **0.0693049** [1.6449 × 0.069 = 0.1134981; 1.6449 × 0.0003049 = 0.0005015;
sum = 0.1139996 ≈ 0.114 ✓].

Lower offsets (subtracted from 0.807), each worked by hand:
- 1.2816 σ_L = 0.0984860 + 0.0984860×0.28 (=0.0275761) + 0.0984860×0.0016 (=0.0001576) = **0.1262197**
  → 0.807 − 0.126220 = 0.680780 → **0.681**
- 1.0364 σ_L = 0.0984860 + 0.0984860×0.0364 (=0.0035849) = **0.1020709** → 0.704929 → **0.705**
- 0.8416 σ_L = 0.0787888 + 0.0039394 + 0.0001576 = **0.0828858** → 0.724114 → **0.724**
- 0.6745 σ_L = 0.0590916 + 0.0068940 + 0.0003939 + 0.0000492 = **0.0664287** → 0.740571 → **0.741**
- 0.5244 σ_L = 0.0492430 + 0.0019697 + 0.0003939 + 0.0000394 = **0.0516460** → 0.755354 → **0.755**
- 0.3853 σ_L = 0.0295458 + 0.0078789 + 0.0004924 + 0.0000295 = **0.0379466** → 0.769053 → **0.769**
- 0.2533 σ_L = 0.0246215 + 0.0002955 + 0.0000295 = **0.0249465** → 0.782053 → **0.782**
- 0.1257 σ_L = 0.0098486 + 0.0019697 + 0.0004924 + 0.0000689 = **0.0123796** → 0.794620 → **0.795**
- 1.6449 σ_L = 0.162 → **0.645**

Upper offsets (added to 0.807):
- 0.1257 σ_U = 0.0069305 + 0.0013861 + 0.0003465 + 0.0000485 = **0.0087116** → 0.815712 → **0.816**
- 0.2533 σ_U = 0.0173262 + 0.0002079 + 0.0000208 = **0.0175549** → 0.824555 → **0.825**
- 0.3853 σ_U = 0.0207915 + 0.0055444 + 0.0003465 + 0.0000208 = **0.0267032** → 0.833703 → **0.834**
- 0.5244 σ_U = 0.0346525 + 0.0013861 + 0.0002772 + 0.0000277 = **0.0363435** → 0.843344 → **0.843**
- 0.6745 σ_U = 0.0415829 + 0.0048513 + 0.0002772 + 0.0000347 = **0.0467461** → 0.853746 → **0.854**
- 0.8416 σ_U = 0.0554439 + 0.0027722 + 0.0001109 = **0.0583270** → 0.865327 → **0.865**
- 1.0364 σ_U = 0.0693049 + 0.0025227 = **0.0718276** → 0.878828 → **0.879**
- 1.2816 σ_U = 0.0693049 + 0.0194054 + 0.0001109 = **0.0888212** → 0.895821 → **0.896**
- 1.6449 σ_U = 0.114 → **0.921**

**Cases:** m = 0.585, symmetric with tail 0.193 → σ = 0.193/1.6449 = **0.1173304**
[1.6449 × 0.117 = 0.1924533; 1.6449 × 0.0003304 = 0.0005435; sum = 0.1929968 ≈ 0.193 ✓]. Offsets and the
resulting lo/hi pairs:
- 1.2816σ = 0.1173304 + 0.0328525 + 0.0001877 = **0.1503706** → 0.434629 / 0.735371 → **0.435 / 0.735**
- 1.0364σ = 0.1173304 + 0.0042708 = **0.1216012** → 0.463399 / 0.706601 → **0.463 / 0.707**
- 0.8416σ = 0.0938643 + 0.0046932 + 0.0001877 = **0.0987452** → 0.486255 / 0.683745 → **0.486 / 0.684**
- 0.6745σ = 0.0703982 + 0.0082131 + 0.0004693 + 0.0000587 = **0.0791393** → 0.505861 / 0.664139 →
  **0.506 / 0.664**
- 0.5244σ = 0.0586652 + 0.0023466 + 0.0004693 + 0.0000469 = **0.0615280** → 0.523472 / 0.646528 →
  **0.523 / 0.647**
- 0.3853σ = 0.0351991 + 0.0093864 + 0.0005867 + 0.0000352 = **0.0452074** → 0.539793 / 0.630207 →
  **0.540 / 0.630**
- 0.2533σ = 0.0293326 + 0.0003520 + 0.0000352 = **0.0297198** → 0.555280 / 0.614720 → **0.555 / 0.615**
- 0.1257σ = 0.0117330 + 0.0023466 + 0.0005867 + 0.0000821 = **0.0147484** → 0.570252 / 0.599748 →
  **0.570 / 0.600**
- 1.6449σ = 0.193 → **0.392 / 0.778**

Factor values, each computed by hand as 1/r — **deaths**: 1/0.921 = 1.08578 → 1.09; 1/0.896 = 1.11607 →
1.12; 1/0.879 = 1.13766 → 1.14; 1/0.865 = 1.15607 → 1.16; 1/0.854 = 1.17096 → 1.17; 1/0.843 = 1.18624 →
1.19; 1/0.834 = 1.19904 → 1.20; 1/0.825 = 1.21212 → 1.21; 1/0.816 = 1.22549 → 1.23; 1/0.807 = 1.23916 →
1.24; 1/0.795 = 1.25786 → 1.26; 1/0.782 = 1.27877 → 1.28; 1/0.769 = 1.30039 → 1.30; 1/0.755 = 1.32450 →
1.32; 1/0.741 = 1.34953 → 1.35; 1/0.724 = 1.38122 → 1.38; 1/0.705 = 1.41844 → 1.42; 1/0.681 = 1.46843 →
1.47; 1/0.645 = 1.55039 → 1.55.
**Cases**: 1/0.778 = 1.28535 → 1.29; 1/0.735 = 1.36054 → 1.36; 1/0.707 = 1.41443 → 1.41; 1/0.684 = 1.46199
→ 1.46; 1/0.664 = 1.50602 → 1.51; 1/0.647 = 1.54560 → 1.55; 1/0.630 = 1.58730 → 1.59; 1/0.615 = 1.62602 →
1.63; 1/0.600 = 1.66667 → 1.67; 1/0.585 = 1.70940 → 1.71; 1/0.570 = 1.75439 → 1.75; 1/0.555 = 1.80180 →
1.80; 1/0.540 = 1.85185 → 1.85; 1/0.523 = 1.91205 → 1.91; 1/0.506 = 1.97628 → 1.98; 1/0.486 = 2.05761 →
2.06; 1/0.463 = 2.15983 → 2.16; 1/0.435 = 2.29885 → 2.30; 1/0.392 = 2.55102 → 2.55.

---

## 5. Implied corrected DRC totals (context only; the CSV reports rates/factors)

- **Cases:** 10467 / 0.585 = **~17,892** (90%: 10467/0.778 = **13,454** to 10467/0.392 = **26,702**)
- **Deaths:** 5103 / 0.807 = **~6,323** (90%: 5103/0.921 = **5,541** to 5103/0.645 = **7,912**)
- Implied crude (still right-censored) true CFR = 6323/17892 = **0.3534**; de-censored × 1.048139 =
  **0.3704** ≈ `p_true` **0.370475** ✓ (§4.4).

These are context figures for the reasoning file only; **no count is written to the CSV**.

---

## 6. Distinctions the reader must keep straight

- This is the **permanent** undercount (never captured, *including* reports that arrive late), **not**
  backfill. The companion `*_future-underreporting` runs estimate the recoverable share; nothing from them
  enters these medians.
- **The §3.4 no-outcome stock (2540 cases, 24.27%) is overwhelmingly *pending*, not *lost*.** The §3.4
  cross-check shows the whole stock is exactly accounted for by expected-but-not-yet-booked outcomes
  (246 deaths + 2294 recoveries), so delay is not read as underreporting anywhere in this file. Equivalently,
  the elevated apparent CFR is interpreted only after allowing for deaths among recent cases that have not
  yet occurred or been booked.
- **Last week's death surge reverted and is not treated as a reporting dump in either direction.** It is
  neither credited to r_d (as a diffuse retrospective capture) nor re-read as a lasting lethality shift; the
  growth-invariant cohort estimator absorbed what was durable about it (+0.0017 at L=7) and the flow
  estimators' swing is attributed to the mechanical growth-rate bias, whose sign reversed exactly as cases
  turned from decelerating to accelerating.
- **The 10-30 parsed deaths value 5372 is a misread, not a data point.** It is non-monotone against 5026
  (10-29) and 5103 (10-31) and was correctly rejected by the combiner. The series' blank is authoritative.
  This is the only in-repo figure this week that disagrees with the DRC series, and it is used nowhere.
- **The "4" and "2" on sitreps N°146/N°147 (10-07, 10-08), and the "36" on N°166 (10-27), are parse
  fragments, not data points.** They were correctly dropped or overridden; 10-07/10-08 are now permanently
  absent from the daily series on both primary metrics.
- **The anchor's parser-only provenance is a small concern, now better evidenced on both sides.** The mirror
  has confirmed the same parser's 10-09/10-10, 10-17/10-18 and now 10-24 output exactly; but the same
  channel emitted a corrupt death level at 10-30. The anchor is two days beyond the mirror, monotone, and
  consistent with it.
- Signal C (07-22 sweep) measures the **total current** gap, most of which is recoverable; it stays demoted
  to direction-and-ordering, because its linear extrapolation (120% of the death stock held at 101 days) is
  impossible against a window whose largest booking multiple is 1.336×.
- Nothing here is a forecast of counts, of the epidemic regime (the +9.6% case and +0.25% death moves in
  §3.1 are discussed **only** as evidence about *ascertainment* and about the bias direction of the CFR
  estimators), or of cross-border spillover.
- No operational biological, laboratory, clinical or protocol material was sought, retrieved, restated or
  reconstructed; only population-level surveillance aggregates were used.

---

## 7. What changed versus the 2026-10-27 prior, and why

**Scoring the prior's six pre-registered tests** (its §8 item 14). This week's data resolves all six.

| prior test | outcome this week | what I did about it |
|---|---|---|
| **(a)** "If the mirror reaches 10-24 and confirms 9964/4841, take ~+0.002 on r_d and narrow the deaths 90% width to ~0.278; if it contradicts them, re-derive every level." | **Triggers, favourably and in full.** Mirror `latest_date` 2026-10-21 → **2026-10-29**; 10-24 **left** `insp_gap_fallbacks`; no conflict recorded; the CSV still carries **9964/4841**. | **+0.002 taken** (§4.1 item 2). Width narrowed 0.282 → **0.276**, i.e. the pre-registered 0.278 **and then some**, because last week's held-back reason (the CFR sign flip) has also resolved — less a hold-back for the new 10-30 corruption. |
| **(b)** "If the isolation 3-point stock falls back below ~1000 **and** throughput recovers above ~0.52, reverse item 6 to −0.001 **and** restore the ratio notch (0.725 → 0.727 before any pass-through)." | **Fails on both clauses, narrowly.** Stock 3-point **1027.67** (not < 1000); throughput **0.512** (not > 0.52). But the per-case ratio fell to **1.956**, below the 2.2 trigger that caused the escalation, and throughput rose 12.0%. | **Partial reversal, explicitly sized at half.** Item 6 −0.004 → **−0.002** (not −0.001); ratio notch restored by **+0.001** of the 0.002 (§4.2 step 2). |
| **(c)** "If the death flow stays above ~37/day for a second week **while** a correction/republication event fires, read it as diffuse retrospective death capture and raise r_d by ~+0.006." | **Fails on the second clause.** Death flow **37.429/day** (just above 37, second week), but `outdated_INSP_reports.csv` is **unchanged at 5 rows** for a fourth week. | **No +0.006.** And because the death flow in fact *fell* 6.0% while the 7-day count reverted to flat, the diffuse-capture reading is actively down-weighted (§3.3, §4.1 item 11). |
| **(d)** "If the L=7 cohort CFR rises above ~0.516 while the flow CFR stays above 0.54, cut the ratio to ~0.718 on full rather than half pass-through." | **Fails on both.** L=7 = **0.511793** (< 0.516); 3-point flow CFR = **0.514769** (< 0.54). | **No large cut.** Half pass-through convention applied (0.725 → 0.724), then the test-(b) half-restoration back to **0.725**. |
| **(e)** "If the no-outcome share falls below 24% with outcome booking still positive, r_A goes to ~0.966." | **Fails, narrowly.** Share fell to **24.267%** — a third consecutive fall, but not below 24%. Outcome booking was flat (−0.7%), not positive. | **r_A moved by the standing placement rule only**, 0.962 → **0.964** (not 0.966). Item 5's credit reduced +0.003 → **+0.002** because the booking-rate clause failed. |
| **(f)** "If 10-15 is still parser-only and 10-07/10-08 still blank, add a further −0.001 for a hardening pattern of permanent mirror gaps." | **Triggers, and worse than specified.** 10-07/10-08 still blank; 10-15 still parser-only; **and 10-20, 10-22, 10-23 joined it** — the mirror ran to 10-29 and skipped all four. | **Item 4 raised −0.004 → −0.005.** |

**One unregistered event required a new item.** The direct-parse channel emitted a **non-monotone deaths
value (5372) at 10-30** which the combiner rejected (§1.1). No prior run anticipated a primary-metric parse
corruption on the *death* series adjacent to the anchor. New §4.1 item 12 at **−0.002**, with the remainder
carried as deaths width (the combiner's guard having worked is what keeps it from being −0.004).

**Were the prior's medians and intervals right?** This week's medians sit almost exactly on last week's:
deaths 0.807 vs 0.808 (≈ the 50th percentile of the prior distribution), cases 0.585 vs 0.586 (≈ the 50th).
**The prior's two most consequential judgement calls were vindicated.** (i) It attributed last week's
flow-CFR explosion to the mechanical upward bias of flow estimators under decelerating case incidence, and
kept the growth-invariant cohort estimator as the arbiter; this week cases *accelerated* and the flow CFR
duly fell 6.8% while the cohort estimator rose again — the bias account predicted the sign of the reversal.
(ii) It credited the "diffuse retrospective death capture" reading at **zero** rather than raising r_d; the
death flow reverted within one week and no correction event fired, which is what that reading could not have
produced. Had the prior taken reading (ii), r_d would have been put near 0.83 and would now need a reversal.
The five-week r_d track is 0.805 → 0.819 → 0.808 → **0.807**: the sawtooth amplitude keeps shrinking
(0.020 → 0.014 → 0.011 → **0.001**), which is the behaviour expected of a converging estimate of a
slowly-evolving structural quantity.

| quantity | prior (anchor 2026-10-24) | this run (anchor 2026-10-31) | dominant reason |
|---|---|---|---|
| Anchor | 10-24, 9964 / 4841, 3 days old, parser-only, mirror 3 days behind | **10-31, 10467 / 5103**, 3 days old, parser-only, mirror **2** days behind (10-29, consistent) | Series extended 7 days |
| Data-quality regime | mirror to 10-21, confirmed 10-17/10-18; no new conflicts; 14 consecutive rows | **mirror to 10-29 and confirmed the anchor 10-24 exactly**; **new conflict at 10-27** (isolation); **corrupt deaths at 10-30 rejected**; 21 consecutive rows on cases; four permanent mirror gaps (10-15, 10-20, 10-22, 10-23); fourth quiet correction week | Corroboration best of the outbreak; parse channel showed its first primary-metric corruption |
| Epidemic regime (as ascertainment evidence only) | cases −1.8%, deaths +19.0% | **cases +9.6%, deaths +0.25%** | **The lead changed hands back** |
| DRC `CFR_obs` | 0.510, range [0.474, 0.546] (±7.0%) | **0.511**, range **[0.479, 0.543]** (±6.3%) | L-scan drifted up a uniform +0.0017 for a second week (L=7 0.51014 → **0.51179**); range **narrowed back** because the flow-vs-cohort sign flip resolved |
| Flow-vs-cohort gap | contemporaneous **+0.042**, de-lagged +0.071 (both above cohort) | **+0.003 / +0.001** | Accelerating cases bias flow estimators down, exactly reversing last week |
| Flow-vs-de-lagged bracket | 0.028608 | **0.002082** | Re-convergence |
| DRC r_A | 0.962, bracket 0.923–0.990 | **0.964**, bracket **0.927–0.990** | No-outcome share fell a third week (−0.352 pp); **vanishing window stationary** (~37.45 → ~37.34 d); test (e) just missed |
| DRC r_B | 0.807 | **0.807** (held) | 7 more dark days (**112**) offset by the stretch narrowing 1.660× → **1.560×** |
| Overlap credit | +0.039 (loss centre 3.8%) | **+0.037** (loss centre 3.6%, scaled 0.90×) | r_A improved again |
| Net directional push on r_d | −0.007 | **−0.008** | Test (f) fired (−0.005 vs −0.004) and new item 12 (−0.002), against a closer anchor (+0.003) and a partially reversed bottleneck (−0.002 vs −0.004) |
| DRC deaths r_d | 0.808 (1.24), 90% [0.642, 0.924] | **0.807 (1.24), 90% [0.645, 0.921]** | 0.964 × 0.807 + 0.037 = 0.814948; net directional −0.008 → 0.806948 → **0.807** |
| DRC cases r_c | 0.586 (1.71), 90% [0.390, 0.782] | **0.585 (1.71), 90% [0.392, 0.778]** | Identity r_c = r_d × ratio with the **ratio held at 0.725** (−0.001 pass-through, +0.001 notch restoration): the whole −0.001 flows from r_d. p_true 0.36975 → **0.370475** |
| Metric gap | r_d − r_c = 0.222 | **0.222** (r_d/r_c = **1.379**) | Unchanged for a second week |
| Intervals | cases 90% width 0.392; deaths 0.282 | **cases 0.386; deaths 0.276** | Pre-registered narrowing taken in full this time, the sign-flip hold-back having lapsed; capped by the 10-30 corruption. Deaths hi90 0.921 is 0.015 inside the p_m floor (binding ≈ 0.936) |
| Dark-channel clocks | suspected deaths 105 d; queue 81 d; sweep 94 d | **112 d / 88 d / 101 d** | Seven more days on each |
| p_m (joint-accounting coherence) | 0.1362 | **0.1386** | In family with 0.137, 0.130, 0.128, 0.128, 0.1235, 0.1345, 0.1274, 0.1362 |

**Method discipline.** The core method (de-lagged `CFR_obs` + CFR-gap identity + joint-accounting check +
queue feasibility + two-piece-normal quantiles) is **unchanged** from the fourteen prior runs, so the series
remains directly comparable. The half-pass-through rule is applied for the fourth time. The
oscillation-damping rule was applied to no item. No diagnostic was removed; the one judgement notch added
last week (the Signal F ratio cut) was **half-undone on its own pre-registered terms**, which is the
behaviour that notch was explicitly flagged for. One new directional item (12) was added for an event no
prior run anticipated, explicitly sized and explicitly reasoned.

---

## 8. Main uncertainties

1. **`p_true` for DRC remains the dominant uncertainty for the case row.** Not measurable in-repo;
   interpolated between two in-repo anchors (Uganda 2/20 = 0.100 and DRC's own confirmed-case CFR 0.511).
   Everything in the case row scales with it: p_true = 0.30 → factor 2.11; p_true = 0.45 → factor 1.41. The
   implied 90% band on p_true from my paired tails is 0.511 × (0.392/0.645) = **0.311** to
   0.511 × (0.778/0.921) = **0.432** [0.392/0.645 = 0.607752 ✓; 0.778/0.921 = 0.844734 ✓]; its lower edge
   sits above the Uganda benchmark's plausible upper range, so the two in-repo anchors are contiguous but
   not overlapping — the same mild tension flagged in every prior run.
2. **The anchor is parser-only and two days beyond the mirror, and that same channel failed one day
   earlier.** 10467/5103 at 10-31 rests on the direct INSP sitrep parse (N°170). The channel's track record
   is now three exact mirror confirmations (10-09/10-10, 10-17/10-18, 10-24) *and* one outright corruption
   (10-30 deaths 5372). The anchor's deaths value is monotone and in family, but if next week's mirror shows
   a different 10-31, the death level shifts. **This is the single biggest reason the deaths width was not
   narrowed below 0.276.**
3. **Permanent gaps are multiplying.** 10-07 and 10-08 carry no cases or deaths; 10-30 carries no deaths;
   10-15, 10-20, 10-22 and 10-23 carry both but only from the parser, the mirror having skipped them. No
   cumulative level is affected, but a reporting system that silently drops days and a mirror that silently
   skips them are systems that can drop other things.
4. **Last week's biggest interpretive risk is now mostly, but not fully, resolved.** The death surge
   reverted and no correction event fired, which argues against the "diffuse retrospective capture of
   community deaths" reading (under which r_d would be *rising*, nearer 0.83). But the repository still
   contains nothing that *proves* the alternative. A reader who believes capture is still occurring, just
   episodically, would put r_d nearer 0.82 and r_c nearer 0.595.
5. **The cohort CFR has now risen two weeks running, in opposite growth regimes.** L=7: 0.50833 → 0.51014 →
   0.51179. Because the cohort estimator is growth-invariant, this is the one CFR move I cannot attribute to
   an artefact. If it is a genuine rise in confirmed-case lethality, `p_true` should eventually follow and
   the ratio should **not** keep falling; if instead the case denominator is deteriorating, the ratio
   **should** fall. The half-pass-through rule deliberately splits the difference and is the main reason the
   case median is stable. A third consecutive rise would make this the dominant question.
6. **Signal F is unresolved at its thresholds.** The isolation bottleneck eased on every measure but cleared
   neither of the prior's two full-reversal thresholds (stock 1027.67 vs 1000; throughput 0.512 vs 0.52).
   Both the item-6 half-reversal and the ratio half-restoration are therefore provisional in both
   directions.
7. **r_A rests on an unobserved quantity.** The stationary test needs the mean confirmation→outcome-recording
   lag, which the repo does not report; at 21 days it implies 10.0% unaccounted, at 28 days 5.9%, at ~37.34
   days none — and the "none" threshold has moved 25 → 27 → 28 → ~30.5 → ~34 → ~36.5 → ~37.45 → **~37.34**
   days, i.e. it has become stationary. That stationarity is the main reason the bracket narrowed, but the
   single unknown still spans r_A ≈ 0.927–0.990.
8. **Recovery booking has swung −30.5%, +35.6%, −17.5%, +10.0% in four consecutive weeks** while death
   booking went −1.8%, +3.9%, +19.8%, **−6.0%**. The amplitude is falling on both, but the repo cannot
   distinguish a reporting artefact from a real register cycle.
9. **Three surveillance channels remain dark.** Alert inflow and the investigation queue stop at 08-04
   (**88** days); suspected deaths stop at 07-11 (**112** days). The queue figure used in §4.4's feasibility
   check (34698) is an **extrapolation** at +242.1/day, not an observation — and at the case lo90 it implies
   46.8% of that pool is genuine unconfirmed Ebola, which is the binding reason lo90 is not lower.
10. **The suspected-death column is ambiguous** (non-monotone, so a periodic count). Stock reading → r ≈
    0.941; flow reading → 0.690–0.807. It is the widest single input to the deaths interval (span 0.251) and
    has not been published for 112 days.
11. **No in-repo measurement of community-death share, unsafe-burial rate, abscondments, refusals,
    insecure/M23-zone coverage, lab turnaround, DRC contact-follow-up completeness, care-seeking barriers or
    vaccination.** Confirmed by grep across `data/` (0 matches, 0 files). Handled by widening intervals, not
    by shifting medians. This is the largest structural data gap and the reason the deaths low tail (0.162)
    is longer than its high tail (0.114).
12. **Nature of the 07-22 jump is still unresolved.** If it was a definition change folding probable deaths
    into the confirmed total, then current deaths already include probable deaths and r_d is nearer 0.94 —
    above this run's hi90 of 0.921 and just above the p_m-floor binding point of 0.936.
13. **The Uganda benchmark is coarse and 95 days stale** (as-of 2026-07-28; 07-28 → 10-31 = 3 + 31 + 30 + 31
    = 95 days; 98 days to `forecast_date`). With n = 20 it gives only a floor for `p_true`, and it is
    derived from a treated, 15/20-imported/screen-detected cohort, so it understates community lethality by
    an unknown amount. It is **not binding** this run (deaths hi90 0.921 against a binding point of 0.936).
14. **Stated tests for next week.** (a) If the mirror reaches 10-31 and confirms **10467/5103**, take
    ~+0.002 on r_d and narrow the deaths 90% width to ~0.270; **if it shows a different 10-31 deaths value,
    re-derive every level and widen the deaths 90% width back to ~0.290.** (b) If the mirror publishes a
    10-30 deaths value, check it against 5372: if it confirms 5372 the whole L-scan must be recomputed and
    the series' blank re-examined; if it supplies a value in (5026, 5103) the rejection was correct and item
    12 should be reduced to −0.001. (c) If the isolation 3-point stock falls below ~1000 **and** throughput
    rises above ~0.52, complete the reversal: item 6 to −0.001 and restore the remaining half of the ratio
    notch (0.725 → 0.726 before any pass-through). (d) If the L=7 cohort CFR rises a **third** consecutive
    week to above ~0.515, treat it as an established level trend and move `p_true` with it on **full**
    pass-through (ratio held, p_true raised) rather than half — this is the opposite of the 10-27 test (d)
    and reflects uncertainty 5. (e) If the no-outcome share falls below 24% with outcome booking positive,
    r_A goes to ~0.967. (f) If a correction/republication event finally fires (a 6th row in
    `outdated_INSP_reports.csv`), restore item 10 to +0.002 **and** re-open the diffuse-capture reading of
    uncertainty 4. (g) If a second primary-metric parse corruption occurs, raise item 12 to −0.004 and stop
    narrowing the deaths width.

---

## 9. Self-check performed

- **Ranges.** Every row: `reporting_rate` ∈ (0,1] (min 0.392, max 0.921); `underreporting_rate` ∈ [0,1)
  (min 0.079, max 0.608); `underreporting_factor` ≥ 1 (min 1.09, max 2.55). **Pass.**
- **Coherence — the three quantities per metric are the same distribution under the stated transforms, at
  the median and at every one of the 18 bounds**, with the bounds swapped (`underreporting_rate` lo90 =
  1 − `reporting_rate` hi90; `underreporting_factor` hi90 = 1/`reporting_rate` lo90):
  - **DRC cases**, r → 1−r: 0.778→0.222, 0.735→0.265, 0.707→0.293, 0.684→0.316, 0.664→0.336, 0.647→0.353,
    0.630→0.370, 0.615→0.385, 0.600→0.400, **0.585→0.415**, 0.570→0.430, 0.555→0.445, 0.540→0.460,
    0.523→0.477, 0.506→0.494, 0.486→0.514, 0.463→0.537, 0.435→0.565, 0.392→0.608 ✓
    r → 1/r (2 dp): 1.29, 1.36, 1.41, 1.46, 1.51, 1.55, 1.59, 1.63, 1.67, **1.71**, 1.75, 1.80, 1.85, 1.91,
    1.98, 2.06, 2.16, 2.30, 2.55 — each verified by hand in §4.5 ✓
  - **DRC deaths**, r → 1−r: 0.921→0.079, 0.896→0.104, 0.879→0.121, 0.865→0.135, 0.854→0.146, 0.843→0.157,
    0.834→0.166, 0.825→0.175, 0.816→0.184, **0.807→0.193**, 0.795→0.205, 0.782→0.218, 0.769→0.231,
    0.755→0.245, 0.741→0.259, 0.724→0.276, 0.705→0.295, 0.681→0.319, 0.645→0.355 ✓
    r → 1/r (2 dp): 1.09, 1.12, 1.14, 1.16, 1.17, 1.19, 1.20, 1.21, 1.23, **1.24**, 1.26, 1.28, 1.30, 1.32,
    1.35, 1.38, 1.42, 1.47, 1.55 — each verified by hand in §4.5 ✓
  **Pass** (within 2-dp / 3-dp rounding).
- **Ordering** `lo90 ≤ lo80 ≤ lo70 ≤ lo60 ≤ lo50 ≤ lo40 ≤ lo30 ≤ lo20 ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90`
  checked on all 6 rows in each quantity's own orientation. **Pass.**
- **Case/death differences justified from the evidence** — §4.3: the 07-22 sweep is 1.66× deeper in deaths
  than cases and 1.37× more death-heavy internally; the correction machinery recovers deaths and publication
  gaps and not mild cases; missing cases are mild survivors outside every measured channel; and the
  case-side isolation queue (980–1101 suspects held against ~503 weekly confirmations) has no death-side
  counterpart. r_d − r_c = 0.222; the interval *shapes* also differ (deaths left-skewed on two bounded
  channels with a p_m-floor cap above, cases symmetric on one unmeasurable parameter). **Pass.**
- **Row count and header.** 6 data rows (1 country × 2 metrics × 3 quantities); header exactly
  `forecast_date,anchor_date,country,metric,quantity,lo90,lo80,lo70,lo60,lo50,lo40,lo30,lo20,lo10,median,hi10,hi20,hi30,hi40,hi50,hi60,hi70,hi80,hi90`;
  **no** `horizon` or `days_from_anchor` column; `country` = `DRC` on every row; rates to 3 dp, factors to
  2 dp; `anchor_date` = 2026-10-31 on every row; `forecast_date` = 2026-11-03. **Pass.**
- **Traceability.** Every CSV value traces to §4.1 (deaths median), §4.2 (cases median) and §4.5 (quantile
  construction, all offsets and reciprocals worked by hand). Every current-outbreak figure traces to
  `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`,
  `data/processed/outdated_INSP_reports.csv`,
  `data/processed/uganda/numerical_data_uganda_numerical_values.csv` (benchmark only), or the in-repo prior
  reasoning file. The DRC series in `data/processed/` is the reference for all counts; the single in-repo
  figure that disagrees with it (10-30 deaths 5372 in the metadata fallback) is identified in §1.1 and §6,
  resolved in favour of the series, and used nowhere. No external or remembered outbreak number is used; the
  only CFR benchmark is derived in-repo and labelled in §4.2. **Pass.**
- **No code executed; all arithmetic done by hand and shown inline.** **Pass.**
- **No file overwritten:** `forecasts/underreporting/2026-11-03.csv` and
  `reasoning/2026-11-03_underreporting.md` did not previously exist (glob verified), so no `_v2` suffix was
  required. No other file was created or modified; nothing was committed to git. **Pass.**
- **Safety boundary:** only population-level surveillance aggregates and epidemiological summaries were read;
  no laboratory, diagnostic, sample-handling, clinical-treatment, dosing or experimental-protocol content was
  sought, used, restated or reconstructed. The one file that could plausibly have contained operational
  detail (`README_bdbv2026_mobility_data.md`) was checked at the descriptive level only and not used.
  **Pass.**
