# Current-underreporting nowcast — 2026 Bundibugyo Ebola outbreak, **DRC only**

**forecast_date:** 2026-10-20 (pipeline runtime contract)
**Information cutoff:** 2026-10-20T00:00:00Z — nothing published after this is used.
**Type:** present-state nowcast of the **permanent** undercount — true cases (by symptom onset) and true deaths
(by date of death) occurring up to `anchor_date` that are **never** reported as confirmed, *including* reports
that arrive after the anchor. Reports still pending are **not** underreporting here; those belong to the
late-reporting task. This is **not** a +1..+4 forecast of counts, regime or spillover.
**Country scope:** `country` = **DRC** only. Uganda enters solely as an in-repo *benchmark* for the
true-infection CFR (§4.2); no Uganda row is written.
**Output CSV:** `forecasts/underreporting/2026-10-20.csv` (6 data rows = 1 country × 2 metrics × 3 quantities,
full 19-column quantile grid). No `_v2` suffix: `forecasts/underreporting/` previously held only 2026-07-28,
08-04, 08-11, 08-18, 08-25, 09-01, 09-08, 09-15, 09-22, 09-29, 10-06, 10-06_v2 and 10-13 (verified by glob).
**Prior:** no `prior_forecasts/` mount this run. Per the runtime contract the in-repo prior round is
`forecasts/underreporting/2026-10-13.csv` + `reasoning/2026-10-13_underreporting.md`. It is a **prior, not a
template**: every number below is re-derived from the data files. §7 scores it, including its four explicit
stated tests and its one interpolated value.

---

## 1. Sources actually read (all in-repo; no internet, no code execution; all arithmetic by hand)

| File (path under repo root) | What I took from it |
|---|---|
| `data/processed/DRC_numerical_data_daily.csv` | DRC daily national cumulative **confirmed** cases / deaths / recovered, plus `national_suspected_cases_in_isolation` and the (stale) suspected-case / suspected-death / under-investigation columns; 2026-05-14 → **2026-10-18** (150 dated rows). **2026-10-03 is now present (8544 / 4114 / 2229 / 824) — last week it was missing entirely.** 2026-10-07 and 2026-10-08 remain **blank on cases and deaths** (recovered 2292 / 2320 and isolation 980 / 950 present). |
| `data/processed/DRC_numerical_data_daily_metadata.json` | Provenance = INSP (Institut National de Santé Publique, RDC) sitreps via the `INRB-UMIE/BDBV2026-Data` mirror plus a direct parse of the INSP sitrep PDF grid. **The mirror has caught up: `latest_date` = 2026-10-16** for cases (9415), deaths (4536), recovered (2522) and isolation (916) — it was stalled at 2026-10-06 last week. `insp_gap_fallbacks` (parser-only dates) now lists 10-07, 10-08, **10-15, 10-17, 10-18** — and **no longer lists 10-09 or 10-10**. `github_parser_conflicts` gains one new entry: **10-11, cases github 9066 vs parser 9065, `github_retained`** — a one-unit rendering difference, not the 4/2 fragment. The 4/2 fragments stand on 10-01, 10-04, 10-05, 10-06 (mirror retained) and 10-07/10-08 (dropped). Suspected cases / under-investigation still `latest_date` **2026-08-04** (270 / 13393); `national_cumulative_suspected_deaths` still **2026-07-11**, value **91**. |
| `data/processed/outdated_INSP_reports.csv` | **Unchanged — still 5 rows**, newest `moved_at` 2026-10-05T00:19Z (N°140 → N°141). **Second consecutive week with no republication/correction event.** |
| `data/processed/uganda/numerical_data_uganda_numerical_values.csv` | Benchmark only: the fully-resolved cohort **20 confirmed cases / 2 deaths / 18 recoveries**, `total_persons_tested` 3525, `contacts_completed_21_day_follow_up` 821 of `contacts_listed_all_time` 831, as-of **2026-07-28** (byte-identical to the last eight weeks; now **84 days** stale). Used **solely** as the in-repo floor for DRC's true-infection CFR (§4.2); the contact-follow-up figure is **Uganda's** and is not transferred to DRC. |
| `data/processed/README_bdbv2026_mobility_data.md` | Listed, **not used**: the mobility mirror is OD travel-time / displacement / CDR relocation data only. No case-ascertainment, burial, alert-outcome or testing-coverage measurement. |
| `reasoning/2026-10-13_underreporting.md`, `forecasts/underreporting/2026-10-13.csv` | Prior (r_c 0.584 / r_d 0.805), its `CFR_obs` 0.511, `p_true` 0.3710, ratio 0.726, r_A 0.958, r_B 0.809, its method, its interpolated 10-03, and its **four explicit stated tests** (§8 item 13 a/b/c/d), all scored in §7. |

### 1.1 Data-quality events this week — a **corroboration-restored** week

**The mirror caught up and vindicated last week's parser-only anchor.** `latest_date` moved 2026-10-06 →
**2026-10-16** on all four published indicators. Decisively: **2026-10-09 and 2026-10-10 are no longer in
`insp_gap_fallbacks`** (they were last week), **no conflict is recorded for either date**, and the combined
CSV still carries exactly **8914/4315** and **8978/4336**. The mirror therefore reproduced the two values that
last week rested on the direct parse alone. This is the favourable resolution of the prior's single largest
stated risk (its §8 item 2) and fires its pre-registered test (a) (§7).

**2026-10-03 was backfilled, exactly as "delay, not loss".** The row now reads cases **8544**, deaths
**4114**, recovered 2229, isolation 824. Last week I linearly interpolated 8523 / 4114 for one diagnostic
window: **deaths exact, cases −21 (−0.25%)**. The publication gap was a late-reporting phenomenon, as §6 of
the prior asserted. This is direct in-repo evidence about the recoverability of publication gaps, and it is
credited (§4.1 item 3). Its one substantive consequence for last week's narrative is corrected in §3.1.

**The direct parser recovered.** Its only disagreement in this week's window is **10-11: 9065 vs the mirror's
9066** — one unit, `github_retained`. On 10-15, 10-17 and 10-18 it produced plausible full cumulative grids
(sitreps N°154, N°156, **N°157**). The 4/2 fragment did not recur after 10-08. The anchor 10-18 is still
**parser-only** (the mirror stops at 10-16), but the parser's credibility is now evidenced in two independent
ways — a 1-unit agreement at 10-11 and the mirror's confirmation of its 10-09/10-10 output.

**What did not improve.**
- **10-07 and 10-08 still carry no cases or deaths**, eleven days on, and the mirror has now run *past* those
  dates (to 10-16) without filling them. Two days of the daily series look **permanently** absent. This does
  not disturb any cumulative level (10-09 onward absorbs them); it costs two diagnostic windows (§3.1).
- **No correction/republication event for a second week** (`outdated_INSP_reports.csv` unchanged at 5 rows,
  newest 2026-10-05).
- **Dark channels, darker still.** `national_cumulative_suspected_cases` / `..._under_investigation` stop at
  **2026-08-04** (270 / 13393): 08-04 → 10-18 = 27 (Aug 4–31) + 30 (Sep) + 18 (Oct) = **75 days** stale (was
  67). `national_cumulative_suspected_deaths` stops at **2026-07-11**, value 91: 07-11 → 07-31 = 20 d; +31 d
  Aug = 51; +30 d Sep = 81; +18 d Oct = **99 days** stale (was 91). Twelfth consecutive dark week.

### 1.2 Source-agreement / authority check

DRC has one authoritative provenance chain (INSP, the national MoH institute) reaching the repo two ways: the
per-indicator mirror CSVs and a direct parse of the INSP sitrep PDF grid. The "conflicts" are
parser-vs-mirror rendering disputes on the *same national source*, not WHO/MoH-vs-aggregator authority
disputes. Standing resolutions re-checked and undisturbed: mirror retained on every conflict date except the
two `parser_preferred_override` dates (2026-08-08 cases 4209→**4294**, deaths 1916→**1960**; 2026-08-25
deaths 2755→**2744**). The one new conflict (10-11, 9066 vs 9065) is resolved to the mirror and is immaterial
at 1 part in 9000. **The DRC series in `data/processed/` remains the reference for all counts in this file;
nothing in the repo disagrees with it.**

### 1.3 Benchmark availability — stated plainly

`Grep` across `data/` for `burial|community.?death|abscond|M23|refus|turnaround|distrust|vaccin|insecur|
probable|case.?fatality|contact.?trac` (case-insensitive) returns **0 matches across 0 files**, re-run this
week. **There is no external expected-BDBV-CFR band anywhere in this repository.** The only CFR benchmark
applied below is derived **inside the repo** — the fully-resolved 20-case / 2-death Uganda cohort (§4.2) — and
it is labelled and treated as highly uncertain (n = 20). **No remembered or outside outbreak number is used
anywhere in this file.**

---

## 2. Frame and anchor

`anchor_date` = the latest date on or before the 2026-10-20 cutoff on which the DRC series reports either
cumulative confirmed cases or deaths = **2026-10-18** (last row of
`data/processed/DRC_numerical_data_daily.csv`; both metrics present).

> **Anchor: 2026-10-18 — confirmed cases C = 9552, confirmed deaths D = 4602.** Two days before
> `forecast_date` — the freshest anchor of the series. Auxiliary indicators current at the same date:
> `recovered` **2550**, `isolation` **937**. All four monotone and smooth; no reconstruction or quarantine
> needed. Source channel: direct INSP sitrep parse (N°157); the mirror stops at 10-16 (9415 / 4536 / 2522 /
> 916), two days behind and fully consistent.

Older auxiliaries, used only where labelled: suspected cases / under-investigation at 2026-08-04; suspected
deaths at 2026-07-11.

*Target-definition note.* The series is indexed by report date, not by onset or death date. The quantity
forecast is keyed to onset/death date up to the anchor, and includes reports that arrive later. The bridge
between the two is handled by (i) the lag-invariant de-lagged cohort CFR (§3.2) and (ii) the explicit
pending-vs-lost guard (§3.4), which prevents right-censoring from being read as underreporting.

---

## 3. Signals: value, arithmetic, direction, magnitude

### 3.0 Base quantities and the new window

**At the anchor (2026-10-18):**
- Crude cumulative CFR = 4602 / 9552 = **0.481784**
  [9552 × 0.48 = 4584.96; 4602 − 4584.96 = 17.04; 17.04/9552 = 0.001784 → 0.481784 ✓]
  (Prior anchor 10-10: 4336/8978 = 0.482958, so crude slipped **−0.001174** in eight days = −0.0001468/day,
  a steeper fall than last week's −0.0000425/day.)

**Increments since the prior anchor (10-10 → 10-18, 8 days):** cases **+574** (71.750/day), deaths **+266**
(33.250/day). Incremental CFR = 266/574 = **0.463415** [574 × 0.463415 = 266.0 ✓].
Prior window (10-02 → 10-10, 8 d) was 67.000 cases/day and 32.000 deaths/day → **+7.1% on cases**
(71.750/67.000 = 1.07090) and **+3.9% on deaths** (33.250/32.000 = 1.03906). **Cases are still accelerating
faster than deaths, for a second week, but both more slowly than last week.**

**Published increments in the new window** (all values as published; none reconstructed):

| date | cases | Δ cases | deaths | Δ deaths | recovered | isolation | channel |
|---|---|---|---|---|---|---|---|
| 10-10 (prior anchor) | 8978 | — | 4336 | — | 2356 | 945 | now **mirror-confirmed** |
| 10-11 | 9066 | +88 | 4381 | +45 | 2389 | 895 | mirror (parser 9065) |
| 10-12 | 9144 | +78 | 4410 | +29 | 2418 | 899 | mirror |
| 10-13 | 9212 | +68 | 4441 | +31 | 2448 | 903 | mirror |
| 10-14 | 9277 | +65 | 4478 | +37 | 2486 | 924 | mirror |
| 10-15 | 9348 | +71 | 4510 | +32 | 2507 | 916 | parser (N°154) |
| 10-16 | 9415 | +67 | 4536 | +26 | 2522 | 916 | mirror |
| 10-17 | 9455 | +40 | 4561 | +25 | 2530 | 925 | parser (N°156) |
| **10-18 (anchor)** | **9552** | **+97** | **4602** | **+41** | **2550** | **937** | parser (N°157) |

[Case increments 88+78+68+65+71+67+40+97 = **574** = 9552 − 8978 ✓. Death increments
45+29+31+37+32+26+25+41 = **266** = 4602 − 4336 ✓. Recovered 33+29+30+38+21+15+8+20 = **194**
= 2550 − 2356 ✓.]

**Is there a reconciliation dump in this window?** No. Largest single day: cases **97** on 10-18 against the
window mean 71.750 = **1.352×**; deaths **45** on 10-11 against 33.250 = **1.353×**. Compare 07-22's **4.59×**
(§3.3). The low Saturday 10-17 (40 / 25) and high Sunday 10-18 (97 / 41) average to 68.5 / 33.0 per day,
squarely in range — a publication-rhythm artefact, not a booking event. **Eight consecutive dated rows
(10-11 … 10-18) carry both primary metrics**, the longest unbroken run since 10-02.

### 3.1 Signal A — incidence still rising; cases again lead deaths, but by less

Trailing 7-day increments, cases(T) − cases(T−7) and deaths(T) − deaths(T−7). **No interpolation is used
this week**; 10-03 is published. Windows ending 10-14 and 10-15 cannot be formed (T−7 = 10-07 / 10-08 are
blank) and are omitted.

| 7-day window ending | T−7 | new confirmed cases | new confirmed deaths | incremental CFR |
|---|---|---|---|---|
| 10-10 (prior anchor, **now recomputed on published 10-03**) | 10-03 | 8978 − 8544 = **434** | 4336 − 4114 = **222** | 222/434 = **0.511521** |
| 10-11 | 10-04 | 9066 − 8603 = **463** | 4381 − 4148 = **233** | 233/463 = **0.503240** |
| 10-12 | 10-05 | 9144 − 8665 = **479** | 4410 − 4178 = **232** | 232/479 = **0.484342** |
| 10-13 | 10-06 | 9212 − 8728 = **484** | 4441 − 4205 = **236** | 236/484 = **0.487603** |
| 10-16 | 10-09 | 9415 − 8914 = **501** | 4536 − 4315 = **221** | 221/501 = **0.441118** |
| 10-17 | 10-10 | 9455 − 8978 = **477** | 4561 − 4336 = **225** | 225/477 = **0.471698** |
| **10-18 (anchor)** | 10-11 | 9552 − 9066 = **486** | 4602 − 4381 = **221** | 221/486 = **0.454733** |

[Checks: 434 × 0.511521 = 222.0 ✓; 463 × 0.503240 = 233.0 ✓; 479 × 0.484342 = 232.0 ✓;
484 × 0.487603 = 236.0 ✓; 501 × 0.441118 = 221.0 ✓; 477 × 0.471698 = 225.0 ✓; 486 × 0.454733 = 221.0 ✓.]

**Correction to last week's reading, forced by the backfilled 10-03.** Last week's window ending 10-10 used
the interpolated 8523 and reported 455 cases and a flow CFR of 0.48791. The published 10-03 (8544) gives
**434 cases** and **0.511521**. Last week's 3-point case mean (10-06, 10-09, 10-10) was therefore
(504 + 472 + 434)/3 = 1410/3 = **470.00**, not 477.00, and its 3-point flow CFR was
(0.44246 + 0.49788 + 0.51152)/3 = 1.45186/3 = **0.483953**, not 0.47608. Two consequences: last week's
"cases +10.7%" was really **+9.1%** (470.00/431.00 = 1.09049), and last week's headline "the flow family has
diverged ~0.03 below the cohort family" was really a **0.023** gap (0.4840 vs 0.5066). The direction of last
week's argument survives; its magnitude was overstated by roughly a sixth. Noted and carried into §7.

Three-point means, anchor end (10-16, 10-17, 10-18) vs the corrected week-earlier triple:
- **Cases:** (501 + 477 + 486)/3 = 1464/3 = **488.00/week = 69.71/day**, vs **470.00/week = 61.57/day** →
  **+3.8%** (488.00/470.00 = 1.038298) [470.00 × 1.038298 = 488.00 ✓].
- **Deaths:** (221 + 225 + 221)/3 = 667/3 = **222.33/week = 31.76/day**, vs (223 + 235 + 222)/3 = 680/3 =
  **226.67/week** → **−1.9%** (222.33/226.67 = 0.98086) [226.67 × 0.98086 = 222.33 ✓].
- **Incremental CFR:** (0.441118 + 0.471698 + 0.454733)/3 = 1.367549/3 = **0.455850**, vs **0.483953** →
  **−5.8%** (0.455850/0.483953 = 0.94193) [0.483953 × 0.94193 = 0.455850 ✓].

> The 7-day case count rose from 434 (10-10) to **486** at the anchor, with a peak 501 on 10-16; the 3-point
> mean is up **+3.8%**. The 7-day death count fell slightly (222 → 221; 3-point **−1.9%**). **Cases still
> lead deaths, but the gap between the two growth rates narrowed from ~7 pp to ~6 pp, and both decelerated.**
> The flow CFR fell another 5.8% as a mechanical consequence.

**Direction-of-bias check (de-lagged flow: deaths in a window vs cases in a same-length window shifted back
6 days), published dates only:**
- deaths 10-10…10-18 (8 d, **266**) vs cases 10-04…10-12 (8 d, 9144 − 8603 = **541**) → 266/541 =
  **0.491682** [541 × 0.491682 = 266.0 ✓]
- deaths 10-09…10-18 (9 d, 4602 − 4315 = **287**) vs cases 10-03…10-12 (9 d, 9144 − 8544 = **600**) →
  287/600 = **0.478333** [600 × 0.478333 = 287.0 ✓]

Mean **0.485008**. Contemporaneous 3-point **0.455850**; de-lagged **0.485008**; bracket width **0.029158**
(0.00214 last week on interpolated data; ~0.013 on the corrected figures). **The bracket re-opened, with the
de-lagged estimator above the contemporaneous one — the classic signature of accelerating case incidence, and
the reason §3.2's growth-invariant estimator remains the arbiter for the level.**

### 3.2 Signal B — the de-lagged cohort CFR (the level estimator)

De-lagged cohort CFR = cumulative deaths by T+L ÷ cumulative cases by T. Under a pure lag-L model this
identity holds independently of the growth rate, which is why every prior run used it for the *level*.
Computed at three lags on the newest data, using only published date pairs:

| lag | cohorts used (T) | values | mean |
|---|---|---|---|
| **L = 6** | 10-09, 10-10, 10-11, 10-12 | 4510/8914 = 0.505946; 4536/8978 = 0.505235; 4561/9066 = 0.503088; 4602/9144 = 0.503281 | **0.504388** |
| **L = 7** | 10-06, 10-09, 10-10, 10-11 | 4441/8728 = 0.508822; 4536/8914 = 0.508863; 4561/8978 = 0.508020; 4602/9066 = 0.507611 | **0.508329** |
| L = 8 | 10-04, 10-05, 10-06, 10-09, 10-10 | 4410/8603 = 0.512612; 4441/8665 = 0.512522; 4478/8728 = 0.513062; 4561/8914 = 0.511667; 4602/8978 = 0.512586 | **0.512490** |

[L=6 sum: 0.505946+0.505235 = 1.011181; +0.503088 = 1.514269; +0.503281 = 2.017550; /4 = 0.504388 ✓.
L=7 sum: 0.508822+0.508863 = 1.017685; +0.508020 = 1.525705; +0.507611 = 2.033316; /4 = 0.508329 ✓ — the
four L=7 cohorts span only **0.00125**, again the tightest family.
L=8 sum: 0.512612+0.512522 = 1.025134; +0.513062 = 1.538196; +0.511667 = 2.049863; +0.512586 = 2.562449;
/5 = 0.512490 ✓. Spot checks: 8914 × 0.505946 = 4510.0 ✓; 9066 × 0.507611 = 4602.0 ✓;
8978 × 0.512586 = 4602.0 ✓.]

> **Week-over-week the whole L-scan drifted *down* by a near-uniform −0.002 to −0.003**, reversing last
> week's uniform +0.0016: L=6 0.506580 → **0.504388** (−0.00219); L=7 0.511212 → **0.508329** (−0.00288);
> L=8 0.514478 → **0.512490** (−0.00199). The **L=6→L=8 spread is 0.512490 − 0.504388 = 0.008102** against
> the mechanical prediction of two extra days of death accrual over a ~9000-case denominator,
> 2 × 33.25 / 9000 = **0.007389** [66.5/9000 = 0.0073889 ✓]. Agreement to **0.0007** (last week 0.0003).
> The spread is still essentially the estimator's own right-censoring structure; the 0.0007 residual is a
> faint hint of lag lengthening, too small to act on. **No lag debit reinstated** (§4.1 item 7 = 0.000).

**Other CFR readings at the anchor, for triangulation:**
- Crude at anchor **0.481784**; drift since 10-10 = −0.0001468/day — a third consecutive week of downward
  drift, now steeper.
- 8-day incremental **0.463415**; contemporaneous 3-point 7-day flow **0.455850**; de-lagged flow
  **0.485008**.
- **14-day smoothed** 10-04 → 10-18: cases 9552 − 8603 = **949**, deaths 4602 − 4148 = **454**, ratio
  454/949 = **0.478398** [949 × 0.478398 = 454.0 ✓]. Preceding 14 days (09-20 → 10-04): cases
  8603 − 7733 = **870**, deaths 4148 − 3732 = **416**, ratio 416/870 = **0.478161** [870 × 0.478161 = 416.0
  ✓]. **Flat within-run (+0.05%)** and flat against last week's 0.477497 — the steadiest estimator in the
  file.
- Flow resolved-outcome CFR 10-10 → 10-18 (8 d): deaths **266**, recoveries **194** → 266/460 =
  **0.578261** [460 × 0.578261 = 266.0 ✓], **down sharply from 0.641604** last week, because recovery
  booking recovered to 194/8 = **24.25/day** from 17.88/day (+35.6%) while death booking rose only
  32.00 → **33.25/day** (+3.9%). An outcome-register signal (§3.4), not a lethality signal.
- Pooled resolved-outcome CFR at 10-18 (known biased **up**) = 4602/(4602 + 2550) = 4602/7152 =
  **0.643456** [7152 × 0.643456 = 4602.0 ✓]. Its monotone fall, which stalled last week, **resumed**:
  0.6704 → 0.6672 → 0.6595 → 0.6483 → 0.6479 → **0.6435** (−0.0044).

> **Adopted `CFR_obs` (confirmed-case CFR, DRC, current) = 0.508**, plausible range **[0.476, 0.540]**.
> Placed by the standing rule used in all twelve prior runs — at/just below the L=7 cohort mean, between L=6
> and L=7 (prior: L=6 0.50658, L=7 0.51121 → 0.511; prior-prior: 0.50542 / 0.50931 → 0.509). This week
> L=6 = 0.504388, L=7 = 0.508329 → **0.508**, a **−0.6%** move (0.508/0.511 = 0.99413).
> The crude 0.4818, the 8-day incremental 0.4634, the 14-day smoothed 0.4784 and both flow estimators
> (0.4559 / 0.4850) sit **below** it; the resolved-outcome readings (0.5783 / 0.6435) sit above as
> upward-biased bounds. **Range held at ±6.3%** (0.508 × 0.063 = 0.032004 → [0.476, 0.540]): the flow/cohort
> cross-family gap is 0.5083 − 0.4559 = **0.052** on the contemporaneous reading and 0.5083 − 0.4850 =
> **0.023** on the de-lagged one, i.e. no narrower than last week's corrected 0.023, so no narrowing is
> licensed.
>
> *Why the cohort estimator remains the level.* Case incidence accelerated again (+3.8% on the 3-point
> 7-day mean) while deaths fell −1.9%. Under accelerating incidence the contemporaneous flow CFR is biased
> **down** (the death numerator reflects a smaller earlier cohort); the de-lagged correction removes that
> bias only if the lag is right, and this week the two flow estimators differ by 0.029, so the lag is not
> pinned. D(T+L)/C(T) is growth-rate-invariant by construction and its internal scatter is 0.00125 at L=7.
> It is the arbiter, exactly as in the twelve prior runs.

### 3.3 Signal C — count-harmonisation sweeps: direction and metric-ordering only; clock at 88 days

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

**Sweep clock: 07-22 → 10-18 = 88 days** (9 d to 07-31 + 31 d Aug + 30 d Sep + 18 d Oct) against a visible
inter-sweep cadence of 32 / 7 / 16 days. Linear pro-rating of the last full interval would imply
88/16 × 11.40% = **62.7%** of cases and 88/16 × 18.97% = **104.3%** held-but-unprinted
[5.5 × 11.40 = 62.70; 5.5 × 18.97 = 104.34 ✓]. **A >100% held death stock is impossible**, against a window
whose largest booking multiple is 1.35× (§3.0). **Signal C therefore contributes direction and metric
ordering only (deaths ~1.66× more under-ascertained than cases in depth) and no magnitude.** The debit for
the lengthening clock is held at −0.004 (§4.1 item 9); it is not increased, because this week produced direct
evidence (the 10-03 backfill) that held material does reach print, which bounds the *permanent* share of the
gap — and permanence is what this file measures.

### 3.4 Signal D — within-register death recording (r_A): the no-outcome-share test, improving again

Computed **at the anchor**: C = 9552, D = 4602, R = 2550.
- Resolved outcomes = 4602 + 2550 = **7152**; cases with no recorded outcome = 9552 − 7152 = **2400**;
  share = 2400/9552 = **25.126%** [9552 × 0.25 = 2388; 2400 − 2388 = 12; 12/9552 = 0.001256 ✓].
- **The stall broke and the share resumed falling:** 27.72% (09-16) → 26.73% (09-22) → 25.98% (09-26) →
  25.456% (10-02) → 25.462% (10-10) → **25.126% (10-18)**, i.e. **−0.336 pp** in 8 days. The no-outcome stock
  rose 2286 → 2400 = **+5.0%** while cumulative cases rose 8978 → 9552 = **+6.4%** — outcome recording
  outpaced confirmation for the first time in three weeks.

Under perfect outcome recording the no-outcome stock should equal the cases confirmed within the last
~(mean confirmation→outcome-recording lag) days. Cases confirmed in trailing windows to 10-18:

| trailing window (to 10-18) | cases confirmed | share of 9552 | excess over the observed 25.126% |
|---|---|---|---|
| 18 d (09-30 → 10-18) | 9552 − 8300 = 1252 | **13.107%** | **12.02 pp** |
| 21 d (09-27 → 10-18) | 9552 − 8116 = 1436 | **15.034%** | **10.09 pp** |
| 24 d (09-24 → 10-18) | 9552 − 7946 = 1606 | **16.813%** | **8.31 pp** |
| 28 d (09-20 → 10-18) | 9552 − 7733 = 1819 | **19.043%** | **6.08 pp** |
| 31 d (09-17 → 10-18) | 9552 − 7541 = 2011 | **21.053%** | **4.07 pp** |
| 34 d (09-14 → 10-18) | 9552 − 7345 = 2207 | **23.105%** | **2.02 pp** |
| 36 d (09-12 → 10-18) | 9552 − 7200 = 2352 | **24.623%** | **0.50 pp** |
| **~36.5 d** | **≈ 2400** | **≈ 25.126%** | **0 (vanishes)** |
| 37 d (09-11 → 10-18) | 9552 − 7113 = 2439 | **25.534%** | −0.41 pp (none) |

[9552 × 0.13107 = 1252.0 ✓; × 0.15034 = 1436.0 ✓; × 0.16813 = 1606.0 ✓; × 0.19043 = 1819.0 ✓;
× 0.21053 = 2011.0 ✓; × 0.23105 = 2207.0 ✓; × 0.24623 = 2352.0 ✓; × 0.25534 = 2439.0 ✓.
Interpolation: (25.126 − 24.623)/(25.534 − 24.623) = 0.503/0.911 = 0.552 → 36 + 0.55 ≈ **36.55 d**.]

**The vanishing window moved 25 → 27 → 28 → ~30.5 → ~34 → ~36.5 days**, i.e. +2.5 d while the anchor moved
+8 d — a *slower* lengthening than last week's +3.5 d. Decomposition: the boundary date moved 09-06 →
~09-11.5 (+5.5 d); cases between 09-06 (6686) and ~09-11.5 (≈ (7113 + 7200)/2 = 7156.5) = **470.5** left the
stock while **574** entered, net **+103.5** against the observed **+114** (2400 − 2286) ✓ to within rounding.
The stock still grows in absolute terms; the share now falls because outcome booking grew faster than cases.

**Supporting quality signals, now favourable** (reversing last week):
- Total outcome booking 10-10 → 10-18 (8 d): deaths 266 (**33.250/day**) + recoveries 194 (**24.250/day**)
  = 460 = **57.500/day**, against 10-02 → 10-10 (8 d) 399 = **49.875/day** → **+15.3%**
  [49.875 × 1.15288 = 57.500 ✓], against a **+7.1%** rise in confirmations. **The register is clearing work
  faster than new work arrives**, reversing last week's −14.4%.
- The recovery-side collapse reversed: recovery booking 17.88 → **24.25/day** (**+35.6%**); death booking
  32.00 → **33.25/day** (+3.9%).
- Pooled resolved-outcome CFR resumed its fall (0.6479 → 0.6435).

I therefore take the unaccounted bracket back to **0–9.5%** (from 0–10.0%) with a working centre of **~4.3%**
(from 4.6%).

Converting to missed deaths (at 10-18, C = 9552, D = 4602), with the share of the truly-lost who died set at
25/33/45%:

| unaccounted share | count (of 9552) | died share | missed deaths | implied r_A |
|---|---|---|---|---|
| 2.0% | 191 | 25% | 48 | 4602/4650 = **0.990** [4650 − 48 = 4602 ✓] |
| 4.3% | 411 | 33% | 136 | 4602/4738 = **0.971** [4738 − 136 = 4602 ✓] |
| 9.5% | 907 | 45% | 408 | 4602/5010 = **0.919** [5010 − 408 = 4602 ✓] |

*Cross-check that the register does not force a loss (the formal pending-vs-lost guard).* At
`CFR_obs` = 0.508, expected eventual deaths among the 9552 confirmed by 10-18 = 9552 × 0.508 = **4852**
[9552 × 0.5 = 4776; 9552 × 0.008 = 76.4; sum 4852.4 ✓] (recorded 4602 = 94.85%), and expected eventual
recoveries = 9552 − 4852 = **4700** (recorded 2550 = 54.26%); pending = (4852 − 4602) + (4700 − 2550) =
250 + 2150 = **2400** = exactly the observed no-outcome stock ✓. Deaths precede recoveries, so the ordering
is expected; the point is that the aggregate arithmetic is **fully satisfiable with no lost outcomes**, so
within-register loss must be inferred from quality signals rather than forced. **This is the guard the task
requires against reading *delay* as underreporting, and it passes exactly at the anchor.**

> **r_A ("within-register death recording") bracket 0.919–0.990, adopted centre 0.960** (prior 0.958,
> bracket 0.915–0.990). Placement rule unchanged: ~0.011 below the working point (0.971 − 0.011 = 0.960) and
> ~0.006 above the bracket midpoint ((0.919 + 0.990)/2 = 0.9545; 0.9545 + 0.006 = 0.9605) → **0.960**. The
> centre moves **up 0.002**, exactly reversing last week's step, on the resumed fall in the no-outcome share,
> outcome booking +15.3% against confirmations +7.1%, the slower lengthening of the vanishing window, and
> the resumed decline of the pooled resolved-outcome CFR.

### 3.5 Signal E — the suspected-death channel (deaths only), now dark for **99 days**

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
- The extrapolation stretch from the frozen July calibration **widened again** to 33.250/24.0 = **1.385×**
  (1.333× last week; 1.243×, 1.172×, 1.396×, 1.797×, 1.600× before that).
- The channel is 8 days darker still (**99 days**).

> **r_B adopted centre 0.808** (prior 0.809), a **deliberately damped half-step** rather than the prior's
> full 0.002 step. Named judgement: the staleness of a dark channel is primarily an argument about
> *uncertainty*, not about *level*, and a mechanical −0.002/week ratchet on a channel that produces no new
> information would drive the centre down without evidence. The stretch widening is genuinely ambiguous in
> sign (if the suspected-death flow scales with the epidemic the ratio is unchanged; only if it is fixed in
> absolute terms does r_B move, and then it moves **up**). I take one 0.001 token step for the extra dark
> days and carry the rest as width. r_B remains the **widest single input** to the deaths interval
> (0.690–0.941, span **0.251**) and the single largest reason the deaths low tail is long.

### 3.6 Signal F — capacity / isolation: the weak-form bottleneck retires again

`national_suspected_cases_in_isolation`, at and around the anchor (10-15, 10-17, 10-18 parser-sourced; 10-16
mirror-sourced):

| date | isolation stock | cases in prior 7 d | suspects isolated per weekly confirmed case | check |
|---|---|---|---|---|
| 10-06 | **1066** (series maximum) | 504 | 2.115 | 504 × 2.115 = 1066.0 ✓ |
| 10-10 (prior anchor) | 945 | 434 | 2.177 | 434 × 2.177 = 944.8 ✓ |
| 10-16 | 916 | 501 | **1.828** | 501 × 1.828 = 915.8 ✓ |
| 10-17 | 925 | 477 | **1.939** | 477 × 1.939 = 924.9 ✓ |
| **10-18 (anchor)** | **937** | **486** | **1.928** | 486 × 1.928 = 937.0 ✓ |

Three-point mean at the anchor (10-16, 10-17, 10-18) = (1.828343 + 1.939203 + 1.927984)/3 = 5.695530/3 =
**1.899**, against last week's **2.065** → **−8.0%** [2.065 × 0.91961 = 1.899 ✓]. Absolute stock, three-point
= (916 + 925 + 937)/3 = 2778/3 = **926.00**, against last week's 947.00 → **−2.2%**
[947.00 × 0.97783 = 926.0 ✓].

**Reading — the bottleneck hypothesis retires again.** The stock fell 2.2% and the per-case ratio fell 8.0%
while 7-day confirmations rose 3.8%. That is the opposite of the suspects-piling-up signature. The 10-06
spike (1066) now looks like an isolated peak; the stock has settled in the 895–937 band for eight straight
days. Residual debit returns from −0.002 to **−0.001** (it is not zeroed: three of the five recent stock days
are parser-sourced, and the stock is still ~10% above its late-September level in absolute terms).

**Throughput signal (confirmations per unit of isolation stock), 7-day cases ÷ same-day stock:** 10-16,
501/916 = **0.546943**; 10-17, 477/925 = **0.515676**; 10-18, 486/937 = **0.518677** [916 × 0.546943 = 501.0
✓; 925 × 0.515676 = 477.0 ✓; 937 × 0.518677 = 486.0 ✓]. Three-point mean
(0.546943 + 0.515676 + 0.518677)/3 = 1.581296/3 = **0.527099**, against 0.48441 last week → **+8.8%**
[0.48441 × 1.08807 = 0.527 ✓]. Last week's −9.5% loss is given back. **This was the prior's pre-registered
test (b) for *raising* the case ratio, which required throughput above ~0.55 with a flat stock: the stock is
flat (−2.2%) but throughput is 0.527 < 0.55 — the test half-triggers and fails its threshold** (§7). No raise
on this ground.

**The investigation-queue channel is dark for 75 days** (13393 at 08-04). Computing it against the anchor
gives 13393/9552 = 1.402, an **artefact** of a frozen numerator over a growing denominator, not evidence.
Last measured queue growth: 12010 (07-25) → 14673 (08-05) = +2663/11 d = **+242.1/day**; extrapolated 75 days
from 08-04 gives 13393 + 75 × 242.1 = 13393 + 18158 = **31551** (used only for the feasibility check in §4.4,
flagged as extrapolation, not observation).

### 3.7 Signal G — reporting-system state, net

Positives — **the mirror image of last week's "corroboration-loss" week**: the GitHub mirror **caught up to
10-16** and **confirmed the previously parser-only 10-09 (8914/4315) and 10-10 (8978/4336) unchanged**;
**10-03 was backfilled** (8544/4114) and my interpolated deaths value was exact; the parser **recovered**,
differing from the mirror by one unit at 10-11 and producing plausible full grids at 10-15/10-17/10-18; the
anchor is only **2 days** old, the freshest of the series; **eight consecutive dated rows (10-11 … 10-18)**
carry both primary metrics; no value was withdrawn or revised; outcome booking +15.3%; the isolation
bottleneck signature retired.

Negatives: the anchor itself is still **parser-only** (mirror two days behind); **10-07 and 10-08 remain
blank on cases and deaths** with the mirror now past them, so those two days look permanently absent from the
daily series; **no republication/correction event for a second week**; `suspected deaths` **99 days** dark;
`suspected cases` / investigation queue **75 days** dark; the harmonisation clock is at **88 days**.

Net: **clearly favourable**, versus last week's mildly adverse. This argues for giving back most of last
week's median loss on deaths and for **narrowing** both intervals modestly — but not all the way, because the
dark channels are darker and two days of the series appear permanently lost.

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
| suspected cases never tested | **partial only** — queue 75 days stale; used for feasibility (§4.4), not magnitude | widen; caps the case low tail |
| care-seeking / access barriers, abscondments, insecurity | **no** | widen; both low tails |
| count harmonisation | **yes** — §3.3, but direction/ordering only | sets r_d > r_c ordering |
| lab turnaround | **no** — still the single most-missed field | widen |

Because the unmeasured channels all point the same way (more loss), the deaths distribution keeps a **longer
low tail than high tail**.

---

## 4. Combining into ONE distribution per metric

### 4.1 Deaths

| # | channel / signal | in-repo basis | implied factor or push |
|---|---|---|---|
| **A** | deaths of confirmed cases never recorded | no-outcome-share test at the anchor, bracket 0–9.5% of cases, working centre 4.3%, × 25–45% dying (§3.4) | r_A ≈ 0.919–0.990, centre **0.960** |
| **B** | deaths of people never confirmed as cases | suspected-death pool, stock and flow readings (§3.5); July-calibration stretch now **1.385×** | r_B ≈ 0.690–0.941, centre **0.808** |
| 1 | anchor only **2 days** old, freshest of the series; series extended 8 days; **8 consecutive rows** with both metrics; no value withdrawn (§1.1, §3.7) | timeliness and continuity | **+0.003** |
| 2 | **mirror caught up to 10-16 and confirmed the parser-only 10-09/10-10 unchanged**; parser–mirror agreement at 10-11 within 1 unit (§1.1) | last week's −0.004 corroboration debit is removed and credited; this is the prior's pre-registered test (a) | **+0.004** |
| 3 | **10-03 backfilled** (8544/4114); my interpolated deaths figure was exact (§1.1, §3.1) | direct evidence that publication gaps are **delay**, not permanent loss | **+0.002** |
| 4 | **10-07 and 10-08 still blank on cases and deaths**, with the mirror now past them (§1.1) | two days of the daily series look permanently absent (levels unaffected; diagnostics lost) | **−0.002** |
| 5 | no-outcome share resumed falling (25.462% → 25.126%); outcome booking **+15.3%** vs confirmations **+7.1%**; recovery booking +35.6%; pooled resolved-outcome CFR resumed falling (§3.4) | outcome recording improving again — **but this diagnostic has now oscillated three weeks running**, so it is credited at **half weight** (see the damping rule below) | **+0.002** (half of +0.004) |
| 6 | isolation stock **−2.2%**, per-case ratio **−8.0%** (2.065 → 1.899), throughput **+8.8%** (§3.6) | weak-form bottleneck signature retires again | **−0.001** (was −0.002) |
| 7 | L-scan drifted down a near-uniform −0.002/−0.003; L=6→L=8 spread **0.008102** vs mechanical **0.007389**, residual 0.0007 (§3.2) | lag structure still essentially stable; faint hint of lengthening, too small to act on | **0.000** |
| 8 | suspected-death indicator dark **99 days** (was 91); stretch 1.333× → **1.385×** (§3.5) | weaker death channel, un-narrowable | **−0.003** |
| 9 | harmonisation sweeps: **88 days** since 07-22 (was 80); linear model implies an impossible >100% held death stock; no dump in the window (max 1.35×) (§3.3) | direction and metric ordering only | **−0.004** |
| 10 | **no new correction event** for a second week (`outdated_INSP_reports.csv` unchanged); the 10-03 backfill is a publication catch-up, credited separately at item 3 | the older correction events still stand as evidence that part of the gap is backfill, at a further reduced level | **+0.001** (was +0.002) |
| 11 | deaths 3-point 7-day **−1.9%** vs cases **+3.8%**; flow CFR −5.8% (§3.1) | deaths not outpacing cases; under case acceleration a pure-lag model predicts exactly this, so nothing adverse is demonstrated | **0.000** |
| — | community-death share, unsafe burials, insecurity, lab turnaround, DRC contact follow-up, care-seeking barriers, suspected-never-tested (§3.8) | **not in repo** | widen only |

**The oscillation-damping rule (named judgement, new this week).** Last week's file criticised itself for
over-moving on one-off credits (r_d went 0.815 → 0.825 → 0.805, a sawtooth). To damp that without ignoring
evidence, I credit at **half weight** any directional item whose sign flipped relative to the previous run
*and* which rests on a single weekly diagnostic that has demonstrably oscillated. Only item 5 (outcome
booking: improving → stalled → improving) qualifies; it is credited +0.002 instead of +0.004. Items 2 and 3
are **not** damped: they are one-time structural resolutions (a mirror catch-up that confirmed specific
values; a backfill that actually occurred), not oscillating diagnostics, and item 2 is the prior's own
pre-registered response.

**Arithmetic.** Naive independent product of the two measurable channels:
0.960 × 0.808 = **0.775680** [0.96 × 0.8 = 0.768000; 0.96 × 0.008 = 0.007680; sum = 0.775680 ✓].
That double-counts, because part of the suspected-death pool consists of already-confirmed cases' deaths
(channel A material). The standing overlap credit is **+0.041** at a channel-A loss centre of 4.0%; this
week's loss centre is 1 − 0.960 = **4.0%** exactly, so the credit is **+0.041** unscaled.
0.775680 + 0.041 = **0.816680**.
Net the directional items:
+0.003 + 0.004 + 0.002 − 0.002 + 0.002 − 0.001 + 0.000 − 0.003 − 0.004 + 0.001 + 0.000 = **+0.002**
[running: 0.003 + 0.004 = 0.007; +0.002 = 0.009; −0.002 = 0.007; +0.002 = 0.009; −0.001 = 0.008;
+0.000 = 0.008; −0.003 = 0.005; −0.004 = 0.001; +0.001 = 0.002; +0.000 = 0.002 ✓].
0.816680 + 0.002 = **0.818680** → **0.819** at 3 dp.

**Rounding judgement (named).** The computed value is 0.818680, which rounds naturally to **0.819**. Last
week I applied a ±0.001 conservatism *toward the prior*; I do **not** apply it again this week, because the
oscillation-damping rule above already shrinks this run's move toward the prior (undamped, item 5 would give
0.821). Damping twice would double-count. Adopted **r_d = 0.819**.

> **DRC deaths: reporting rate r_d median 0.819; 90% [0.652, 0.936].** Factor median **1.22**, 90%
> [1.07, 1.53]. (Prior 0.805 / 1.24, 90% [0.633, 0.925].) **+0.014** on the median: r_A +0.002, r_B −0.001
> (product effect +0.000658), overlap unchanged, and the net directional swung from **−0.014 to +0.002** —
> almost all of it the favourable resolution of last week's three adverse items (the mirror stall, the
> publication gaps, the outcome-recording stall), half-damped where the underlying diagnostic oscillates.
> Interval widths **narrow modestly**: 90% width 0.292 → **0.284**, with the **low tail 0.167 kept longer
> than the high tail 0.117** for the unmeasurable channels of §3.8. The narrowing is the prior's own
> pre-registered response (test a, §7) to the mirror confirming the anchor-adjacent values; it is only
> 0.008 rather than the full 0.012 back to 0.280 because 10-07/10-08 now look permanently blank and both
> dark channels are eight days darker. The high tail is checked against the joint-accounting floor in §4.4,
> where it is **nearly** binding this week (binding point ≈ 0.940 against hi90 = 0.936).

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
relative to deaths. Prior runs: 0.727, 0.727, **0.726**.

| direction | evidence this week | strength |
|---|---|---|
| **up** (cases better relative to deaths) | the lag-invariant cohort L-scan drifted **down** at all three lags (L=7 0.51121 → **0.50833**, −0.56%); throughput per unit of isolation stock **+8.8%**; suspects per confirmed case **−8.0%**; stock −2.2% | **moderate**: the cohort estimator is the only growth-invariant one and it moved the way that, at constant `p_true`, raises the ratio |
| **up, but discounted** | 3-point 7-day flow CFR **−5.8%**; 8-day incremental 0.4634; crude drift negative a third week; cases +3.8% vs deaths −1.9% | **weak once corrected**: under accelerating case incidence every flow reading is mechanically biased *down*; the acceleration is the cause, not evidence about the net |
| **down** (cases worse) | 10-07/10-08 still carry no case publication at all; investigation queue 75 days dark | **weak**: a publication gap, not an ascertainment finding |
| **neutral** | 14-day smoothed CFR flat (0.47816 → 0.47840) | no information |

> **Judgement: raise the ratio one notch, 0.726 → 0.728, by the half-pass-through rule.**
> `CFR_obs` fell 0.511 → 0.508. `p_true` is a slow-moving population quantity: it can drift with treatment
> access and the infected age/comorbidity mix, but not materially in eight days. Holding **p_true** fixed at
> 0.3710 forces the ratio to 0.3710/0.508 = **0.730315** [0.508 × 0.730315 = 0.371000 ✓]; holding the
> **ratio** fixed at 0.726 forces p_true down to 0.508 × 0.726 = **0.368808**. I pass through **half** the
> move, exactly as the rule introduced last week prescribes (and symmetrically — last week it cut the ratio
> when `CFR_obs` rose): ratio = (0.726 + 0.730315)/2 = 1.456315/2 = 0.728158 → **0.728**.
> Both of the prior's pre-registered ratio tests failed (§7): test (b) required the L=7 cohort CFR **above
> ~0.514** with the flow CFR below 0.49 before cutting the ratio to ~0.720 — L=7 **fell** to 0.5083, so no
> cut; the throughput test required >0.55 with a flat stock before raising — throughput reached only 0.527,
> so no raise on that ground either. The move made here is the convention, not a test outcome.

p_true = CFR_obs × ratio = 0.508 × 0.728 = **0.369824 ≈ 0.3698**
[0.5 × 0.728 = 0.364000; 0.008 × 0.728 = 0.005824; sum = 0.369824 ✓]. (Prior 0.3710 — a −0.3% drift over
eight days, which is the point of the half-pass-through rule.)

r_c = r_d × ratio = 0.819 × 0.728 = **0.596232**
[0.8 × 0.728 = 0.582400; 0.019 × 0.728 = 0.013832; sum = 0.596232 ✓].
Equivalently via the identity: r_c = 0.819 × 0.3698 / 0.508 = 0.302866/0.508 = **0.596193**
[0.819 × 0.3698 = 0.302866; 0.508 × 0.596193 = 0.302866 ✓]. Agreement to 4 dp. Adopted **r_c = 0.596**.

Sensitivity to `p_true`, holding r_d = 0.819 and CFR_obs = 0.508:

| p_true | r_c = 0.819·p_true/0.508 | factor |
|---|---|---|
| 0.30 | 0.245700/0.508 = **0.484** | 2.07 |
| 0.35 | 0.286650/0.508 = **0.564** | 1.77 |
| **0.3698** | **0.596** | **1.68** |
| 0.45 | 0.368550/0.508 = **0.725** | 1.38 |
| 0.508 | **0.819** | 1.22 |

[0.508 × 0.483661 = 0.245700 ✓; 0.508 × 0.564272 = 0.286650 ✓; 0.508 × 0.725492 = 0.368550 ✓]

Sensitivity to `CFR_obs`, holding r_d = 0.819 and p_true = 0.3698 (numerator 0.302866):
CFR_obs = 0.476 → r_c = 0.302866/0.476 = **0.636** (factor 1.57); CFR_obs = 0.540 → r_c = **0.561**
(factor 1.78). [0.476 × 0.636273 = 0.302866 ✓; 0.540 × 0.560863 = 0.302866 ✓]

Adopted median **r_c = 0.596** — a care/access multiplier of 0.3698/0.100 = **3.70×** over the Uganda
benchmark CFR (was 3.71×), and 0.3698/0.508 = **0.728** of DRC's own confirmed-case CFR. Both sit strictly
inside the bracket set by the two in-repo anchors.

> **DRC cases: reporting rate r_c median 0.596; 90% [0.398, 0.794].** Factor median **1.68**, 90%
> [1.26, 2.51]. (Prior 0.584 / 1.71, 90% [0.381, 0.787].) The **+0.012** on the median is **almost entirely**
> r_d's +0.014 flowing through the ratio (0.819 × 0.728 = 0.5962 vs 0.805 × 0.726 = 0.5844); the ratio's own
> one-notch rise contributes only +0.0016 of it. 90% width 0.406 → **0.396**, kept symmetric: the dominant
> uncertainty — `p_true` between two bracketing in-repo anchors — is roughly symmetric in r_c space; the
> unmeasured downward channels of §3.8 set the *width*, and the low tail is separately capped by the
> queue-feasibility check (§4.4). The narrowing (−0.005 per tail) mirrors the deaths narrowing and rests on
> the same restored corroboration.

### 4.3 Why cases and deaths differ, justified from the evidence

The missing cases are overwhelmingly **mild-to-moderate infections that never seek care, never generate an
alert, and survive** — invisible by construction, and entirely outside any channel this repository measures.
A death produces a body and a burial, and in this response is actively hunted: the **direct in-repo proof**
is the 07-22 sweep, which recovered material **1.66× deeper in deaths than in cases** proportionally (18.97%
vs 11.40% of pre-event cumulative) with an internal batch CFR of **0.678** against a running 0.4945
(**1.37×** more death-heavy). The system retrospectively recovers missed deaths and publication gaps — this
week's 10-03 backfill is a fresh demonstration — and it does **not** retrospectively recover missed mild
cases. Hence r_d > r_c by a wide margin throughout.

This week: **r_d − r_c = 0.819 − 0.596 = 0.223** (was 0.221), i.e. the metric gap widened marginally, and
r_d/r_c = 0.819/0.596 = **1.374161** = CFR_obs/p_true = 0.508/0.3698 = **1.373716** [0.3698 × 1.373716 =
0.508000 ✓; the 0.03% discrepancy is the 3-dp rounding of r_c ✓]. The gap widened only because the ratio was
raised one notch; essentially the whole of this week's movement is a level shift applied to both metrics.

Second, independent reason the two differ in *interval shape*: the deaths distribution has two separately
estimable channels (r_A, r_B) whose pessimistic combination is bounded below by in-repo arithmetic and whose
optimistic combination is bounded above by the p_m floor (§4.4), so it is left-skewed (tails 0.167/0.117);
the cases distribution rests on a single unmeasurable parameter (`p_true`) that is symmetric between its two
in-repo anchors, so it is symmetric (tails 0.198/0.198) and much wider.

### 4.4 Joint-accounting check — does the pair hang together mechanistically?

Write true deaths = confirmed deaths + (unrecorded deaths of confirmed cases, U) + (deaths among
never-confirmed cases, p_m × M_c), where M_c = C_rep(1/r_c − 1). At the anchor C_rep = 9552, D_rep = 4602.

- **At the medians:** C_true = 9552/0.596 = **16027** [0.596 × 16027 = 9552.1 ✓]; M_c = 16027 − 9552 =
  **6475**. D_true = 4602/0.819 = **5619** [0.819 × 5619 = 4601.96 ✓], missed deaths = 1017. With
  r_A = 0.960, U = 4602(1/0.960 − 1) = 4602 × 0.0416667 = **192** [4602/0.96 = 4793.75;
  4793.75 − 4602 = 191.75 ✓], leaving 1017 − 192 = 825 deaths among 6475 missed cases →
  **p_m = 825/6475 = 0.1274** [6475 × 0.1274 = 824.9 ✓]. A ~12.7% fatality among a never-detected stratum
  (mostly mild survivors plus a minority of unswabbed community deaths) is coherent and sits above the
  Uganda treated-cohort 0.100. Prior runs: 0.137, 0.130, 0.128, 0.128, 0.1235, 0.1345 — **0.1274 is squarely
  in family.**
- **At the pessimistic tail** (r_c 0.398, r_d 0.652, r_A 0.919): C_true = 9552/0.398 = **24000**
  [0.398 × 24000 = 9552.0 ✓], M_c = **14448**; D_true = 4602/0.652 = **7058** [0.652 × 7058 = 4601.8 ✓],
  missed deaths 2456; U = 4602 × (0.081/0.919) = 4602 × 0.088139 = **406** [4602/0.919 = 5007.6;
  5007.6 − 4602 = 405.6 ✓], leaving 2050/14448 → p_m = **0.1419** [14448 × 0.1419 = 2050.2 ✓]. Coherent.
- **At the optimistic tail** (r_c 0.794, r_d 0.936, r_A 0.990): C_true = 9552/0.794 = **12030**
  [0.794 × 12030 = 9551.8 ✓], M_c = **2478**; D_true = 4602/0.936 = **4917** [0.936 × 4917 = 4602.3 ✓],
  missed deaths 315; U = 4602 × (0.010/0.990) = 4602 × 0.010101 = **46**, leaving 269/2478 →
  p_m = **0.1086** [2478 × 0.1086 = 269.1 ✓]. Above the in-repo floor 0.100, but by less than last week.
  *Where would the floor bind?* At r_d = 0.945 with the same r_c and r_A: D_true = 4870, missed 268,
  minus U 46 = 222, p_m = 222/2478 = **0.0896** — below the floor. At r_d = 0.940: D_true = 4896, missed
  294, −46 = 248, p_m = 248/2478 = **0.1001** — just at it. So the binding point is r_d hi90 ≈ **0.940**,
  and this week's **0.936 sits only 0.004 inside it**. This is an independent reason not to narrow the
  deaths high tail any further than the 0.120 → 0.117 step taken in §4.1.
- **Consistency of `p_true` with the corrected totals:** D_true/C_true = 5619/16027 = **0.350596**
  [16027 × 0.350596 = 5619.0 ✓]; multiplied by the censoring ratio CFR_obs/crude = 0.508/0.481784 =
  **1.054415** [0.481784 × 1.054415 = 0.508000 ✓] gives 0.350596 × 1.054415 = **0.369673**
  [0.350596 + 0.350596 × 0.054415 = 0.350596 + 0.019077 = 0.369673 ✓] ≈ the adopted p_true **0.3698** (to
  0.0001) ✓. The corrected totals and the CFR-gap identity are mutually consistent.
- **Feasibility against the pending pool (the main brake on the low tail):** 6475 missed cases against the
  last *published* queue of 13393 (08-04) = **48.3%**; against the extrapolated queue at the anchor
  (31551, §3.6) = **20.5%** [31551 × 0.205 = 6468 ✓]. At the 5th percentile (r_c 0.398):
  14448/31551 = **45.8%** [31551 × 0.458 = 14450 ✓]; at the 95th (r_c 0.794): 2478/31551 = **7.9%**.
  Roughly a fifth of a pool under active investigation being genuine unconfirmed Ebola is plausible; **half
  is a real stretch — which is why lo90 sits at 0.398 and not lower.** The largest group of missed cases
  (mild infections that never generate an alert) never enters the pool at all, which is what makes the
  median feasible.

### 4.5 Quantile construction — how the 19 CSV columns were produced

One distribution per metric for the **reporting rate**; the other two quantities are exact monotone
transforms (`underreporting_rate` = 1 − r with the bounds swapped; `underreporting_factor` = 1/r with the
bounds swapped).

Each reporting-rate distribution is a two-piece normal on the median, with each side's scale fixed by its
90% bound: σ = (tail width)/1.6449. Standard-normal z-values used: 1.6449 (5/95), 1.2816 (10/90), 1.0364
(15/85), 0.8416 (20/80), 0.6745 (25/75), 0.5244 (30/70), 0.3853 (35/65), 0.2533 (40/60), 0.1257 (45/55).

**Deaths:** m = 0.819; lower tail 0.167 → σ_L = 0.167/1.6449 = **0.1015261**
[1.6449 × 0.1015261 = 0.167000 ✓]; upper tail 0.117 → σ_U = 0.117/1.6449 = **0.0711292**
[1.6449 × 0.0711292 = 0.117000 ✓].

Lower offsets (subtracted from 0.819), each worked by hand:
- 1.2816 σ_L = 0.1015261 + 0.1015261×0.28 (=0.0284273) + 0.1015261×0.0016 (=0.0001624) = **0.1301158**
  → 0.819 − 0.130116 = 0.688884 → **0.689**
- 1.0364 σ_L = 0.1015261 + 0.1015261×0.0364 (=0.0036955) = **0.1052216** → 0.713778 → **0.714**
- 0.8416 σ_L = 0.0812209 + 0.0040610 + 0.0001624 = **0.0854443** → 0.733556 → **0.734**
- 0.6745 σ_L = 0.0609157 + 0.0071068 + 0.0004061 + 0.0000508 = **0.0684794** → 0.750521 → **0.751**
- 0.5244 σ_L = 0.0507631 + 0.0020305 + 0.0004061 + 0.0000406 = **0.0532403** → 0.765760 → **0.766**
- 0.3853 σ_L = 0.0304578 + 0.0081221 + 0.0005076 + 0.0000305 = **0.0391180** → 0.779882 → **0.780**
- 0.2533 σ_L = 0.0253815 + 0.0003046 + 0.0000305 = **0.0257166** → 0.793283 → **0.793**
- 0.1257 σ_L = 0.0101526 + 0.0020305 + 0.0005076 + 0.0000711 = **0.0127618** → 0.806238 → **0.806**

Upper offsets (added to 0.819):
- 0.1257 σ_U = 0.0071129 + 0.0014226 + 0.0003556 + 0.0000498 = **0.0089409** → 0.827941 → **0.828**
- 0.2533 σ_U = 0.0177823 + 0.0002134 + 0.0000213 = **0.0180170** → 0.837017 → **0.837**
- 0.3853 σ_U = 0.0213388 + 0.0056903 + 0.0003556 + 0.0000213 = **0.0274060** → 0.846406 → **0.846**
- 0.5244 σ_U = 0.0355646 + 0.0014226 + 0.0002845 + 0.0000285 = **0.0373002** → 0.856300 → **0.856**
- 0.6745 σ_U = 0.0426775 + 0.0049790 + 0.0002845 + 0.0000356 = **0.0479766** → 0.866977 → **0.867**
- 0.8416 σ_U = 0.0569034 + 0.0028452 + 0.0001138 = **0.0598624** → 0.878862 → **0.879**
- 1.0364 σ_U = 0.0711292 + 0.0025891 = **0.0737183** → 0.892718 → **0.893**
- 1.2816 σ_U = 0.0711292 + 0.0199162 + 0.0001138 = **0.0911592** → 0.910159 → **0.910**
- 1.6449 σ_U = 0.117 → 0.936

**Cases:** m = 0.596, symmetric with tail 0.198 → σ = 0.198/1.6449 = **0.1203718**
[1.6449 × 0.1203718 = 0.198000 ✓]. Offsets and the resulting lo/hi pairs:
- 1.2816σ = 0.1203718 + 0.0337041 + 0.0001926 = **0.1542685** → 0.441731 / 0.750269 → **0.442 / 0.750**
- 1.0364σ = 0.1203718 + 0.0043815 = **0.1247533** → 0.471247 / 0.720753 → **0.471 / 0.721**
- 0.8416σ = 0.0962974 + 0.0048149 + 0.0001926 = **0.1013049** → 0.494695 / 0.697305 → **0.495 / 0.697**
- 0.6745σ = 0.0722231 + 0.0084260 + 0.0004815 + 0.0000602 = **0.0811908** → 0.514809 / 0.677191 →
  **0.515 / 0.677**
- 0.5244σ = 0.0601859 + 0.0024074 + 0.0004815 + 0.0000481 = **0.0631229** → 0.532877 / 0.659123 →
  **0.533 / 0.659**
- 0.3853σ = 0.0361115 + 0.0096297 + 0.0006019 + 0.0000361 = **0.0463792** → 0.549621 / 0.642379 →
  **0.550 / 0.642**
- 0.2533σ = 0.0300930 + 0.0003611 + 0.0000361 = **0.0304902** → 0.565510 / 0.626490 → **0.566 / 0.626**
- 0.1257σ = 0.0120372 + 0.0024074 + 0.0006019 + 0.0000843 = **0.0151308** → 0.580869 / 0.611131 →
  **0.581 / 0.611**
- 1.6449σ = 0.198 → 0.398 / 0.794

Factor values, each computed by hand as 1/r — **deaths**: 1/0.936 = 1.06838 → 1.07; 1/0.910 = 1.09890 →
1.10; 1/0.893 = 1.11982 → 1.12; 1/0.879 = 1.13766 → 1.14; 1/0.867 = 1.15340 → 1.15; 1/0.856 = 1.16822 →
1.17; 1/0.846 = 1.18203 → 1.18; 1/0.837 = 1.19474 → 1.19; 1/0.828 = 1.20773 → 1.21; 1/0.819 = 1.22100 →
1.22; 1/0.806 = 1.24069 → 1.24; 1/0.793 = 1.26103 → 1.26; 1/0.780 = 1.28205 → 1.28; 1/0.766 = 1.30548 →
1.31; 1/0.751 = 1.33156 → 1.33; 1/0.734 = 1.36240 → 1.36; 1/0.714 = 1.40056 → 1.40; 1/0.689 = 1.45138 →
1.45; 1/0.652 = 1.53374 → 1.53.
**Cases**: 1/0.794 = 1.25945 → 1.26; 1/0.750 = 1.33333 → 1.33; 1/0.721 = 1.38696 → 1.39; 1/0.697 = 1.43472
→ 1.43; 1/0.677 = 1.47710 → 1.48; 1/0.659 = 1.51745 → 1.52; 1/0.642 = 1.55763 → 1.56; 1/0.626 = 1.59744 →
1.60; 1/0.611 = 1.63666 → 1.64; 1/0.596 = 1.67785 → 1.68; 1/0.581 = 1.72117 → 1.72; 1/0.566 = 1.76678 →
1.77; 1/0.550 = 1.81818 → 1.82; 1/0.533 = 1.87617 → 1.88; 1/0.515 = 1.94175 → 1.94; 1/0.495 = 2.02020 →
2.02; 1/0.471 = 2.12314 → 2.12; 1/0.442 = 2.26244 → 2.26; 1/0.398 = 2.51256 → 2.51.

---

## 5. Implied corrected DRC totals (context only; the CSV reports rates/factors)

- **Cases:** 9552 / 0.596 = **~16,027** (90%: 9552/0.794 = **12,030** to 9552/0.398 = **24,000**)
- **Deaths:** 4602 / 0.819 = **~5,619** (90%: 4602/0.936 = **4,917** to 4602/0.652 = **7,058**)
- Implied crude (still right-censored) true CFR = 5619/16027 = **0.3506**; de-censored × 1.054415 =
  **0.3697** ≈ `p_true` **0.3698** ✓ (§4.4).

These are context figures for the reasoning file only; **no count is written to the CSV**.

---

## 6. Distinctions the reader must keep straight

- This is the **permanent** undercount (never captured, *including* reports that arrive late), **not**
  backfill. The companion `*_future-underreporting` runs estimate the recoverable share; nothing from them
  enters these medians. The clearest instance: last week's missing 10-03 row **was** backfill, and it arrived
  exactly as predicted — which is why publication gaps earn only small pipeline-quality debits here.
- **The §3.4 no-outcome stock (2400 cases, 25.13%) is overwhelmingly *pending*, not *lost*.** The §3.4
  cross-check shows the whole stock is exactly accounted for by expected-but-not-yet-booked outcomes
  (250 deaths + 2150 recoveries), so delay is not read as underreporting anywhere in this file. Equivalently,
  the elevated apparent CFR is interpreted only after allowing for deaths among recent cases that have not
  yet occurred or been booked.
- **The "4" and "2" on sitreps N°146/N°147 (10-07, 10-08) are parse fragments, not data points.** They were
  correctly dropped by the combiner; the identical fragment appears on four dates where the mirror
  contradicts it outright (10-01, 10-04, 10-05, 10-06). They are used here only as evidence about pipeline
  quality. The two blank days affect no cumulative level.
- **The anchor's parser-only provenance is now a much smaller concern.** The mirror has confirmed the
  parser's 10-09/10-10 output and agrees with it to 1 unit at 10-11; the anchor is two days beyond the
  mirror's reach and is monotone, smooth and consistent with it.
- Signal C (07-22 sweep) measures the **total current** gap, most of which is recoverable; it stays demoted
  to direction-and-ordering, because its linear extrapolation (>100% of the death stock held at 88 days) is
  impossible against a window whose largest booking multiple is 1.35×.
- Nothing here is a forecast of counts, of the epidemic regime (the +3.8% case and −1.9% death moves in §3.1
  are discussed **only** as evidence about *ascertainment* and about the bias direction of the CFR
  estimators), or of cross-border spillover.
- No operational biological, laboratory, clinical or protocol material was sought, retrieved, restated or
  reconstructed; only population-level surveillance aggregates were used.

---

## 7. What changed versus the 2026-10-13 prior, and why

**Scoring the prior's four explicit stated tests** (its §8 item 13). This week's data resolves all four.

| prior test | outcome this week | what I did about it |
|---|---|---|
| **(a)** "If the mirror catches up and confirms 8978/4336 at 10-10, give back ~+0.004 on r_d and narrow the deaths 90% width back toward 0.280; if it contradicts them, re-derive every level." | **Triggers, favourably.** Mirror `latest_date` 2026-10-06 → **2026-10-16**; 10-09 and 10-10 have **left** `insp_gap_fallbacks`; no conflict is recorded for either; the CSV still carries 8914/4315 and **8978/4336**. | **+0.004 given back** (§4.1 item 2) and the deaths 90% width narrowed 0.292 → **0.284** — short of the full 0.280 because 10-07/10-08 now look permanently blank and both dark channels are 8 days darker. |
| **(b)** "If the L=7 cohort CFR rises above ~0.514 while the flow CFR stays below 0.49, two consecutive weeks of cohort drift become a trend and the ratio should be cut to ~0.720." | **Fails on the first clause.** L=7 **fell** 0.511212 → **0.508329**; the flow CFR did stay below 0.49 (0.4559). | **No cut.** The drift reversed, so the "trend" reading is dead. The ratio moved the *other* way, to 0.728, by the stated half-pass-through rule — not by this test. |
| **(c)** "If the no-outcome share rises above ~26% or the outcome-booking rate falls again, r_A should go to ~0.950." | **Fails — the opposite happened.** Share 25.462% → **25.126%**; outcome booking **+15.3%**. | **r_A moved up**, 0.958 → **0.960**, bracket re-narrowed to 0.919–0.990. |
| **(d)** "If the isolation stock stays above ~1000 with the per-case ratio above ~2.2, the bottleneck reading is no longer 'weak form' and r_d should take a −0.005 debit rather than −0.002." | **Fails.** 3-point stock **926** (not >1000); per-case ratio **1.899** (not >2.2); throughput +8.8%. | **Debit eased to −0.001** (§4.1 item 6). |

**Scoring the prior's one interpolated value.** The prior interpolated 10-03 as cases **8523**, deaths
**4114**. Published: **8544 / 4114**. Deaths exact; cases **−21 (−0.25%)**. The prior flagged the
interpolation as non-structural and said dropping it would *strengthen* its direction; in fact the published
value **weakens** it — the corrected 7-day window ending 10-10 is 434 cases (not 455) and its flow CFR is
0.5115 (not 0.4879), so last week's "flow family diverged ~0.03 below cohort" was really ~0.023 and its
"cases +10.7%" was really +9.1% (§3.1). Correcting this is part of why the ratio moved up rather than down
this week.

**Were the prior's medians and intervals right?** This week's medians sit comfortably inside last week's 90%
intervals: deaths 0.819 ∈ [0.633, 0.925] (≈ the 58th percentile of the prior distribution: 0.014/0.0729529 =
z 0.19); cases 0.596 ∈ [0.381, 0.787] (≈ the 54th: 0.012/0.1234116 = z 0.10). For a nowcast of a
slowly-evolving structural quantity that is the right behaviour. The three-week r_d track is now
0.825 → 0.805 → **0.819**: still a sawtooth, but the amplitude fell from 0.020 to 0.014, which is what the
oscillation-damping rule (§4.1) is for. Undamped, this week would have printed 0.821 and the sawtooth would
have been as large as before.

| quantity | prior (anchor 2026-10-10) | this run (anchor 2026-10-18) | dominant reason |
|---|---|---|---|
| Anchor | 10-10, 8978 / 4336, 3 days old, **parser-only** | **10-18, 9552 / 4602**, **2 days old**, parser-only but mirror 2 days behind and consistent | Series extended 8 days; corroboration restored upstream |
| Data-quality regime | mirror stalled at 10-06; 10-03 missing; 10-07/10-08 blank; parser fragments on 6 dates; no correction event | **mirror caught up to 10-16 and confirmed 10-09/10-10; 10-03 backfilled; parser recovered (1-unit diff at 10-11); 8 consecutive rows with both metrics**; 10-07/10-08 still blank; still no correction event | The prior's largest stated risk resolved favourably |
| Epidemic regime (as ascertainment evidence only) | cases +9.1% (corrected), deaths +3.7% | **cases +3.8%, deaths −1.9%** | Cases still lead; both decelerated |
| DRC `CFR_obs` | 0.511, range [0.480, 0.544] | **0.508**, range **[0.476, 0.540]** | L-scan drifted **down** a uniform −0.002/−0.003 (L=7 0.51121 → **0.50833**); range held at ±6.3% because the flow/cohort gap did not narrow |
| Flow-vs-de-lagged bracket | 0.00214 (on interpolated data) | **0.029158**, de-lagged above | Re-accelerating cases re-open the bracket |
| DRC r_A | 0.958, bracket 0.915–0.990 | **0.960**, bracket **0.919–0.990** | No-outcome share resumed falling; outcome booking +15.3% vs confirmations +7.1%; vanishing window lengthening slowed (34 → 36.5 d over 8 d) |
| DRC r_B | 0.809 | **0.808** | One damped token step: 8 more dark days (**99**); stretch 1.333× → **1.385×**, but sign-ambiguous |
| Net directional push on r_d | −0.014 | **+0.002** | Mirror catch-up (+0.004), 10-03 backfill (+0.002), outcome recording (+0.002 after damping), bottleneck retired; against 10-07/10-08 (−0.002), dark channels (−0.003), sweep clock (−0.004) |
| DRC deaths r_d | 0.805 (1.24), 90% [0.633, 0.925] | **0.819 (1.22), 90% [0.652, 0.936]** | 0.960 × 0.808 + 0.041 = 0.816680; net directional +0.002 → 0.818680 → **0.819** |
| DRC cases r_c | 0.584 (1.71), 90% [0.381, 0.787] | **0.596 (1.68), 90% [0.398, 0.794]** | Identity r_c = r_d × ratio with the **ratio raised one notch to 0.728**: +0.014 from r_d, +0.0016 from the ratio. p_true 0.3710 → **0.3698** |
| Metric gap | r_d − r_c = 0.221 | **0.223** (r_d/r_c = **1.374**) | Marginally wider, from the one-notch ratio rise |
| Intervals | cases 90% width 0.406; deaths 0.292 | **cases 0.396; deaths 0.284** | Pre-registered narrowing (test a) fired; partial because of 10-07/10-08 and the darker channels. Deaths hi90 0.936 is now **nearly** p_m-floor-bound (binding ≈ 0.940, §4.4) |
| Dark-channel clocks | suspected deaths 91 d; queue 67 d; sweep 80 d | **99 d / 75 d / 88 d** | Eight more days on each |
| p_m (joint-accounting coherence) | 0.1345 | **0.1274** | In family with 0.137, 0.130, 0.128, 0.128, 0.1235, 0.1345 |

**Method discipline.** The core method (de-lagged `CFR_obs` + CFR-gap identity + joint-accounting check +
queue feasibility + two-piece-normal quantiles) is **unchanged** from the twelve prior runs, so the series
remains directly comparable. The half-pass-through rule introduced last week is applied for the first time in
the *upward* direction, confirming it is symmetric. One convention was added: the **oscillation-damping rule**
(§4.1), which halves the weight of a directional item whose sign flipped and whose underlying weekly
diagnostic has demonstrably oscillated. No diagnostic was removed.

---

## 8. Main uncertainties

1. **`p_true` for DRC remains the dominant uncertainty for the case row.** Not measurable in-repo;
   interpolated between two in-repo anchors (Uganda 2/20 = 0.100 and DRC's own confirmed-case CFR 0.508).
   Everything in the case row scales with it: p_true = 0.30 → factor 2.07; p_true = 0.45 → factor 1.38. The
   implied 90% band on p_true from my paired tails is 0.508 × (0.398/0.652) = **0.310** to
   0.508 × (0.794/0.936) = **0.431** [0.398/0.652 = 0.610429 ✓; 0.794/0.936 = 0.848291 ✓]; its lower edge
   sits above the Uganda benchmark's plausible upper range, so the two in-repo anchors are contiguous but
   not overlapping — the same mild tension flagged in every prior run.
2. **The anchor is still two days beyond the mirror.** 9552/4602 at 10-18 rests on the direct INSP sitrep
   parse (N°157). The risk is materially smaller than last week — the mirror confirmed the same parser's
   10-09/10-10 output and agrees to 1 unit at 10-11 — but if next week's mirror shows a different 10-18,
   the levels shift.
3. **10-07 and 10-08 look permanently blank.** The mirror has passed them without filling them. No
   cumulative level is affected, but two diagnostic windows are gone each week they are used, and a reporting
   system that silently drops two days is a system that can drop other things.
4. **The flow and cohort CFR families are 0.052 apart on the contemporaneous reading** (flow 0.4559 vs
   cohort 0.5083), 0.023 on the de-lagged one. I attribute the gap to the mechanical downward bias of flow
   estimators under renewed case acceleration and take the growth-invariant cohort estimator for the level.
   A reader who weights the flow family instead would put `CFR_obs` near 0.48, which via §4.2's sensitivity
   table raises r_c to ~0.63 (factor ~1.59) — a materially more optimistic case row. This is the largest
   *judgement* risk.
5. **Two damping conventions are now doing visible work.** The half-pass-through rule moved the ratio
   0.726 → 0.728 (full pass-through would give 0.730, r_c = 0.598; none would give 0.726, r_c = 0.594 — a
   0.004 span, not load-bearing). The oscillation-damping rule cost r_d 0.002 (0.821 → 0.819). Both are
   conventions, not measurements; both are stated so a reader can undo them.
6. **r_A rests on an unobserved quantity.** The stationary test needs the mean confirmation→outcome-recording
   lag, which the repo does not report; at 18 days it implies 12.0% unaccounted, at 24 days 8.3%, at ~36.5
   days none — and the "none" threshold has moved 25 → 27 → 28 → ~30.5 → ~34 → **~36.5** days. The
   lengthening slowed this week (+2.5 d over 8 d, against +3.5 d over 8 d last week) and is now roughly what
   the incidence curve's shape predicts, but the single unknown still spans r_A ≈ 0.919–0.990.
7. **Recovery booking swung −30.5% then +35.6% in consecutive weeks.** Death booking was steady in both
   (−1.8%, +3.9%). The repo cannot distinguish a reporting artefact from a real register cycle; this is
   exactly the oscillation the damping rule addresses, and it may yet swing back.
8. **Three surveillance channels remain dark.** Alert inflow and the investigation queue stop at 08-04
   (**75** days); suspected deaths stop at 07-11 (**99** days). The queue figure used in §4.4's feasibility
   check (31551) is an **extrapolation** at +242.1/day, not an observation — and at the case lo90 it implies
   45.8% of that pool is genuine unconfirmed Ebola, which is the binding reason lo90 is not lower.
9. **The suspected-death column is ambiguous** (non-monotone, so a periodic count). Stock reading → r ≈
   0.941; flow reading → 0.690–0.807. It is the widest single input to the deaths interval (span 0.251), has
   not been published for 99 days, and its July calibration is now stretched 1.385×.
10. **No in-repo measurement of community-death share, unsafe-burial rate, abscondments, refusals,
    insecure/M23-zone coverage, lab turnaround, DRC contact-follow-up completeness, care-seeking barriers or
    vaccination.** Confirmed by grep across `data/` (0 matches, 0 files). Handled by widening intervals, not
    by shifting medians. This is the largest structural data gap and the reason the deaths low tail (0.167)
    is longer than its high tail (0.117).
11. **Nature of the 07-22 jump is still unresolved.** If it was a definition change folding probable deaths
    into the confirmed total, then current deaths already include probable deaths and r_d is nearer 0.94 —
    which is approximately where the p_m floor binds (§4.4), so the two bounds now nearly coincide.
12. **The Uganda benchmark is coarse and 84 days stale** (as-of 2026-07-28; 07-28 → 10-20 = 3 + 31 + 30 + 20
    = 84 days). With n = 20 it gives only a floor for `p_true`, and it is derived from a treated,
    15/20-imported/screen-detected cohort, so it understates community lethality by an unknown amount. It is
    **nearly binding** this run: the deaths high tail would hit the p_m ≥ 0.100 floor at r_d ≈ 0.940 against
    an adopted hi90 of 0.936.
13. **Stated tests for next week.** (a) If the mirror reaches 10-18 and confirms 9552/4602, take a further
    ~+0.002 on r_d and narrow the deaths 90% width to ~0.278; if it contradicts them, re-derive every level.
    (b) If 10-07/10-08 are still blank next week, treat them as permanent and raise item 4's debit from
    −0.002 to −0.004. (c) If the L=7 cohort CFR falls below ~0.504 while the de-lagged flow CFR stays above
    0.48, two consecutive weeks of downward cohort drift become a trend and the ratio should be raised to
    ~0.732 on full rather than half pass-through. (d) If the no-outcome share falls below ~24% with outcome
    booking still positive, r_A should go to ~0.966 and the oscillation damping on that item should be
    dropped (two consecutive confirmations end the oscillation reading). (e) If a correction/republication
    event finally fires (a 6th row in `outdated_INSP_reports.csv`), restore item 10 to +0.003.

---

## 9. Self-check performed

- **Ranges.** Every row: `reporting_rate` ∈ (0,1] (min 0.398, max 0.936); `underreporting_rate` ∈ [0,1)
  (min 0.064, max 0.602); `underreporting_factor` ≥ 1 (min 1.07, max 2.51). **Pass.**
- **Coherence — the three quantities per metric are the same distribution under the stated transforms, at
  the median and at every one of the 18 bounds**, with the bounds swapped (`underreporting_rate` lo90 =
  1 − `reporting_rate` hi90; `underreporting_factor` hi90 = 1/`reporting_rate` lo90):
  - **DRC cases**, r → 1−r: 0.794→0.206, 0.750→0.250, 0.721→0.279, 0.697→0.303, 0.677→0.323, 0.659→0.341,
    0.642→0.358, 0.626→0.374, 0.611→0.389, **0.596→0.404**, 0.581→0.419, 0.566→0.434, 0.550→0.450,
    0.533→0.467, 0.515→0.485, 0.495→0.505, 0.471→0.529, 0.442→0.558, 0.398→0.602 ✓
    r → 1/r (2 dp): 1.26, 1.33, 1.39, 1.43, 1.48, 1.52, 1.56, 1.60, 1.64, **1.68**, 1.72, 1.77, 1.82, 1.88,
    1.94, 2.02, 2.12, 2.26, 2.51 — each verified by hand in §4.5 ✓
  - **DRC deaths**, r → 1−r: 0.936→0.064, 0.910→0.090, 0.893→0.107, 0.879→0.121, 0.867→0.133, 0.856→0.144,
    0.846→0.154, 0.837→0.163, 0.828→0.172, **0.819→0.181**, 0.806→0.194, 0.793→0.207, 0.780→0.220,
    0.766→0.234, 0.751→0.249, 0.734→0.266, 0.714→0.286, 0.689→0.311, 0.652→0.348 ✓
    r → 1/r (2 dp): 1.07, 1.10, 1.12, 1.14, 1.15, 1.17, 1.18, 1.19, 1.21, **1.22**, 1.24, 1.26, 1.28, 1.31,
    1.33, 1.36, 1.40, 1.45, 1.53 — each verified by hand in §4.5 ✓
  **Pass** (within 2-dp / 3-dp rounding).
- **Ordering** `lo90 ≤ lo80 ≤ lo70 ≤ lo60 ≤ lo50 ≤ lo40 ≤ lo30 ≤ lo20 ≤ lo10 ≤ median ≤ hi10 ≤ … ≤ hi90`
  checked on all 6 rows in each quantity's own orientation. **Pass.**
- **Case/death differences justified from the evidence** — §4.3: the 07-22 sweep is 1.66× deeper in deaths
  than cases and 1.37× more death-heavy internally; the correction machinery recovers deaths and publication
  gaps (10-03 this week) and not mild cases; missing cases are mild survivors outside every measured channel.
  r_d − r_c = 0.223; the interval *shapes* also differ (deaths left-skewed on two bounded channels with a
  p_m-floor cap above, cases symmetric on one unmeasurable parameter). **Pass.**
- **Row count and header.** 6 data rows (1 country × 2 metrics × 3 quantities); header exactly
  `forecast_date,anchor_date,country,metric,quantity,lo90,lo80,lo70,lo60,lo50,lo40,lo30,lo20,lo10,median,hi10,hi20,hi30,hi40,hi50,hi60,hi70,hi80,hi90`;
  **no** `horizon` or `days_from_anchor` column; `country` = `DRC` on every row; rates to 3 dp, factors to
  2 dp; `anchor_date` = 2026-10-18 on every row; `forecast_date` = 2026-10-20. **Pass.**
- **Traceability.** Every CSV value traces to §4.1 (deaths median), §4.2 (cases median) and §4.5 (quantile
  construction, all offsets and reciprocals worked by hand). Every current-outbreak figure traces to
  `data/processed/DRC_numerical_data_daily.csv`,
  `data/processed/DRC_numerical_data_daily_metadata.json`,
  `data/processed/outdated_INSP_reports.csv`,
  `data/processed/uganda/numerical_data_uganda_numerical_values.csv` (benchmark only), or the in-repo prior
  reasoning file. The DRC series in `data/processed/` is the reference for all counts; no other in-repo source
  disagrees with it. No external or remembered outbreak number is used; the only CFR benchmark is derived
  in-repo and labelled in §4.2. **Pass.**
- **No code executed; all arithmetic done by hand and shown inline.** **Pass.**
- **No file overwritten:** `forecasts/underreporting/2026-10-20.csv` and
  `reasoning/2026-10-20_underreporting.md` did not previously exist (glob verified), so no `_v2` suffix was
  required. No other file was created or modified; nothing was committed to git. **Pass.**
- **Safety boundary:** only population-level surveillance aggregates and epidemiological summaries were read;
  no laboratory, diagnostic, sample-handling, clinical-treatment, dosing or experimental-protocol content was
  sought, used, restated or reconstructed. The one file that could plausibly have contained operational
  detail (`README_bdbv2026_mobility_data.md`) was checked at the descriptive level only and not used.
  **Pass.**
