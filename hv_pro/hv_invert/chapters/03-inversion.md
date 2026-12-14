<a name="chapter"></a>
# 03 · Inversion and monitoring

*HV_Pro › HV Invert · Print pp. 22–31*

[← Bounds and model assumptions](02-models.md) · [Contents](../README.md#contents) · [Results and profile transfer →](04-results.md)

Start from a reviewed model setup. Check the objective, selected frequencies and solver before submitting the checked cases. The live display is an intermediate view.

### In this chapter

- [Configure the primary and secondary peak terms](#run-peak-objective)
- [Choose the curve objective and roughness terms](#run-curve-objective)
- [Choose normalized or absolute fit before running](#run-normalization)
- [Set the HVf solver and frequency grid](#run-forward-preferences)
- [Set Phase 1 particle-swarm search](#run-phase-one)
- [Choose Phase 2 refinement and optional polish](#run-refinement)
- [Review checked cases, seeds and worker budget](#run-review-jobs)
- [Start the checked jobs](#run-start-sequential)
- [Use live fit, Vs and convergence together](#run-watch-live)
- [Cancel a run or diagnose an unsuccessful case](#run-recover)

<a name="run-peak-objective"></a>
## Configure the primary and secondary peak terms

**Inversion → Peak → Primary peak / Amplitude constraints / secondary peaks**

The target frequency, its uncertainty in Hz and the peak weight determine how strongly the search tries to place a resonance near the selected primary.

1. In Peak, enter the Station A primary of 16.3094 Hz and inspect its frequency tolerance. Record the value actually used.
2. Review Strict, missing-peak handling and any amplitude constraints. Enable each term deliberately.
3. Inspect the secondary list after importing or syncing picks. For this teaching run, leave the secondary penalties off.

<a href="../images/20-run-peak-objective.png"><img src="../images/20-run-peak-objective.png" width="900" alt="Configure the primary and secondary peak terms. Primary peak settings for Station A. The soft target uses 16.309 Hz at the displayed precision, with a 0.314 Hz frequency tolerance and a peak weight of 50."></a>

*Figure 19 · Primary peak settings for Station A. The soft target uses 16.309 Hz at the displayed precision, with a 0.314 Hz frequency tolerance and a peak weight of 50.*

**Check.** The saved settings specify 16.3094 Hz, a frequency tolerance of 0.3139 Hz and a peak weight of 50. No secondary peak term was active.

The primary frequency term can fit closely even where the modeled peak is too narrow or the shoulders differ from the observations.

> [!NOTE]
> Peak tolerance is specified in hertz. The uncertainty used to score the curve is an amplitude spread at each frequency.

[↑ Chapter 3](#chapter) · [All procedures](../README.md#contents)

<a name="run-curve-objective"></a>
## Choose the curve objective and roughness terms

**Inversion → Curve → Curve settings**

The curve term compares predicted and observed amplitudes at the selected frequencies. Its weight determines the influence of these residuals relative to other terms.

1. In Curve settings set a positive curve weight. The teaching run uses 1 over the entire 8–35 Hz interval.
2. Review synthetic roughness controls, including the region excluded around each peak. Leave optional penalties at the documented run settings.
3. Check any phase-specific multipliers before interpreting a change in the displayed objective.

<a href="../images/21-run-curve-objective.png"><img src="../images/21-run-curve-objective.png" width="900" alt="Choose the curve objective and roughness terms. A curve weight of 1 applies the measured uncertainty across all 148 frequency samples. The selected samples span 8.007–34.92 Hz."></a>

*Figure 20 · A curve weight of 1 applies the measured uncertainty across all 148 frequency samples. The selected samples span 8.007–34.92 Hz.*

**Check.** The worked run specifies curve weight 1 and roughness weight 0. The best model’s objective is 12.80826, of which 12.80803 comes from the curve term.

A zero curve weight disables the full-curve contribution. It can leave a visually poor curve with a favorable score from other terms.

[↑ Chapter 3](#chapter) · [All procedures](../README.md#contents)

<a name="run-normalization"></a>
## Choose normalized or absolute fit before running

**Inversion → Phases → Normalization & output**

Normalization changes the amplitude question being asked. A max-normalized objective compares shapes after each curve is divided by its maximum.

1. In Phases expand Normalization & output. Enable normalization and select max for this example.
2. Use the mean option for mean-scaled comparisons. Clear normalization when the measured and modeled absolute amplitudes are the intended target.
3. Record the normalization and uncertainty convention with each run. Select Generate figures when its optional per-model images are needed.

<a href="../images/22-run-normalization.png"><img src="../images/22-run-normalization.png" width="900" alt="Choose normalized or absolute fit before running. Normalize output is enabled with the max method. This setting establishes the amplitude convention for the configured fit."></a>

*Figure 21 · Normalize output is enabled with the max method. This setting establishes the amplitude convention for the configured fit.*

**Check.** The worked configuration records normalization enabled with method max. The plotted observed and modeled curves are expressed on that scale.

The absolute-amplitude diagnostic shown later is a separate forward evaluation of the retained model. Its amplitude differences did not enter this normalized objective.

**Related** · [Verify what ±σ means](04-results.md#results-sigma-readback)

[↑ Chapter 3](#chapter) · [All procedures](../README.md#contents)

<a name="run-forward-preferences"></a>
## Set the HVf solver and frequency grid

**File → Preferences… → Paths & defaults / Forward model (HVf solver)**

A forward calculation evaluates the H/V response of a candidate layered model. Numerical resolution and the number of observed data points have different meanings.

1. Open File → Preferences… and check the HVf executable. Under Forward model choose Observed frequencies only for the example.
2. Inspect the Rayleigh and Love mode counts and reference k sampling. Adding support frequencies retains every measured frequency in the selected band.
3. Confirm the settings actually used in the saved model and run configuration. Check them again on any exported configuration.

<a href="../images/23-run-forward-preferences.png"><img src="../images/23-run-forward-preferences.png" width="900" alt="Set the HVf solver and frequency grid. The forward solver uses observed frequencies, ten Rayleigh modes, ten Love modes and a reference wavenumber-sample count of 200."></a>

*Figure 22 · The forward solver uses observed frequencies, ten Rayleigh modes, ten Love modes and a reference wavenumber-sample count of 200.*

**Check.** Observed frequencies only is enabled with 10 Rayleigh modes, 10 Love modes and 200 reference k samples. The returned fit uses all 148 measured frequencies.

The retained example used 10 Rayleigh modes, 10 Love modes and a reference k setting of 200. The selected backend recorded successful guarded adaptive integration.

[↑ Chapter 3](#chapter) · [All procedures](../README.md#contents)

<a name="run-phase-one"></a>
## Set Phase 1 particle-swarm search

**Inversion → Phases → Phase 1 — PSO**

The global particle swarm searches the admissible combinations of layer parameters. The seed identifies one realization of that search.

1. In Phases set Search seed, Swarm size and Iterations. The worked example uses seed 42 and a swarm of 12 with a 12-iteration budget.
2. Choose how many diverse starts to retain for refinement. Inspect guided and Vs-prior seeding if those options are used.
3. Check the stall condition and commit any edited seed before opening **Run** plan.

<a href="../images/24-run-phase-one.png"><img src="../images/24-run-phase-one.png" width="900" alt="Set Phase 1 particle-swarm search. The global search starts at seed 42 with twelve particles and a limit of twelve iterations. Two diverse starts are passed to refinement."></a>

*Figure 23 · The global search starts at seed 42 with twelve particles and a limit of twelve iterations. Two diverse starts are passed to refinement.*

**Check.** The saved job records seed 42, 12 particles, a 12-iteration budget and two diverse starts for refinement.

This small budget is suitable for demonstrating the controls. Scientific comparisons should record effective evaluations, stopping conditions and variation across seeds.

> [!NOTE]
> The example search budget is intentionally small. A successful run alone cannot establish fit quality.

[↑ Chapter 3](#chapter) · [All procedures](../README.md#contents)

<a name="run-refinement"></a>
## Choose Phase 2 refinement and optional polish

**Inversion → Phases → Phase 2 — Refinement**

Refinement searches near promising first-phase candidates. Optional Nelder–Mead polish adds a local optimization around a retained starting point.

1. Under Phase 2 — Refinement, keep refinement enabled for the worked example. Set the refine swarm to 5 and the iteration budget to 5.
2. Inspect Tighten fraction and N best. This run retains two candidates. Leave Enable polish off for this bounded example.
3. Inspect the saved phase results. A result folder named phase_2 alone does not prove that polish ran.

<a href="../images/25-run-refinement.png"><img src="../images/25-run-refinement.png" width="900" alt="Choose Phase 2 refinement and optional polish. The teaching run refines each start with five particles and five iterations and retains two models. Local Nelder–Mead polishing is disabled."></a>

*Figure 24 · The teaching run refines each start with five particles and five iterations and retains two models. Local Nelder–Mead polishing is disabled.*

**Check.** Two Phase 2 candidates were retained. Enable polish was off for the worked inversion.

The Refinement field used for a physical transition’s slice check serves a different purpose from Phase 2 of the parameter search.

> [!NOTE]
> The alternative refinement controls were inspected. The worked run does not compare their performance.

[↑ Chapter 3](#chapter) · [All procedures](../README.md#contents)

<a name="run-review-jobs"></a>
## Review checked cases, seeds and worker budget

**Bounds → Model setups. Inversion → Run → Checked model setups / Workers / HPC**

The checked setups and seed repeats define the batch. Select a row to inspect it and use its checkmark to include it.

1. In Bounds verify the checked setup and preparation status. Return to Inversion → **Run**.
2. Confirm Shallow, one seed repeat and two CPUs for the worked example. Additional repeats use consecutive seeds.
3. Review the output folder before launching. Use a new destination for an independent attempt.

<a href="../images/26-run-review-jobs.png"><img src="../images/26-run-review-jobs.png" width="900" alt="Review checked cases, seeds and worker budget. Shallow is the only checked setup. One seed repeat and two CPUs produce one desktop job using two workers."></a>

*Figure 25 · Shallow is the only checked setup. One seed repeat and two CPUs produce one desktop job using two workers.*

**Check.** The queue summary shows one sequential job and two workers. Selecting additional catalogue rows without checking them does not add jobs.

Desktop jobs run sequentially with the worker budget applied to each job. The HPC mode applies to the separate bundle runner.

> [!NOTE]
> Desktop batches run sequentially. The checked setups and seeds in this example do not demonstrate multi-station automation or machine-learning initialization.

[↑ Chapter 3](#chapter) · [All procedures](../README.md#contents)

<a name="run-start-sequential"></a>
## Start the checked jobs

**Inversion → Run → Run inversion**

The **Run** action freezes the effective inputs for the checked batch. The job can initialize before the first candidate appears on the chart.

1. Confirm a writable output location, prepared model, target and valid constraints. Choose **Run** inversion once.
2. Read the active case, phase and progress in **Run** and Console. Follow startup and evaluation messages until the first plotted candidate arrives.
3. On completion, inspect Results and the new run directory. Record the setup, seed, phase and retained model index.

<a href="../images/27-run-start-sequential.png"><img src="../images/27-run-start-sequential.png" width="900" alt="Start the checked jobs. The ready state reconstructed from the saved Station A configuration. Run inversion starts the one listed job with a budget of two workers."></a>

*Figure 26 · The ready state reconstructed from the saved Station A configuration. Run inversion starts the one listed job with a budget of two workers.*

**Check.** Results lists a completed Shallow case at seed 42. Opening its results folder restores both retained Phase 2 candidates.

A completed calculation supplies a result to inspect. The observed fit and numerical checks are assessed separately.

[↑ Chapter 3](#chapter) · [All procedures](../README.md#contents)

<a name="run-watch-live"></a>
## Use live fit, Vs and convergence together

**Inversion → Run → Display. View → Toggle Console → Progress**

Use the H/V, Vs and Convergence views together. They answer different questions about the same active calculation.

1. Set Live plot to Best model or All top models and look for an actual evaluation or iteration frame.
2. Inspect the modeled curve near the primary and on both flanks. Read the matching Vs profile, phase and objective value.
3. Open Convergence to follow the objective history. Use the Console if computation has started but no plotted frame is available yet.

<a href="../images/28-run-watch-live.png"><img src="../images/28-run-watch-live.png" width="900" alt="Use live fit, Vs and convergence together. Live H/V and convergence during a separate two-seed cancellation exercise. The intermediate model covered 26 of 148 bins. The convergence trace records the best objective through four iterations."></a>

*Figure 27 · Live H/V and convergence during a separate two-seed cancellation exercise. The intermediate model covered 26 of 148 bins. The convergence trace records the best objective through four iterations.*

**Check.** The selected objective updates as the search progresses. In the separate live example the convergence chart shows four completed iterations.

The candidate shown during a search can be replaced. Use the retained model’s saved curve for the final fit statement.

> [!NOTE]
> The live traces shown here come from a cancellation exercise. Read the final fit from the retained candidate in Results.

**Related** · [Cancel a run or diagnose an unsuccessful case](03-inversion.md#run-recover)

[↑ Chapter 3](#chapter) · [All procedures](../README.md#contents)

<a name="run-recover"></a>
## Cancel a run or diagnose an unsuccessful case

**Inversion → Run → Cancel. Console → Progress → Cancel run. Console → Problems**

A quiet plot, a failed forward calculation and a cancelled batch leave different evidence.

1. Read Console → Progress and Problems. Check for a current worker, an invalid constraint, an unavailable executable or a refused numerical check.
2. To stop, choose **Cancel** while the job is active. Allow the active evaluation to unwind before reopening its folder.
3. Preserve any completed job. Correct the reported cause and rerun in a new destination if needed. Identify partial or missing cases in the comparison.

<a href="../images/29-run-recover.png"><img src="../images/29-run-recover.png" width="900" alt="Cancel a run or diagnose an unsuccessful case. A separate two-seed batch was cancelled during seed 42. The Cancel control became inactive and the completion record confirmed that seed 43 never started."></a>

*Figure 28 · A separate two-seed batch was cancelled during seed 42. The Cancel control became inactive and the completion record confirmed that seed 43 never started.*

**Check.** In the cancellation example the active case at seed 42 stopped. No completed result or folder was produced for the queued seed 43.

On this Windows host an initialization attempt had a child-output encoding error. Relaunching the isolated application with matching UTF-8 parent and child output restored the progress stream.

> [!NOTE]
> Use completed candidates for model comparison. Preserve messages from interrupted jobs for diagnosis.

[↑ Chapter 3](#chapter) · [All procedures](../README.md#contents)

---

[← Bounds and model assumptions](02-models.md) · [Contents](../README.md#contents) · [Results and profile transfer →](04-results.md)

[Read PDF](../pdf/HV-Invert-Operator-Guide.pdf) · [Download PDF (43 pages)](../pdf/HV-Invert-Operator-Guide.pdf?raw=true)
