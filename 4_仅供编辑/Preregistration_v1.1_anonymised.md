<!-- REVIEW-ONLY COPY -->
> **Anonymised copy of the frozen preregistration (v1.1), supplied for double-anonymised review only.**
> It is identical to the registered file except for one line: the author line (line 4) is replaced by "[withheld for anonymised review]".
> The registered original (Open Science Framework, submitted 10 November 2026) and its checksum are available to the editor on the title page.
> The heading below still reads "FREEZE-READY v1.1 (not yet registered)" because the file was frozen and uploaded unchanged: the heading describes the file as it was written immediately before registration, and the same file, with that heading, is the registered version.

# OSF Preregistration — FREEZE-READY v1.1 (not yet registered)

**Title:** How much extreme-weather load-forecasting skill survives operational evaluation? Evidence from 40 US balancing authorities
**Authors:** [withheld for anonymised review]
**Template:** OSF Preregistration, secondary-data variant. **Version:** 1.1, 2026-11-09 (PT); changes vs v1.0 in `prereg/deviations.md` (pre-registration, dev-only).
**Freeze procedure:** (1) commit this file; (2) run `sha256sum -c prereg/MANIFEST.sha256` (hashes of every frozen script/data-definition file);
(3) upload `prereg.md`, `MANIFEST.sha256` and the commit hash to OSF and register; (4) only then run any confirmatory script. Any later change
goes to `prereg/deviations.md`.

## 0. Prior data contact — honest disclosure
- All data are public and downloaded: EIA-930 2015-07 … 2026-11; ERA5 point series 2015-07 … 2026-11; HRRR 2 m temperature backfill
  da00 + f00 analyses 2020-12-03 … 2026-11-08 and da12 2018-07-14 … 2020-12-02 (`nwp/backfill/README.md`). The authors have seen the data.
- **No confirmatory model has been fit or scored.** For da00/anl only coverage counts (hours present, lead ranges) were computed.
- **Pilot (excluded):** PJM winter 2022/23 incl. Winter Storm Elliott (`proto/README.md`): optimism gap ≈ 20 pp cov90. PJM winter 2022/23 is
  excluded from every confirmatory analysis. Descriptive HRRR-vs-ERA5 temperature errors for Uri, Elliott and Jan-2024 were computed (`nwp/`);
  no load-model results exist for those BA-events.
- **Development:** model specification and calibration rule were chosen on pre-confirmatory folds only (local dates < 2020-12-01;
  `proto/dev_model/README.md`; improvement round log `proto/dev_model/round3/LOG.md`). The dev results show coverage loss when ERA5-calibrated intervals are fed forecast weather (0.888 → 0.844 all
  hours; 0.829 → 0.785 event hours), so the direction of H2 is partly anticipated from dev data; magnitudes on test seasons are unknown.
- **Closest prior work** (found 2026-11-09, grey literature): Cardinal Grid Notes 3–4 (Zenodo 10.5281/zenodo.23327589, .23327591) and WS-ACI
  (10.5281/zenodo.23457556); see `lit/novelty.md`. Our contribution is the factorial decomposition, the audit and the load-shed-censored windows.

## 1. Hypotheses
Cell = weather W ∈ {ERA5, NWP} × split S ∈ {CHR, RETRO} × window M ∈ {AGG, EVT}. Operational cell (NWP, CHR, EVT); all-shortcuts cell
(ERA5, RETRO, AGG). **W = NWP means NWP inputs at test time *and* conformal scores computed with NWP inputs in the calibration data
("consistent pipeline", primary).** A secondary arm NWP-naive (ERA5-calibrated, NWP at test) is reported for every cell.
- **H1 (optimism gap).** OG = cov90(ERA5,RETRO,AGG) − cov90(NWP,CHR,EVT) ≥ 10 pp, 95 % cluster-bootstrap CI excludes 0.
- **H2 (weather).** Under CHR and EVT, cov90(NWP) − cov90(ERA5) ≤ −5 pp (CI excludes 0) *or* pinball ratio NWP/ERA5 ≥ 1.10.
- **H3 (window).** Under (NWP, CHR): cov90(EVT) − cov90(AGG) ≤ −5 pp.
- **H4 (interaction).** [(RETRO−CHR)|NWP − (RETRO−CHR)|ERA5] on event-window cov90 ≠ 0 (two-sided).
- **H5 (rank reversal).** Ranking of calibrators (§5) by event-window pinball under the all-shortcuts cell vs the operational cell: median
  Kendall τ across BA-events < 0.5 and top-ranked calibrator differs in ≥ 30 % of BA-events.
- **H6 (heterogeneity).** OG larger for cold than heat; increases with severity (moderators: kind, severity degree-days, BA mean load, HRRR
  temperature MAE in window).
- **H7 (audit).** Among audited papers with a determinable code, ≥ 50 % use observed/reanalysis test-time weather *or* a non-chronological /
  event-holdout split, without an ex-ante arm. The share of papers whose evaluation design is not determinable from the full text is reported
  as a co-primary descriptive outcome.
Smallest effect of interest: 5 pp coverage; 10 % relative pinball.

## 2. Data
- **Load:** EIA-930 six-month bulk files; raw "Demand (MW)" primary, "Adjusted" sensitivity; operator "Demand Forecast (MW)" as anchor
  (operator comparisons use hours with 0.5 < DF/D < 2).
- **BAs (frozen, `scripts/02_ba_quality.py` → `data/ba_quality.csv`):** 40 usable BAs: PJM MISO ERCO SOCO CISO TVA NYIS FPL ISNE DUK CPLE BPAT
  PACE PSCO NEVP LGEE AZPS SRP SC LDWP SCEG AECI TEC PGE PACW FMPP IPCO PNM TEPC JEA AVA NWMT SCL WALC EPE GCPD CPLW TPWR TIDC TAL.
  SWPP (flat-run flag) is **excluded** from confirmatory analysis and used only as a sensitivity.
- **Weather points:** `data/ba_points.csv` (115 points, metro-population weights), frozen.
- **ERA5:** Open-Meteo archive `models=era5`, hourly 2 m temperature, BA-weighted.
- **NWP (confirmatory ex-ante, rule da00):** HRRR 2 m TMP, 00Z cycle of UTC day D−1, leads f24–f47 for valid hours 00–23Z of D, nearest grid
  point. Coverage 51,997/52,008 h (missing: 2020-12-03 13–23Z only). Lead ranges verified (24–47).
  *Timing caveat:* local evening hours of local day D fall on UTC D+1 and come from the D 00Z cycle (issued ≈ evening of local D−1), later than
  a D−1-morning operator issuance → the ex-ante arm is slightly optimistic and the weather gap is a lower bound.
- **NWP for calibration scores:** da00 where available; before 2020-12-03, **da12** (12Z of D−1, leads f12–f35; HRRRv3 has no f24–f47).
  This affects only the calibration year of the first winter (2020/21) and first summer (2021: calibration Jun 2020–May 2021 mixes da12/da00).
- **Decomposition arm:** HRRR f00 analyses (100 % coverage) as ex-post input on the HRRR grid (forecast error vs representativeness).
- **GFS:** not available on AWS before 2021-01-01; no pre-2021 GFS arm. Optional robustness arm 2021+ only (same da00 rule), not confirmatory.
- Open-Meteo Historical Forecast API is not used (near-analysis stitching).

## 3. Events, exclusions, confirmatory set
- **Events (frozen, `scripts/06_events.py` → `events/events.csv`):** daily mean BA temperature on the local standard-time day (offset
  round(mean lon/15)); cold (heat) day ≤ 2.5th (≥ 97.5th) percentile of 2019–2026 daily means; ≥ 2 consecutive days, single-day gaps merged.
  1,403 BA-events (698 cold, 705 heat). Windows are defined from exogenous ERA5 only (forecaster's dilemma, Lerch et al. 2017).
  Sensitivity: 1st/99th percentiles; windows ±1 day.
- **Load-shed exclusion (frozen, `data/load_shed_exclusions.csv`, verified against FERC–NERC staff reports on Uri (Nov 2021) and Elliott
  (Oct 2023), local copies `lit/reports/`).** Rule: a BA-day is excluded from load-level scoring if documented firm load shed ≥ 0.5 % of the BA's
  mean load; excluded = affected local days + the following day.
  | BA | event | firm shed (max MW) | excluded local days |
  |---|---|---|---|
  | ERCO | Uri | 20,000 | 2021-02-15 … 02-18 |
  | MISO | Uri | 1,400 | 2021-02-15 … 02-17 |
  | (SWPP) | Uri | 2,718 | 2021-02-15 … 02-17 (SWPP not in confirmatory set) |
  | TVA | Elliott | ≈ 3,200 | 2022-12-23 … 12-25 |
  | DUK | Elliott | 1,000 | 2022-12-24 … 12-25 |
  | CPLE | Elliott | 961 | 2022-12-24 … 12-25 |
  | LGEE | Elliott | 317 | 2022-12-23 … 12-24 |
  | SCEG | Elliott | 94.7 | 2022-12-24 … 12-25 |
  | SC | Elliott | 86.4 | 2022-12-24 … 12-25 |
  SWPP 29 MW on 2022-12-22 is below threshold (not excluded). CISO 2020-08-14…16 (dev period) excluded from dev scoring.
  Sensitivity: keep excluded days and score against EIA-930 demand as reported.
- **Confirmatory set:** BA-events of the 40 BAs inside test seasons winter (Dec–Feb) 2020/21 … 2025/26 and summer (Jun–Aug) 2021 … 2026;
  winter 2020/21 starts 2020-12-04 (first local day with complete da00); hours lacking da00 are dropped; PJM winter 2022/23 excluded;
  BA-events with < 24 scored hours dropped.

## 4. Forecast model (frozen v1.1; chosen on dev folds only, `scripts/16_dev_model_v3.py`, model `lgb_mix`, variant `ens_nobias`)
Day-ahead for local day D; information set: load through 06:00 local of D−1; weather per §2.
- **Target:** y / L, L = mean load over local days D−8 … D−2; predictions × L.
- **Features:** hour, weekday, day-of-year, month; US federal holidays (observed), day after Thanksgiving, 24/26/31 Dec, Christmas-week flag;
  T, T², T lags 1/2/3/24 h, 24/48/72-h rolling means, EWMs α = 0.9/0.97/0.99, HDD/CDD (18 °C) 48-h means, target-day mean/max/min T,
  mean T of D−1 and D−2; fold-specific beyond-support degrees max(0, p2 − T), max(0, T − p98) (hourly and daily-mean; p2/p98 = training
  ERA5 hourly percentiles); load (÷L): same hour D−2, same hour D−7, mean 00–06 local of D−1, mean and max of D−2.
- **M1 = LightGBM quantile + ridge ensemble.** LightGBM one model per quantile (19 quantiles 0.05 … 0.95; lr 0.05, num_leaves 31,
  min_child_samples 50, 800 trees, subsample 0.8/freq 1, colsample 0.9), unweighted, quantiles sorted. **Training inputs: NWP temperature
  where available (da12 before 2020-12-03, da00 after), ERA5 elsewhere** ("mixed"). The same fitted model is used in every cell; cells differ
  only in test/calibration inputs, split and window.
  Ridge (α = 1, standardised): R1 = Tao-vanilla design (hour×weekday, month, T/T²/T³ × hour and × month) + recency + holidays + load lags;
  R2 = R1 + 48/72-h means, D−2 mean T, HDD/CDD 48 h (+ squares); R3 = R2 + beyond-support terms (+ squares). Ridge trained on ERA5.
  Per BA and test season, the ridge design k ∈ {R1,R2,R3} and weight w ∈ {0, 0.1, …, 0.6} minimise MAPE of (1−w)·q50 + w·ridge on
  calibration half A; all 19 LightGBM quantiles are shifted by w·(ridge − q50).
- **M2 (benchmark):** the selected ridge alone, interval from residual 5/95 % quantiles of calibration half A.
- Not used (tested on dev, rejected): quantile-level bias offsets, extreme-day sample weights, lagged MOS of HRRR, regime-dependent weights,
  33-km neighbourhood-mean HRRR, linear-leaf trees.
- Dev performance (not a hypothesis): ex-ante event MAPE 4.66 % vs operator 5.03 % (pooled), median model/operator ratio 1.13, model ≤ operator
  in 40 % of BA-seasons; event-day peak error −2.3 %; cov90 0.889 when calibration uses NWP inputs.

## 5. Calibrators
C1 (primary) **same-season split CQR**: calibration data = same-season months (Dec–Feb or Jun–Aug) of the calibration period, split by ISO-week parity: even weeks = half A (ridge choice and ensemble weight, §4), odd weeks = half B (conformal scores);
C1n normalised CQR (score ÷ (q95 − q05)); C0 raw quantiles; C2 temperature-binned Mondrian CQR; C3 ACI (Gibbs & Candès 2021, γ = 0.005);
C4 SPCI (Xu & Xie 2023); C5 EnbPI (Xu & Xie 2021); C6 GPD tail (POT above the 90th percentile of calibration scores).
Calibration data always obey the split rule and the weather-source rule of §1.

## 6. Splits
- **CHR:** for each test season starting at date a: proper-train = 2015-07-01 … a − 365 d; calibration = the 365 days before a (C1 uses its
  same-season months). Identical to the dev folds.
- **RETRO:** leave-season-out: train on all other data 2015-07 … 2026-10 incl. future seasons, ±7-day buffer; calibration = random 20 % of
  non-test days restricted to the same season months (seed 0), split into halves A/B by ISO-week parity as in C1.
- Sensitivity: random-day 80/20; leave-one-event-out.

## 7. Metrics
Primary cov90. Secondary: mean pinball over 19 quantiles (% of mean load), Winkler score, width, threshold-weighted CRPS (upper tail),
daily-peak error %, point MAPE vs operator DF. Windows: AGG = whole test season; EVT = union of event days (after exclusions).

## 8. Analysis
Unit = BA-event × cell; pooled = hour-weighted means. Two-stage cluster bootstrap (episodes, then BAs; 2,000 reps; seed 20261109).
H4 interaction contrast; H6 linear mixed model with random intercepts for BA and episode. Holm across H1–H6. Supplementary table of every
cell × BA-event. Missing hours dropped; counts reported.

## 9. Literature audit (H7) — `lit/audit/`
- Corpus (frozen list `lit/audit/coded.csv`): OpenAlex title/abstract queries + Crossref; filter + manual screen; 231 screened, **148 included**,
  every DOI resolved at Crossref/DataCite on 2026-11-09. Additional Scopus/WoS/IEEE search by the authors is allowed **only** before coding
  starts and with the same inclusion rule (load/demand forecasting of electricity, extreme-weather focus, quantitative evaluation); added
  papers are logged.
- Codebook `lit/audit/codebook.md` (weather_test_input, split_type, event_window_metric, probabilistic, multi_system, day_ahead, evidence).
- Coding: first coder = machine-assisted pass (done; 101 of 148 abstract-only, mostly `unclear`) followed by full-text human coding by
  coder 1; independent coder 2 on the 30-paper random subset (`second_coder_flag`, seed 20261109); Cohen's κ per variable; disagreements
  resolved by discussion. H7 is tested only on the final human codes.

## 10. Deviations
Logged in `prereg/deviations.md` with date and reason; reported in the paper.
