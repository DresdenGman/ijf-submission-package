# Figure captions (supplied separately, as the IJF Guide for Authors asks)

Colour: online only. The figures use a palette chosen to stay distinguishable for readers with colour-vision deficiency; in Figure 1a the split is also encoded by marker fill.

**Figure 1.** What the evaluation choices change, primary calibrator C1. (a) 90% interval coverage of the eight cells of the 2 × 2 × 2 design, hour-weighted over 1,029 events, with 95% two-stage cluster-bootstrap intervals; colour gives the weather input and fill the split. The optimism gap (H1) is the all-shortcuts cell (ERA5, retrospective split, whole season) minus the operational cell (NWP, chronological split, event window). (b) Shapley decomposition of the coverage gap into the three evaluation choices, with 95% intervals and shares of the total: the scoring window dominates. (c) The same decomposition of the hour-weighted pinball-loss gap (operational minus all-shortcuts, percentage points of load): the weather input dominates. Panels (b) and (c) are exploratory (post hoc).
File: `figures/Figure1.pdf` (vector PDF, fonts embedded)

**Figure 2.** Cost of forecast weather (H2): event-window pinball-loss ratio of NWP to ERA5 under the chronological split, log scale, with 95% intervals. The registered estimate is followed by every re-estimate reported in the paper, grouped by status; the dashed line is the registered 1.10 threshold. The shaded band spans the seven refit or reweighted re-estimates (1.17–1.28). The registered estimate and the rescoring of the frozen models on adjusted demand lie just above it; of the three ridge diagnostics (Online Supplement, Table S10), the clipped and ridge-free variants lie inside it and the unclipped variant with (k, w) fixed lies far above it.
File: `figures/Figure2.pdf` (vector PDF, fonts embedded)

**Figure 3.** Ranking instability (H5) for the eight calibrators ranked by event-level pinball loss. (a) Share of events whose top-ranked calibrator differs between the two designs and (b) median per-event Kendall τ between the two rankings, with 95% intervals, for the registered full-design contrast, the three one-factor contrasts from the operational cell and the near-null benchmark (ERA5 against the HRRR analysis field); all but the first are exploratory (post hoc). Dashed lines are the registered bars.
File: `figures/Figure3.pdf` (vector PDF, fonts embedded)
