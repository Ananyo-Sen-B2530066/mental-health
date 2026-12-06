# Term project: behavioral and EEG changes in children with learning difficulties

**Run first:** [EEG cohort coverage and extraction QC](eeg_cohort_coverage_and_extraction_qc.ipynb). It uses the four saved cohort exports and tells you which children contribute to the EEG results. Then follow the numbered EEG workflow below. **For a presentation without rerunning anything**, open the [executed provenance notebook](eeg_signal_provenance_and_figure_validation.ipynb): it shows the plots, checks the underlying recordings, and explains the PRE imbalance.

## Before running

Keep the original dataset one directory above `analysis/`: `participants.tsv`, `sub-*/`, `stimuli/`, the electrode-location file, and the five workbooks are inputs. Keep the supplied [cohort exports](eeg_cohort_exports/) under `analysis/`. In a Python Jupyter environment, launch `jupyter lab` **from `analysis/`**. For each notebook listed below, use **Restart Kernel and Run All**, then check the indicated output before continuing. No notebook needs variables from a previous notebook’s kernel.

The EEG workflow uses NumPy 2+, pandas 2.2+, SciPy, Matplotlib, MNE and statsmodels. For the behavioral notebooks, also install seaborn and openpyxl (Excel input).

## EEG: run these notebooks in order

| Step | Notebook | What to check before continuing |
|---:|---|---|
| 1 | [Cohort coverage and extraction QC](eeg_cohort_coverage_and_extraction_qc.ipynb) | In [the cohort audit](outputs/eeg_cohort_audit/), confirm 63 included: math control **15**, math experimental **19**, reading control **12**, reading experimental **17**. |
| 2 | [Channel power averaging](eeg_step_01_channel_power_averaging.ipynb) | Inspect [channel-aggregation output](outputs/eeg_aggregation_step1/). This summarizes the channel exports; step 3 uses those **original channel exports**, not the averages. |
| 3 | [Regional power mapping](eeg_step_02_regional_power_mapping.ipynb) | Apply the [channel-to-region mapping](eeg_channel_to_region_mapping.csv). The [regional power table](eeg_roi_step2_outputs/eeg_roi_power_long.csv) should contain **8,000 rows**. This is the input for the group results and figures. |
| 4 | [Power distribution audit](eeg_step_03a_power_distribution_audit.ipynb) | Generate the [extreme-value flags](eeg_step3A_distribution_audit_outputs/eeg_power_extreme_flags.csv) needed by step 5. |
| 5 | [Extreme power investigation](eeg_step_03b_extreme_power_investigation.ipynb) | Trace flagged regional values back to contributing channels. A flag identifies a recording to inspect, not a participant to delete. |
| 6 | [Extreme power sensitivity](eeg_step_03c_extreme_power_sensitivity.ipynb) | Compare PRE–POST changes and pair counts with and without flagged observations in the [sensitivity outputs](eeg_step3C_absolute_power_evaluation_outputs/). |
| 7 | [Group and session statistics](eeg_group_and_session_statistics.ipynb) | Inspect within-group paired changes separately from experimental-versus-control change tests, including Holm-adjusted p-values. |
| 8 | [Statistical contrasts and effect sizes](eeg_statistical_contrasts_and_effect_sizes.ipynb) | Read the [finalization summary](eeg_roi_step2_outputs/eeg_phase2_review_fixed_outputs/phase2_finalization_audit_summary.json). Matched math-versus-reading contrasts are **not estimable**: these are different children. |
| 9 | [Figure 1: baseline relative power](figure_01_baseline_relative_power.ipynb) | Resting-state PRE and POST means for math and reading. |
| 10 | [Figure 2: activity relative power](figure_02_activity_relative_power.ipynb) | Compare Math Activity 1, Math Activity 2 and Reading Activity. Look at the starting values as well as the POST endpoints. |
| 11 | [Figure 3: relative power change](figure_03_relative_power_change.ipynb) | Inspect participant-level POST minus PRE differences alongside group summaries. |
| 12 | [Figure 4: log absolute power](figure_04_log_absolute_power.ipynb) | Compare the absolute-power results with the relative-power figures. All four figure sets are under [phase3_figures/](phase3_figures/). |
| 13 | [Signal provenance and figure validation](eeg_signal_provenance_and_figure_validation.ipynb) | **Final check:** independently reproduce **1,500 means and their participant counts** across Figures 1–4 from the recordings. Run this after the figure notebooks when rebuilding; it reads their saved summaries. |

## Behavioral and event analyses: a separate track

These answer different questions from the EEG power figures. They can be reviewed independently. For a project walkthrough, use this order:

1. [Psychometric PRE–POST analysis](psychometric_pre_post_analysis.ipynb) — start with the workbook scores for all 76 children. Inspect within-group change and the between-group comparison in [results/eda/](results/eda/). The [Python script](psychometric_pre_post_analysis.py) is an alternative entry point, not a second required step.
2. [Math event timing and response times](math_event_timing_and_response_times.ipynb) — check operation–answer pairing and use the balanced participant summaries for PRE–POST comparisons. Use [results/events_math_corrected/](results/events_math_corrected/) for this notebook’s results.
3. [Reading event timing and speed](reading_event_timing_and_speed.ipynb) — inspect reading-phase durations and passage assignments in [results/events_reading/](results/events_reading/). Speed estimates depend on the [passage word counts](reading_metadata/reading_text_word_count_metadata.csv); they remain provisional until manually verified.

## Raw extraction and optional notebooks

- **If rebuilding a cohort export:** use [math control extraction](math_control_eeg_extraction.ipynb), [reading control extraction](reading_control_eeg_extraction.ipynb), or [reading experimental extraction](reading_experimental_eeg_extraction.ipynb) for that cohort, then restart at EEG step 1. These notebooks write cohort files. The reading-control notebook also contains a single-subject demonstration configured for `Rc15`, whose recordings are incomplete. There is **no separately configured math-experimental extraction notebook** in this submission: use its saved export for the four-cohort workflow. Step 13 checks that cohort against its raw recordings too.
- **To inspect individual recordings:** use the [EEGLAB recording viewer](eeg_recording_viewer.ipynb) or the [reading baseline/activity walkthrough](legacy_reading_baseline_and_activity_viewer.ipynb). The [exploratory EEG pipeline](eeg_dataset_exploration.ipynb) has its own preprocessing and pilot settings; its outputs are separate from the numbered workflow.
- **To inspect table similarity:** use the [EEG and psychometric table audit](eeg_and_psychometric_table_integrity_audit.ipynb). The [saved audit](table_integrity_audit_outputs/) describes the pre-reorganization snapshot: its `Results/` paths refer to today’s `eeg_cohort_exports/`. Similarity flags alone do not establish duplication of an EEG signal.

## Current progress and interpretation

The four EEG figure sets have been generated and checked against the recordings. All 63 plotted participants have readable PRE and POST runs for every required condition. One additional participant (`Mc21`) has readable signals but missing required metadata. Its PRE Math Activity 1 signal is identical to `Me17`’s under a different source label. Only `Me17` was plotted; double counting does not explain Figure 2.

The experimental PRE gap is already present in the recordings and is concentrated in a range of original source IDs. The audit establishes where the pattern appears, not why it occurred. Resolving its cause and the duplicate’s ownership requires source provenance. The reported behavioral between-group comparisons of change were not significant (math *p* = 0.3772; reading *p* = 0.5030). Neither convergence in the EEG plots nor change within a group establishes an intervention effect.

## Dataset Reference

Corona-González, C. E., Stefano-Ramos, C. R. D., Rosado-Aíza, J. P.,
Ibarra-Zarate, D. I., Gómez-Velázquez, F. R., & Alonso-Valerdi, L. M.
(2026). *Dataset of psychophysiological data from children with learning
difficulties who strengthen reading and math skills through assistive
technology* (Version 1.0.0) \[Data set\]. NEMAR.
https://doi.org/10.82901/nemar.on006260

Dataset page: https://nemar.org/dataset/on006260

Associated paper: *Enhancing learning skills in children by using
assistive technology: A psychophysiological database.*
https://pmc.ncbi.nlm.nih.gov/articles/PMC12522821/
