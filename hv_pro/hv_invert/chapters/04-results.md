<a name="chapter"></a>
# 04 · Results and profile transfer

*HV_Pro › HV Invert · Print pp. 32–40*

[← Inversion and monitoring](03-inversion.md) · [Contents](../README.md#contents) · [Fit comparison, transfer recipe and glossary →](05-reference.md)

Open a completed calculation. Keep the observation, objective and candidate identity together when comparing fit, reading site parameters or transferring a profile.

### In this chapter

- [Inspect rankings and choose a comparison group](#results-rank-group)
- [Inspect individual curves and the Vs ensemble](#results-show-models)
- [Verify what ±σ means](#results-sigma-readback)
- [Recompute site parameters for the best-ranked profile](#results-site-parameters)
- [Export a calculation bundle with Save config](#run-save-config)
- [Restore input project/bundle settings and any packaged results](#results-reopen-project)
- [Reopen completed or partial results from disk](#results-reopen-folder)
- [Return to the Hub and refresh project evidence](#hub-invert-refresh)
- [Transfer one retained profile into HV Strip](#results-strip-handoff)

<a name="results-rank-group"></a>
## Inspect rankings and choose a comparison group

**Results → Comparison group / Rankings**

Compare candidates that share a target, objective and compatible calculation settings. Ranking is meaningful within the selected comparison group.

1. Open Results and choose the intended comparison group. Identify the setup, range, structure, seed and retained phase.
2. Inspect Best misfit, coverage and refinement information where saved. Select a candidate by its case and model index as well as its displayed rank.
3. For an existing comparison, open the parent folder of the run directories. Check group membership before comparing visible curves.

<a href="../images/30-results-rank-group.png"><img src="../images/30-results-rank-group.png" width="900" alt="Inspect rankings and choose a comparison group. A separate saved field comparison groups two compatible setups near 4.73 Hz. Station A belongs to a different group."></a>

*Figure 29 · A separate saved field comparison groups two compatible setups near 4.73 Hz. Station A belongs to a different group.*

**Check.** The stored comparison contains two setups and 12 candidate models at a 4.7285 Hz target. The fresh Station A calculation has one setup and two candidates.

The separate saved field example contains Shallow and Medium Shallow cases. Its 4.73 Hz target belongs to another observation and has its own group.

> [!NOTE]
> The saved two-setup example uses a different target and objective. Keep it separate from Station A.

**Related** · [Inspect individual curves and the Vs ensemble](04-results.md#results-show-models)

[↑ Chapter 4](#chapter) · [All procedures](../README.md#contents)

<a name="results-show-models"></a>
## Inspect individual curves and the Vs ensemble

**Results → Layers / properties…. Layers tree and Properties**

Visibility selects which saved curves and profiles are drawn. The underlying candidate files preserve their scientific values.

1. Use the Results layer controls to show a candidate or hide an overlay. Match the curve color with its Vs profile.
2. Inspect Best visible and the selected comparison group. A visibility change can change the visible summary.
3. Where applicable, inspect the median profile alongside the individual profiles. A structural transition may lack a meaningful row-wise median.

<a href="../images/31-results-show-models.png"><img src="../images/31-results-show-models.png" width="900" alt="Inspect individual curves and the Vs ensemble. Rank 1 is hidden under H/V Curves while both Vs profiles remain visible. The displayed fit status switches to the surviving H/V curve, with 29 of 148 samples inside the envelope."></a>

*Figure 30 · Rank 1 is hidden under H/V Curves while both Vs profiles remain visible. The displayed fit status switches to the surviving H/V curve, with 29 of 148 samples inside the envelope.*

**Check.** Hiding rank 1 changes the visible H/V coverage from 31/148 to 29/148. Restoring rank 1 returns the original count.

Compare the lower-velocity layers and the half-space jump at fixed axis limits. State the identity of the candidate used in any subsequent calculation.

[↑ Chapter 4](#chapter) · [All procedures](../README.md#contents)

<a name="results-sigma-readback"></a>
## Verify what ±σ means

**Inversion live-fit or Results saved-fit badge. Results summary**

The uncertainty count tests amplitudes at individual frequencies. It gives no probability that a particular subsurface model is correct.

1. Read the configured fit badge and identify the source of σ. Here the source is the saved station amplitude spread, scaled by 1.
2. On the saved grid, subtract the observed value from the prediction and divide by σ at each frequency. Count samples with an absolute residual of at most 1.
3. Report the count together with the normalization, target band and largest discrepancies. A missing uncertainty source yields unavailable.

<a href="../images/32-results-sigma-readback.png"><img src="../images/32-results-sigma-readback.png" width="900" alt="Verify what ±σ means. The retained model covers 31 of 148 measured bins in the normalized fit. The same candidate covers 10 of 148 on a separate fixed-model absolute-amplitude evaluation."></a>

*Figure 31 · The retained model covers 31 of 148 measured bins in the normalized fit. The same candidate covers 10 of 148 on a separate fixed-model absolute-amplitude evaluation.*

**Check.** The normalized rank-1 curve lies inside ±σ at 31 of 148 frequencies and below it at 117. The full-band RMS discrepancy is 3.58 σ.

The fresh run fits the primary at approximately 16.309 Hz. Its prediction is below the lower envelope at 117 frequencies. The original 48-point saved example lacks measured σ and cannot support an observed coverage claim.

**Related** · [Fit comparison](05-reference.md#fit-comparison)

[↑ Chapter 4](#chapter) · [All procedures](../README.md#contents)

<a name="results-site-parameters"></a>
## Recompute site parameters for the best-ranked profile

**Phase 3 → Site parameters → Recompute**

Phase 3 derives site parameters from the best-ranked profile in the active result context. Identify that model before quoting any value.

1. Open Phase 3 and choose Recompute. Read Vs30, H800, Z1.0, Z2.5 and the displayed site class where available.
2. Verify Vs30 as 30 m divided by the summed shear-wave travel time through the upper 30 m. Use the half-space velocity for any remaining thickness below its top.
3. For threshold depths, confirm that a modeled layer reaches the specified velocity. Read the unavailable symbol as missing information.

<a href="../images/33-results-site-parameters.png"><img src="../images/33-results-site-parameters.png" width="734" alt="Recompute site parameters for the best-ranked profile. Phase 3 recomputed Vs30 of 685.2 m/s and H800 of 4.0 m for the top-ranked candidate. The model never reaches 1.0 or 2.5 km/s."></a>

*Figure 32 · Phase 3 recomputed Vs30 of 685.2 m/s and H800 of 4.0 m for the top-ranked candidate. The model never reaches 1.0 or 2.5 km/s.*

**Check.** The selected model gives Vs30 of 685.2 m/s and H800 of 4.0 m. Dashes appear for Z1.0 and Z2.5 because the modeled velocities never reach those thresholds.

The shallow profile’s half-space begins at about 4.01 m. Much of its calculated Vs30 therefore depends on the modeled rock velocity.

[↑ Chapter 4](#chapter) · [All procedures](../README.md#contents)

<a name="run-save-config"></a>
## Export a calculation bundle with Save config

**Inversion → Run → Save config…**

Save config… produces the portable inputs for a calculation. Archive completed candidate outputs separately when the recipient needs to inspect the results.

1. Open Inversion → **Run**, choose Save config… and select an empty destination.
2. Check for hpc_config.json and the Model folder. Inspect the observed curve, applicable bounds, priors and model setup records.
3. Reopen the bundle in a clean workbench. Compare seed, band, peak, normalization, forward settings and bounds against the actual producing job.

<a href="../images/34-run-save-config.png"><img src="../images/34-run-save-config.png" width="900" alt="Export a calculation bundle with Save config. Save config… writes the model inputs and run configuration. The completed candidates are stored in the producing run folder."></a>

*Figure 33 · Save config… writes the model inputs and run configuration. The completed candidates are stored in the producing run folder.*

**Check.** The input folder contains hpc_config.json and Model. In the example it restores 148 frequencies, max normalization and the station peak.

The exported configuration and the desktop solver can obtain forward preferences through different paths. Compare the values directly before treating the bundle as a reproduction recipe.

**Related** · [Restore input project/bundle settings and any packaged results](04-results.md#results-reopen-project)

[↑ Chapter 4](#chapter) · [All procedures](../README.md#contents)

<a name="results-reopen-project"></a>
## Restore input project/bundle settings and any packaged results

**File → Open project folder… or Results → Load project folder…**

A project bundle can restore the target, parameterization and run settings in a fresh workbench.

1. Choose File → **Open project** folder… or Results → Load project folder…. Select the folder containing hpc_config.json.
2. Open Data and confirm the observation and fitting band. In Inversion, check the primary, normalization and search settings.
3. Inspect Results. Candidates are available only if compatible output files accompany the bundle.

<a href="../images/35-results-reopen-project.png"><img src="../images/35-results-reopen-project.png" width="484" alt="Restore input project/bundle settings and any packaged results. Opening the input bundle restores the target and controls. The displayed frequency is rounded to three decimal places."></a>

*Figure 34 · Opening the input bundle restores the target and controls. The displayed frequency is rounded to three decimal places.*

**Check.** A clean workbench recovers the selected band, measured uncertainty and 16.3094 Hz primary. No ranked models appear when the folder contains only inputs.

Packaging a directory as a ZIP changes how it is transported. Extract it before using the folder picker.

[↑ Chapter 4](#chapter) · [All procedures](../README.md#contents)

<a name="results-reopen-folder"></a>
## Reopen completed or partial results from disk

**File → Open results folder… or Results → Open results folder… / Reload current run**

Use the results-folder route to inspect completed models without repeating the inversion.

1. Choose File → Open results folder… and select the run directory or a supported parent comparison directory.
2. Check the retained ranks, setup identity, phase, model layers and fit reference. Use Reload current run to read the folder again.
3. If the observation overlay is absent, restore the matching target from the appropriate input. Identify older results whose uncertainty is unavailable.

<a href="../images/36-results-reopen-folder.png"><img src="../images/36-results-reopen-folder.png" width="900" alt="Reopen completed or partial results from disk. The fresh case reports 31/148 within ±σ. The earlier result reports Unavailable because the stored target lacks measured uncertainty."></a>

*Figure 35 · The fresh case reports 31/148 within ±σ. The earlier result reports Unavailable because the stored target lacks measured uncertainty.*

**Check.** Opening the completed example recovers two candidates. Rank 1 has objective 12.80826 and a rock interface at 4.00675 m.

The earlier Station A example uses 48 samples through 49.592 Hz and an absolute-amplitude objective. The fresh example uses 148 measured samples with max normalization. Keep these comparisons separate.

[↑ Chapter 4](#chapter) · [All procedures](../README.md#contents)

<a name="hub-invert-refresh"></a>
## Return to the Hub and refresh project evidence

**HV Hub → HV Invert → Open HV Invert / Refresh**

Hub shows project-level observations and the presence of inversion directories. Detailed rankings are inspected inside HV Invert.

1. Return to the active project in HV Hub and choose **Refresh**.
2. Inspect the Combined H/V entry and inversion summary. Verify that the expected combined observation is still available.
3. To inspect a particular calculation, open HV Invert and choose its saved results folder explicitly.

<a href="../images/37-hub-invert-refresh.png"><img src="../images/37-hub-invert-refresh.png" width="900" alt="Return to the Hub and refresh project evidence. After Refresh, the Combined row still reports two stations and its curve file remains ready."></a>

*Figure 36 · After Refresh, the Combined row still reports two stations and its curve file remains ready.*

**Check.** In the teaching project, **Refresh** leaves one two-station Combined observation available. Runs stored in a separate output folder can be opened directly from HV Invert.

The Hub directory count depends on where the inversion was saved. An external results directory can be readable in the workbench even when the copied Hub project lists zero runs.

[↑ Chapter 4](#chapter) · [All procedures](../README.md#contents)

<a name="results-strip-handoff"></a>
## Transfer one retained profile into HV Strip

**Results → chosen candidate on disk → HV Strip → Project → Add data → File(s) → Choose file(s)… → Import this file**

Transfer the actual retained layers. A Vs profile traced from a screenshot loses precision and can obscure a thin layer or the half-space.

1. Identify the chosen phase and model index. From model.json write one CSV row per saved layer, preserving thickness, Vp, Vs and density in m, m/s, m/s and kg/m³.
2. In HV Strip choose Project → Add data → File(s) → Choose file(s)…. Select the thickness layout and confirm all four column roles and units. Choose Last row is the half-space.
3. Select Import this file. Open Profiles, save, reopen and compare every received row with the producer file. A final thickness of zero denotes the terminal half-space.

<a href="../images/38-results-strip-handoff.png"><img src="../images/38-results-strip-handoff.png" width="900" alt="Transfer one retained profile into HV Strip. HV Strip recognized the four columns. Its reopened profile lists the two finite thicknesses followed by the terminal zero-thickness row."></a>

*Figure 37 · HV Strip recognized the four columns. Its reopened profile lists the two finite thicknesses followed by the terminal zero-thickness row.*

**Check.** The reopened Strip profile contains two finite layers and one half-space. All four transferred properties agree with the selected inversion model at stored precision.

The worked transfer uses phase_2/model_001. Its two finite layers total 4.00675 m. The candidate selected on this page is the one evaluated in the uncertainty example.

**Related** · [Profile transfer recipe](05-reference.md#transfer-recipe) · [Import in HV Strip](../../hv_strip/chapters/01-project.md#profile-receive)

[↑ Chapter 4](#chapter) · [All procedures](../README.md#contents)

---

[← Inversion and monitoring](03-inversion.md) · [Contents](../README.md#contents) · [Fit comparison, transfer recipe and glossary →](05-reference.md)

[Read PDF](../pdf/HV-Invert-Operator-Guide.pdf) · [Download PDF (43 pages)](../pdf/HV-Invert-Operator-Guide.pdf?raw=true)
