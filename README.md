# Data and code for "Visual Error Saliency and Goal Attainment in Implicit Motor Adaptation"

This folder contains the processed data from all 80 participants and two R scripts. Run the scripts from this folder with Rscript, or open them in RStudio and click Source.

Figure.R makes Figures 2–5 and Extended Data Figure 2-1 and fits the additive model shown in Figure 4. It needs the ggplot2 package. The figures are saved as PDF and PNG files in a new folder called figures.

model_fits.R fits the mixed-effects exponential model to initial learning, computes the deviation from extrapolated learning, and repeats the validation of the extrapolation. It prints how far its results are from the values stored in participant_measures.csv and extrapolation_validation.csv (less than 0.00001°). It then fits the additive model and prints the statistics reported in the paper: G, Sal and c with their 95% confidence intervals, the lack-of-fit tests, the saliency proportion with its bootstrap interval, the check of the coding assumption, and Stouffer's test. It needs the nlme package, which comes with R, and takes a few seconds.

```
Rscript Figure.R
Rscript model_fits.R
```

## Groups and session

There were four groups of 20 participants (P01–P20 in group 1, P21–P40 in group 2, and so on). Groups are named by the target before and after the change, as in the paper.

| group | group_label | experiment |
|---|---|---|
| 1 | Straddle → Hit | 1 |
| 2 | Straddle + Line → Hit + Line | 1 |
| 3 | Hit → Hit + Line | 2 |
| 4 | Hit + Line → Hit | 2 |

Every participant did 250 cycles, and one cycle was one reach to each of the four targets. Cycle numbers start at the beginning of the session, so EC cycle 1 is cycle 31. The phase column codes the session as follows:

- baseline_VF: cycles 1–20, veridical feedback
- baseline_NF: cycles 21–30, no feedback
- initial_learning: cycles 31–150, error clamp
- second_learning: cycles 151–230, error clamp after the change of target representation
- washout_NF: cycles 231–250, no feedback

## Data files

All angles are in degrees.

**cycle_data.csv** has one row per participant and cycle. hand_angle_deg is the baseline-corrected hand angle at peak velocity, averaged over the four reaches of the cycle. Excluded trials (see Data analysis in the paper) were left out of the average. These are the curves in Figures 2 and 3.

**participant_measures.csv** has one row per participant:

| column | measure |
|---|---|
| initial_learning_extent_deg | initial learning extent (mean of cycles 141–150); Figure 5 |
| nlme_a_deg, nlme_k_per_cycle | a and k of the participant's curve h(n) = a(1 − exp(−kn)) from the mixed-effects fit to initial learning (n = EC cycle); the dashed lines in Figures 2B and 3B are the group means of these curves |
| deviation_from_extrapolated_learning_deg | deviation from extrapolated learning (second learning extent minus the extrapolated value for cycles 221–230); Figure 4 |

**extrapolation_validation.csv** holds the prediction errors shown in Extended Data Figure 2-1. Each participant's EC cycles 1 to T were fitted (fit_end_ec_cycle, T = 40 to 90) and the mean of EC cycles 111–120 was predicted. prediction_error_deg is observed minus predicted, cycles_to_first_predicted is 111 − T, and predictor is exponential, power_function or learning_stopped.
