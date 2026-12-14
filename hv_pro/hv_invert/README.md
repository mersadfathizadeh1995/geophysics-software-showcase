# HV_Pro · HV Invert

[Start the guide](#entry-hv-hub) · [Contents](#contents) · [Read PDF](pdf/HV-Invert-Operator-Guide.pdf) · [Download PDF (43 pages)](pdf/HV-Invert-Operator-Guide.pdf?raw=true) · [HV_Pro](../README.md)

Fit a layered shear-wave velocity model to a measured H/V curve. The Station A example follows the chosen observation through parameterization, search, model ranking and transfer of a retained profile.

<a href="images/01-overview.png"><img src="images/01-overview.png" width="900" alt="HV Invert showing the observed station spectrum, picked peaks, uncertainty band, layer list and properties."></a>

*Start in Data with the observed H/V curve. Check the target station and the selected frequency range before preparing models.*

- **A** · Stage navigation
- **B** · Controls
- **C** · Observed H/V
- **D** · Layers
- **E** · Properties

**Quick review**  
[Select the band](#data-fit-band)  →  [Compare scenarios](#bounds-four-scenarios)  →  [Watch a run](#run-watch-live)  →  [Evaluate the fit](#fit-comparison)  →  [Transfer a profile](#transfer-recipe)

> [!NOTE]
> The calculated peak is 16.30872 Hz for a 16.3094 Hz target. The full-curve comparison tells a different story. Only 31 of 148 normalized samples lie within ±σ. Read the [two evaluations](#fit-comparison) before interpreting the profile.

## Contents

| Chapter | Print pages |
| --- | --- |
| [01 · Project and observations](#chapter-01) | 4–11 |
| [02 · Bounds and model assumptions](#chapter-02) | 12–21 |
| [03 · Inversion and monitoring](#chapter-03) | 22–31 |
| [04 · Results and profile transfer](#chapter-04) | 32–40 |
| [05 · Fit comparison, transfer recipe and glossary](#chapter-05) | 41–43 |

<a name="chapter-01"></a>
## 01 · Project and observations

*HV_Pro › HV Invert · Print pp. 4–11*

Start from a project or select a station file directly. Confirm which H/V curve is loaded, then check the measured frequency band, uncertainty and peaks.

<details>
<summary><strong>In this chapter</strong></summary>

- [Launch for an HV Pro project](#entry-hv-hub)
- [Identify the workbench regions](#entry-workbench)
- [Open the standalone workbench](#entry-standalone)
- [Open a saved inversion folder](#entry-saved-folder)
- [Load an observed H/V curve](#data-observed-file)
- [Select the inversion frequency band](#data-fit-band)
- [Select observed-scale or uniform uncertainty](#data-uncertainty)
- [Review imported, detected and manually picked peaks](#data-peak-evidence)

</details>

<a name="entry-hv-hub"></a>
### Launch for an HV Pro project

**HV Hub → HV Invert → Open HV Invert**

A Hub project provides a place to store inversion work. It can also provide a combined H/V observation. Check the observation identity before designing a model for an individual station.

1. Open the teaching project in HV Hub. Select HV Invert in the module list and inspect the Combined H/V table.
2. Choose **Open HV Invert**. In Data & Project, read the H/V curve filename, project name and output folder.
3. For this example, use **Browse…** to choose Station A.json. Confirm 300 frequency samples before continuing.

<a href="images/02-entry-hv-hub.png"><img src="images/02-entry-hv-hub.png" width="900" alt="Launch for an HV Pro project. The Hub reports one Combined curve ready for inversion. Open HV Invert loads that curve for the project."></a>

*Figure 01 · The Hub reports one Combined curve ready for inversion. Open HV Invert loads that curve for the project.*

**Check.** In the worked project, **Open HV Invert** first loads the 200-point Combined observation. After browsing to Station A, the count changes to 300.

The example Hub combination contains 200 samples. Double-clicking its row also launches the workbench. Use the results-folder command to resume inspection of a completed inversion.

[↑ Chapter 1](#chapter-01) · [Contents](#contents)

<a name="entry-workbench"></a>
### Identify the workbench regions

**Stage ribbon → Data, Bounds, Inversion, Results, Phase 3   ·   View → panel controls**

The ribbon follows the calculation from Data through Phase 3. The active stage determines what appears in the controls and the central canvas.

1. Select Data, then Observed H/V. Use Controls on the left to edit the target and Layers to select what the chart displays.
2. Select a layer and open **Properties** to inspect its presentation settings. Use View to restore a collapsed panel.
3. Open Console and select Progress while a job runs. Problems contains operation errors. Collapse the console when more plotting space is needed.

<a href="images/03-entry-workbench.png"><img src="images/03-entry-workbench.png" width="900" alt="Identify the workbench regions. Selecting the observed H/V layer exposes its display properties. The expandable Console provides Log, Problems and Progress."></a>

*Figure 02 · Selecting the observed H/V layer exposes its display properties. The expandable Console provides Log, Problems and Progress.*

**Check.** With the observation selected under Layers, **Properties** displays its colour, line style, width and opacity. The Console opens beneath the workspace.

Controls change the session or its configuration. Hiding a plotted layer changes the view.

[↑ Chapter 1](#chapter-01) · [Contents](#contents)

<a name="entry-standalone"></a>
### Open the standalone workbench

`python -m invert_hvsr.app`

Use the standalone workbench when the observation and output location are available independently of HV Hub.

1. Start HV Invert in its configured application environment. For a package installation, the entry command is python -m invert_hvsr.app.
2. In Data & Project enter a project name, choose the observed curve with **Browse…** and select a writable output folder.
3. Inspect Metadata. Advance to Observed H/V once the curve has loaded.

<a href="images/04-entry-standalone.png"><img src="images/04-entry-standalone.png" width="900" alt="Open the standalone workbench. A projectless workbench opens with empty fields. The populated controls show the station file, an output folder and the 300-sample readback."></a>

*Figure 03 · A projectless workbench opens with empty fields. The populated controls show the station file, an output folder and the 300-sample readback.*

**Check.** At standalone startup the input fields are empty. After the station file loads, Data displays 300 samples over 5–100 Hz.

An empty workbench has no active frequency samples. Choosing an empty directory as the output is sufficient for a new run.

[↑ Chapter 1](#chapter-01) · [Contents](#contents)

<a name="entry-saved-folder"></a>
### Open a saved inversion folder

**File → Open project folder… or Open results folder…**

Choose the reopening route from the contents of the folder you received.

1. For a saved configuration, find the directory containing hpc_config.json and Model. Choose File → **Open project** folder….
2. For completed candidates, find the run containing the phase directories, or the comparison directory above its runs. Choose File → Open results folder….
3. Inspect the restored target in Data or the candidates in Results. Extract a ZIP into a separate directory before selecting its folder.

<a href="images/05-entry-saved-folder.png"><img src="images/05-entry-saved-folder.png" width="900" alt="Open a saved inversion folder. Open project folder restores a saved input configuration. Open results folder reads a completed run’s ranked candidates."></a>

*Figure 04 · Open project folder restores a saved input configuration. Open results folder reads a completed run’s ranked candidates.*

**Check.** A configuration folder restores the target and settings. A completed results folder opens ranked models for inspection.

A configuration-only bundle can open with zero ranked models. A set of result images alone cannot restore the candidate layers.

[↑ Chapter 1](#chapter-01) · [Contents](#contents)

<a name="data-observed-file"></a>
### Load an observed H/V curve

**Data → Data & Project → H/V curve file → Browse…**

An observation supplies frequency in Hz and an H/V amplitude ratio at each sample. For Station A the input is the saved result from HVSR Analysis.

1. Browse to Station A.json. Expand Metadata and check the frequency range and sample count.
2. Confirm the intended statistic. The JSON reader uses median_hvsr when available and otherwise reads mean_hvsr. It also expects aligned frequencies and std_hvsr.
3. Inspect the full observation before narrowing the band. Compare the station identity and the high-frequency peak with the Analysis result.

<a href="images/06-data-observed-file.png"><img src="images/06-data-observed-file.png" width="900" alt="Load an observed H/V curve. Station A.json contains 300 samples from 5 to 100 Hz. The imported metadata reports zero picked peaks."></a>

*Figure 05 · Station A.json contains 300 samples from 5 to 100 Hz. The imported metadata reports zero picked peaks.*

**Check.** Metadata shows 300 frequencies spanning 5–100 Hz. The example JSON contains per-frequency standard deviations and no saved peak rows.

Plain text accepts whitespace-delimited frequency, amplitude and an optional uncertainty column. A comma-separated file may appear in the picker but needs conversion to the supported layout.

[↑ Chapter 1](#chapter-01) · [Contents](#contents)

<a name="data-fit-band"></a>
### Select the inversion frequency band

**Data → Observed H/V → Frequency range → Apply range**

The fitting interval determines which *measured* amplitudes enter the curve objective. It can target an interface while retaining both flanks of its peak.

1. In Observed H/V, enter 8 and 35 Hz in Frequency range. Choose Apply range.
2. Inspect the active curve and verify the sample count. The first and last retained observations are approximately 8.0072 and 34.9234 Hz.
3. Use this band in the **Run** configuration. Inspect the full observation again whenever a different peak or geological question is under consideration.

<a href="images/07-data-fit-band.png"><img src="images/07-data-fit-band.png" width="900" alt="Select the inversion frequency band. Apply range changes the fitting interval from 5–100 Hz to 8–35 Hz. The selected interval contains 148 measured frequencies."></a>

*Figure 06 · Apply range changes the fitting interval from 5–100 Hz to 8–35 Hz. The selected interval contains 148 measured frequencies.*

**Check.** The active band contains 148 samples. The first measured bin is 8.00718 Hz and the last is 34.92340 Hz.

The 84.54 Hz secondary lies outside this example. Its height on the full curve has no bearing on the selected 148 amplitudes.

**Related** · [Review imported, detected and manually picked peaks](#data-peak-evidence)

[↑ Chapter 1](#chapter-01) · [Contents](#contents)

<a name="data-uncertainty"></a>
### Select observed-scale or uniform uncertainty

**Data → Observed H/V → Uncertainty (σ) → Apply σ**

The amplitude spread saved at each frequency gives broad and narrow parts of the curve different tolerances.

1. Under Uncertainty (σ), retain the supplied values with scale 1 and choose Apply σ.
2. To explore a fixed tolerance, enable Uniform σ, enter a positive amplitude value and apply it. Observe the envelope across the band.
3. Return to the supplied values and apply scale 1 before running the Station A example.

<a href="images/08-data-uncertainty.png"><img src="images/08-data-uncertainty.png" width="900" alt="Select observed-scale or uniform uncertainty. Scale factor 1.00 retains the measured variation at each frequency. Uniform σ assigns 0.150 to every selected frequency in this alternative."></a>

*Figure 07 · Scale factor 1.00 retains the measured variation at each frequency. Uniform σ assigns 0.150 to every selected frequency in this alternative.*

**Check.** With Uniform off and scale 1, the applied amplitude uncertainty varies with frequency. With a 0.150 uniform value, all 148 amplitudes use that same tolerance.

Uniform σ is an assumption. The percentile band reported by Analysis and the frequency uncertainty of an individual peak are separate quantities.

[↑ Chapter 1](#chapter-01) · [Contents](#contents)

<a name="data-peak-evidence"></a>
### Review imported, detected and manually picked peaks

**Data → Observed H/V → Peak detection and H/V canvas**

The strongest maximum need not be the primary peak selected in Analysis. Station A illustrates the difference.

1. Inspect the curve over its full range. Auto-detect peaks to see the proposed maxima. Compare these with the saved Analysis picks.
2. Select or enter the approximately 16.3094 Hz primary. Use the peak table to check its role and frequency. A secondary near 84.54 Hz has a larger amplitude.
3. On the canvas, click to add a pick, double-click to promote it and right-click a marker to remove it. Restore the saved primary before applying the band, then check it in Inversion → Peak.

<a href="images/09-data-peak-evidence.png"><img src="images/09-data-peak-evidence.png" width="900" alt="Review imported, detected and manually picked peaks. The peak table restores the saved Analysis roles. The primary is 16.309 Hz and the higher-amplitude secondary is 84.538 Hz."></a>

*Figure 08 · The peak table restores the saved Analysis roles. The primary is 16.309 Hz and the higher-amplitude secondary is 84.538 Hz.*

**Check.** Full-range detection proposes 84.339 Hz first. After editing, the primary row should read approximately 16.309 Hz and the stronger secondary approximately 84.538 Hz.

The Station A interchange contains curve arrays without pick rows. Recover the intended primary from the saved Analysis record.

[↑ Chapter 1](#chapter-01) · [Contents](#contents)

<a name="chapter-02"></a>
## 02 · Bounds and model assumptions

*HV_Pro › HV Invert · Print pp. 12–21*

Choose a target observation first. Explore the four depth scenarios or define a layered model. Inspect the generated bounds before copying any constraints to inversion.

<details>
<summary><strong>In this chapter</strong></summary>

- [Review the four starting depth scenarios](#bounds-four-scenarios)
- [Build or revise a layered setup](#bounds-custom-layered)
- [Add different structural assumptions](#bounds-structural-alternatives)
- [Load or enter known shallow Vs layers](#bounds-known-vs-profile)
- [Constrain parameterization and inspect effective limits](#bounds-search-constraints)
- [Use a supplied Param Studio document](#bounds-import-parameterization)
- [Create, review and apply a Param Studio setup](#bounds-author-parameterization)
- [Use supplied bounds JSON](#bounds-import-json)
- [Set inversion acceptance and scoring rules](#bounds-scored-constraints)
- [Prepare checked setups and sample their feasible starting models](#bounds-prepare-preview)

</details>

<a name="bounds-four-scenarios"></a>
### Review the four starting depth scenarios

**Bounds → Model setups → Definition. More → Review data…**

The four starting scenarios express alternative depth and velocity assumptions. A single H/V peak can admit several combinations of thickness and velocity.

1. Select Shallow, Medium Shallow, Medium Deep and Deep in the Model setups table. Read the definition and depth basis for each row.
2. Compare the assumed average Vs ranges and resulting depth limits. Where a peak-based estimate is used, its basis is approximately H = average Vs / (4 f₀).
3. For the worked inversion, edit Shallow to two soil layers above a half-space and keep the peak-based depth estimate. Check only Shallow. A highlighted row alone selects it for inspection.

<a href="images/10-bounds-four-scenarios.png"><img src="images/10-bounds-four-scenarios.png" width="900" alt="Review the four starting depth scenarios. The catalogue identifies the checked setup. In the structural source picker, the same four scenarios have six finite layers and overlapping average-Vs ranges."></a>

*Figure 09 · The catalogue identifies the checked setup. In the structural source picker, the same four scenarios have six finite layers and overlapping average-Vs ranges.*

**Check.** The catalogue lists Shallow, Medium Shallow, Medium Deep and Deep. Check only Shallow for the worked inversion.

A best fit in one range is conditional on the alternatives and search budget you evaluated.

[↑ Chapter 2](#chapter-02) · [Contents](#contents)

<a name="bounds-custom-layered"></a>
### Build or revise a layered setup

**Bounds → Add → From scenario…. More → New range setup…. Edit…**

A layered setup specifies the finite soil layers and the underlying half-space. Every finite layer requires an admissible positive thickness.

1. Under Add choose From scenario… or use More → New range setup…. Give the setup a descriptive name.
2. Choose the layer count and total soil-depth mode. Enter the applicable thickness, Vs, Poisson’s ratio and density limits.
3. Save and inspect Definition. Check the count of finite layers and the separately represented half-space.

<a href="images/11-bounds-custom-layered.png"><img src="images/11-bounds-custom-layered.png" width="900" alt="Build or revise a layered setup. The example uses three finite soil layers above a half-space. Selecting Set a depth range enables the 5 m and 12 m total-depth limits."></a>

*Figure 10 · The example uses three finite soil layers above a half-space. Selecting Set a depth range enables the 5 m and 12 m total-depth limits.*

**Check.** Reopen the example definition. Its finite-layer count is three and its total soil-depth range is 5–12 m.

The 5–12 m range illustrates manual setup editing. For the Station A run, choose the peak-based estimate and two finite layers. Its Shallow average-Vs range is 120–350 m/s and half-space Vs range is 300–2500 m/s.

[↑ Chapter 2](#chapter-02) · [Contents](#contents)

<a name="bounds-structural-alternatives"></a>
### Add different structural assumptions

**Bounds → Add → Structural alternatives…**

Use a structural alternative when the arrangement of material matters in addition to the search range.

1. Under Add open Structural alternatives…. Choose a source range and a weathered transition, multiple interfaces or possible low-velocity layer.
2. Add the alternative and inspect its definition. New alternatives enter the table unchecked.
3. For an intentional velocity reversal, inspect any conflict with increasing Vs. Review the local ordering rule, choose its scope and record why the exception is appropriate.

<a href="images/12-bounds-structural-alternatives.png"><img src="images/12-bounds-structural-alternatives.png" width="900" alt="Add different structural assumptions. Three structural alternatives are selected. The low-velocity option permits a local reversal after review of its ordering rule."></a>

*Figure 11 · Three structural alternatives are selected. The low-velocity option permits a local reversal after review of its ordering rule.*

**Check.** Each accepted structural alternative has its own catalogue row. Inspect the allowed velocity reversal before preparing the low-velocity example.

An exception changes a specified transition in its selected setup. Inspect the effective constraints before preparing it.

[↑ Chapter 2](#chapter-02) · [Contents](#contents)

<a name="bounds-known-vs-profile"></a>
### Load or enter known shallow Vs layers

**Bounds → Parameterization constraints… → Known Vs layers. Edit… → Extend known Vs layers**

A measured upper profile can restrict which shallow layers the search may construct. Preserve the measurement units and the meaning of its depth column.

1. Open Parameterization constraints… and expand Known Vs layers. Load a compatible profile or use Manual entry.
2. Identify whether geometry is thickness or interface depth and whether Vs is given by limits or mean and uncertainty. Check every measured row.
3. Apply the appropriate extension or mapping in the selected setup. Recheck the mapping if the layer count or geometry changes.

<a href="images/13-bounds-known-vs-profile.png"><img src="images/13-bounds-known-vs-profile.png" width="900" alt="Load or enter known shallow Vs layers. The CSV supplies a fixed 1 m layer with mean Vs of 180 m/s and standard deviation of 5 m/s. Top and bottom depths are displayed in the final two columns."></a>

*Figure 12 · The CSV supplies a fixed 1 m layer with mean Vs of 180 m/s and standard deviation of 5 m/s. Top and bottom depths are displayed in the final two columns.*

**Check.** The known-layer example contains a 1 m interval at 180 m/s above the deeper search. The final model row identifies the half-space.

A tolerance on a thickness and an interval on a bottom depth describe different sets of admissible models. A prior’s Vs uncertainty is expressed in velocity units or as a stated percentage.

[↑ Chapter 2](#chapter-02) · [Contents](#contents)

<a name="bounds-search-constraints"></a>
### Constrain parameterization and inspect effective limits

**Bounds → Parameterization constraints…. Model setups → Constraints → Effective limits…**

Search constraints describe where the optimizer may look. Enter them in the generation scope before preparing a model.

1. Open Parameterization constraints…. Enable only the quantities supported by field information. For each value specify the units and limits.
2. Inspect the effective treatment for the selected setup. In particular, verify any change to the depth basis and whether an ordering rule limits a layer.
3. Prepare the checked setup again. Resolve incompatible ranges or measured-layer assignments before starting a job.

<a href="images/14-bounds-search-constraints.png"><img src="images/14-bounds-search-constraints.png" width="900" alt="Constrain parameterization and inspect effective limits. Selecting Range under Bedrock depth restricts the search to 5–12 m. This control belongs to the parameterization scope."></a>

*Figure 13 · Selecting Range under Bedrock depth restricts the search to 5–12 m. This control belongs to the parameterization scope.*

**Check.** In the worked branch, the 5–12 m depth range appears in parameterization constraints. The inversion depth rule remains unset until explicitly configured.

A constraint can narrow an admissible interval without supplying the value of any deeper interface.

**Related** · [Set inversion acceptance and scoring rules](#bounds-scored-constraints)

[↑ Chapter 2](#chapter-02) · [Contents](#contents)

<a name="bounds-import-parameterization"></a>
### Use a supplied Param Studio document

**Bounds → Add → Import parameterization…**

Use a supplied .param file when its author has already defined the layer ranges. It can be an independent starting point outside the four scenarios.

1. In Bounds choose Add → Import parameterization…. Select the document and a project storage location if prompted.
2. Inspect the imported definition and reported compatibility. Review units, layers, fixed parameters, material linkages and the half-space.
3. Review and apply any changes in the editor. Check the row and prepare it only when its effective definition is ready to use.

<a href="images/15-bounds-import-parameterization.png"><img src="images/15-bounds-import-parameterization.png" width="900" alt="Use a supplied Param Studio document. The supplied Param Studio file opens with two finite layers above a half-space. Horizontal bounds indicate the allowed Vs range and vertical bounds show the interface-depth windows."></a>

*Figure 14 · The supplied Param Studio file opens with two finite layers above a half-space. Horizontal bounds indicate the allowed Vs range and vertical bounds show the interface-depth windows.*

**Check.** The supplied example opens with two finite layers above a half-space. After import, review the limits and confirm whether its row is checked for calculation.

Some authored features cannot be translated into this inversion. Read the compatibility finding before changing an assumption to make a file usable.

[↑ Chapter 2](#chapter-02) · [Contents](#contents)

<a name="bounds-author-parameterization"></a>
### Create, review and apply a Param Studio setup

**Bounds → Add → Create in Param Studio… or More → Edit a copy in Param Studio…**

A Param Studio setup separates the working draft from the definition used for a run.

1. Choose Add → Create in Param Studio…, or edit an independent copy of a supported layered setup. Enter a name, layer count and initial limits.
2. Edit a range. Review the minimum-thickness policy and any mapped known layers. Save draft if you intend to resume editing.
3. Choose Review…, examine the effective limits and constraint scopes, then Apply to setup. Verify the applied revision before preparation.

<a href="images/16-bounds-author-parameterization.png"><img src="images/16-bounds-author-parameterization.png" width="900" alt="Create, review and apply a Param Studio setup. Review compares the authored and effective limits. After a Ready review, Apply to setup commits the revision with the selected 0.50 m minimum."></a>

*Figure 15 · Review compares the authored and effective limits. After a Ready review, Apply to setup commits the revision with the selected 0.50 m minimum.*

**Check.** The revised setup records the reviewed minimum thickness. Changing a shared rule requires another review before Apply is available.

A very thin first layer can look horizontal at ordinary plot scale. Read its stored thickness before interpreting the profile, and set a justified minimum for a new search if needed.

[↑ Chapter 2](#chapter-02) · [Contents](#contents)

<a name="bounds-import-json"></a>
### Use supplied bounds JSON

**Bounds → Parameterization constraints… → Import JSON…**

Bounds JSON describes numeric limits. The detached import route is distinct from adding a revisioned .param document to the model setup catalogue.

1. Open Parameterization constraints… and choose Import JSON…. Select the bounds document.
2. Inspect the detached definition and its layer limits in the controls. Use Initial Models to review the source being previewed.
3. Return to Model setups and inspect **Run** plan. Confirm that the actual checked job uses the definition you intend.

<a href="images/17-bounds-import-json.png"><img src="images/17-bounds-import-json.png" width="900" alt="Use supplied bounds JSON. External limits is the selected detached table. Its first row fixes thickness at 1 m and bounds Vs at 175–185 m/s. The fourth row is the half-space."></a>

*Figure 16 · External limits is the selected detached table. Its first row fixes thickness at 1 m and bounds Vs at 175–185 m/s. The fourth row is the half-space.*

**Check.** The detached example shows a 1 m first layer and Vs limits of 175–185 m/s. Check the **Run** plan before launching from this preview.

A successful file import establishes a readable bounds definition. **Run**-plan membership must be checked independently.

[↑ Chapter 2](#chapter-02) · [Contents](#contents)

<a name="bounds-scored-constraints"></a>
### Set inversion acceptance and scoring rules

**Bounds → Constraints → Edit inversion constraints…. Inversion → Model**

Inversion → Model controls how physical information contributes to candidate acceptance and scoring. This scope is independent of the generation limits.

1. Review the hard and soft choices for the measured quantities you intend to use.
2. To reuse generation rules, choose Copy parameterization constraints… and select the relevant categories. Read the destination mode before confirming.
3. Inspect the copied limits and weights in Model. For the Station A run, enable increasing Vs and density with depth. Leave measured-profile, bedrock-depth and Vs30 constraints unset.

<a href="images/18-bounds-scored-constraints.png"><img src="images/18-bounds-scored-constraints.png" width="893" alt="Set inversion acceptance and scoring rules. Only Bedrock depth is checked for copying into Inversion · Model. Soft penalties apply to the copied rule."></a>

*Figure 17 · Only Bedrock depth is checked for copying into Inversion · Model. Soft penalties apply to the copied rule.*

**Check.** After copying Bedrock depth as a soft penalty, compare the limits under Model with those under Bounds. Changing a search limit does not revise the copied penalty.

A hard constraint can reject a candidate, while a soft penalty contributes to its score. Later edits to either scope require a fresh review of the other.

**Related** · [Constrain parameterization and inspect effective limits](#bounds-search-constraints)

[↑ Chapter 2](#chapter-02) · [Contents](#contents)

<a name="bounds-prepare-preview"></a>
### Prepare checked setups and sample their feasible starting models

**Bounds → Prepare checked setups. Preview → Sample profiles / Forward responses (up to 3)**

Feasible initial profiles provide a direct check on thickness and velocity assumptions before an inversion starts.

1. Check the intended rows and choose Prepare checked setups. Inspect any refusal and fix the identified conflict.
2. Select a prepared setup. Under **Preview** choose a sample count and seed, then Sample profiles. Use Forward responses for a small preview of starting curves.
3. Open **Run** plan. Check the setup name, current revision, repeat count and readiness.

<a href="images/19-bounds-prepare-preview.png"><img src="images/19-bounds-prepare-preview.png" width="900" alt="Prepare checked setups and sample their feasible starting models. Preview is configured for one sampled model at seed 42. Its red forward H/V response can be compared with the black observation before starting the inversion."></a>

*Figure 18 · Preview is configured for one sampled model at seed 42. Its red forward H/V response can be compared with the black observation before starting the inversion.*

**Check.** The preview shows sampled starting profiles. The worked run plan contains one ready Shallow case.

Starting profiles and their computed forward curves show the consequences of the bounds. They carry no inversion rank.

[↑ Chapter 2](#chapter-02) · [Contents](#contents)

<a name="chapter-03"></a>
## 03 · Inversion and monitoring

*HV_Pro › HV Invert · Print pp. 22–31*

Start from a reviewed model setup. Check the objective, selected frequencies and solver before submitting the checked cases. The live display is an intermediate view.

<details>
<summary><strong>In this chapter</strong></summary>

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

</details>

<a name="run-peak-objective"></a>
### Configure the primary and secondary peak terms

**Inversion → Peak → Primary peak / Amplitude constraints / secondary peaks**

The target frequency, its uncertainty in Hz and the peak weight determine how strongly the search tries to place a resonance near the selected primary.

1. In Peak, enter the Station A primary of 16.3094 Hz and inspect its frequency tolerance. Record the value actually used.
2. Review Strict, missing-peak handling and any amplitude constraints. Enable each term deliberately.
3. Inspect the secondary list after importing or syncing picks. For this teaching run, leave the secondary penalties off.

<a href="images/20-run-peak-objective.png"><img src="images/20-run-peak-objective.png" width="900" alt="Configure the primary and secondary peak terms. Primary peak settings for Station A. The soft target uses 16.309 Hz at the displayed precision, with a 0.314 Hz frequency tolerance and a peak weight of 50."></a>

*Figure 19 · Primary peak settings for Station A. The soft target uses 16.309 Hz at the displayed precision, with a 0.314 Hz frequency tolerance and a peak weight of 50.*

**Check.** The saved settings specify 16.3094 Hz, a frequency tolerance of 0.3139 Hz and a peak weight of 50. No secondary peak term was active.

The primary frequency term can fit closely even where the modeled peak is too narrow or the shoulders differ from the observations.

> [!NOTE]
> Peak tolerance is specified in hertz. The uncertainty used to score the curve is an amplitude spread at each frequency.

[↑ Chapter 3](#chapter-03) · [Contents](#contents)

<a name="run-curve-objective"></a>
### Choose the curve objective and roughness terms

**Inversion → Curve → Curve settings**

The curve term compares predicted and observed amplitudes at the selected frequencies. Its weight determines the influence of these residuals relative to other terms.

1. In Curve settings set a positive curve weight. The teaching run uses 1 over the entire 8–35 Hz interval.
2. Review synthetic roughness controls, including the region excluded around each peak. Leave optional penalties at the documented run settings.
3. Check any phase-specific multipliers before interpreting a change in the displayed objective.

<a href="images/21-run-curve-objective.png"><img src="images/21-run-curve-objective.png" width="900" alt="Choose the curve objective and roughness terms. A curve weight of 1 applies the measured uncertainty across all 148 frequency samples. The selected samples span 8.007–34.92 Hz."></a>

*Figure 20 · A curve weight of 1 applies the measured uncertainty across all 148 frequency samples. The selected samples span 8.007–34.92 Hz.*

**Check.** The worked run specifies curve weight 1 and roughness weight 0. The best model’s objective is 12.80826, of which 12.80803 comes from the curve term.

A zero curve weight disables the full-curve contribution. It can leave a visually poor curve with a favorable score from other terms.

[↑ Chapter 3](#chapter-03) · [Contents](#contents)

<a name="run-normalization"></a>
### Choose normalized or absolute fit before running

**Inversion → Phases → Normalization & output**

Normalization changes the amplitude question being asked. A max-normalized objective compares shapes after each curve is divided by its maximum.

1. In Phases expand Normalization & output. Enable normalization and select max for this example.
2. Use the mean option for mean-scaled comparisons. Clear normalization when the measured and modeled absolute amplitudes are the intended target.
3. Record the normalization and uncertainty convention with each run. Select Generate figures when its optional per-model images are needed.

<a href="images/22-run-normalization.png"><img src="images/22-run-normalization.png" width="900" alt="Choose normalized or absolute fit before running. Normalize output is enabled with the max method. This setting establishes the amplitude convention for the configured fit."></a>

*Figure 21 · Normalize output is enabled with the max method. This setting establishes the amplitude convention for the configured fit.*

**Check.** The worked configuration records normalization enabled with method max. The plotted observed and modeled curves are expressed on that scale.

The absolute-amplitude diagnostic shown later is a separate forward evaluation of the retained model. Its amplitude differences did not enter this normalized objective.

**Related** · [Verify what ±σ means](#results-sigma-readback)

[↑ Chapter 3](#chapter-03) · [Contents](#contents)

<a name="run-forward-preferences"></a>
### Set the HVf solver and frequency grid

**File → Preferences… → Paths & defaults / Forward model (HVf solver)**

A forward calculation evaluates the H/V response of a candidate layered model. Numerical resolution and the number of observed data points have different meanings.

1. Open File → Preferences… and check the HVf executable. Under Forward model choose Observed frequencies only for the example.
2. Inspect the Rayleigh and Love mode counts and reference k sampling. Adding support frequencies retains every measured frequency in the selected band.
3. Confirm the settings actually used in the saved model and run configuration. Check them again on any exported configuration.

<a href="images/23-run-forward-preferences.png"><img src="images/23-run-forward-preferences.png" width="900" alt="Set the HVf solver and frequency grid. The forward solver uses observed frequencies, ten Rayleigh modes, ten Love modes and a reference wavenumber-sample count of 200."></a>

*Figure 22 · The forward solver uses observed frequencies, ten Rayleigh modes, ten Love modes and a reference wavenumber-sample count of 200.*

**Check.** Observed frequencies only is enabled with 10 Rayleigh modes, 10 Love modes and 200 reference k samples. The returned fit uses all 148 measured frequencies.

The retained example used 10 Rayleigh modes, 10 Love modes and a reference k setting of 200. The selected backend recorded successful guarded adaptive integration.

[↑ Chapter 3](#chapter-03) · [Contents](#contents)

<a name="run-phase-one"></a>
### Set Phase 1 particle-swarm search

**Inversion → Phases → Phase 1 — PSO**

The global particle swarm searches the admissible combinations of layer parameters. The seed identifies one realization of that search.

1. In Phases set Search seed, Swarm size and Iterations. The worked example uses seed 42 and a swarm of 12 with a 12-iteration budget.
2. Choose how many diverse starts to retain for refinement. Inspect guided and Vs-prior seeding if those options are used.
3. Check the stall condition and commit any edited seed before opening **Run** plan.

<a href="images/24-run-phase-one.png"><img src="images/24-run-phase-one.png" width="900" alt="Set Phase 1 particle-swarm search. The global search starts at seed 42 with twelve particles and a limit of twelve iterations. Two diverse starts are passed to refinement."></a>

*Figure 23 · The global search starts at seed 42 with twelve particles and a limit of twelve iterations. Two diverse starts are passed to refinement.*

**Check.** The saved job records seed 42, 12 particles, a 12-iteration budget and two diverse starts for refinement.

This small budget is suitable for demonstrating the controls. Scientific comparisons should record effective evaluations, stopping conditions and variation across seeds.

> [!NOTE]
> The example search budget is intentionally small. A successful run alone cannot establish fit quality.

[↑ Chapter 3](#chapter-03) · [Contents](#contents)

<a name="run-refinement"></a>
### Choose Phase 2 refinement and optional polish

**Inversion → Phases → Phase 2 — Refinement**

Refinement searches near promising first-phase candidates. Optional Nelder–Mead polish adds a local optimization around a retained starting point.

1. Under Phase 2 — Refinement, keep refinement enabled for the worked example. Set the refine swarm to 5 and the iteration budget to 5.
2. Inspect Tighten fraction and N best. This run retains two candidates. Leave Enable polish off for this bounded example.
3. Inspect the saved phase results. A result folder named phase_2 alone does not prove that polish ran.

<a href="images/25-run-refinement.png"><img src="images/25-run-refinement.png" width="900" alt="Choose Phase 2 refinement and optional polish. The teaching run refines each start with five particles and five iterations and retains two models. Local Nelder–Mead polishing is disabled."></a>

*Figure 24 · The teaching run refines each start with five particles and five iterations and retains two models. Local Nelder–Mead polishing is disabled.*

**Check.** Two Phase 2 candidates were retained. Enable polish was off for the worked inversion.

The Refinement field used for a physical transition’s slice check serves a different purpose from Phase 2 of the parameter search.

> [!NOTE]
> The alternative refinement controls were inspected. The worked run does not compare their performance.

[↑ Chapter 3](#chapter-03) · [Contents](#contents)

<a name="run-review-jobs"></a>
### Review checked cases, seeds and worker budget

**Bounds → Model setups. Inversion → Run → Checked model setups / Workers / HPC**

The checked setups and seed repeats define the batch. Select a row to inspect it and use its checkmark to include it.

1. In Bounds verify the checked setup and preparation status. Return to Inversion → **Run**.
2. Confirm Shallow, one seed repeat and two CPUs for the worked example. Additional repeats use consecutive seeds.
3. Review the output folder before launching. Use a new destination for an independent attempt.

<a href="images/26-run-review-jobs.png"><img src="images/26-run-review-jobs.png" width="900" alt="Review checked cases, seeds and worker budget. Shallow is the only checked setup. One seed repeat and two CPUs produce one desktop job using two workers."></a>

*Figure 25 · Shallow is the only checked setup. One seed repeat and two CPUs produce one desktop job using two workers.*

**Check.** The queue summary shows one sequential job and two workers. Selecting additional catalogue rows without checking them does not add jobs.

Desktop jobs run sequentially with the worker budget applied to each job. The HPC mode applies to the separate bundle runner.

> [!NOTE]
> Desktop batches run sequentially. The checked setups and seeds in this example do not demonstrate multi-station automation or machine-learning initialization.

[↑ Chapter 3](#chapter-03) · [Contents](#contents)

<a name="run-start-sequential"></a>
### Start the checked jobs

**Inversion → Run → Run inversion**

The **Run** action freezes the effective inputs for the checked batch. The job can initialize before the first candidate appears on the chart.

1. Confirm a writable output location, prepared model, target and valid constraints. Choose **Run** inversion once.
2. Read the active case, phase and progress in **Run** and Console. Follow startup and evaluation messages until the first plotted candidate arrives.
3. On completion, inspect Results and the new run directory. Record the setup, seed, phase and retained model index.

<a href="images/27-run-start-sequential.png"><img src="images/27-run-start-sequential.png" width="900" alt="Start the checked jobs. The ready state reconstructed from the saved Station A configuration. Run inversion starts the one listed job with a budget of two workers."></a>

*Figure 26 · The ready state reconstructed from the saved Station A configuration. Run inversion starts the one listed job with a budget of two workers.*

**Check.** Results lists a completed Shallow case at seed 42. Opening its results folder restores both retained Phase 2 candidates.

A completed calculation supplies a result to inspect. The observed fit and numerical checks are assessed separately.

[↑ Chapter 3](#chapter-03) · [Contents](#contents)

<a name="run-watch-live"></a>
### Use live fit, Vs and convergence together

**Inversion → Run → Display. View → Toggle Console → Progress**

Use the H/V, Vs and Convergence views together. They answer different questions about the same active calculation.

1. Set Live plot to Best model or All top models and look for an actual evaluation or iteration frame.
2. Inspect the modeled curve near the primary and on both flanks. Read the matching Vs profile, phase and objective value.
3. Open Convergence to follow the objective history. Use the Console if computation has started but no plotted frame is available yet.

<a href="images/28-run-watch-live.png"><img src="images/28-run-watch-live.png" width="900" alt="Use live fit, Vs and convergence together. Live H/V and convergence during a separate two-seed cancellation exercise. The intermediate model covered 26 of 148 bins. The convergence trace records the best objective through four iterations."></a>

*Figure 27 · Live H/V and convergence during a separate two-seed cancellation exercise. The intermediate model covered 26 of 148 bins. The convergence trace records the best objective through four iterations.*

**Check.** The selected objective updates as the search progresses. In the separate live example the convergence chart shows four completed iterations.

The candidate shown during a search can be replaced. Use the retained model’s saved curve for the final fit statement.

> [!NOTE]
> The live traces shown here come from a cancellation exercise. Read the final fit from the retained candidate in Results.

**Related** · [Cancel a run or diagnose an unsuccessful case](#run-recover)

[↑ Chapter 3](#chapter-03) · [Contents](#contents)

<a name="run-recover"></a>
### Cancel a run or diagnose an unsuccessful case

**Inversion → Run → Cancel. Console → Progress → Cancel run. Console → Problems**

A quiet plot, a failed forward calculation and a cancelled batch leave different evidence.

1. Read Console → Progress and Problems. Check for a current worker, an invalid constraint, an unavailable executable or a refused numerical check.
2. To stop, choose **Cancel** while the job is active. Allow the active evaluation to unwind before reopening its folder.
3. Preserve any completed job. Correct the reported cause and rerun in a new destination if needed. Identify partial or missing cases in the comparison.

<a href="images/29-run-recover.png"><img src="images/29-run-recover.png" width="900" alt="Cancel a run or diagnose an unsuccessful case. A separate two-seed batch was cancelled during seed 42. The Cancel control became inactive and the completion record confirmed that seed 43 never started."></a>

*Figure 28 · A separate two-seed batch was cancelled during seed 42. The Cancel control became inactive and the completion record confirmed that seed 43 never started.*

**Check.** In the cancellation example the active case at seed 42 stopped. No completed result or folder was produced for the queued seed 43.

On this Windows host an initialization attempt had a child-output encoding error. Relaunching the isolated application with matching UTF-8 parent and child output restored the progress stream.

> [!NOTE]
> Use completed candidates for model comparison. Preserve messages from interrupted jobs for diagnosis.

[↑ Chapter 3](#chapter-03) · [Contents](#contents)

<a name="chapter-04"></a>
## 04 · Results and profile transfer

*HV_Pro › HV Invert · Print pp. 32–40*

Open a completed calculation. Keep the observation, objective and candidate identity together when comparing fit, reading site parameters or transferring a profile.

<details>
<summary><strong>In this chapter</strong></summary>

- [Inspect rankings and choose a comparison group](#results-rank-group)
- [Inspect individual curves and the Vs ensemble](#results-show-models)
- [Verify what ±σ means](#results-sigma-readback)
- [Recompute site parameters for the best-ranked profile](#results-site-parameters)
- [Export a calculation bundle with Save config](#run-save-config)
- [Restore input project/bundle settings and any packaged results](#results-reopen-project)
- [Reopen completed or partial results from disk](#results-reopen-folder)
- [Return to the Hub and refresh project evidence](#hub-invert-refresh)
- [Transfer one retained profile into HV Strip](#results-strip-handoff)

</details>

<a name="results-rank-group"></a>
### Inspect rankings and choose a comparison group

**Results → Comparison group / Rankings**

Compare candidates that share a target, objective and compatible calculation settings. Ranking is meaningful within the selected comparison group.

1. Open Results and choose the intended comparison group. Identify the setup, range, structure, seed and retained phase.
2. Inspect Best misfit, coverage and refinement information where saved. Select a candidate by its case and model index as well as its displayed rank.
3. For an existing comparison, open the parent folder of the run directories. Check group membership before comparing visible curves.

<a href="images/30-results-rank-group.png"><img src="images/30-results-rank-group.png" width="900" alt="Inspect rankings and choose a comparison group. A separate saved field comparison groups two compatible setups near 4.73 Hz. Station A belongs to a different group."></a>

*Figure 29 · A separate saved field comparison groups two compatible setups near 4.73 Hz. Station A belongs to a different group.*

**Check.** The stored comparison contains two setups and 12 candidate models at a 4.7285 Hz target. The fresh Station A calculation has one setup and two candidates.

The separate saved field example contains Shallow and Medium Shallow cases. Its 4.73 Hz target belongs to another observation and has its own group.

> [!NOTE]
> The saved two-setup example uses a different target and objective. Keep it separate from Station A.

**Related** · [Inspect individual curves and the Vs ensemble](#results-show-models)

[↑ Chapter 4](#chapter-04) · [Contents](#contents)

<a name="results-show-models"></a>
### Inspect individual curves and the Vs ensemble

**Results → Layers / properties…. Layers tree and Properties**

Visibility selects which saved curves and profiles are drawn. The underlying candidate files preserve their scientific values.

1. Use the Results layer controls to show a candidate or hide an overlay. Match the curve color with its Vs profile.
2. Inspect Best visible and the selected comparison group. A visibility change can change the visible summary.
3. Where applicable, inspect the median profile alongside the individual profiles. A structural transition may lack a meaningful row-wise median.

<a href="images/31-results-show-models.png"><img src="images/31-results-show-models.png" width="900" alt="Inspect individual curves and the Vs ensemble. Rank 1 is hidden under H/V Curves while both Vs profiles remain visible. The displayed fit status switches to the surviving H/V curve, with 29 of 148 samples inside the envelope."></a>

*Figure 30 · Rank 1 is hidden under H/V Curves while both Vs profiles remain visible. The displayed fit status switches to the surviving H/V curve, with 29 of 148 samples inside the envelope.*

**Check.** Hiding rank 1 changes the visible H/V coverage from 31/148 to 29/148. Restoring rank 1 returns the original count.

Compare the lower-velocity layers and the half-space jump at fixed axis limits. State the identity of the candidate used in any subsequent calculation.

[↑ Chapter 4](#chapter-04) · [Contents](#contents)

<a name="results-sigma-readback"></a>
### Verify what ±σ means

**Inversion live-fit or Results saved-fit badge. Results summary**

The uncertainty count tests amplitudes at individual frequencies. It gives no probability that a particular subsurface model is correct.

1. Read the configured fit badge and identify the source of σ. Here the source is the saved station amplitude spread, scaled by 1.
2. On the saved grid, subtract the observed value from the prediction and divide by σ at each frequency. Count samples with an absolute residual of at most 1.
3. Report the count together with the normalization, target band and largest discrepancies. A missing uncertainty source yields unavailable.

<a href="images/32-results-sigma-readback.png"><img src="images/32-results-sigma-readback.png" width="900" alt="Verify what ±σ means. The retained model covers 31 of 148 measured bins in the normalized fit. The same candidate covers 10 of 148 on a separate fixed-model absolute-amplitude evaluation."></a>

*Figure 31 · The retained model covers 31 of 148 measured bins in the normalized fit. The same candidate covers 10 of 148 on a separate fixed-model absolute-amplitude evaluation.*

**Check.** The normalized rank-1 curve lies inside ±σ at 31 of 148 frequencies and below it at 117. The full-band RMS discrepancy is 3.58 σ.

The fresh run fits the primary at approximately 16.309 Hz. Its prediction is below the lower envelope at 117 frequencies. The original 48-point saved example lacks measured σ and cannot support an observed coverage claim.

**Related** · [Fit comparison](#fit-comparison)

[↑ Chapter 4](#chapter-04) · [Contents](#contents)

<a name="results-site-parameters"></a>
### Recompute site parameters for the best-ranked profile

**Phase 3 → Site parameters → Recompute**

Phase 3 derives site parameters from the best-ranked profile in the active result context. Identify that model before quoting any value.

1. Open Phase 3 and choose Recompute. Read Vs30, H800, Z1.0, Z2.5 and the displayed site class where available.
2. Verify Vs30 as 30 m divided by the summed shear-wave travel time through the upper 30 m. Use the half-space velocity for any remaining thickness below its top.
3. For threshold depths, confirm that a modeled layer reaches the specified velocity. Read the unavailable symbol as missing information.

<a href="images/33-results-site-parameters.png"><img src="images/33-results-site-parameters.png" width="734" alt="Recompute site parameters for the best-ranked profile. Phase 3 recomputed Vs30 of 685.2 m/s and H800 of 4.0 m for the top-ranked candidate. The model never reaches 1.0 or 2.5 km/s."></a>

*Figure 32 · Phase 3 recomputed Vs30 of 685.2 m/s and H800 of 4.0 m for the top-ranked candidate. The model never reaches 1.0 or 2.5 km/s.*

**Check.** The selected model gives Vs30 of 685.2 m/s and H800 of 4.0 m. Dashes appear for Z1.0 and Z2.5 because the modeled velocities never reach those thresholds.

The shallow profile’s half-space begins at about 4.01 m. Much of its calculated Vs30 therefore depends on the modeled rock velocity.

[↑ Chapter 4](#chapter-04) · [Contents](#contents)

<a name="run-save-config"></a>
### Export a calculation bundle with Save config

**Inversion → Run → Save config…**

Save config… produces the portable inputs for a calculation. Archive completed candidate outputs separately when the recipient needs to inspect the results.

1. Open Inversion → **Run**, choose Save config… and select an empty destination.
2. Check for hpc_config.json and the Model folder. Inspect the observed curve, applicable bounds, priors and model setup records.
3. Reopen the bundle in a clean workbench. Compare seed, band, peak, normalization, forward settings and bounds against the actual producing job.

<a href="images/34-run-save-config.png"><img src="images/34-run-save-config.png" width="900" alt="Export a calculation bundle with Save config. Save config… writes the model inputs and run configuration. The completed candidates are stored in the producing run folder."></a>

*Figure 33 · Save config… writes the model inputs and run configuration. The completed candidates are stored in the producing run folder.*

**Check.** The input folder contains hpc_config.json and Model. In the example it restores 148 frequencies, max normalization and the station peak.

The exported configuration and the desktop solver can obtain forward preferences through different paths. Compare the values directly before treating the bundle as a reproduction recipe.

**Related** · [Restore input project/bundle settings and any packaged results](#results-reopen-project)

[↑ Chapter 4](#chapter-04) · [Contents](#contents)

<a name="results-reopen-project"></a>
### Restore input project/bundle settings and any packaged results

**File → Open project folder… or Results → Load project folder…**

A project bundle can restore the target, parameterization and run settings in a fresh workbench.

1. Choose File → **Open project** folder… or Results → Load project folder…. Select the folder containing hpc_config.json.
2. Open Data and confirm the observation and fitting band. In Inversion, check the primary, normalization and search settings.
3. Inspect Results. Candidates are available only if compatible output files accompany the bundle.

<a href="images/35-results-reopen-project.png"><img src="images/35-results-reopen-project.png" width="484" alt="Restore input project/bundle settings and any packaged results. Opening the input bundle restores the target and controls. The displayed frequency is rounded to three decimal places."></a>

*Figure 34 · Opening the input bundle restores the target and controls. The displayed frequency is rounded to three decimal places.*

**Check.** A clean workbench recovers the selected band, measured uncertainty and 16.3094 Hz primary. No ranked models appear when the folder contains only inputs.

Packaging a directory as a ZIP changes how it is transported. Extract it before using the folder picker.

[↑ Chapter 4](#chapter-04) · [Contents](#contents)

<a name="results-reopen-folder"></a>
### Reopen completed or partial results from disk

**File → Open results folder… or Results → Open results folder… / Reload current run**

Use the results-folder route to inspect completed models without repeating the inversion.

1. Choose File → Open results folder… and select the run directory or a supported parent comparison directory.
2. Check the retained ranks, setup identity, phase, model layers and fit reference. Use Reload current run to read the folder again.
3. If the observation overlay is absent, restore the matching target from the appropriate input. Identify older results whose uncertainty is unavailable.

<a href="images/36-results-reopen-folder.png"><img src="images/36-results-reopen-folder.png" width="900" alt="Reopen completed or partial results from disk. The fresh case reports 31/148 within ±σ. The earlier result reports Unavailable because the stored target lacks measured uncertainty."></a>

*Figure 35 · The fresh case reports 31/148 within ±σ. The earlier result reports Unavailable because the stored target lacks measured uncertainty.*

**Check.** Opening the completed example recovers two candidates. Rank 1 has objective 12.80826 and a rock interface at 4.00675 m.

The earlier Station A example uses 48 samples through 49.592 Hz and an absolute-amplitude objective. The fresh example uses 148 measured samples with max normalization. Keep these comparisons separate.

[↑ Chapter 4](#chapter-04) · [Contents](#contents)

<a name="hub-invert-refresh"></a>
### Return to the Hub and refresh project evidence

**HV Hub → HV Invert → Open HV Invert / Refresh**

Hub shows project-level observations and the presence of inversion directories. Detailed rankings are inspected inside HV Invert.

1. Return to the active project in HV Hub and choose **Refresh**.
2. Inspect the Combined H/V entry and inversion summary. Verify that the expected combined observation is still available.
3. To inspect a particular calculation, open HV Invert and choose its saved results folder explicitly.

<a href="images/37-hub-invert-refresh.png"><img src="images/37-hub-invert-refresh.png" width="900" alt="Return to the Hub and refresh project evidence. After Refresh, the Combined row still reports two stations and its curve file remains ready."></a>

*Figure 36 · After Refresh, the Combined row still reports two stations and its curve file remains ready.*

**Check.** In the teaching project, **Refresh** leaves one two-station Combined observation available. Runs stored in a separate output folder can be opened directly from HV Invert.

The Hub directory count depends on where the inversion was saved. An external results directory can be readable in the workbench even when the copied Hub project lists zero runs.

[↑ Chapter 4](#chapter-04) · [Contents](#contents)

<a name="results-strip-handoff"></a>
### Transfer one retained profile into HV Strip

**Results → chosen candidate on disk → HV Strip → Project → Add data → File(s) → Choose file(s)… → Import this file**

Transfer the actual retained layers. A Vs profile traced from a screenshot loses precision and can obscure a thin layer or the half-space.

1. Identify the chosen phase and model index. From model.json write one CSV row per saved layer, preserving thickness, Vp, Vs and density in m, m/s, m/s and kg/m³.
2. In HV Strip choose Project → Add data → File(s) → Choose file(s)…. Select the thickness layout and confirm all four column roles and units. Choose Last row is the half-space.
3. Select Import this file. Open Profiles, save, reopen and compare every received row with the producer file. A final thickness of zero denotes the terminal half-space.

<a href="images/38-results-strip-handoff.png"><img src="images/38-results-strip-handoff.png" width="900" alt="Transfer one retained profile into HV Strip. HV Strip recognized the four columns. Its reopened profile lists the two finite thicknesses followed by the terminal zero-thickness row."></a>

*Figure 37 · HV Strip recognized the four columns. Its reopened profile lists the two finite thicknesses followed by the terminal zero-thickness row.*

**Check.** The reopened Strip profile contains two finite layers and one half-space. All four transferred properties agree with the selected inversion model at stored precision.

The worked transfer uses phase_2/model_001. Its two finite layers total 4.00675 m. The candidate selected on this page is the one evaluated in the uncertainty example.

**Related** · [Profile transfer recipe](#transfer-recipe) · [Import in HV Strip](../hv_strip/README.md#profile-receive)

[↑ Chapter 4](#chapter-04) · [Contents](#contents)

<a name="chapter-05"></a>
## 05 · Fit comparison, transfer recipe and glossary

*HV_Pro › HV Invert · Print pp. 41–43*

Use the same ranked candidate for both fit evaluations and the transfer. The example preserves the input layer order and the terminal half-space.

<details>
<summary><strong>In this chapter</strong></summary>

- [Fit comparison](#fit-comparison)
- [Profile transfer recipe](#transfer-recipe)
- [Glossary](#glossary)

</details>

### Fit comparison

The same retained profile was evaluated twice over the measured station frequencies. The left panel reproduces the objective used in the inversion. The right panel shows a separate forward evaluation in absolute H/V units.

<a href="images/39-fit-comparison.png"><img src="images/39-fit-comparison.png" width="900" alt="Normalized and absolute Station A responses with the observed amplitude uncertainty"></a>

*The shaded interval is based on the per-frequency standard deviation of the station observation. The vertical dotted line marks the target peak.*

| Evaluation | Inside ±σ | Below | Above |
| --- | --- | --- | --- |
| Max-normalized | 31 / 148 | 117 | 0 |
| Absolute diagnostic | 10 / 148 | 0 | 138 |

**Peak.** Target 16.3094 Hz. Calculated 16.30872 Hz. The best model follows the location of the resonance but underpredicts the normalized shoulders.

**Full-band fit.** The normalized RMS residual is 3.58 σ and the maximum is 5.85 σ. Replaying the model with its saved solver settings gave the same normalized response at all 148 frequencies.

**Absolute amplitudes.** The unnormalized evaluation did not enter the search. A physical amplitude comparison requires confirmation that the observation and forward model use compatible horizontal-component conventions.

> [!IMPORTANT]
> A close peak frequency is compatible with poor agreement across the rest of the band. For this profile, only 31 of the 148 normalized samples lie inside ±σ.

[Return to the uncertainty procedure](#results-sigma-readback)

[↑ Chapter 5](#chapter-05) · [Contents](#contents)

<a name="transfer-recipe"></a>
### Profile transfer recipe

Use the ordered layers in the retained model to prepare the four-column table. Execute this Python example in the directory containing the selected `model.json`.

```python
import csv, json
from pathlib import Path

layers = json.loads(Path("model.json").read_text())["layers"]
with open("retained-profile.csv", "w", newline="") as target:
    out = csv.writer(target)
    out.writerow(["Thickness (m)", "Vp (m/s)", "Vs (m/s)",
                  "Density (kg/m3)"])
    for layer in layers:
        out.writerow([layer[k] for k in
                      ("thickness", "vp", "vs", "rho")])
```

| Layer | H (m) | Vp (m/s) | Vs (m/s) | ρ (kg/m³) |
| --- | --- | --- | --- | --- |
| 1 | 2.19922 | 526.873 | 193.594 | 1930.923 |
| 2 | 1.80753 | 616.607 | 312.844 | 1973.298 |
| Half-space | 0 | 1646.916 | 975.439 | 2396.748 |

**Readback.** The values above are rounded for display. Full-precision CSV values matched all twelve numeric entries after saving and reopening in HV Strip. The rock interface lies 4.00675 m below the surface.

**Scope.** The transfer covers thickness, Vp, Vs and density. HV Strip may show a rounded Poisson ratio derived from its own profile settings.

[Return to the retained model](#results-strip-handoff) · [Check the imported columns in HV Strip](../hv_strip/README.md#profile-receive)

[↑ Chapter 5](#chapter-05) · [Contents](#contents)

### Glossary

| Term | Meaning in this guide |
| --- | --- |
| Observed H/V | The measured horizontal-to-vertical spectral ratio as a function of frequency. A station curve and a combined observation can have different frequency grids, peaks and uncertainty. |
| Primary peak | The resonance identified for the inversion. A stronger local maximum may belong to a different interface. |
| Frequency tolerance | The uncertainty or tolerance in the position of a picked peak, expressed in hertz. |
| Observed amplitude σ | The measured spread of the H/V amplitude at a given frequency. For a normalized comparison, the amplitude and its uncertainty must be expressed on the same scale. |
| Search bound | An admissible range or structural restriction used to generate candidate profiles. Preparation can fail if these restrictions have no common solution. |
| Hard constraint and soft penalty | A hard constraint can disqualify a candidate. A soft constraint can increase its objective according to the weighted discrepancy. |
| Optimization phase | One step of the search, such as the global swarm or refinement. Phase 3 in the workbench displays derived site parameters. |
| Half-space | The final layer extends downward indefinitely. Its zero thickness in an exchange table identifies the half-space convention. |
| Numerical convergence | A solver check on the modeled response at the requested resolution. The observed fit is evaluated separately using frequency, amplitude and residuals. |
| Vs30 | Shear-wave travel-time average through the upper 30 m, including the half-space where it occurs above 30 m. |

[↑ Chapter 5](#chapter-05) · [Contents](#contents) · [Download PDF](pdf/HV-Invert-Operator-Guide.pdf?raw=true) · [HV_Pro tutorials](../README.md) · [All software](../../README.md)
