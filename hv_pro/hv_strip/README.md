# HV_Pro · HV Strip

[Start the guide](#hub-launch) · [Contents](#contents) · [Read PDF](pdf/HV-Strip-Operator-Guide.pdf) · [Download PDF (28 pages)](pdf/HV-Strip-Operator-Guide.pdf?raw=true) · [HV_Pro](../README.md)

Start with a velocity profile, calculate its forward response and remove one interface at a time. Compare successive models to see how the peak frequency and amplitude change.

<a href="images/01-cover.png"><img src="images/01-cover.png" width="900" alt="HV Strip Project workspace with checked profiles, layer table, velocity versus depth and Console."></a>

*Figure 1 · The Project workspace. Check the layer order and the last row before running a model.*

- **A** · Tools
- **B** · Files and checked run set
- **C** · Controls
- **D** · Layer table and depth profile
- **E** · Console

**Quick review**  
[Import a profile](#profile-receive)  →  [Check the peak](#forward-wizard)  →  [Remove an interface](#strip-peel)  →  [Read the ledger](#strip-ledger)  →  [Compare engines](#research-metrics)

In this example, removing the interface at 4.01 m changes the modeled peak from 16.50 to 18.57 Hz. The response amplitude falls from 11.30 to 2.22. The [step comparison](#strip-peel) shows both curves on the same axes.

## Contents

| Chapter | Print pages |
| --- | --- |
| [01 · Projects and velocity profiles](#chapter-01) | 4–12 |
| [02 · Forward response](#chapter-02) | 13–16 |
| [03 · Progressive stripping](#chapter-03) | 17–23 |
| [04 · Engine comparison and field evidence](#chapter-04) | 24–26 |
| [05 · Saved files and interpretation](#chapter-05) | 27–28 |

<a name="chapter-01"></a>
## 01 · Projects and velocity profiles

*HV_Pro › HV Strip · Print pp. 4–12*

Open a blank project or reopen a saved run. For the station example use the [retained HV Invert profile](../hv_invert/README.md#transfer-recipe). The import routes below also accept independent model files.

<details>
<summary><strong>In this chapter</strong></summary>

- [Open from HV Hub](#hub-launch)
- [Open a standalone session](#standalone-start)
- [Switch tools and recover a hidden panel](#workspace-tools)
- [Set the output folder](#project-create)
- [Restore the project](#project-reopen)
- [Open only an existing Strip result](#run-folder-open)
- [Map the four supplied columns](#profile-receive)
- [Resolve an invalid mapping](#profile-mapping)
- [Queue files and choose a worksheet](#profile-file-queue)
- [Choose the intended Geopsy model](#profile-multiple-models)
- [Assemble separate Vs, Vp and density profiles](#profile-property-set)
- [Select eligible sources from a directory](#profile-folder)
- [Create a model from layers or a pasted table](#profile-manual-paste)
- [Distinguish focus from checked profiles](#profile-scope)
- [Assign a configuration to specific profiles](#profile-assign-settings)
- [Apply or revert a layer edit](#profile-edit)
- [Export a model or remove a duplicate](#profile-export-remove)
- [Inspect external engine paths](#app-preferences)
- [Locate an error or a completed operation](#jobs-console)

</details>

### Open the workbench

<a name="hub-launch"></a>
#### Open from HV Hub

Open the teaching project in HV Hub. In Modules, select HV Strip and click **Open HV Strip**. A new module workspace opens on the Project tool. If the module has a saved project, the workbench can restore it. Import the retained station profile separately.

<a href="images/02-hub.png"><img src="images/02-hub.png" width="900" alt="Select the module at left, then Open HV Strip at the upper right."></a>

*Figure 2 · Select the module at left, then Open HV Strip at the upper right.*

<a name="standalone-start"></a>
#### Open a standalone session

Start HV Strip using its normal launcher. To restore a specific project from an environment configured for HV Pro, run the module command below. Replace PATH with the folder containing hvstrip_project.json. The optional --focus argument takes an existing profile name.

```text
python -m HV_Strip_Progressive.gui.v2.app --project-root "PATH" --focus "Station A retained profile"
```

<a name="workspace-tools"></a>
#### Switch tools and recover a hidden panel

The four tabs are peer workspaces. Use the View menu or Ctrl+1 through Ctrl+4 to move between them. In View, toggle Files, Controls, Layers, **Properties** or Console when the panel you need is hidden.

<a href="images/03-view.png"><img src="images/03-view.png" width="219" alt="The View menu provides both tool navigation and panel visibility."></a>

*Figure 3 · The View menu provides both tool navigation and panel visibility.*

[↑ Chapter 1](#chapter-01) · [Contents](#contents)

---

### Save a project or open a previous run

<a name="project-create"></a>
#### Set the output folder

In Project → Setup, set the project name and output folder, then choose Save under Project file. The folder contains separate forward, strip and research directories. **Save as** writes another project document and keeps its recorded output root. Choose a new output root as well if the new exercise needs independent results.

<a href="images/04-project-file.png"><img src="images/04-project-file.png" width="474" alt="The project file controls sit directly below the output-folder summary."></a>

*Figure 4 · The project file controls sit directly below the output-folder summary.*

<a name="project-reopen"></a>
#### Restore the project

Choose Project → Setup → Project file → Open and select hvstrip_project.json. Compare the reopened profile name and layer table to the saved values. Focus a profile, check the intended run set and reassign any per-profile settings before a new calculation.

<a name="run-folder-open"></a>
#### Open only an existing Strip result

Expand Earlier strip runs and choose Re-open strip run. Select either the completed run directory or its strip subfolder. Read the step names, curve and picks in the Step Wizard. Open run folder in the review controls opens the directory in the file browser. If the first display is empty after opening, explicitly select the profile and step and verify the curve file.

[↑ Chapter 1](#chapter-01) · [Contents](#contents)

---

### Receive the retained velocity profile

<a name="profile-receive"></a>
#### Map the four supplied columns

Choose Project → Add data → File(s) → Choose file(s). Open the retained profile CSV. In the raw table, confirm Thickness, Vp, Vs and Density, with one header row. Choose thickness in metres, velocities in m/s, density in kg/m³ and the last row as half-space. Inspect the preview, choose Import this file, then open Profiles.

[Prepare the four columns in HV Invert](../hv_invert/README.md#transfer-recipe)

<a href="images/05-import.png"><img src="images/05-import.png" width="706" alt="The parsed table and depth profile preview the layer order before import."></a>

*Figure 5 · The parsed table and depth profile preview the layer order before import.*

| Layer | Thickness (m) | Vp (m/s) | Vs (m/s) | ρ (kg/m³) |
| --- | --- | --- | --- | --- |
| 1 | 2.199216 | 526.873 | 193.594 | 1930.923 |
| 2 | 1.807534 | 616.607 | 312.844 | 1973.298 |
| Half-space | 0 | 1646.916 | 975.439 | 2396.748 |

Depth is measured down from the surface. The two finite thicknesses sum to 4.006750 m. The zero in the last row identifies a half-space extending below that depth. All twelve supplied numbers survived save and reopen at full precision. Poisson’s ratio is a separate receiver field. This four-column transfer does not supply it.

[↑ Chapter 1](#chapter-01) · [Contents](#contents)

---

### Correct the import preview

<a name="profile-mapping"></a>
#### Resolve an invalid mapping

Read the roles immediately above the raw columns. A source without a Vs role cannot form this profile. Choose Vs for the velocity column, or use Reset to detected when the detected layout is correct. A valid preview shows the stepped profile and a parsed layer table. For another source, distinguish layer thickness, top depth, bottom depth and staircase coordinates before importing.

<a href="images/06-mapping.png"><img src="images/06-mapping.png" width="844" alt="The preview reports the missing Vs role. The corrected layer table is illustrated on the preceding page."></a>

*Figure 6 · The preview reports the missing Vs role. The corrected layer table is illustrated on the preceding page.*

<a name="profile-file-queue"></a>
#### Queue files and choose a worksheet

Choose multiple files in File(s). Select a queue item and inspect its reading settings. For a workbook, select the required Sheet and inspect the parsed rows again. In the two-sheet exercise the first thickness changed from 5 to 9 m when the second sheet was selected. Use Import all ready after each intended source is ready.

<a href="images/07-queue.png"><img src="images/07-queue.png" width="335" alt="The parsed worksheet shows the 9 m first layer and a terminal half-space."></a>

*Figure 7 · The parsed worksheet shows the 9 m first layer and a terminal half-space.*

[↑ Chapter 1](#chapter-01) · [Contents](#contents)

---

### Import model exports and property files

<a name="profile-multiple-models"></a>
#### Choose the intended Geopsy model

Load the multi-model export in File(s) and read the model-selection note. The current importer uses the lowest-misfit candidate. A two-model example selected model 2 with misfit 0.2. To use a different candidate, supply that model in a single-model file.

<a href="images/08-geopsy.png"><img src="images/08-geopsy.png" width="847" alt="The source recognition and model choice are shown before import."></a>

*Figure 8 · The source recognition and model choice are shown before import.*

<a name="profile-property-set"></a>
#### Assemble separate Vs, Vp and density profiles

Start with the Vs file and use Vs · Vp · ρ files (one profile). Check the discovered siblings or browse to supply them. On the Vs interfaces retains the Vs breakpoints and averages the other properties over those intervals. Every interface uses all property breakpoints. **Preview** the thicknesses and the final half-space, then import the assembled profile.

<a href="images/09-properties.png"><img src="images/09-properties.png" width="336" alt="The property-set preview gives the layer count and depth of the assembled model."></a>

*Figure 9 · The property-set preview gives the layer count and depth of the assembled model.*

Where interfaces differ, the Vp average preserves vertical travel time and the density average is thickness-weighted. Record which properties the files supplied and which the loader estimated.

[↑ Chapter 1](#chapter-01) · [Contents](#contents)

---

### Scan a folder or construct a profile

<a name="profile-folder"></a>
#### Select eligible sources from a directory

Choose Add data → Folder. Set the file types and Include sub-folders, then Scan folder. Inspect the status for each entry and clear unwanted rows. An error row can be sent to File(s) to fix its column mapping. Choose Import selected and check which profiles appear in Files.

<a href="images/10-folder.png"><img src="images/10-folder.png" width="847" alt="The folder scan distinguishes ready files from sources needing a mapping correction."></a>

*Figure 10 · The folder scan distinguishes ready files from sources needing a mapping correction.*

<a name="profile-manual-paste"></a>
#### Create a model from layers or a pasted table

Choose Add data → Manual. Start with Blank 3-layer, the focused profile, or Paste (Ctrl+V). Enter thickness and Vs for each finite layer, then review Vp, density and the final half-space. A four-column paste can retain explicit Vp and density. Choose Add to project after the draft is valid and save the project.

<a href="images/11-paste.png"><img src="images/11-paste.png" width="847" alt="Check the entered rows against the resulting stepped profile."></a>

*Figure 11 · Check the entered rows against the resulting stepped profile.*

[↑ Chapter 1](#chapter-01) · [Contents](#contents)

---

### Choose the run set

<a name="profile-scope"></a>
#### Distinguish focus from checked profiles

Click a row in Files to focus its profile. Use the checkboxes to define a batch. On Forward Model or HV Strip select Focused or Checked at the run bar. Read the name or count beside the option before pressing **Run**. A focused model can be outside the checked set.

<a href="images/12-scope.png"><img src="images/12-scope.png" width="735" alt="A focused row controls the displayed profile. The checkmarks identify the batch run set."></a>

*Figure 12 · A focused row controls the displayed profile. The checkmarks identify the batch run set.*

<a name="profile-assign-settings"></a>
#### Assign a configuration to specific profiles

Prepare the settings in the relevant tool, check the target profiles, then choose **Assign settings**. The assignment captures the settings for that tool. Editing the controls later can leave the earlier snapshot assigned. Reassign deliberately before rerunning. After reopening the project, select the run set and establish the assignments again.

Use a duplicate to test assignments. In the exercise only the checked duplicate received the Forward snapshot. A model without an assignment uses the current configuration.

[↑ Chapter 1](#chapter-01) · [Contents](#contents)

---

### Edit and export a profile

<a name="profile-edit"></a>
#### Apply or revert a layer edit

Choose Project → Profiles → Actions → Duplicate. Focus the duplicate in Files and edit its layer table. Revert restores its original values. Apply changes commits the edit to that profile and invalidates the results that depend on its former geometry. Save and reopen to confirm the change.

<a href="images/13-edit.png"><img src="images/13-edit.png" width="847" alt="Compare the layer table with the depth profile as the duplicate is edited."></a>

*Figure 13 · Compare the layer table with the depth profile as the duplicate is edited.*

<a name="profile-export-remove"></a>
#### Export a model or remove a duplicate

In the Actions group, use Export CSV or Export HVf and reopen the resulting file in the import preview. Check layer order, units and the terminal row. The native HVf text format rounds model properties to its written precision. To remove a practice model, focus its row and choose Remove. Read the confirmation before accepting.

In the exercise the first thickness in the duplicate increased by 0.20 m. The retained Station A model preserved its original upper layer and all supplied values.

[↑ Chapter 1](#chapter-01) · [Contents](#contents)

---

### Check preferences and job messages

<a name="app-preferences"></a>
#### Inspect external engine paths

Open File → **Settings** to inspect the HVf, gpell and Git Bash paths and default output folder. A status badge identifies an available installation. **Run** a small calculation to confirm that the selected engine actually works. Save settings stores preferences. Use Project → Setup → Save for project data.

<a href="images/14-preferences.png"><img src="images/14-preferences.png" width="562" alt="Engine paths can be configured separately. A blank field may use the packaged or detected dependency."></a>

*Figure 14 · Engine paths can be configured separately. A blank field may use the packaged or detected dependency.*

<a name="jobs-console"></a>
#### Locate an error or a completed operation

Open the Console from View. Progress shows queued work, Log gives the operation history, and Problems displays failures such as a missing project document. Read the named profile and output root before retrying. For a study or batch, cancellation takes effect at a supported phase or profile boundary.

<a href="images/15-problems.png"><img src="images/15-problems.png" width="882" alt="Problems reports the missing project file in the failed-open exercise."></a>

*Figure 15 · Problems reports the missing project file in the failed-open exercise.*

[↑ Chapter 1](#chapter-01) · [Contents](#contents)

<a name="chapter-02"></a>
## 02 · Forward response

*HV_Pro › HV Strip · Print pp. 13–16*

Select a profile and verify the checked run set. Keep the calculation engine and the frequency grid with the curves you save.

<details>
<summary><strong>In this chapter</strong></summary>

- [Select an engine in Setup](#forward-engine)
- [Specify the requested band](#forward-band)
- [Run the focused model](#forward-run)
- [Read a guided or manual pick](#forward-wizard)
- [Write the curve and shown picks](#forward-save)
- [Inspect All Profiles and its spread](#forward-ensemble)

</details>

### Choose the modeled response

<a name="forward-engine"></a>
#### Select an engine in Setup

Focus the retained profile. In Forward Model → Setup expand Engine. Select diffuse_field to compute the diffuse-field spectral ratio. sh_wave calculates vertical-incidence SH transfer and ellipticity evaluates Rayleigh-wave ellipticity through gpell. Each represents a different physical response. Use separate amplitude labels when comparing engines.

<a href="images/16-forward-map.png"><img src="images/16-forward-map.png" width="900" alt="A Engine and frequency controls. B Forward review and model. C Layers and Properties."></a>

*Figure 16 · A Engine and frequency controls. B Forward review and model. C Layers and Properties.*

<a href="images/17-engine.png"><img src="images/17-engine.png" width="694" alt="The primary diffuse-field run used stabilization with 1% damping and 50 body-wave points."></a>

*Figure 17 · The primary diffuse-field run used stabilization with 1% damping and 50 body-wave points.*

The inversion from which this profile was retained had a 16.3094 Hz target. Its normalized response lay within the measured spread at 31 of 148 selected frequencies. Strip takes the model as input and computes a response without fitting the observed curve. Use the engine named in the run record when describing a curve. The primary Forward and Strip calculations in this guide both completed with HVf. SH was run separately in Research.

[↑ Chapter 2](#chapter-02) · [Contents](#contents)

---

### Set the grid and calculate

<a name="forward-band"></a>
#### Specify the requested band

Expand Frequency band. For this profile set 2 and 60 Hz, 128 HVf points and log-spaced diffuse-field frequencies. Auto band from the model was enabled. Record the requested values and check the returned minimum, maximum and count in the saved curve.

<a href="images/18-band.png"><img src="images/18-band.png" width="694" alt="Setup distinguishes HVf point count, the setting for SH/ellipticity samples, and HVf frequency spacing."></a>

*Figure 18 · Setup distinguishes HVf point count, the setting for SH/ellipticity samples, and HVf frequency spacing.*

<a name="forward-run"></a>
#### Run the focused model

Select Focused at the bottom of Setup and choose **Run** forward. Wait for the completion state for Station A. In Review, select Profile Wizard. The returned curve has 128 finite ordinates over approximately 2–60 Hz. Its largest sampled H/V is 11.372 at 16.591 Hz.

<a href="images/19-focused.png"><img src="images/19-focused.png" width="471" alt="The run bar identifies the target and completion status. The lower frame illustrates a two-profile alternative."></a>

*Figure 19 · The run bar identifies the target and completion status. The lower frame illustrates a two-profile alternative.*

Ten Rayleigh and ten Love modes were requested for the baseline. The independently retained curve and the saved CSV agree to the precision of the file. In a separate test a 20–25 Hz request with 96 samples expanded to 5–70 Hz and 1,136 samples when model-based band selection was enabled.

[↑ Chapter 2](#chapter-02) · [Contents](#contents)

---

### Review and save the forward peak

<a name="forward-wizard"></a>
#### Read a guided or manual pick

In Review → Profile Wizard, inspect the curve beside the velocity model. With Strip workflow (recommended), the guided refined peak was 16.4500 Hz at H/V 11.3897. The column SH-mode guide was approximately 16.62 Hz. Both the sampled maximum and refined pick can be valid outputs of different operations.

<a href="images/20-curve.png"><img src="images/20-curve.png" width="900" alt="The red marker identifies the displayed refined pick. The raw maximum falls at a nearby grid frequency."></a>

*Figure 20 · The red marker identifies the displayed refined pick. The raw maximum falls at a nearby grid frequency.*

<a name="forward-save"></a>
#### Write the curve and shown picks

On a practice copy, choose Select f₀ or Secondary. Click on the curve for an interpolated value or drag across a band to select its sampled maximum. Review the displayed marker. Use Save outputs and inspect the profile’s forward folder. Read the frequency–amplitude columns in hv_curve.csv and compare peak_info.txt with the shown pick. Save the project to reopen its forward review.

<a href="images/21-save.png"><img src="images/21-save.png" width="632" alt="The save control publishes forward products for the calculated profiles. The file values below were read from the saved output."></a>

*Figure 21 · The save control publishes forward products for the calculated profiles. The file values below were read from the saved output.*

[↑ Chapter 2](#chapter-02) · [Contents](#contents)

---

### Compare two candidate profiles

<a name="forward-ensemble"></a>
#### Inspect All Profiles and its spread

Check and calculate both retained candidates. In Review → All Profiles, display both curves, the median and ±1σ. The two members here are distinct inversion hypotheses for Station A. The spread is calculated between model curves on a common grid. The observed station’s window-to-window uncertainty is a separate quantity.

<a href="images/22-ensemble.png"><img src="images/22-ensemble.png" width="900" alt="Both candidates have a resonance near 16.5 Hz. Their modeled responses form the displayed envelope."></a>

*Figure 22 · Both candidates have a resonance near 16.5 Hz. Their modeled responses form the displayed envelope.*

| Member or summary | Refined frequency (Hz) |
| --- | --- |
| Retained model 1 | 16.4500 |
| Retained model 2 | 16.5691 |
| Median modeled curve | 16.5207 |

Use Save all outputs and inspect the combined summary and median_hv_curve.csv in all_profile_output. Identify which members contributed before interpreting the median or its spread.

[↑ Chapter 2](#chapter-02) · [Contents](#contents)

<a name="chapter-03"></a>
## 03 · Progressive stripping

*HV_Pro › HV Strip · Print pp. 17–23*

Begin with the full profile. Read each child relative to its parent and distinguish a computed resonance from an interpreted interface.

<details>
<summary><strong>In this chapter</strong></summary>

- [Choose workflow or engine only](#strip-setup)
- [Read the new model after one peel](#strip-peel)
- [Navigate the modeled steps](#strip-wizard)
- [Identify the interfaces contributing to a peak](#strip-ledger)
- [Check a detection rule](#strip-method)
- [Compare an identified peak across steps](#strip-tracks)
- [Edit and finish on a separate copy](#strip-manual)
- [Read the overlay, summary and figures](#strip-outputs)
- [Check a reopened folder](#strip-recover)

</details>

### Configure the stripping run

<a name="strip-setup"></a>
#### Choose workflow or engine only

In HV Strip → Setup, choose the retained profile and Strip workflow (recommended). Check the engine, requested band, run scope and output root. The workflow includes guided picks and publishes results automatically. Engine only permits a separate manual review and **Finish** when automatic finishing is disabled. Preserve a separate run folder for alternate picks.

<a href="images/23-strip-map.png"><img src="images/23-strip-map.png" width="900" alt="A Setup and picking controls. B Step Wizard, spectrum and Vs. C Layer and Properties panels."></a>

*Figure 23 · A Setup and picking controls. B Step Wizard, spectrum and Vs. C Layer and Properties panels.*

Here the saved run_info.json identifies workflow and diffuse_field. For both short Station A models, Strip extended the requested upper limit from 60 to approximately 120 Hz and used 128 linearly spaced frequencies. The short-profile calculation can do this even when adaptive rescanning is disabled. Verify the effective band in each step’s saved curve.

[↑ Chapter 3](#chapter-03) · [Contents](#contents)

---

### Remove one interface

<a name="strip-peel"></a>
#### Read the new model after one peel

**Run** the workflow, open Step Wizard and compare Step0_2-layer with Step1_1-layer. The surface datum and first layer remain fixed. The deeper finite layer becomes the new half-space with its Vp, Vs and density preserved. The interface with the original half-space therefore disappears.

| Interval below surface | Step 0 · Vs (m/s) | Step 1 · Vs (m/s) |
| --- | --- | --- |
| 0–2.20 m | 193.6 | 193.6 |
| 2.20–4.01 m | 312.8 | 312.8 · new half-space |
| Below 4.01 m | 975.4 | 312.8 · continuation |

<a href="images/24-step-curves.png"><img src="images/24-step-curves.png" width="900" alt="Both lines use the same axes and come from the saved step curves. Dots mark the displayed, refined f₀."></a>

*Figure 24 · Both lines use the same axes and come from the saved step curves. Dots mark the displayed, refined f₀.*

The interface at 4.01 m disappears. The modeled principal peak shifts from 16.50 to 18.57 Hz and decreases from H/V 11.30 to 2.22. The model files retain 2.20 and 1.81 m after serialization. Their rounded geometry explains the slight difference from the full-precision project depth of 4.006750 m.

[↑ Chapter 3](#chapter-03) · [Contents](#contents)

---

### Follow a step into the interface ledger

<a name="strip-wizard"></a>
#### Navigate the modeled steps

Choose a profile in the Step Wizard. Select a step row or use Back and Next. The first displayed item, 1 of 2, corresponds to Step0_2-layer. Inspect the spectrum, Vs and selected peak before advancing. Show Vs, Interfaces and Previous step provide complementary context.

<a href="images/25-step-wizard.png"><img src="images/25-step-wizard.png" width="900" alt="The step selector, spectrum and velocity profile refer to the same run and step."></a>

*Figure 25 · The step selector, spectrum and velocity profile refer to the same run and step.*

Read the selection state in the step list. Auto identifies a calculated pick. A manual or confirmed pick and an absent pick have separate states. Use Auto-detect this step to recompute one selection or Auto-detect all to revisit the set. Work on a separate run copy when preserving earlier decisions.

To compare adjacent models, enable Previous step. The broken curve supplies the earlier response. Show Vs reveals the velocity column. Check the active bedrock interface before reporting VsAvg or depth. Choose Interfaces for the current step’s attribution.

[↑ Chapter 3](#chapter-03) · [Contents](#contents)

---

### Read the exported interface ledger

<a name="strip-ledger"></a>
#### Identify the interfaces contributing to a peak

With Step 0 selected, open Interfaces. The modeled fundamental is shared between the contrasts at 2.20 and 4.01 m. The saved primary share is 0.534 for the shallower contrast. Return to the wizard, choose Step 1 and reopen Interfaces. Only the 2.20 m contrast remains and its assigned share is 1.000.

<a href="images/26-ledger-export.png"><img src="images/26-ledger-export.png" width="900" alt="Step 0 native ledger. The 16.50 Hz principal peak is shared by both interfaces. The 73 Hz secondary has a different attribution."></a>

*Figure 26 · Step 0 native ledger. The 16.50 Hz principal peak is shared by both interfaces. The 73 Hz secondary has a different attribution.*

Read the geometric depth separately from the interface selected as bedrock in the wizard. For Step 0 the run report lists 4.01 m as the deepest interface, while the selected bedrock-depth field is 2.20 m. For Step 1 the two depths coincide.

[↑ Chapter 3](#chapter-03) · [Contents](#contents)

---

### Distinguish modes, tracks and secondary peaks

<a name="strip-method"></a>
#### Check a detection rule

Open Pick peaks and expand Peak picking. Select Strip workflow for model-guided picking or Lowest clear peak only for a simpler rule. Review the marked f₀ and the number and ordering of secondaries after running detection. A theoretical mode may be broad, weak or unexpressed. Report that state if the curve supports no accepted peak.

<a name="strip-tracks"></a>
#### Compare an identified peak across steps

In the Summary Table, follow P1 along the two ordered models. P identifies an original track. A newly exposed track can receive an H label. The model guide, an SH cross-check and a possible higher mode supply context. A frequency ratio by itself does not demonstrate a harmonic.

<a href="images/27-summary.png"><img src="images/27-summary.png" width="900" alt="The native Summary Table records step-specific picks and track identity."></a>

*Figure 27 · The native Summary Table records step-specific picks and track identity.*

| Saved quantity | Step 0 | Step 1 |
| --- | --- | --- |
| Guided f₀ (Hz) | 16.5013 | 18.5667 |
| Guided secondary (Hz) | 73.0018 | 71.0226 |
| Primary attribution | Shared · 53% / 47% | Clear · 100% |

The independent dual-resonance calculation returned different sampled primary values and did not resolve two separate resonances here. Keep its table distinct from the wizard picks. The Summary Table’s bedrock field reflects the current interface choice. The original model’s deepest interface is read from the layer geometry.

[↑ Chapter 3](#chapter-03) · [Contents](#contents)

---

### Save an explicit manual pick

<a name="strip-manual"></a>
#### Edit and finish on a separate copy

Choose Engine only on a separate run copy and disable automatic **Finish**. In the Step Wizard, select Step 0, choose the f₀ tool and click at the desired frequency. A band drag selects a sampled maximum. Check the step and marked value, change steps and return, then choose **Finish**. Choose Secondary to add another marker. Right-click an existing pick to remove it. Undo or Clear changes the working selection before **Finish**. Keep the numerical curve and the pick sidecar together.

<a href="images/28-manual.png"><img src="images/28-manual.png" width="900" alt="The separate practice run retains a manually chosen Step 0 frequency of 16.70 Hz."></a>

*Figure 28 · The separate practice run retains a manually chosen Step 0 frequency of 16.70 Hz.*

| Run | Shown Step 0 f₀ (Hz) | H/V | Source |
| --- | --- | --- | --- |
| Workflow baseline | 16.5013 | 11.3022 | auto |
| Manual copy | 16.7000 | 11.2060 | manual |

After reopening the manual run, the marker was still 16.70 Hz and the saved source was manual. The original and manual runs retained identical sampled curve files. Editing the marker changed the interpretation without recalculating the model.

[↑ Chapter 3](#chapter-03) · [Contents](#contents)

---

### Export and reopen the results

<a name="strip-outputs"></a>
#### Read the overlay, summary and figures

Choose All Steps and check the legend against the two step keys. In Summary Table compare the reported frequencies and amplitudes. In Figure Studio choose the run and figure. For a per-step plate, select the step first in Step Wizard. Use Export for an individual PNG, PDF or SVG, or Export all for the run’s set.

<a href="images/29-studio.png"><img src="images/29-studio.png" width="900" alt="Figure Studio has its own run and figure list. The per-step ledger follows the Step Wizard selection."></a>

*Figure 29 · Figure Studio has its own run and figure list. The per-step ledger follows the Step Wizard selection.*

<a name="strip-recover"></a>
#### Check a reopened folder

Use Project → Setup → Earlier strip runs → Re-open strip run. Reopen the published run and select its profile. The automatic workflow used HVf throughout. If a different run uses an SH fallback, report the engine recorded in run_info.json. Verify each step has a nonempty curve. A partial copy missing its second hv_curve.csv still listed both step names. Restore the intact folder, or rerun into a new folder if the source model and settings are available.

Compare the wizard pick with picked_peaks.json, the step summary, interfaces.csv and the printed report. Rounding can differ between the screen, CSV and report. The baseline step summaries reproduce 16.501 and 18.567 Hz at three decimals.

[↑ Chapter 3](#chapter-03) · [Contents](#contents)

<a name="chapter-04"></a>
## 04 · Engine comparison and field evidence

*HV_Pro › HV Strip · Print pp. 24–26*

Use a checked candidate to compare response calculations. Engine agreement, report completion and independent field validation are separate checks.

<details>
<summary><strong>In this chapter</strong></summary>

- [Set the study population and engines](#research-inputs)
- [Read each phase outcome](#research-phases)
- [Compare corresponding detected peaks](#research-metrics)
- [Check field-validation availability](#research-field)

</details>

### Compare engines on one checked profile

<a name="research-inputs"></a>
#### Set the study population and engines

Check only Station A in Files. In Research → Setup select Study the project’s CHECKED profiles. Choose diffuse_field and sh_wave and set the study band to 2–60 Hz with 128 frequencies. Use a clean research output folder so an older exported profile cannot enter the comparison.

<a href="images/30-research-map.png"><img src="images/30-research-map.png" width="900" alt="A Checked profile. B Source, engines and study band. C Figures, metrics and report."></a>

*Figure 30 · A Checked profile. B Source, engines and study band. C Figures, metrics and report.*

The checked profile is exported as a model before the comparison. To study a supplied model, first import it in Project. Clearing the checked-profile option exposes synthetic settings and a SoilGen directory. Here the local generator returned zero models for one requested random profile. Inspect the reported profile count before continuing. Use the checked-model route for this exercise.

[↑ Chapter 4](#chapter-04) · [Contents](#contents)

---

### Run the phases and inspect an incomplete study

<a name="research-phases"></a>
#### Read each phase outcome

Open **Run** & report and choose **Run** full study. The workbench loads profiles, runs the engines, computes metrics, checks field validation and writes the report. **Run** one phase allows a retry after the predecessor has completed. **Cancel** is cooperative between phases. An attempt to run Metrics before Comparison reports that comparison data are missing.

<a href="images/31-research-status.png"><img src="images/31-research-status.png" width="694" alt="Separate SH-only study. All five phase outcomes are visible, including zero field sites."></a>

*Figure 31 · Separate SH-only study. All five phase outcomes are visible, including zero field sites.*

> [!WARNING]
> In the two-engine run, both responses were calculated. Metrics then stopped on an array-condition error. This build consequently produced no native two-engine metrics table or report for that run. Preserve the calculation outcome before another run. For a native per-engine table, start a separate study with one checked engine. The SH-only run completed and wrote 16 files. Three optional plot types failed during rendering, including the curve-overlay grid.

<a href="images/32-research-table.png"><img src="images/32-research-table.png" width="900" alt="The SH-only native Metrics Tables view reports one successful model and two detected peaks."></a>

*Figure 32 · The SH-only native Metrics Tables view reports one successful model and two detected peaks.*

[↑ Chapter 4](#chapter-04) · [Contents](#contents)

---

### Check peak agreement and field evidence

<a name="research-metrics"></a>
#### Compare corresponding detected peaks

> [!WARNING]
> The native two-engine Metrics stage stopped after the responses were computed. This comparison uses an independent readback of the retained detector values and numerical arrays. Only the separate single-engine run produced its native report.

Research uses the first detected peak of each successful engine result. Both first peaks fell in the same grid bin near 16.5909 Hz. The absolute difference was 0.000006 Hz. This one eligible pair met the 0.5 Hz or 15% agreement rule. The independent readback used the returned detector values. It cannot establish performance across sites.

<a href="images/33-engine-pair.png"><img src="images/33-engine-pair.png" width="900" alt="Calculated Research responses, plotted from the retained numerical arrays. The two panels have the same frequency and amplitude limits."></a>

*Figure 33 · Calculated Research responses, plotted from the retained numerical arrays. The two panels have the same frequency and amplitude limits.*

<a name="research-field"></a>
#### Check field-validation availability

Read the Field validation phase status. This example reported No field sites configured and zero sites. A report image named field_validation can exist even in that state. Independent validation requires a measured site curve or peak with its own provenance and a matched model. The modeled agreement above measures agreement between engines.

The one-engine report’s f0_comparison.csv retains 16.59087157 Hz for SH. Its engine_statistics.csv records one successful result and zero failures. The comparison dataset stores detected peaks and timings. Preserve raw numerical arrays separately when a curve-level readback is needed.

[↑ Chapter 4](#chapter-04) · [Contents](#contents)

<a name="chapter-05"></a>
## 05 · Saved files and interpretation

*HV_Pro › HV Strip · Print pp. 27–28*

Use the saved project and its run folders to identify the recorded quantity. Refer to the interpretation key when comparing the full profile and the reduced models.

<details>
<summary><strong>In this chapter</strong></summary>

- [Locate the numerical source](#output-files)
- [Use the label and evidence together](#interpretation-key)

</details>

### Read the saved output

<a name="output-files"></a>
#### Locate the numerical source

Begin with the profile name and producing tool. For Strip, also record the step directory and mode. A project file can reference external runs. Copy its associated run folders when a result must remain portable.

| Location or file | Content and check |
| --- | --- |
| hvstrip_project.json | Saved layers, configuration, forward results and references to Strip run folders. |
| forward / profile / hv_curve.csv | Frequency and amplitude. Compare the selected pick with peak_info.txt. Read vs_profile.csv for the saved model. |
| forward / all_profile_output | Combined summaries and, where available, the median curve and between-model spread. |
| strip / profile / strip / Step… | Effective model text, hv_curve.csv and the per-step numerical summary. Inspect thickness, units, last row and frequency support. |
| strip / profile / strip | run_info.json identifies engine and mode. picked_peaks.json retains f₀, secondaries and their source. |
| strip / profile | interfaces.csv, progressive_stripping_summary.csv, figures and the progressive stripping report. |
| research / report | f0_comparison.csv, engine_statistics.csv, metrics.json and available figures. The paired metric requires a successful Metrics phase. |

Forward and Strip Step 0 used the same candidate and engine, with different grids. Linear interpolation of Step 0 onto all 128 Forward frequencies over their shared support gave an RMS amplitude difference of 0.0544 and a maximum absolute difference of 0.505. The comparison quantifies the effect of differing sampling and solver inputs over their common support.

[↑ Chapter 5](#chapter-05) · [Contents](#contents)

---

### Interpretation key

#### Use the label and evidence together

The following terms refer to this worked example. Keep the distinction between a model property, a computed curve, a reviewed pick and a field observation when reporting a result.

| Term | Meaning in this guide |
| --- | --- |
| Surface datum | Depth origin shared by all step models. Peeling preserves the shallow geometry. |
| Half-space | Final material continues indefinitely. A zero thickness in the exchange file identifies this terminal row. |
| Peel | Remove the deepest finite-layer boundary by promoting that finite material to half-space. The next response is computed for the changed model. |
| f₀ and secondary | Primary and additional peaks under the selected detection or manual-picking rule. A refined peak can lie between sampled frequencies. |
| Model guide | A predicted resonance of the model column. The curve can express it sharply, weakly or ambiguously. |
| Track and interface share | A track connects peak evidence across steps. A share describes the modeled attribution to a contrast. It is not a probability of field geology. |
| Diffuse-field H/V | Modeled horizontal-to-vertical spectral ratio for the selected model and forward settings. |
| SH transfer and ellipticity | Vertical-incidence SH transfer magnitude and Rayleigh-motion ellipticity. Their amplitude interpretations differ. |
| Ensemble spread | Variation across included model curves. Measured H/V uncertainty comes from observations. |
| Field validation | An independent comparison to measured site evidence. A saved model or agreement between engines alone cannot provide it. |

[↑ Chapter 5](#chapter-05) · [Contents](#contents) · [Download PDF](pdf/HV-Strip-Operator-Guide.pdf?raw=true) · [HV_Pro tutorials](../README.md) · [All software](../../README.md)
