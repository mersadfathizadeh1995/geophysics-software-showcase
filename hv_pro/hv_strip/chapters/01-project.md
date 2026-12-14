<a name="chapter"></a>
# 01 · Projects and velocity profiles

*HV_Pro › HV Strip · Print pp. 4–12*

[← HV Strip](../README.md) · [Contents](../README.md#contents) · [Forward response →](02-forward.md)

Open a blank project or reopen a saved run. For the station example use the [retained HV Invert profile](../../hv_invert/chapters/05-reference.md#transfer-recipe). The import routes below also accept independent model files.

### In this chapter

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

---

## Open the workbench

<a name="hub-launch"></a>
### Open from HV Hub

Open the teaching project in HV Hub. In Modules, select HV Strip and click **Open HV Strip**. A new module workspace opens on the Project tool. If the module has a saved project, the workbench can restore it. Import the retained station profile separately.

<a href="../images/02-hub.png"><img src="../images/02-hub.png" width="900" alt="Select the module at left, then Open HV Strip at the upper right."></a>

*Figure 2 · Select the module at left, then Open HV Strip at the upper right.*

<a name="standalone-start"></a>
### Open a standalone session

Start HV Strip using its normal launcher. To restore a specific project from an environment configured for HV Pro, run the module command below. Replace PATH with the folder containing hvstrip_project.json. The optional --focus argument takes an existing profile name.

```text
python -m HV_Strip_Progressive.gui.v2.app --project-root "PATH" --focus "Station A retained profile"
```

<a name="workspace-tools"></a>
### Switch tools and recover a hidden panel

The four tabs are peer workspaces. Use the View menu or Ctrl+1 through Ctrl+4 to move between them. In View, toggle Files, Controls, Layers, **Properties** or Console when the panel you need is hidden.

<a href="../images/03-view.png"><img src="../images/03-view.png" width="219" alt="The View menu provides both tool navigation and panel visibility."></a>

*Figure 3 · The View menu provides both tool navigation and panel visibility.*

[↑ Chapter 1](#chapter) · [All procedures](../README.md#contents)

---

## Save a project or open a previous run

<a name="project-create"></a>
### Set the output folder

In Project → Setup, set the project name and output folder, then choose Save under Project file. The folder contains separate forward, strip and research directories. **Save as** writes another project document and keeps its recorded output root. Choose a new output root as well if the new exercise needs independent results.

<a href="../images/04-project-file.png"><img src="../images/04-project-file.png" width="474" alt="The project file controls sit directly below the output-folder summary."></a>

*Figure 4 · The project file controls sit directly below the output-folder summary.*

<a name="project-reopen"></a>
### Restore the project

Choose Project → Setup → Project file → Open and select hvstrip_project.json. Compare the reopened profile name and layer table to the saved values. Focus a profile, check the intended run set and reassign any per-profile settings before a new calculation.

<a name="run-folder-open"></a>
### Open only an existing Strip result

Expand Earlier strip runs and choose Re-open strip run. Select either the completed run directory or its strip subfolder. Read the step names, curve and picks in the Step Wizard. Open run folder in the review controls opens the directory in the file browser. If the first display is empty after opening, explicitly select the profile and step and verify the curve file.

[↑ Chapter 1](#chapter) · [All procedures](../README.md#contents)

---

## Receive the retained velocity profile

<a name="profile-receive"></a>
### Map the four supplied columns

Choose Project → Add data → File(s) → Choose file(s). Open the retained profile CSV. In the raw table, confirm Thickness, Vp, Vs and Density, with one header row. Choose thickness in metres, velocities in m/s, density in kg/m³ and the last row as half-space. Inspect the preview, choose Import this file, then open Profiles.

[Prepare the four columns in HV Invert](../../hv_invert/chapters/05-reference.md#transfer-recipe)

<a href="../images/05-import.png"><img src="../images/05-import.png" width="706" alt="The parsed table and depth profile preview the layer order before import."></a>

*Figure 5 · The parsed table and depth profile preview the layer order before import.*

| Layer | Thickness (m) | Vp (m/s) | Vs (m/s) | ρ (kg/m³) |
| --- | --- | --- | --- | --- |
| 1 | 2.199216 | 526.873 | 193.594 | 1930.923 |
| 2 | 1.807534 | 616.607 | 312.844 | 1973.298 |
| Half-space | 0 | 1646.916 | 975.439 | 2396.748 |

Depth is measured down from the surface. The two finite thicknesses sum to 4.006750 m. The zero in the last row identifies a half-space extending below that depth. All twelve supplied numbers survived save and reopen at full precision. Poisson’s ratio is a separate receiver field. This four-column transfer does not supply it.

[↑ Chapter 1](#chapter) · [All procedures](../README.md#contents)

---

## Correct the import preview

<a name="profile-mapping"></a>
### Resolve an invalid mapping

Read the roles immediately above the raw columns. A source without a Vs role cannot form this profile. Choose Vs for the velocity column, or use Reset to detected when the detected layout is correct. A valid preview shows the stepped profile and a parsed layer table. For another source, distinguish layer thickness, top depth, bottom depth and staircase coordinates before importing.

<a href="../images/06-mapping.png"><img src="../images/06-mapping.png" width="844" alt="The preview reports the missing Vs role. The corrected layer table is illustrated on the preceding page."></a>

*Figure 6 · The preview reports the missing Vs role. The corrected layer table is illustrated on the preceding page.*

<a name="profile-file-queue"></a>
### Queue files and choose a worksheet

Choose multiple files in File(s). Select a queue item and inspect its reading settings. For a workbook, select the required Sheet and inspect the parsed rows again. In the two-sheet exercise the first thickness changed from 5 to 9 m when the second sheet was selected. Use Import all ready after each intended source is ready.

<a href="../images/07-queue.png"><img src="../images/07-queue.png" width="335" alt="The parsed worksheet shows the 9 m first layer and a terminal half-space."></a>

*Figure 7 · The parsed worksheet shows the 9 m first layer and a terminal half-space.*

[↑ Chapter 1](#chapter) · [All procedures](../README.md#contents)

---

## Import model exports and property files

<a name="profile-multiple-models"></a>
### Choose the intended Geopsy model

Load the multi-model export in File(s) and read the model-selection note. The current importer uses the lowest-misfit candidate. A two-model example selected model 2 with misfit 0.2. To use a different candidate, supply that model in a single-model file.

<a href="../images/08-geopsy.png"><img src="../images/08-geopsy.png" width="847" alt="The source recognition and model choice are shown before import."></a>

*Figure 8 · The source recognition and model choice are shown before import.*

<a name="profile-property-set"></a>
### Assemble separate Vs, Vp and density profiles

Start with the Vs file and use Vs · Vp · ρ files (one profile). Check the discovered siblings or browse to supply them. On the Vs interfaces retains the Vs breakpoints and averages the other properties over those intervals. Every interface uses all property breakpoints. **Preview** the thicknesses and the final half-space, then import the assembled profile.

<a href="../images/09-properties.png"><img src="../images/09-properties.png" width="336" alt="The property-set preview gives the layer count and depth of the assembled model."></a>

*Figure 9 · The property-set preview gives the layer count and depth of the assembled model.*

Where interfaces differ, the Vp average preserves vertical travel time and the density average is thickness-weighted. Record which properties the files supplied and which the loader estimated.

[↑ Chapter 1](#chapter) · [All procedures](../README.md#contents)

---

## Scan a folder or construct a profile

<a name="profile-folder"></a>
### Select eligible sources from a directory

Choose Add data → Folder. Set the file types and Include sub-folders, then Scan folder. Inspect the status for each entry and clear unwanted rows. An error row can be sent to File(s) to fix its column mapping. Choose Import selected and check which profiles appear in Files.

<a href="../images/10-folder.png"><img src="../images/10-folder.png" width="847" alt="The folder scan distinguishes ready files from sources needing a mapping correction."></a>

*Figure 10 · The folder scan distinguishes ready files from sources needing a mapping correction.*

<a name="profile-manual-paste"></a>
### Create a model from layers or a pasted table

Choose Add data → Manual. Start with Blank 3-layer, the focused profile, or Paste (Ctrl+V). Enter thickness and Vs for each finite layer, then review Vp, density and the final half-space. A four-column paste can retain explicit Vp and density. Choose Add to project after the draft is valid and save the project.

<a href="../images/11-paste.png"><img src="../images/11-paste.png" width="847" alt="Check the entered rows against the resulting stepped profile."></a>

*Figure 11 · Check the entered rows against the resulting stepped profile.*

[↑ Chapter 1](#chapter) · [All procedures](../README.md#contents)

---

## Choose the run set

<a name="profile-scope"></a>
### Distinguish focus from checked profiles

Click a row in Files to focus its profile. Use the checkboxes to define a batch. On Forward Model or HV Strip select Focused or Checked at the run bar. Read the name or count beside the option before pressing **Run**. A focused model can be outside the checked set.

<a href="../images/12-scope.png"><img src="../images/12-scope.png" width="735" alt="A focused row controls the displayed profile. The checkmarks identify the batch run set."></a>

*Figure 12 · A focused row controls the displayed profile. The checkmarks identify the batch run set.*

<a name="profile-assign-settings"></a>
### Assign a configuration to specific profiles

Prepare the settings in the relevant tool, check the target profiles, then choose **Assign settings**. The assignment captures the settings for that tool. Editing the controls later can leave the earlier snapshot assigned. Reassign deliberately before rerunning. After reopening the project, select the run set and establish the assignments again.

Use a duplicate to test assignments. In the exercise only the checked duplicate received the Forward snapshot. A model without an assignment uses the current configuration.

[↑ Chapter 1](#chapter) · [All procedures](../README.md#contents)

---

## Edit and export a profile

<a name="profile-edit"></a>
### Apply or revert a layer edit

Choose Project → Profiles → Actions → Duplicate. Focus the duplicate in Files and edit its layer table. Revert restores its original values. Apply changes commits the edit to that profile and invalidates the results that depend on its former geometry. Save and reopen to confirm the change.

<a href="../images/13-edit.png"><img src="../images/13-edit.png" width="847" alt="Compare the layer table with the depth profile as the duplicate is edited."></a>

*Figure 13 · Compare the layer table with the depth profile as the duplicate is edited.*

<a name="profile-export-remove"></a>
### Export a model or remove a duplicate

In the Actions group, use Export CSV or Export HVf and reopen the resulting file in the import preview. Check layer order, units and the terminal row. The native HVf text format rounds model properties to its written precision. To remove a practice model, focus its row and choose Remove. Read the confirmation before accepting.

In the exercise the first thickness in the duplicate increased by 0.20 m. The retained Station A model preserved its original upper layer and all supplied values.

[↑ Chapter 1](#chapter) · [All procedures](../README.md#contents)

---

## Check preferences and job messages

<a name="app-preferences"></a>
### Inspect external engine paths

Open File → **Settings** to inspect the HVf, gpell and Git Bash paths and default output folder. A status badge identifies an available installation. **Run** a small calculation to confirm that the selected engine actually works. Save settings stores preferences. Use Project → Setup → Save for project data.

<a href="../images/14-preferences.png"><img src="../images/14-preferences.png" width="562" alt="Engine paths can be configured separately. A blank field may use the packaged or detected dependency."></a>

*Figure 14 · Engine paths can be configured separately. A blank field may use the packaged or detected dependency.*

<a name="jobs-console"></a>
### Locate an error or a completed operation

Open the Console from View. Progress shows queued work, Log gives the operation history, and Problems displays failures such as a missing project document. Read the named profile and output root before retrying. For a study or batch, cancellation takes effect at a supported phase or profile boundary.

<a href="../images/15-problems.png"><img src="../images/15-problems.png" width="882" alt="Problems reports the missing project file in the failed-open exercise."></a>

*Figure 15 · Problems reports the missing project file in the failed-open exercise.*

[↑ Chapter 1](#chapter) · [All procedures](../README.md#contents)

---

[← HV Strip](../README.md) · [Contents](../README.md#contents) · [Forward response →](02-forward.md)

[Read PDF](../pdf/HV-Strip-Operator-Guide.pdf) · [Download PDF (28 pages)](../pdf/HV-Strip-Operator-Guide.pdf?raw=true)
