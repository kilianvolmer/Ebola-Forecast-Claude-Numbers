# Current-underreporting nowcast — 2026 Bundibugyo Ebola outbreak, **DRC only**

**forecast_date:** 2026-10-27 (pipeline runtime contract)
**Information cutoff:** 2026-10-27T00:00:00Z — nothing published after this is used.
**Type:** present-state nowcast of the **permanent** undercount — true cases (by symptom onset) and true deaths
(by date of death) occurring up to `anchor_date` that are **never** reported as confirmed, *including* reports
that arrive after the anchor. Reports still pending are **not** underreporting here; those belong to the
late-reporting task. This is **not** a +1..+4 forecast of counts, regime or spillover.
**Country scope:** `country` = **DRC** only. Uganda enters solely as an in-repo *benchmark* for the
true-infection CFR (§4.2); no Uganda row is written.
**Output CSV:** `forecasts/underreporting/2026-10-27.csv` (6 data rows = 1 country × 2 metrics × 3 quantities,
full 19-column quantile grid). No `_v2` suffix: `forecasts/underreporting/` previously held only 2026-07-28,
08-04, 08-11, 08-18, 08-25, 09-01, 09-08, 09-15, 09-22, 09-29, 10-06, 10-06_v2, 10-13 and 10-20 (verified by
glob).
**Prior:** no `prior_forecasts/` mount this run. Per the runtime contract the in-repo prior round is
`forecasts/underreporting/2026-10-20.csv` + `reasoning/2026-10-20_underreporting.md`. It is a **prior, not a
template**: every number below is re-derived from the data files. §7 scores it, including its five explicit
pre-registered tests.

---

## 1. Sources actually read (all in-repo; no internet, no code execution; all arithmetic by hand)

| File (path under repo root) | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily national cumulative **confirmed** cases / deaths / recovered, plus `national_suspected_cases_in_isolation` and the (stale) suspected-case / suspected-death / under-investigation columns; 2026-05-14 → **2026-10-24** (156 dated rows). Six new dated rows since last week (10-19 … 10-24), all carrying both primary metrics. **2026-10-07 and 2026-10-08 remain blank on cases and deaths** (recovered 2292 / 2320 and isolation 980 / 950 present). |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance = INSP (Institut National de Santé Publique, RDC) sitreps via the `INRB-UMIE/BDBV2026-Data` mirror plus a direct parse of the INSP sitrep PDF grid. **The mirror advanced 2026-10-16 → `latest_date` 2026-10-21** on cases (9765), deaths (4727), recovered (2618) and isolation (1091). Decisively, **10-17 and 10-18 have LEFT `insp_gap_fallbacks`** — the mirror now supplies them and records **no conflict**, so last week's parser-only anchor 9552/4602 is now **mirror-confirmed exactly**. `insp_gap_fallbacks` (parser-only dates) in the recent window now lists 10-07, 10-08, **10-15, 10-20, 10-22, 10-23, 10-24**. `github_parser_conflicts` is **unchanged at 8 entries** (08-02, 08-08, 08-25, 10-01, 10-04, 10-05, 10-06, 10-11) — **no new conflict this week**. `insp_fallback` (the anchor) = 2026-10-24, sitrep **N°163**, cases **9964**, deaths **4841**, recovered **2670**, isolation **1008**. Suspected cases / under-investigation still `latest_date` **2026-08-04** (270 / 13393); `national_cumulative_suspected_deaths` still **2026-07-11**, value **91**. |
| `data/processed/outdated_INSP_reports.csv` | **Unchanged — still 5 rows**, newest `moved_at` 2026-10-05T00:19Z (N°140 → N°141), now **19 days** old. **Third consecutive week with no republication/correction event.** |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Benchmark only: the fully-resolved cohort **20 confirmed cases / 2 deaths / 18 recoveries**, `total_persons_tested` 3525, `contacts_completed_21_day_follow_up` 821 of `contacts_listed_all_time` 831, as-of **2026-07-28** (byte-identical for a ninth week; **88 days** stale at the anchor, 91 at `forecast_date`). Used **solely** as the in-repo floor for DRC's true-infection CFR (§4.2); the contact-follow-up figure is **Uganda's** and is not transferred to DRC. |
| `data/processed/uganda/numerical_data_uganda_cases.csv` | Listed, not used (Uganda line-level roster; outside DRC scope). |
| `data/processed/README_bdbv2026_mobility_data.md` | Listed, **not used**: the mobility mirror is OD travel-time / displacement / CDR relocation data only. No case-ascertainment, burial, alert-outcome or testing-coverage measurement. |
| `reasoning/2026-10-20_underreporting.md`, `forecasts/underreporting/2026-10-20.csv` | Prior (r_c 0.596 / r_d 0.819), its `CFR_obs` 0.508, `p_true` 0.3698, ratio 0.728, r_A 0.960, r_B 0.808, its method, and its **five pre-registered tests** (§8 item 13 a–e), all scored in §7. |

### 1.1 Data-quality events this week — **corroboration confirmed, but the register is under new strain**

**The mirror overtook last week's anchor and vindicated it exactly.** `latest_date` moved 2026-10-16 →
**2026-10-21** on all four published indicators. **10-17 and 10-18 are no longer in `insp_gap_fallbacks`**
(they were last week), **no conflict is recorded for either date**, and the combined CSV still carries exactly
**9455/4561** and **9552/4602**. The mirror therefore reproduced the two values that last week's anchor rested
on. This is the prior's pre-registered test (a) firing in its strongest possible form — not merely "the mirror
caught up" but "the mirror confirmed the anchor itself" — and it is the **second consecutive week** in which
the direct parser's output has been independently vindicated. The parser's credibility is now evidenced three
ways: the 10-09/10-10 confirmation (last week), the 1-unit agreement at 10-11, and this week's exact
confirmation of 10-17/10-18.

**No new parser–mirror conflicts.** `github_parser_conflicts` is unchanged at 8 entries; the 4/2 fragment has
not recurred since 10-08.

**What did not improve, and what newly deteriorated.**
- **10-07 and 10-08 still carry no cases or deaths**, now 16–17 days on, with the mirror a **full week past
  them** (to 10-21) and still not filling them. Two days of the daily series are now treated as
  **permanently absent**. This disturbs no cumulative level (10-09 onward absorbs them); it costs two
  diagnostic windows. **This fires the prior's pre-registered test (b)** → debit raised −0.002 → −0.004.
- **10-15 is still parser-only** even though the mirror has run past it to 10-21: the mirror appears to have
  skipped the date rather than lagged it. A second class of permanent mirror gap.
- **The anchor is parser-only and three days beyond the mirror** (10-24 vs 10-21), one day further out than
  last week's two.
- A **minor provenance wrinkle**: the 10-23 entry is `report_number` 162 with `post_url` `…sitrep-n162…` but
  `pdf_url` filename `SITREP_MVEBDB_163_23_10_2026.pdf`, while 10-24 is N°163 with filename
  `SitRep_MVEBDB_163_24_10_2026.pdf`. The two dates carry distinct, monotone values (9876/4803 and
  9964/4841), so no level is affected; it is logged as a pipeline-quality flag only and earns no separate
  debit.
- **No correction/republication event for a third week** (`outdated_INSP_reports.csv` unchanged at 5 rows,
  newest 2026-10-05, 19 days old). The prior's test (e) did not fire → item 10 reduced +0.001 → 0.000.
- **Dark channels, darker still.** `national_cumulative_suspected_cases` / `..._under_investigation` stop at
  **2026-08-04** (270 / 13393): 08-04 → 10-24 = 27 (Aug 4–31) + 30 (Sep) + 24 (Oct) = **81 days** stale (was
  75). `national_cumulative_suspected_deaths` stops at **2026-07-11**, value 91: 07-11 → 07-31 = 20 d;
  +31 d Aug = 51; +30 d Sep = 81; +24 d Oct = **105 days** stale (was 99). Thirteenth consecutive dark week.
- **New this week: the isolation queue is at a series high and confirmations are falling** (§3.6). This is
  the first genuinely adverse *ascertainment* signal in three weeks, and it is the main reason both medians
  move down despite the favourable corroboration news.

### 1.2 Source-agreement / authority check

DRC has one authoritative provenance chain (INSP, the national MoH institute) reaching the repo two ways: the
per-indicator mirror CSVs and a direct parse of the INSP sitrep PDF grid. The "conflicts" are
parser-vs-mirror rendering disputes on the *same national source*, not WHO/MoH-vs-aggregator authority
disputes. Standing resolutions re-checked and undisturbed: mirror retained on every conflict date except the
two `parser_preferred_override` dates (2026-08-08 cases 4209→**4294**, deaths 1916→**1960**; 2026-08-25
deaths 2755→**2744**). No new conflict was added this week. **The DRC series in `data/processed/` remains the
reference for all counts in this file; nothing in the repo disagrees with it.**

### 1.3 Benchmark availability — stated plainly

`Grep` across `data/` for `burial|community.?death|abscond|M23|refus|turnaround|distrust|vaccin|insecur|
probable|case.?fatality|contact.?trac` (case-insensitive) returns **0 matches across 0 files**, re-run this
week. **There is no external expected-BDBV-CFR band anywhere in this repository.** The only CFR benchmark
applied below is derived **inside the repo** — the fully-resolved 20-case / 2-death Uganda cohort (§4.2) — and
it is labelled and treated as highly uncertain (n = 20). **No remembered or outside outbreak number is used
anywhere in this file.**

---

## 2. Frame and anchor

`anchor_date` = the latest date on or before the 2026-10-27 cutoff on which the DRC series reports either
cumulative confirmed cases or deaths = **2026-10-24** (last row of
`data/processed/DRC_numerical_data_daily.csv`; both metrics present).

> **Anchor: 2026-10-24 — confirmed cases C = 9964, confirmed deaths D = 4841.** Three days before
> `forecast_date`. Auxiliary indicators current at the same date: `recovered` **2670**, `isolation`
> **1008**. All four monotone and smooth; no reconstruction or quarantine needed. Source channel: direct
> INSP sitrep parse (N°163); the mirror stops at 10-21 (9765 / 4727 / 2618 / 1091), three days behind and
> fully consistent.

Older auxiliaries, used only where labelled: suspected cases / under-investigation at 2026-08-04; suspected
deaths at 2026-07-11.

*Target-definition note.* The series is indexed by report date, not by onset or death date. The quantity
forecast is keyed to onset/death date up to the anchor, and includes reports that arrive later. The bridge
between the two is handled by (i) the lag-invariant de-lagged cohort CFR (§3.2) and (ii) the explicit
pending-vs-lost guard (§3.4), which prevents right-censoring from being read as underreporting.

---

## 3. Signals: value, arithmetic, direction, magnitude

### 3.0 Base quantities and the new window

**At the anchor (2026-10-24):**
- Crude cumulative CFR = 4841 / 9964 = **0.485849**
  [9964 × 0.4858 = 4840.5112; 4841 − 4840.5112 = 0.4888; 0.4888/9964 = 0.0000491 → 0.4858491 ✓]
  (Prior anchor 10-18: 4602/9552 = 0.481784, so crude **rose +0.004065** in six days = +0.000678/day.
  **This reverses three consecutive weeks of downward crude drift** and is the headline change of the week.)

**Increments since the prior anchor (10-18 → 10-24, 6 days):** cases **+412** (68.667/day), deaths **+239**
(39.833/day). Incremental CFR = 239/412 = **0.580097** [412 × 0.58 = 238.96; 0.04/412 = 0.0000971 ✓].
Prior window (10-10 → 10-18, 8 d) was 71.750 cases/day and 33.250 deaths/day → **−4.3% on cases**
(68.667/71.750 = 0.95703) and **+19.8% on deaths** (39.833/33.250 = 1.19799). **For the first time in six
weeks deaths are growing faster than cases — sharply so.**

**Published increments in the new window** (all values as published; none reconstructed):

| date | cases | Δ cases | deaths | Δ deaths | recovered | isolation | channel |
|---|---|---|---|---|---|---|---|
| 10-18 (prior anchor) | 9552 | — | 4602 | — | 2550 | 937 | now **mirror-confirmed** |
| 10-19 | 9637 | +85 | 4646 | +44 | 2574 | 1029 | mirror |
| 10-20 | 9704 | +67 | 4687 | +41 | 2595 | 1041 | parser (N°159) |
| 10-21 | 9765 | +61 | 4727 | +40 | 2618 | 1091 | mirror |
| 10-22 | 9816 | +51 | 4757 | +30 | 2635 | 1130 | parser (N°161) |
| 10-23 | 9876 | +60 | 4803 | +46 | 2646 | 1018 | parser (N°162) |
| **10-24 (anchor)** | **9964** | **+88** | **4841** | **+38** | **2670** | **1008** | parser (N°163) |

[Case increments 85+67+61+51+60+88 = **412** = 9964 − 9552 ✓. Death increments
44+41+40+30+46+38 = **239** = 4841 − 4602 ✓. Recovered 24+21+23+17+11+24 = **120** = 2670 − 2550 ✓.]

**Is there a reconciliation dump in this window?** No. Largest single day: cases **88** on 10-24 against the
window mean 68.667 = **1.282×**; deaths **46** on 10-23 against 39.833 = **1.155×**. Compare 07-22's
**4.59×** (§3.3). **Fourteen consecutive dated rows (10-11 … 10-24) carry both primary metrics**, the longest
unbroken run of the outbreak. So the death surge is *not* a booking event — it is spread evenly across six
days (44, 41, 40, 30, 46, 38) with no outlier.

### 3.1 Signal A — deaths now outpace cases; the flow CFR jumps

Trailing 7-day increments, cases(T) − cases(T−7) and deaths(T) − deaths(T−7). **No interpolation is used**;
every T−7 in the anchor window (10-12 … 10-17) is published.

| 7-day window ending | T−7 | new confirmed cases | new confirmed deaths | incremental CFR |
|---|---|---|---|---|
| 10-18 (prior anchor) | 10-11 | 9552 − 9066 = **486** | 4602 − 4381 = **221** | 221/486 = **0.454733** |
| 10-19 | 10-12 | 9637 − 9144 = **493** | 4646 − 4410 = **236** | 236/493 = **0.478702** |
| 10-20 | 10-13 | 9704 − 9212 = **492** | 4687 − 4441 = **246** | 246/492 = **0.500000** |
| 10-21 | 10-14 | 9765 − 9277 = **488** | 4727 − 4478 = **249** | 249/488 = **0.510246** |
| 10-22 | 10-15 | 9816 − 9348 = **468** | 4757 − 4510 = **247** | 247/468 = **0.527778** |
| 10-23 | 10-16 | 9876 − 9415 = **461** | 4803 − 4536 = **267** | 267/461 = **0.579175** |
| **10-24 (anchor)** | 10-17 | 9964 − 9455 = **509** | 4841 − 4561 = **280** | 280/509 = **0.550098** |

[Checks: 493 × 0.478702 = 236.0 ✓; 492 × 0.5 = 246.0 ✓; 488 × 0.510246 = 249.0 ✓; 468 × 0.527778 = 247.0 ✓;
461 × 0.579175 = 267.0 ✓; 509 × 0.550098 = 280.0 ✓.]

Three-point means, anchor end (10-22, 10-23, 10-24) vs the week-earlier triple (10-16, 10-17, 10-18):
- **Cases:** (468 + 461 + 509)/3 = 1438/3 = **479.33/week = 68.48/day**, vs **488.00/week** →
  **−1.8%** (479.33/488.00 = 0.98224) [488.00 × 0.98224 = 479.33 ✓].
- **Deaths:** (247 + 267 + 280)/3 = 794/3 = **264.67/week = 37.81/day**, vs **222.33/week** →
  **+19.0%** (264.67/222.33 = 1.19043) [222.33 × 1.19043 = 264.67 ✓].
- **Incremental CFR:** (0.527778 + 0.579175 + 0.550098)/3 = 1.657051/3 = **0.552350**, vs **0.455850** →
  **+21.2%** (0.552350/0.455850 = 1.21169) [0.455850 × 1.21169 = 0.552350 ✓].

> The 7-day case count fell from 486 to 509 with a dip to 461 on 10-23 — net **−1.8%** on the 3-point mean,
> the first fall since early September. The 7-day death count rose 221 → 280, **+19.0%**. **The lead has
> changed hands: deaths now grow far faster than cases.**

**Direction-of-bias check (de-lagged flow: deaths in a window vs cases in a same-length window shifted back
6 days), published dates only:**
- deaths 10-18…10-24 (6 d, **239**) vs cases 10-12…10-18 (6 d, 9552 − 9144 = **408**) → 239/408 =
  **0.585784** [408 × 0.585784 = 239.0 ✓]
- deaths 10-17…10-24 (7 d, 4841 − 4561 = **280**) vs cases 10-11…10-18 (7 d, 9552 − 9066 = **486**) →
  280/486 = **0.576132** [486 × 0.576132 = 280.0 ✓]

Mean **0.580958**. Contemporaneous 3-point **0.552350**; de-lagged **0.580958**; bracket width **0.028608**
(0.029158 last week). The de-lagged estimator remains above the contemporaneous one, but **both flow
estimators have now crossed above the cohort family** — the reverse of every prior week. That sign flip is
the central interpretive problem of this run and is addressed in §3.2 and §4.2.

### 3.2 Signal B — the de-lagged cohort CFR (the level estimator)

De-lagged cohort CFR = cumulative deaths by T+L ÷ cumulative cases by T. Under a pure lag-L model this
identity holds independently of the growth rate, which is why every prior run used it for the *level*.
Computed at three lags on the newest data, using only published date pairs:

| lag | cohorts used (T) | values | mean |
|---|---|---|---|
| **L = 6** | 10-15, 10-16, 10-17, 10-18 | 4727/9348 = 0.505670; 4757/9415 = 0.505258; 4803/9455 = 0.507986; 4841/9552 = 0.506805 | **0.506430** |
| **L = 7** | 10-14, 10-15, 10-16, 10-17 | 4727/9277 = 0.509540; 4757/9348 = 0.508879; 4803/9415 = 0.510144; 4841/9455 = 0.512004 | **0.510142** |
| L = 8 | 10-13, 10-14, 10-15, 10-16 | 4727/9212 = 0.513135; 4757/9277 = 0.512773; 4803/9348 = 0.513800; 4841/9415 = 0.514180 | **0.513472** |

[L=6 sum: 0.505670+0.505258 = 1.010928; +0.507986 = 1.518914; +0.506805 = 2.025719; /4 = 0.506430 ✓.
L=7 sum: 0.509540+0.508879 = 1.018419; +0.510144 = 1.528563; +0.512004 = 2.040567; /4 = 0.510142 ✓.
L=8 sum: 0.513135+0.512773 = 1.025908; +0.513800 = 1.539708; +0.514180 = 2.053888; /4 = 0.513472 ✓.
Spot checks: 9348 × 0.505670 = 4727.0 ✓; 9552 × 0.506805 = 4841.0 ✓; 9455 × 0.512004 = 4841.0 ✓;
9415 × 0.514180 = 4841.0 ✓.]

> **Week-over-week the whole L-scan drifted *up*, reversing last week's uniform −0.002/−0.003:**
> L=6 0.504388 → **0.506430** (+0.00204); L=7 0.508329 → **0.510142** (+0.00181); L=8 0.512490 →
> **0.513472** (+0.00098). The **L=6→L=8 spread is 0.513472 − 0.506430 = 0.007042** against the mechanical
> prediction of two extra days of death accrual over the mean L=6 denominator
> ((9348+9415+9455+9552)/4 = 9442.5): 2 × 39.833 / 9442.5 = 79.667/9442.5 = **0.008437**. Observed spread is
> **0.0014 below** mechanics (last week it was 0.0007 *above*). A spread tighter than mechanics is a faint
> hint of lag *shortening* — deaths arriving sooner after confirmation — which is exactly what a death-side
> surge looks like. Too small to act on. **No lag debit** (§4.1 item 7 = 0.000).
> Internal scatter: L=6 span 0.002728, L=7 span 0.003125, L=8 span **0.001407** (tightest). All three
> families trended within the week, which inflates spans; L=8 being tightest is a consequence of the trend,
> not a reason to re-anchor the lag.

**Other CFR readings at the anchor, for triangulation:**
- Crude at anchor **0.485849**; drift since 10-18 = **+0.000678/day** (first upward week in four).
- 6-day incremental **0.580097**; contemporaneous 3-point 7-day flow **0.552350**; de-lagged flow
  **0.580958**.
- **14-day smoothed** 10-10 → 10-24: cases 9964 − 8978 = **986**, deaths 4841 − 4336 = **505**, ratio
  505/986 = **0.512170** [986 × 0.512170 = 505.0 ✓]. Preceding 14 days (09-26 → 10-10): cases
  8978 − 8067 = **911**, deaths 4336 − 3901 = **435**, ratio 435/911 = **0.477497** [911 × 0.477497 = 435.0
  ✓]. **+7.3%** — the steadiest estimator in the file has moved materially for the first time in six weeks.
- Flow resolved-outcome CFR 10-18 → 10-24 (6 d): deaths **239**, recoveries **120** → 239/359 =
  **0.665738** [359 × 0.665738 = 239.0 ✓], **up from 0.578261**, because recovery booking fell to 120/6 =
  **20.000/day** from 24.250/day (−17.5%) while death booking rose 33.250 → **39.833/day** (+19.8%).
- Pooled resolved-outcome CFR at 10-24 (known biased **up**) = 4841/(4841 + 2670) = 4841/7511 =
  **0.644521** [7511 × 0.644521 = 4841.0 ✓]. Its monotone fall **reversed**:
  0.6672 → 0.6595 → 0.6483 → 0.6479 → 0.6435 → **0.6445** (+0.0010).

> **Adopted `CFR_obs` (confirmed-case CFR, DRC, current) = 0.510**, plausible range **[0.474, 0.546]**.
> Placed by the standing rule used in all thirteen prior runs — at/just below the L=7 cohort mean, between
> L=6 and L=7 (this week L=6 = 0.506430, L=7 = 0.510142 → **0.510**), a **+0.4%** move from 0.508
> (0.510/0.508 = 1.00394).
> **The range is widened from ±6.3% to ±7.0%** (0.510 × 0.070 = 0.0357 → [0.474, 0.546] after rounding),
> because the cross-family gap did not merely persist, it **changed sign**: last week the contemporaneous
> flow CFR sat 0.052 *below* the cohort estimator, this week it sits 0.552 − 0.510 = **0.042 above**, and
> the de-lagged flow sits **0.071 above**. A sign flip of that size in one week is evidence that the lag
> model is less reliable right now, not more; narrowing would be unjustified.
>
> *Why the cohort estimator remains the level.* Case incidence is roughly flat (−1.8% on the 3-point 7-day
> mean) while deaths rose +19.0%. Under *decelerating* case incidence every contemporaneous flow CFR is
> biased **up** (the death numerator reflects a larger earlier cohort), which is precisely the direction the
> flow family moved. D(T+L)/C(T) is growth-rate-invariant by construction and its internal scatter is
> 0.0014–0.0031. It remains the arbiter, exactly as in the thirteen prior runs. But the flow family's move
> is far larger than flat-incidence deceleration alone explains, which is why the *range* widens and why
> §4.2 takes an extra downward notch on the case/death ratio.

### 3.3 Signal C — count-harmonisation sweeps: direction and metric-ordering only; clock at 94 days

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

**Sweep clock: 07-22 → 10-24 = 94 days** (9 d to 07-31 + 31 d Aug + 30 d Sep + 24 d Oct) against a visible
inter-sweep cadence of 32 / 7 / 16 days. Linear pro-rating of the last full interval would imply
94/16 × 11.40% = **66.98%** of cases and 94/16 × 18.97% = **111.45%** held-but-unprinted
[5.875 × 11.40 = 66.975; 5.875 × 18.97 = 111.449 ✓]. **A >100% held death stock is impossible**, against a
window whose largest booking multiple is 1.28× (§3.0). **Signal C therefore contributes direction and metric
ordering only (deaths ~1.66× more under-ascertained than cases in depth) and no magnitude.** The debit for the
lengthening clock is held at −0.004 (§4.1 item 9); it is not increased, because the 10-03 backfill remains
standing in-repo evidence that held material does reach print, which bounds the *permanent* share of the gap —
and permanence is what this file measures.

*An alternative reading of this week's death surge, considered and rejected as a magnitude input.* A 19%
rise in death booking with no single-day outlier could in principle be a **diffuse** sweep of community
deaths spread across six reports rather than one dump. If so, r_d would be rising (previously-missed deaths
being captured). But the repo offers no way to distinguish that from a genuine rise in lethality or from a
deficient case denominator, and no correction event fired. It is therefore carried as **0.000** in §4.1
(item 11) and noted as an uncertainty (§8 item 4), not credited.

### 3.4 Signal D — within-register death recording (r_A): the no-outcome-share test, improving a second week

Computed **at the anchor**: C = 9964, D = 4841, R = 2670.
- Resolved outcomes = 4841 + 2670 = **7511**; cases with no recorded outcome = 9964 − 7511 = **2453**;
  share = 2453/9964 = **24.619%** [9964 × 0.2462 = 2453.14, so 0.2462 − 0.14/9964 = 0.246186 ✓].
- **The share fell for a second consecutive week, and faster:** 27.72% (09-16) → 26.73% (09-22) → 25.98%
  (09-26) → 25.456% (10-02) → 25.462% (10-10) → 25.126% (10-18) → **24.619% (10-24)**, i.e. **−0.507 pp**
  in 6 days (−0.0845 pp/day, against −0.042 pp/day last week). The no-outcome stock rose 2400 → 2453 =
  **+2.2%** while cumulative cases rose 9552 → 9964 = **+4.3%** — outcome recording outpaced confirmation
  for a second week.

Under perfect outcome recording the no-outcome stock should equal the cases confirmed within the last
~(mean confirmation→outcome-recording lag) days. Cases confirmed in trailing windows to 10-24:

| trailing window (to 10-24) | cases confirmed | share of 9964 | excess over the observed 24.619% |
|---|---|---|---|
| 18 d (10-06 → 10-24) | 9964 − 8728 = 1236 | **12.405%** | **12.21 pp** |
| 21 d (10-03 → 10-24) | 9964 − 8544 = 1420 | **14.251%** | **10.37 pp** |
| 24 d (09-30 → 10-24) | 9964 − 8300 = 1664 | **16.700%** | **7.92 pp** |
| 28 d (09-26 → 10-24) | 9964 − 8067 = 1897 | **19.039%** | **5.58 pp** |
| 31 d (09-23 → 10-24) | 9964 − 7890 = 2074 | **20.815%** | **3.80 pp** |
| 34 d (09-20 → 10-24) | 9964 − 7733 = 2231 | **22.391%** | **2.23 pp** |
| 37 d (09-17 → 10-24) | 9964 − 7541 = 2423 | **24.318%** | **0.30 pp** |
| **~37.45 d** | **≈ 2453** | **≈ 24.619%** | **0 (vanishes)** |
| 38 d (09-16 → 10-24) | 9964 − 7475 = 2489 | **24.980%** | −0.36 pp (none) |

[9964 × 0.124046 = 1236.0 ✓; × 0.142513 = 1420.0 ✓; × 0.166999 = 1664.0 ✓; × 0.190386 = 1897.0 ✓;
× 0.208149 = 2074.0 ✓; × 0.223906 = 2231.0 ✓; × 0.243175 = 2423.0 ✓; × 0.249799 = 2489.0 ✓.
Interpolation: (24.619 − 24.318)/(24.980 − 24.318) = 0.301/0.662 = 0.4547 → 37 + 0.45 ≈ **37.45 d**.]

**The vanishing window moved 25 → 27 → 28 → ~30.5 → ~34 → ~36.5 → ~37.45 days**, i.e. **+0.9 d while the
anchor moved +6 d** (0.15 d/d), against last week's 0.31 d/d and the week before's 0.44 d/d. The lengthening
is decelerating sharply and is approaching stationarity — the behaviour expected once outcome booking catches
up with an incidence curve that has stopped accelerating.

**Supporting quality signals, mixed this week:**
- Total outcome booking 10-18 → 10-24 (6 d): deaths 239 (**39.833/day**) + recoveries 120 (**20.000/day**)
  = 359 = **59.833/day**, against 10-10 → 10-18 (8 d) 460 = **57.500/day** → **+4.1%**
  [57.500 × 1.04058 = 59.833 ✓], against a **−4.3%** fall in confirmations. **The register is still clearing
  work faster than new work arrives**, for a second week.
- But the **composition flipped**: recovery booking 24.25 → **20.00/day** (**−17.5%**), death booking
  33.25 → **39.83/day** (**+19.8%**). The recovery side has now swung −30.5%, +35.6%, −17.5% in three
  consecutive weeks.
- Pooled resolved-outcome CFR ticked **up** (0.6435 → 0.6445), reversing its fall — the arithmetic
  consequence of the recovery dip.

I therefore narrow the unaccounted bracket to **0–9.0%** (from 0–9.5%) with a working centre of **~4.0%**
(from 4.3%), crediting the two-week-consistent fall in the no-outcome share and the decelerating vanishing
window, while declining to narrow further because the recovery-booking component is oscillating.

Converting to missed deaths (at 10-24, C = 9964, D = 4841), with the share of the truly-lost who died set at
25/33/45%:

| unaccounted share | count (of 9964) | died share | missed deaths | implied r_A |
|---|---|---|---|---|
| 2.0% | 199 | 25% | 50 | 4841/4891 = **0.990** [4891 − 50 = 4841 ✓] |
| 4.0% | 399 | 33% | 132 | 4841/4973 = **0.973** [4973 − 132 = 4841 ✓] |
| 9.0% | 897 | 45% | 404 | 4841/5245 = **0.923** [5245 − 404 = 4841 ✓] |

*Cross-check that the register does not force a loss (the formal pending-vs-lost guard).* At
`CFR_obs` = 0.510, expected eventual deaths among the 9964 confirmed by 10-24 = 9964 × 0.510 = **5082**
[9964 × 0.5 = 4982; 9964 × 0.01 = 99.64; sum 5081.64 ✓] (recorded 4841 = 95.26%), and expected eventual
recoveries = 9964 − 5082 = **4882** (recorded 2670 = 54.69%); pending = (5082 − 4841) + (4882 − 2670) =
241 + 2212 = **2453** = exactly the observed no-outcome stock ✓. Deaths precede recoveries, so the ordering
is expected; the point is that the aggregate arithmetic is **fully satisfiable with no lost outcomes**, so
within-register loss must be inferred from quality signals rather than forced. **This is the guard the task
requires against reading *delay* as underreporting, and it passes exactly at the anchor.**

> **r_A ("within-register death recording") bracket 0.923–0.990, adopted centre 0.962** (prior 0.960,
> bracket 0.919–0.990). Placement rule unchanged: ~0.011 below the working point (0.973 − 0.011 = 0.962) and
> ~0.006 above the bracket midpoint ((0.923 + 0.990)/2 = 0.9565; 0.9565 + 0.006 = 0.9625) → **0.962**. The
> prior's pre-registered test (d) required the no-outcome share **below ~24%** before r_A could go to 0.966;
> at **24.619%** it does **not** fire, so the standing placement rule governs and the move is +0.002.

### 3.5 Signal E — the suspected-death channel (deaths only), now dark for **105 days**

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

The two readings straddle **0.690–0.941**; arithmetic midpoint (0.690 + 0.941)/2 = **0.8155**. Two changes,
both nominally adverse:
- The extrapolation stretch from the frozen July calibration **widened sharply** to 39.833/24.0 = **1.660×**
  (1.385× last week; 1.333×, 1.243×, 1.172×, 1.396×, 1.797×, 1.600× before that) — the death surge pushed it
  out by a fifth in one week.
- The channel is 6 days darker still (**105 days**).

> **r_B adopted centre 0.807** (prior 0.808), a **deliberately damped half-step**, exactly as last week.
> Named judgement, unchanged: the staleness of a dark channel is primarily an argument about *uncertainty*,
> not about *level*, and a mechanical ratchet on a channel that produces no new information would drive the
> centre down without evidence. The stretch widening remains ambiguous in sign (if the suspected-death flow
> scales with the epidemic the ratio is unchanged; only if it is fixed in absolute terms does r_B move, and
> then it moves **up**). I take one 0.001 token step for the extra dark days and carry the rest as width.
> r_B remains the **widest single input** to the deaths interval (0.690–0.941, span **0.251**) and the single
> largest reason the deaths low tail is long.

### 3.6 Signal F — capacity / isolation: **the bottleneck signature returns, at a series high**

`national_suspected_cases_in_isolation`, at and around the anchor (10-22, 10-23, 10-24 parser-sourced; 10-19
and 10-21 mirror-sourced):

| date | isolation stock | cases in prior 7 d | suspects isolated per weekly confirmed case | check |
|---|---|---|---|---|
| 10-18 (prior anchor) | 937 | 486 | 1.928 | 486 × 1.928 = 937.0 ✓ |
| 10-19 | 1029 | 493 | 2.087 | 493 × 2.087 = 1028.9 ✓ |
| 10-21 | 1091 | 488 | 2.236 | 488 × 2.236 = 1091.2 ✓ |
| 10-22 | **1130** (series maximum) | 468 | **2.415** | 468 × 2.41453 = 1130.0 ✓ |
| 10-23 | 1018 | 461 | **2.208** | 461 × 2.20824 = 1018.0 ✓ |
| **10-24 (anchor)** | **1008** | **509** | **1.980** | 509 × 1.98036 = 1008.0 ✓ |

Three-point mean at the anchor (10-22, 10-23, 10-24) = (2.41453 + 2.20824 + 1.98036)/3 = 6.60313/3 =
**2.201**, against last week's **1.899** → **+15.9%** [1.899 × 1.15903 = 2.201 ✓]. Absolute stock, three-point
= (1130 + 1018 + 1008)/3 = 3156/3 = **1052.00**, against last week's 926.00 → **+13.6%**
[926.00 × 1.13607 = 1052.0 ✓].

**Throughput signal (confirmations per unit of isolation stock), 7-day cases ÷ same-day stock:** 10-22,
468/1130 = **0.414159**; 10-23, 461/1018 = **0.452849**; 10-24, 509/1008 = **0.504960** [1130 × 0.414159 =
468.0 ✓; 1018 × 0.452849 = 461.0 ✓; 1008 × 0.504960 = 509.0 ✓]. Three-point mean
(0.414159 + 0.452849 + 0.504960)/3 = 1.371968/3 = **0.457323**, against 0.527099 last week → **−13.2%**
[0.527099 × 0.86762 = 0.457 ✓].

**Reading — the bottleneck hypothesis is no longer "weak form".** The stock rose 13.6% to a 3-point mean
**above 1000** (six of the last seven days ≥ 1008, with 1091 and 1130 the two highest values of the
outbreak), the per-case ratio rose 15.9% to **2.201**, and throughput fell 13.2%, while 7-day confirmations
fell 1.8%. That is the textbook suspects-piling-up signature: **more suspects held per confirmed case and
fewer confirmations produced per unit of held stock.** The 2026-10-13 prior pre-registered exactly this
threshold ("stock above ~1000 with the per-case ratio above ~2.2 → no longer weak form, debit −0.005 rather
than −0.002"); both clauses are now met. **Debit raised from −0.001 to −0.004** (§4.1 item 6) — not the full
−0.005, because the ratio clears 2.2 by only 0.001, the series-max day (10-22, 1130) is parser-sourced, and
the stock already retreated to 1018/1008 on the last two days.

This signal bears **more on cases than on deaths** — a confirmation queue that is not clearing means true
infections going unconfirmed, whereas deaths produce a body and are actively hunted. It therefore also
drives a one-notch cut in the case/death ratio in §4.2, deliberately kept small to avoid double-counting.

**The investigation-queue channel is dark for 81 days** (13393 at 08-04). Computing it against the anchor
gives 13393/9964 = 1.344, an **artefact** of a frozen numerator over a growing denominator, not evidence.
Last measured queue growth: 12010 (07-25) → 14673 (08-05) = +2663/11 d = **+242.1/day**; extrapolated 81 days
from 08-04 gives 13393 + 81 × 242.1 = 13393 + 19610 = **33003** (used only for the feasibility check in §4.4,
flagged as extrapolation, not observation).

### 3.7 Signal G — reporting-system state, net

Positives: the GitHub mirror **advanced to 10-21** and **confirmed the previously parser-only 10-17
(9455/4561) and 10-18 (9552/4602) exactly** — both left `insp_gap_fallbacks` with no conflict recorded, so
last week's anchor is now independently corroborated; **no new parser–mirror conflict** was recorded at all;
**fourteen consecutive dated rows (10-11 … 10-24)** carry both primary metrics, the longest unbroken run of
the outbreak; no value was withdrawn or revised; outcome booking +4.1% against confirmations −4.3%; the
no-outcome share fell for a second week.

Negatives: the anchor is **parser-only and three days beyond the mirror** (one day further out than last
week); **10-07 and 10-08 remain blank on cases and deaths** with the mirror a full week past them, so they
are now treated as **permanently** absent; **10-15 is still parser-only** despite the mirror running past it,
a second class of permanent mirror gap; the 10-23 report-number/filename mismatch; **no
republication/correction event for a third week**; `suspected deaths` **105 days** dark; `suspected cases` /
investigation queue **81 days** dark; the harmonisation clock is at **94 days**; and — the substantive item —
**the isolation queue hit a series high while confirmations fell** (§3.6).

Net: **pipeline provenance clearly improved; surveillance throughput clearly worsened.** On balance mildly
adverse for ascertainment, which is why both medians fall despite the corroboration win.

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
| suspected cases never tested | **partial only** — queue 81 days stale; isolation stock live but is a queue, not an outcome | feasibility (§4.4) and §3.6 direction; caps the case low tail |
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
| **A** | deaths of confirmed cases never recorded | no-outcome-share test at the anchor, bracket 0–9.0% of cases, working centre 4.0%, × 25–45% dying (§3.4) | r_A ≈ 0.923–0.990, centre **0.962** |
| **B** | deaths of people never confirmed as cases | suspected-death pool, stock and flow readings (§3.5); July-calibration stretch now **1.660×** | r_B ≈ 0.690–0.941, centre **0.807** |
| 1 | anchor **3 days** old; series extended 6 days; **14 consecutive rows** with both metrics; no value withdrawn or revised (§1.1, §3.7) | timeliness and continuity | **+0.002** (was +0.003: the anchor sits 3 days beyond the mirror, not 2) |
| 2 | **mirror advanced to 10-21 and confirmed the previously parser-only 10-17 and 10-18 exactly**; no new conflicts (§1.1) | the prior's pre-registered test (a), which specified **~+0.002** for exactly this outcome | **+0.002** (honouring the pre-registration; not re-crediting last week's +0.004 give-back) |
| 3 | the 10-03 backfill remains the standing in-repo demonstration that publication gaps are delay, not loss — but it was not repeated, and 10-07/10-08 were **not** backfilled (§1.1) | evidence persists, a week older, not renewed | **+0.001** (was +0.002) |
| 4 | **10-07 and 10-08 still blank**, with the mirror a **full week** past them (§1.1) | the prior's pre-registered test (b): treat as permanent and raise the debit | **−0.004** (was −0.002) |
| 5 | no-outcome share fell a second week (25.126% → 24.619%, −0.507 pp, faster than last week); outcome booking **+4.1%** vs confirmations **−4.3%**; vanishing-window lengthening decelerated to 0.15 d/d; **but** recovery booking −17.5% and pooled resolved-outcome CFR ticked up (§3.4) | the headline diagnostic has now improved twice consecutively, so the oscillation damping on *it* is relaxed; the recovery-booking component is the oscillating part and is not separately credited or debited | **+0.003** (was +0.002) |
| 6 | isolation 3-point stock **1052** (+13.6%, above 1000, series max 1130), per-case ratio **2.201** (+15.9%, above 2.2), throughput **−13.2%**, confirmations −1.8% (§3.6) | the 2026-10-13 prior's "no longer weak form" threshold is met on both clauses | **−0.004** (was −0.001) |
| 7 | L-scan drifted up a near-uniform +0.001/+0.002; L=6→L=8 spread **0.007042** vs mechanical **0.008437**, residual −0.0014 (§3.2) | faint hint of lag *shortening*; too small to act on | **0.000** |
| 8 | suspected-death indicator dark **105 days** (was 99); stretch 1.385× → **1.660×** (§3.5) | weaker death channel, un-narrowable | **−0.003** |
| 9 | harmonisation sweeps: **94 days** since 07-22 (was 88); linear model implies an impossible 111% held death stock; no dump in the window (max 1.28×) (§3.3) | direction and metric ordering only | **−0.004** |
| 10 | **no new correction event for a third week** (`outdated_INSP_reports.csv` unchanged, newest 19 days old); the prior's test (e) did not fire (§1.1) | the older correction events are too stale to keep earning credit | **0.000** (was +0.001) |
| 11 | deaths 3-point 7-day **+19.0%** vs cases **−1.8%**; flow CFR +21.2%; crude up for the first time in four weeks; 14-day smoothed 0.4775 → 0.5122; **no single-day outlier** (§3.0, §3.1, §3.3) | could be a diffuse retrospective capture of community deaths (would raise r_d) or a case-denominator deficit (would lower r_c) or a genuine lethality move (neither); the repo cannot separate them | **0.000** — carried as uncertainty (§8 item 4) and as the reason for the ratio cut in §4.2, not as a death-side credit |
| — | community-death share, unsafe burials, insecurity, lab turnaround, DRC contact follow-up, care-seeking barriers, suspected-never-tested (§3.8) | **not in repo** | widen only |

**The oscillation-damping rule (carried over from last week).** I credit at **half weight** any directional
item whose sign flipped relative to the previous run *and* which rests on a single weekly diagnostic that has
demonstrably oscillated. **No item qualifies this week.** Item 5's headline diagnostic (the no-outcome share)
has now improved twice consecutively, so its damping is *released* (+0.002 → +0.003); its oscillating
sub-component (recovery booking) is excluded from the credit rather than damped. Items 4 and 6 did not flip
sign — their magnitudes rose on **pre-registered thresholds** stated in earlier runs, which is the opposite of
an ad-hoc reaction, so they are not damped. Item 2 is a pre-registered one-time structural resolution.

**Arithmetic.** Naive independent product of the two measurable channels:
0.962 × 0.807 = **0.776334** [0.962 × 0.8 = 0.769600; 0.962 × 0.007 = 0.006734; sum = 0.776334 ✓].
That double-counts, because part of the suspected-death pool consists of already-confirmed cases' deaths
(channel A material). The standing overlap credit is **+0.041 at a channel-A loss centre of 4.0%**, scaled
proportionally to this week's loss centre 1 − 0.962 = **3.8%**: 0.041 × (3.8/4.0) = 0.041 × 0.95 =
**0.038950 → +0.039**.
0.776334 + 0.039 = **0.815334**.
Net the directional items:
+0.002 + 0.002 + 0.001 − 0.004 + 0.003 − 0.004 + 0.000 − 0.003 − 0.004 + 0.000 + 0.000 = **−0.007**
[running: 0.002 + 0.002 = 0.004; +0.001 = 0.005; −0.004 = 0.001; +0.003 = 0.004; −0.004 = 0.000;
+0.000 = 0.000; −0.003 = −0.003; −0.004 = −0.007; +0.000 = −0.007; +0.000 = −0.007 ✓].
0.815334 − 0.007 = **0.808334** → **0.808** at 3 dp.

**Rounding judgement (named).** The computed value is 0.808334, which rounds naturally to **0.808**. No
conservatism toward the prior is applied: the move is driven by two **pre-registered** threshold escalations
(items 4 and 6), not by a fresh ad-hoc reading, so nudging it back toward 0.819 would discard the prior's own
stated commitments. Adopted **r_d = 0.808**.

*Reconciliation with last week:* product +0.000654 (0.776334 vs 0.775680), overlap −0.002 (0.039 vs 0.041),
directional −0.009 (−0.007 vs +0.002) → net −0.010346, i.e. 0.818680 → 0.808334 ✓.

> **DRC deaths: reporting rate r_d median 0.808; 90% [0.642, 0.924].** Factor median **1.24**, 90%
> [1.08, 1.56]. (Prior 0.819 / 1.22, 90% [0.652, 0.936].) **−0.011** on the median: r_A +0.002 and r_B
> −0.001 roughly cancel in the product (+0.00065), the overlap credit rescales down −0.002 because channel-A
> loss shrank, and the net directional swung −0.009 — almost all of it the two pre-registered escalations
> (10-07/10-08 permanent, −0.002; isolation bottleneck no longer weak form, −0.003) plus the lapsed
> correction-event credit. Interval widths **narrow by 0.002**: 90% width 0.284 → **0.282**, with the **low
> tail 0.166 kept longer than the high tail 0.116** for the unmeasurable channels of §3.8. The prior
> pre-registered a narrowing to ~0.278 if the mirror confirmed; it did, but I take only 0.002 of the 0.006,
> because the flow-vs-cohort CFR gap **changed sign** this week (§3.2) — a fresh instability that offsets
> most of the corroboration gain. The high tail is checked against the joint-accounting floor in §4.4, where
> it is **comfortably non-binding** this week (binding point ≈ 0.937 against hi90 = 0.924).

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
relative to deaths. Prior runs: 0.727, 0.727, 0.726, **0.728**.

| direction | evidence this week | strength |
|---|---|---|
| **down** (cases worse relative to deaths) | isolation 3-point stock **1052** (+13.6%, series max 1130), per-case ratio **2.201** (+15.9%), throughput **−13.2%**, 7-day confirmations **−1.8%** (§3.6) | **moderate–strong**: a confirmation queue that stops clearing is the one mechanism in the repo that hits *cases* specifically; deaths are actively hunted and swabbed |
| **down** | the lag-invariant cohort L-scan drifted **up** at all three lags (L=7 0.50833 → **0.51014**, +0.36%) | **moderate**: the cohort estimator is the only growth-invariant one and it moved the way that, at constant `p_true`, lowers the ratio |
| **down, but discounted** | 3-point 7-day flow CFR **+21.2%**; 6-day incremental 0.5801; crude up; 14-day smoothed +7.3%; deaths +19.0% vs cases −1.8% | **weak**: under *decelerating* case incidence every flow reading is mechanically biased *up*; the deceleration is part of the cause. But the magnitude (flow 0.042–0.071 **above** cohort, having been 0.052 **below** last week) exceeds what flat incidence explains |
| **up** (cases better) | no-outcome share improving; outcome booking outpacing confirmations; mirror corroboration restored | **weak**: these are register/pipeline facts, not case-ascertainment findings |
| **neutral** | nothing | — |

> **Judgement: cut the ratio 0.728 → 0.725 — one half-pass-through step plus one notch for the bottleneck.**
> *Step 1, the standing half-pass-through rule.* `CFR_obs` rose 0.508 → 0.510. `p_true` is a slow-moving
> population quantity: it can drift with treatment access and the infected age/comorbidity mix, but not
> materially in six days. Holding **p_true** fixed at 0.3698 forces the ratio to 0.3698/0.510 =
> **0.725098** [0.510 × 0.725098 = 0.369800 ✓]; holding the **ratio** fixed at 0.728 forces p_true up to
> 0.510 × 0.728 = **0.371280**. Half pass-through: (0.728 + 0.725098)/2 = 1.453098/2 = 0.726549 → **0.727**.
> *Step 2, one notch for Signal F.* The isolation/throughput signature (§3.6) is the first direct in-repo
> evidence in several weeks that **case confirmation specifically** is constrained, and it bears on the
> metric *differential* rather than on the level. One notch down: 0.727 − 0.002 = **0.725**. The notch is
> deliberately small (0.002, the same size as the half-pass-through step) because the signal is one week
> old, the stock retreated on 10-23/10-24 (1130 → 1018 → 1008), and the same signal has already been debited
> once on the death side (§4.1 item 6) — a larger notch would double-count.
> **Neither of the prior's two ratio tests fired.** Test (c) required the L=7 cohort CFR **below ~0.504**
> with the de-lagged flow above 0.48 before raising the ratio to ~0.732 on full pass-through: L=7 **rose**
> to 0.5101, so no raise. The 2026-10-13 test for cutting to ~0.720 required L=7 **above ~0.514** with the
> flow CFR below 0.49: L=7 is 0.5101 and the flow CFR is 0.5524, so neither clause holds and no large cut
> is licensed either. The move made here is the convention plus one stated notch.

p_true = CFR_obs × ratio = 0.510 × 0.725 = **0.369750 ≈ 0.3698**
[0.5 × 0.725 = 0.362500; 0.010 × 0.725 = 0.007250; sum = 0.369750 ✓]. (Prior 0.3698 — essentially unchanged,
which is the point of the half-pass-through rule: a six-day move in `CFR_obs` should not move a structural
population parameter.)

r_c = r_d × ratio = 0.808 × 0.725 = **0.585800**
[0.8 × 0.725 = 0.580000; 0.008 × 0.725 = 0.005800; sum = 0.585800 ✓].
Equivalently via the identity: r_c = 0.808 × 0.36975 / 0.510 = 0.298758/0.510 = **0.585800**
[0.808 × 0.36975 = 0.298758; 0.510 × 0.585800 = 0.298758 ✓]. Exact agreement. Adopted **r_c = 0.586**.

Sensitivity to `p_true`, holding r_d = 0.808 and CFR_obs = 0.510:

| p_true | r_c = 0.808·p_true/0.510 | factor |
|---|---|---|
| 0.30 | 0.242400/0.510 = **0.475** | 2.10 |
| 0.35 | 0.282800/0.510 = **0.555** | 1.80 |
| **0.36975** | **0.586** | **1.71** |
| 0.45 | 0.363600/0.510 = **0.713** | 1.40 |
| 0.510 | **0.808** | 1.24 |

[0.510 × 0.475294 = 0.242400 ✓; 0.510 × 0.554510 = 0.282800 ✓; 0.510 × 0.712941 = 0.363600 ✓]

Sensitivity to `CFR_obs`, holding r_d = 0.808 and p_true = 0.36975 (numerator 0.298758):
CFR_obs = 0.474 → r_c = 0.298758/0.474 = **0.630** (factor 1.59); CFR_obs = 0.546 → r_c = **0.547**
(factor 1.83). [0.474 × 0.630291 = 0.298758 ✓; 0.546 × 0.547176 = 0.298758 ✓]

Adopted median **r_c = 0.586** — a care/access multiplier of 0.36975/0.100 = **3.70×** over the Uganda
benchmark CFR (unchanged), and 0.36975/0.510 = **0.725** of DRC's own confirmed-case CFR. Both sit strictly
inside the bracket set by the two in-repo anchors.

> **DRC cases: reporting rate r_c median 0.586; 90% [0.390, 0.782].** Factor median **1.71**, 90%
> [1.28, 2.56]. (Prior 0.596 / 1.68, 90% [0.398, 0.794].) The **−0.010** on the median decomposes as
> **−0.008** flowing through from r_d (−0.011 × 0.728) and **−0.002** from the ratio's own cut
> (−0.003 × 0.808) [0.819 × 0.728 = 0.596232; 0.808 × 0.725 = 0.585800; difference −0.010432 ✓]. 90% width
> 0.396 → **0.392**, kept symmetric: the dominant uncertainty — `p_true` between two bracketing in-repo
> anchors — is roughly symmetric in r_c space; the unmeasured downward channels of §3.8 set the *width*,
> and the low tail is separately capped by the queue-feasibility check (§4.4). The narrowing (−0.002 per
> tail) mirrors the deaths narrowing and rests on the same restored corroboration, held small for the same
> reason (the CFR cross-family sign flip).

### 4.3 Why cases and deaths differ, justified from the evidence

The missing cases are overwhelmingly **mild-to-moderate infections that never seek care, never generate an
alert, and survive** — invisible by construction, and entirely outside any channel this repository measures.
A death produces a body and a burial, and in this response is actively hunted: the **direct in-repo proof**
is the 07-22 sweep, which recovered material **1.66× deeper in deaths than in cases** proportionally (18.97%
vs 11.40% of pre-event cumulative) with an internal batch CFR of **0.678** against a running 0.4945
(**1.37×** more death-heavy). The system retrospectively recovers missed deaths and publication gaps (the
10-03 backfill) and it does **not** retrospectively recover missed mild cases. Hence r_d > r_c by a wide
margin throughout.

**This week adds a second, live mechanism for the gap.** The isolation/throughput signature (§3.6) is a
*case-side* bottleneck: suspects accumulate unconfirmed (stock at a series high, per-case ratio +15.9%,
throughput −13.2%) while the death series accelerates +19.0%. Whatever is constraining confirmation is not
constraining death recording. That is the first time in this run series that an in-repo indicator has spoken
directly to the differential rather than only to the level, and it is why the ratio was cut a notch beyond
the mechanical half-pass-through.

This week: **r_d − r_c = 0.808 − 0.586 = 0.222** (was 0.223), and r_d/r_c = 0.808/0.586 = **1.378840** =
CFR_obs/p_true = 0.510/0.36975 = **1.379310** [0.36975 × 1.379310 = 0.510000 ✓; the 0.03% discrepancy is the
3-dp rounding of r_c ✓]. The gap is essentially unchanged in absolute terms while both levels fell.

Second, independent reason the two differ in *interval shape*: the deaths distribution has two separately
estimable channels (r_A, r_B) whose pessimistic combination is bounded below by in-repo arithmetic and whose
optimistic combination is bounded above by the p_m floor (§4.4), so it is left-skewed (tails 0.166/0.116);
the cases distribution rests on a single unmeasurable parameter (`p_true`) that is symmetric between its two
in-repo anchors, so it is symmetric (tails 0.196/0.196) and much wider.

### 4.4 Joint-accounting check — does the pair hang together mechanistically?

Write true deaths = confirmed deaths + (unrecorded deaths of confirmed cases, U) + (deaths among
never-confirmed cases, p_m × M_c), where M_c = C_rep(1/r_c − 1). At the anchor C_rep = 9964, D_rep = 4841.

- **At the medians:** C_true = 9964/0.586 = **17003** [0.586 × 17003 = 9963.76 ✓]; M_c = 17003 − 9964 =
  **7039**. D_true = 4841/0.808 = **5991** [0.808 × 5991 = 4840.73 ✓], missed deaths = 1150. With
  r_A = 0.962, U = 4841(1/0.962 − 1) = 4841 × 0.0395010 = **191** [4841/0.962 = 5032.2;
  5032.2 − 4841 = 191.2 ✓], leaving 1150 − 191 = 959 deaths among 7039 missed cases →
  **p_m = 959/7039 = 0.1362** [7039 × 0.1362 = 958.7 ✓]. A ~13.6% fatality among a never-detected stratum
  (mostly mild survivors plus a minority of unswabbed community deaths) is coherent and sits above the
  Uganda treated-cohort 0.100. Prior runs: 0.137, 0.130, 0.128, 0.128, 0.1235, 0.1345, 0.1274 — **0.1362 is
  squarely in family**, at the top of it.
- **At the pessimistic tail** (r_c 0.390, r_d 0.642, r_A 0.923): C_true = 9964/0.390 = **25549**
  [0.390 × 25549 = 9964.1 ✓], M_c = **15585**; D_true = 4841/0.642 = **7540** [0.642 × 7540 = 4840.7 ✓],
  missed deaths 2699; U = 4841 × (0.077/0.923) = 4841 × 0.0834236 = **404** [4841/0.923 = 5244.9;
  5244.9 − 4841 = 403.9 ✓], leaving 2295/15585 → p_m = **0.1473** [15585 × 0.1473 = 2295.7 ✓]. Coherent and
  appropriately above the median p_m.
- **At the optimistic tail** (r_c 0.782, r_d 0.924, r_A 0.990): C_true = 9964/0.782 = **12742**
  [0.782 × 12742 = 9964.2 ✓], M_c = **2778**; D_true = 4841/0.924 = **5239** [0.924 × 5239 = 4840.8 ✓],
  missed deaths 398; U = 4841 × (0.010/0.990) = 4841 × 0.010101 = **49**, leaving 349/2778 →
  p_m = **0.1256** [2778 × 0.1256 = 348.9 ✓]. Comfortably above the in-repo floor 0.100.
  *Where would the floor bind?* Set p_m = 0.100 → deaths among missed cases = 0.100 × 2778 = **278**;
  plus U = 49 → missed deaths 327 → D_true = 4841 + 327 = 5168 → r_d = 4841/5168 = **0.937**
  [5168 × 0.937 = 4842.4, so 0.93672 ✓]. The binding point is r_d hi90 ≈ **0.937**, and this week's
  **0.924 sits 0.013 inside it** (last week only 0.004). The floor is **not** binding this run — because
  r_c hi90 fell to 0.782, M_c at the optimistic tail grew to 2778, giving the arithmetic more room. This is
  the one respect in which this week's distribution is internally more comfortable than last week's.
- **Consistency of `p_true` with the corrected totals:** D_true/C_true = 5991/17003 = **0.352349**
  [17003 × 0.352349 = 5990.99 ✓]; multiplied by the censoring ratio CFR_obs/crude = 0.510/0.485849 =
  **1.049708** [0.485849 × 1.049708 = 0.485849 + 0.024151 = 0.510000 ✓] gives 0.352349 × 1.049708 =
  0.352349 + 0.017515 = **0.369864** [✓] ≈ the adopted p_true **0.36975** (to 0.0001) ✓. The corrected
  totals and the CFR-gap identity are mutually consistent.
- **Feasibility against the pending pool (the main brake on the low tail):** 7039 missed cases against the
  last *published* queue of 13393 (08-04) = **52.6%**; against the extrapolated queue at the anchor
  (33003, §3.6) = **21.3%** [33003 × 0.213 = 7029 ✓]. At the 5th percentile (r_c 0.390):
  15585/33003 = **47.2%** [33003 × 0.472 = 15577 ✓]; at the 95th (r_c 0.782): 2778/33003 = **8.4%**.
  Roughly a fifth of a pool under active investigation being genuine unconfirmed Ebola is plausible; **half
  is a real stretch — which is why lo90 sits at 0.390 and not lower.** The largest group of missed cases
  (mild infections that never generate an alert) never enters the pool at all, which is what makes the
  median feasible. *Mild corroboration this week:* the live isolation stock is at a series high (1008 at the
  anchor, 1130 on 10-22), which is consistent with a larger-than-usual unconfirmed pool — but it is a queue
  measurement, not an outcome measurement, so it is used qualitatively only.

### 4.5 Quantile construction — how the 19 CSV columns were produced

One distribution per metric for the **reporting rate**; the other two quantities are exact monotone
transforms (`underreporting_rate` = 1 − r with the bounds swapped; `underreporting_factor` = 1/r with the
bounds swapped).

Each reporting-rate distribution is a two-piece normal on the median, with each side's scale fixed by its
90% bound: σ = (tail width)/1.6449. Standard-normal z-values used: 1.6449 (5/95), 1.2816 (10/90), 1.0364
(15/85), 0.8416 (20/80), 0.6745 (25/75), 0.5244 (30/70), 0.3853 (35/65), 0.2533 (40/60), 0.1257 (45/55).

**Deaths:** m = 0.808; lower tail 0.166 → σ_L = 0.166/1.6449 = **0.1009182**
[1.6449 × 0.1009182 = 0.16449 + 0.0015103 = 0.1660003 ✓]; upper tail 0.116 → σ_U = 0.116/1.6449 =
**0.0705210** [1.6449 × 0.0705210 = 0.115143 + 0.000857 = 0.116000 ✓].

Lower offsets (subtracted from 0.808), each worked by hand:
- 1.2816 σ_L = 0.1009182 + 0.1009182×0.28 (=0.0282571) + 0.1009182×0.0016 (=0.0001615) = **0.1293368**
  → 0.808 − 0.129337 = 0.678663 → **0.679**
- 1.0364 σ_L = 0.1009182 + 0.1009182×0.0364 (=0.0036734) = **0.1045916** → 0.703408 → **0.703**
- 0.8416 σ_L = 0.0807346 + 0.0040367 + 0.0001615 = **0.0849328** → 0.723067 → **0.723**
- 0.6745 σ_L = 0.0605509 + 0.0070643 + 0.0004037 + 0.0000505 = **0.0680694** → 0.739931 → **0.740**
- 0.5244 σ_L = 0.0504591 + 0.0020184 + 0.0004037 + 0.0000404 = **0.0529216** → 0.755078 → **0.755**
- 0.3853 σ_L = 0.0302755 + 0.0080735 + 0.0005046 + 0.0000303 = **0.0388839** → 0.769116 → **0.769**
- 0.2533 σ_L = 0.0252296 + 0.0003028 + 0.0000303 = **0.0255627** → 0.782437 → **0.782**
- 0.1257 σ_L = 0.0100918 + 0.0020184 + 0.0005046 + 0.0000706 = **0.0126854** → 0.795315 → **0.795**
- 1.6449 σ_L = 0.166 → **0.642**

Upper offsets (added to 0.808):
- 0.1257 σ_U = 0.0070521 + 0.0014104 + 0.0003526 + 0.0000494 = **0.0088645** → 0.816865 → **0.817**
- 0.2533 σ_U = 0.0176303 + 0.0002116 + 0.0000212 = **0.0178631** → 0.825863 → **0.826**
- 0.3853 σ_U = 0.0211563 + 0.0056417 + 0.0003526 + 0.0000212 = **0.0271718** → 0.835172 → **0.835**
- 0.5244 σ_U = 0.0352605 + 0.0014104 + 0.0002821 + 0.0000282 = **0.0369812** → 0.844981 → **0.845**
- 0.6745 σ_U = 0.0423126 + 0.0049365 + 0.0002821 + 0.0000353 = **0.0475665** → 0.855567 → **0.856**
- 0.8416 σ_U = 0.0564168 + 0.0028208 + 0.0001128 = **0.0593504** → 0.867350 → **0.867**
- 1.0364 σ_U = 0.0705210 + 0.0025670 = **0.0730880** → 0.881088 → **0.881**
- 1.2816 σ_U = 0.0705210 + 0.0197459 + 0.0001128 = **0.0903797** → 0.898380 → **0.898**
- 1.6449 σ_U = 0.116 → **0.924**

**Cases:** m = 0.586, symmetric with tail 0.196 → σ = 0.196/1.6449 = **0.1191562**
[1.6449 × 0.1191562 = 0.195740 + 0.000257 = 0.195997 ≈ 0.196 ✓]. Offsets and the resulting lo/hi pairs:
- 1.2816σ = 0.1191562 + 0.0333637 + 0.0001906 = **0.1527105** → 0.433290 / 0.738710 → **0.433 / 0.739**
- 1.0364σ = 0.1191562 + 0.0043373 = **0.1234935** → 0.462507 / 0.709494 → **0.463 / 0.709**
- 0.8416σ = 0.0953250 + 0.0047662 + 0.0001906 = **0.1002818** → 0.485718 / 0.686282 → **0.486 / 0.686**
- 0.6745σ = 0.0714937 + 0.0083409 + 0.0004766 + 0.0000596 = **0.0803708** → 0.505629 / 0.666371 →
  **0.506 / 0.666**
- 0.5244σ = 0.0595781 + 0.0023831 + 0.0004766 + 0.0000477 = **0.0624855** → 0.523515 / 0.648486 →
  **0.524 / 0.648**
- 0.3853σ = 0.0357469 + 0.0095325 + 0.0005958 + 0.0000357 = **0.0459109** → 0.540089 / 0.631911 →
  **0.540 / 0.632**
- 0.2533σ = 0.0297891 + 0.0003575 + 0.0000357 = **0.0301823** → 0.555818 / 0.616182 → **0.556 / 0.616**
- 0.1257σ = 0.0119156 + 0.0023831 + 0.0005958 + 0.0000834 = **0.0149779** → 0.571022 / 0.600978 →
  **0.571 / 0.601**
- 1.6449σ = 0.196 → **0.390 / 0.782**

Factor values, each computed by hand as 1/r — **deaths**: 1/0.924 = 1.08225 → 1.08; 1/0.898 = 1.11359 →
1.11; 1/0.881 = 1.13507 → 1.14; 1/0.867 = 1.15340 → 1.15; 1/0.856 = 1.16822 → 1.17; 1/0.845 = 1.18343 →
1.18; 1/0.835 = 1.19760 → 1.20; 1/0.826 = 1.21065 → 1.21; 1/0.817 = 1.22399 → 1.22; 1/0.808 = 1.23762 →
1.24; 1/0.795 = 1.25786 → 1.26; 1/0.782 = 1.27877 → 1.28; 1/0.769 = 1.30039 → 1.30; 1/0.755 = 1.32450 →
1.32; 1/0.740 = 1.35135 → 1.35; 1/0.723 = 1.38313 → 1.38; 1/0.703 = 1.42248 → 1.42; 1/0.679 = 1.47275 →
1.47; 1/0.642 = 1.55763 → 1.56.
**Cases**: 1/0.782 = 1.27877 → 1.28; 1/0.739 = 1.35318 → 1.35; 1/0.709 = 1.41044 → 1.41; 1/0.686 = 1.45773
→ 1.46; 1/0.666 = 1.50150 → 1.50; 1/0.648 = 1.54321 → 1.54; 1/0.632 = 1.58228 → 1.58; 1/0.616 = 1.62338 →
1.62; 1/0.601 = 1.66389 → 1.66; 1/0.586 = 1.70648 → 1.71; 1/0.571 = 1.75131 → 1.75; 1/0.556 = 1.79856 →
1.80; 1/0.540 = 1.85185 → 1.85; 1/0.524 = 1.90840 → 1.91; 1/0.506 = 1.97628 → 1.98; 1/0.486 = 2.05761 →
2.06; 1/0.463 = 2.15983 → 2.16; 1/0.433 = 2.30947 → 2.31; 1/0.390 = 2.56410 → 2.56.

---

## 5. Implied corrected DRC totals (context only; the CSV reports rates/factors)

- **Cases:** 9964 / 0.586 = **~17,003** (90%: 9964/0.782 = **12,742** to 9964/0.390 = **25,549**)
- **Deaths:** 4841 / 0.808 = **~5,991** (90%: 4841/0.924 = **5,239** to 4841/0.642 = **7,540**)
- Implied crude (still right-censored) true CFR = 5991/17003 = **0.3523**; de-censored × 1.049708 =
  **0.3699** ≈ `p_true` **0.36975** ✓ (§4.4).

These are context figures for the reasoning file only; **no count is written to the CSV**.

---

## 6. Distinctions the reader must keep straight

- This is the **permanent** undercount (never captured, *including* reports that arrive late), **not**
  backfill. The companion `*_future-underreporting` runs estimate the recoverable share; nothing from them
  enters these medians.
- **The §3.4 no-outcome stock (2453 cases, 24.62%) is overwhelmingly *pending*, not *lost*.** The §3.4
  cross-check shows the whole stock is exactly accounted for by expected-but-not-yet-booked outcomes
  (241 deaths + 2212 recoveries), so delay is not read as underreporting anywhere in this file. Equivalently,
  the elevated apparent CFR is interpreted only after allowing for deaths among recent cases that have not
  yet occurred or been booked.
- **This week's death surge is not treated as a reporting dump.** No single day exceeds 1.155× the window
  mean, no correction event fired, and the increments are flat across six days. It is handled as evidence
  about the *CFR level* (which rose) and about the *case denominator* (which the isolation signal says is
  deficient), not as a credit to r_d (§4.1 item 11).
- **The "4" and "2" on sitreps N°146/N°147 (10-07, 10-08) are parse fragments, not data points.** They were
  correctly dropped by the combiner; the identical fragment appears on four dates where the mirror
  contradicts it outright (10-01, 10-04, 10-05, 10-06). The two blank days affect no cumulative level; they
  are now treated as permanently absent from the daily series.
- **The anchor's parser-only provenance is a small and shrinking concern.** The mirror has now confirmed the
  same parser's 10-09/10-10 and 10-17/10-18 output exactly, and agreed to 1 unit at 10-11. The anchor is
  three days beyond the mirror and is monotone, smooth and consistent with it.
- Signal C (07-22 sweep) measures the **total current** gap, most of which is recoverable; it stays demoted
  to direction-and-ordering, because its linear extrapolation (111% of the death stock held at 94 days) is
  impossible against a window whose largest booking multiple is 1.28×.
- Nothing here is a forecast of counts, of the epidemic regime (the −1.8% case and +19.0% death moves in
  §3.1 are discussed **only** as evidence about *ascertainment* and about the bias direction of the CFR
  estimators), or of cross-border spillover.
- No operational biological, laboratory, clinical or protocol material was sought, retrieved, restated or
  reconstructed; only population-level surveillance aggregates were used.

---

## 7. What changed versus the 2026-10-20 prior, and why

**Scoring the prior's five pre-registered tests** (its §8 item 13). This week's data resolves all five.

| prior test | outcome this week | what I did about it |
|---|---|---|
| **(a)** "If the mirror reaches 10-18 and confirms 9552/4602, take a further ~+0.002 on r_d and narrow the deaths 90% width to ~0.278; if it contradicts them, re-derive every level." | **Triggers, favourably and in full.** Mirror `latest_date` 2026-10-16 → **2026-10-21**; 10-17 and 10-18 **left** `insp_gap_fallbacks`; no conflict recorded; the CSV still carries 9455/4561 and **9552/4602**. | **+0.002 taken** (§4.1 item 2). Width narrowed only 0.284 → **0.282**, not to 0.278, because the flow-vs-cohort CFR gap **changed sign** this week — a fresh instability the prior could not have foreseen. Stated as a partial honouring, with the reason. |
| **(b)** "If 10-07/10-08 are still blank next week, treat them as permanent and raise item 4's debit from −0.002 to −0.004." | **Triggers.** Both still blank; the mirror has now run a **full week** past them (to 10-21) without filling them. | **Debit raised to −0.004** (§4.1 item 4). |
| **(c)** "If the L=7 cohort CFR falls below ~0.504 while the de-lagged flow CFR stays above 0.48, raise the ratio to ~0.732 on full pass-through." | **Fails on the first clause, decisively.** L=7 **rose** 0.508329 → **0.510142**. The de-lagged flow did stay above 0.48 (0.5810). | **No raise.** The ratio moved the *other* way, to 0.725, by the half-pass-through rule plus one stated notch for Signal F. |
| **(d)** "If the no-outcome share falls below ~24% with outcome booking still positive, r_A should go to ~0.966 and the oscillation damping on that item should be dropped." | **Half-triggers.** Share fell to **24.619%** — down, but not below 24%. Outcome booking was positive (+4.1%). | **r_A moved by the standing placement rule only**, 0.960 → **0.962** (not 0.966). The **damping on item 5 was released** (+0.002 → +0.003) because the headline diagnostic improved twice consecutively — the part of the test that did trigger. |
| **(e)** "If a correction/republication event finally fires (a 6th row in `outdated_INSP_reports.csv`), restore item 10 to +0.003." | **Fails.** Still 5 rows, newest 2026-10-05 (19 days old), a third quiet week. | **Item 10 reduced +0.001 → 0.000**: evidence this stale cannot keep earning credit. |

**One unregistered threshold also fired.** The 2026-10-13 run had stated: "if the isolation stock stays above
~1000 with the per-case ratio above ~2.2, the bottleneck reading is no longer 'weak form' and r_d should take
a −0.005 debit rather than −0.002." The 2026-10-20 run retired that hypothesis (stock 926, ratio 1.899) and
dropped the test from its own list. This week **both clauses are met** (3-point stock **1052**, ratio
**2.201**), so the older threshold is honoured at **−0.004** (discounted from −0.005 for the reasons in
§3.6). This, plus test (b), accounts for most of the median move.

**Were the prior's medians and intervals right?** This week's medians sit comfortably inside last week's 90%
intervals: deaths 0.808 ∈ [0.652, 0.936] (≈ the 44th percentile of the prior distribution: 0.011/0.1015261 =
z −0.11 on the lower side); cases 0.586 ∈ [0.398, 0.794] (≈ the 47th: 0.010/0.1203718 = z −0.08). For a
nowcast of a slowly-evolving structural quantity that is the right behaviour. The four-week r_d track is now
0.825 → 0.805 → 0.819 → **0.808**: the sawtooth continues but its amplitude keeps shrinking
(0.020 → 0.014 → 0.011), and this week's move is driven by two **pre-registered** escalations rather than by
fresh judgement, which is the best available evidence that the method is self-correcting rather than
drifting.

| quantity | prior (anchor 2026-10-18) | this run (anchor 2026-10-24) | dominant reason |
|---|---|---|---|
| Anchor | 10-18, 9552 / 4602, 2 days old, parser-only | **10-24, 9964 / 4841**, 3 days old, parser-only (mirror 3 days behind at 10-21, consistent) | Series extended 6 days |
| Data-quality regime | mirror caught up to 10-16, confirmed 10-09/10-10; 10-03 backfilled; parser recovered; 8 consecutive rows | **mirror advanced to 10-21 and confirmed 10-17/10-18 exactly; no new conflicts; 14 consecutive rows**; 10-07/10-08 permanent; 10-15 permanently parser-only; third quiet correction week | Provenance improved; gaps hardened |
| Epidemic regime (as ascertainment evidence only) | cases +3.8%, deaths −1.9% | **cases −1.8%, deaths +19.0%** | **The lead changed hands** |
| DRC `CFR_obs` | 0.508, range [0.476, 0.540] (±6.3%) | **0.510**, range **[0.474, 0.546]** (±7.0%) | L-scan drifted **up** a uniform +0.001/+0.002 (L=7 0.50833 → **0.51014**); range **widened** because the flow-vs-cohort gap changed sign (−0.052 → +0.042) |
| Flow-vs-de-lagged bracket | 0.029158, de-lagged above | **0.028608**, de-lagged above; **both now above the cohort family** | Decelerating cases bias flow estimators up |
| DRC r_A | 0.960, bracket 0.919–0.990 | **0.962**, bracket **0.923–0.990** | No-outcome share fell a second week (−0.507 pp); vanishing-window lengthening decelerated to 0.15 d/d; test (d) half-fired |
| DRC r_B | 0.808 | **0.807** | One damped token step: 6 more dark days (**105**); stretch 1.385× → **1.660×**, but sign-ambiguous |
| Overlap credit | +0.041 (loss centre 4.0%) | **+0.039** (loss centre 3.8%, scaled 0.95×) | r_A improved, so there is less channel-A material to de-double-count |
| Net directional push on r_d | +0.002 | **−0.007** | Pre-registered escalations: 10-07/10-08 permanent (−0.004 vs −0.002), isolation bottleneck no longer weak form (−0.004 vs −0.001), correction credit lapsed (0.000 vs +0.001); against mirror confirmation (+0.002) and released damping on outcome recording (+0.003) |
| DRC deaths r_d | 0.819 (1.22), 90% [0.652, 0.936] | **0.808 (1.24), 90% [0.642, 0.924]** | 0.962 × 0.807 + 0.039 = 0.815334; net directional −0.007 → 0.808334 → **0.808** |
| DRC cases r_c | 0.596 (1.68), 90% [0.398, 0.794] | **0.586 (1.71), 90% [0.390, 0.782]** | Identity r_c = r_d × ratio with the **ratio cut to 0.725**: −0.008 from r_d, −0.002 from the ratio. p_true 0.3698 → **0.36975** (flat) |
| Metric gap | r_d − r_c = 0.223 | **0.222** (r_d/r_c = **1.379**) | Essentially unchanged; both levels fell together |
| Intervals | cases 90% width 0.396; deaths 0.284 | **cases 0.392; deaths 0.282** | Pre-registered narrowing fired but was taken only in part (CFR sign flip). Deaths hi90 0.924 is now **comfortably** inside the p_m floor (binding ≈ 0.937, §4.4) |
| Dark-channel clocks | suspected deaths 99 d; queue 75 d; sweep 88 d | **105 d / 81 d / 94 d** | Six more days on each |
| p_m (joint-accounting coherence) | 0.1274 | **0.1362** | In family with 0.137, 0.130, 0.128, 0.128, 0.1235, 0.1345, 0.1274 |

**Method discipline.** The core method (de-lagged `CFR_obs` + CFR-gap identity + joint-accounting check +
queue feasibility + two-piece-normal quantiles) is **unchanged** from the thirteen prior runs, so the series
remains directly comparable. The half-pass-through rule is applied for the third time (second time downward).
The oscillation-damping rule was applied to no item this week and was **released** on item 5; its release
condition (two consecutive confirmations of the underlying diagnostic) is the one stated last week. No
diagnostic was removed; one judgement notch was added (the Signal F ratio cut, §4.2 step 2), explicitly
sized and explicitly flagged as undoable.

---

## 8. Main uncertainties

1. **`p_true` for DRC remains the dominant uncertainty for the case row.** Not measurable in-repo;
   interpolated between two in-repo anchors (Uganda 2/20 = 0.100 and DRC's own confirmed-case CFR 0.510).
   Everything in the case row scales with it: p_true = 0.30 → factor 2.10; p_true = 0.45 → factor 1.40. The
   implied 90% band on p_true from my paired tails is 0.510 × (0.390/0.642) = **0.310** to
   0.510 × (0.782/0.924) = **0.432** [0.390/0.642 = 0.607477 ✓; 0.782/0.924 = 0.846320 ✓]; its lower edge
   sits above the Uganda benchmark's plausible upper range, so the two in-repo anchors are contiguous but
   not overlapping — the same mild tension flagged in every prior run.
2. **The anchor is three days beyond the mirror.** 9964/4841 at 10-24 rests on the direct INSP sitrep parse
   (N°163). The risk is now small — the same parser's 10-09/10-10 and 10-17/10-18 output has been confirmed
   exactly — but if next week's mirror shows a different 10-24, the levels shift. The 10-23
   report-number/filename mismatch (N°162 post, "163" in the PDF filename) is a reminder that the upstream
   numbering is not perfectly clean.
3. **10-07, 10-08 and now 10-15 are permanent gaps of two different kinds.** 10-07/10-08 carry no cases or
   deaths at all; 10-15 carries them but only from the parser, with the mirror having skipped rather than
   lagged the date. No cumulative level is affected, but a reporting system that silently drops days is a
   system that can drop other things.
4. **The biggest interpretive risk this week is the death surge.** Deaths rose +19.0% on the 3-point 7-day
   mean while cases fell −1.8%, with no single-day outlier. Three readings are consistent with the repo:
   (i) a genuine rise in lethality or a shift in the infected mix — neither r changes, `CFR_obs` rises;
   (ii) a **diffuse retrospective capture** of previously-missed (likely community) deaths — r_d would be
   *rising*, and my −0.011 move would be the wrong sign; (iii) a **deficient case denominator** from the
   confirmation bottleneck — r_c falls, which is what I have assumed via the ratio cut. The repository
   contains nothing that separates them. I chose (iii)+(i) and credited (ii) at zero; a reader who believes
   (ii) would put r_d nearer 0.83 and r_c nearer 0.60.
5. **The flow and cohort CFR families changed sign of their gap**, from flow 0.052 *below* cohort to flow
   0.042 above (contemporaneous) / 0.071 above (de-lagged). I attribute the swing to the mechanical upward
   bias of flow estimators under decelerating case incidence and keep the growth-invariant cohort estimator
   for the level. A reader who weights the flow family instead would put `CFR_obs` near 0.55, which via
   §4.2's sensitivity direction lowers r_c to ~0.543 (factor ~1.84) — a materially more pessimistic case
   row. This is the largest *judgement* risk and the reason the `CFR_obs` range was widened to ±7.0%.
6. **Signal F is one week old.** The isolation stock has been above 1000 on six of the last seven days and
   hit a series maximum of 1130, but it already retreated to 1018/1008 on 10-23/10-24, and three of the
   three days in the 3-point mean are parser-sourced. If it falls back below 1000 next week the −0.004 debit
   and the 0.002 ratio notch should both be reversed. The per-case ratio cleared its 2.2 threshold by only
   0.001.
7. **r_A rests on an unobserved quantity.** The stationary test needs the mean confirmation→outcome-recording
   lag, which the repo does not report; at 18 days it implies 12.2% unaccounted, at 24 days 7.9%, at ~37.45
   days none — and the "none" threshold has moved 25 → 27 → 28 → ~30.5 → ~34 → ~36.5 → **~37.45** days. The
   lengthening is decelerating fast (0.44 → 0.31 → 0.15 d/d), which is the main reason the bracket narrowed,
   but the single unknown still spans r_A ≈ 0.923–0.990.
8. **Recovery booking has now swung −30.5%, +35.6%, −17.5% in three consecutive weeks** while death booking
   went −1.8%, +3.9%, **+19.8%**. The repo cannot distinguish a reporting artefact from a real register
   cycle. I excluded the recovery component from the item-5 credit rather than damping it; if the next
   reading swings back up, nothing needs undoing, but if death booking also reverts, §8 item 4's reading
   (ii) gains ground.
9. **Three surveillance channels remain dark.** Alert inflow and the investigation queue stop at 08-04
   (**81** days); suspected deaths stop at 07-11 (**105** days). The queue figure used in §4.4's feasibility
   check (33003) is an **extrapolation** at +242.1/day, not an observation — and at the case lo90 it implies
   47.2% of that pool is genuine unconfirmed Ebola, which is the binding reason lo90 is not lower.
10. **The suspected-death column is ambiguous** (non-monotone, so a periodic count). Stock reading → r ≈
    0.941; flow reading → 0.690–0.807. It is the widest single input to the deaths interval (span 0.251),
    has not been published for 105 days, and its July calibration is now stretched **1.660×** — the widest
    stretch since early August.
11. **No in-repo measurement of community-death share, unsafe-burial rate, abscondments, refusals,
    insecure/M23-zone coverage, lab turnaround, DRC contact-follow-up completeness, care-seeking barriers or
    vaccination.** Confirmed by grep across `data/` (0 matches, 0 files). Handled by widening intervals, not
    by shifting medians. This is the largest structural data gap and the reason the deaths low tail (0.166)
    is longer than its high tail (0.116).
12. **Nature of the 07-22 jump is still unresolved.** If it was a definition change folding probable deaths
    into the confirmed total, then current deaths already include probable deaths and r_d is nearer 0.94 —
    above this run's hi90 of 0.924 and just above the p_m-floor binding point of 0.937.
13. **The Uganda benchmark is coarse and 88 days stale** (as-of 2026-07-28; 07-28 → 10-24 = 3 + 31 + 30 + 24
    = 88 days; 91 days to `forecast_date`). With n = 20 it gives only a floor for `p_true`, and it is
    derived from a treated, 15/20-imported/screen-detected cohort, so it understates community lethality by
    an unknown amount. It is **not binding** this run (deaths hi90 0.924 against a binding point of 0.937).
14. **Stated tests for next week.** (a) If the mirror reaches 10-24 and confirms 9964/4841, take ~+0.002 on
    r_d and narrow the deaths 90% width to ~0.278; if it contradicts them, re-derive every level. (b) If the
    isolation 3-point stock falls back below ~1000 **and** throughput recovers above ~0.52, reverse item 6
    to −0.001 **and** restore the ratio notch (0.725 → 0.727 before any pass-through). (c) If the death flow
    stays above ~37/day for a second week **while** a correction/republication event fires, read it as
    reading (ii) of §8 item 4 — diffuse retrospective death capture — and raise r_d by ~+0.006 rather than
    cutting it. (d) If the L=7 cohort CFR rises above ~0.516 while the flow CFR stays above 0.54, two
    consecutive weeks of upward cohort drift become a trend and the ratio should be cut to ~0.718 on full
    rather than half pass-through. (e) If the no-outcome share falls below 24% with outcome booking still
    positive, r_A goes to ~0.966. (f) If 10-15 is still parser-only and 10-07/10-08 still blank, add a
    further −0.001 for a hardening pattern of permanent mirror gaps.

---

## 9. Self-check performed

- **Ranges.** Every row: `reporting_rate` ∈ (0,1] (min 0.390, max 0.924); `underreporting_rate` ∈ [0,1)
  (min 0.076, max 0.610); `underreporting_factor` ≥ 1 (min 1.08, max 2.56). **Pass.**
- **Coherence — the three quantities per metric are the same distribution under the stated transforms, at
  the median and at every one of the 18 bounds**, with the bounds swapped (`underreporting_rate` lo90 =
  1 − `reporting_rate` hi90; `underreporting_factor` hi90 = 1/`reporting_rate` lo90):
  - **DRC cases**, r → 1−r: 0.782→0.218, 0.739→0.261, 0.709→0.291, 0.686→0.314, 0.666→0.334, 0.648→0.352,
    0.632→0.368, 0.616→0.384, 0.601→0.399, **0.586→0.414**, 0.571→0.429, 0.556→0.444, 0.540→0.460,
    0.524→0.476, 0.506→0.494, 0.486→0.514, 0.463→0.537, 0.433→0.567, 0.390→0.610 ✓
    r → 1/r (2 dp): 1.28, 1.35, 1.41, 1.46, 1.50, 1.54, 1.58, 1.62, 1.66, **1.71**, 1.75, 1.80, 1.85, 1.91,
    1.98, 2.06, 2.16, 2.31, 2.56 — each verified by hand in §4.5 ✓
  - **DRC deaths**, r → 1−r: 0.924→0.076, 0.898→0.102, 0.881→0.119, 0.867→0.133, 0.856→0.144, 0.845→0.155,
    0.835→0.165, 0.826→0.174, 0.817→0.183, **0.808→0.192**, 0.795→0.205, 0.782→0.218, 0.769→0.231,
    0.755→0.245, 0.740→0.260, 0.723→0.277, 0.703→0.297, 0.679→0.321, 0.642→0.358 ✓
    r → 1/r (2 dp): 1.08, 1.11, 1.14, 1.15, 1.17, 1.18, 1.20, 1.21, 1.22, **1.24**, 1.26, 1.28, 1.30, 1.32,
    1.35, 1.38, 1.42, 1.47, 1.56 — each verified by hand in §4.5 ✓
  **Pass** (within 2-dp / 3-dp rounding).
- **Ordering** `lo90 ≤ lo80 ≤ lo70 ≤ lo60 ≤ lo50 ≤ lo40 ≤ lo30 ≤ lo20 ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90`
  checked on all 6 rows in each quantity's own orientation. **Pass.**
- **Case/death differences justified from the evidence** — §4.3: the 07-22 sweep is 1.66× deeper in deaths
  than cases and 1.37× more death-heavy internally; the correction machinery recovers deaths and publication
  gaps and not mild cases; missing cases are mild survivors outside every measured channel; and this week a
  **live** case-side mechanism appeared (isolation queue at a series high with throughput −13.2% while death
  booking rose +19.8%). r_d − r_c = 0.222; the interval *shapes* also differ (deaths left-skewed on two
  bounded channels with a p_m-floor cap above, cases symmetric on one unmeasurable parameter). **Pass.**
- **Row count and header.** 6 data rows (1 country × 2 metrics × 3 quantities); header exactly
  `forecast_date,anchor_date,country,metric,quantity,lo90,lo80,lo70,lo60,lo50,lo40,lo30,lo20,lo10,median,hi10,hi20,hi30,hi40,hi50,hi60,hi70,hi80,hi90`;
  **no** `horizon` or `days_from_anchor` column; `country` = `DRC` on every row; rates to 3 dp, factors to
  2 dp; `anchor_date` = 2026-10-24 on every row; `forecast_date` = 2026-10-27. **Pass.**
- **Traceability.** Every CSV value traces to §4.1 (deaths median), §4.2 (cases median) and §4.5 (quantile
  construction, all offsets and reciprocals worked by hand). Every current-outbreak figure traces to
  `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`,
  `data/processed/outdated_INSP_reports.csv`,
  `data/processed/uganda/numerical_data_uganda_numerical_values.csv` (benchmark only), or the in-repo prior
  reasoning file. The DRC series in `data/processed/` is the reference for all counts; no other in-repo
  source disagrees with it. No external or remembered outbreak number is used; the only CFR benchmark is
  derived in-repo and labelled in §4.2. **Pass.**
- **No code executed; all arithmetic done by hand and shown inline.** **Pass.**
- **No file overwritten:** `forecasts/underreporting/2026-10-27.csv` and
  `reasoning/2026-10-27_underreporting.md` did not previously exist (glob verified), so no `_v2` suffix was
  required. No other file was created or modified; nothing was committed to git. **Pass.**
- **Safety boundary:** only population-level surveillance aggregates and epidemiological summaries were read;
  no laboratory, diagnostic, sample-handling, clinical-treatment, dosing or experimental-protocol content was
  sought, used, restated or reconstructed. The one file that could plausibly have contained operational
  detail (`README_bdbv2026_mobility_data.md`) was checked at the descriptive level only and not used.
  **Pass.**
