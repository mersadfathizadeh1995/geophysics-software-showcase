# SW_Pro · SW_Transform

**Part I** · Windows `0.1.0` · [Download PDF (24 pages)](pdf/SW_Pro_Part_01.pdf?raw=true) · [Contents](#contents) · [Part II · SW_Trim](../sw_trim/README.md)

Use SW_Transform to generate dispersion images and pick phase velocities from field recordings. Set up the survey in SW_Pro, process three acquisitions and mark the runs for SW_Trim.

<a href="images/01-opening.png"><img src="images/01-opening.png" width="900" alt="SW Pro inventory of marked runs beside the cylindrical FDBF dispersion image for the hammer shot at −5 m."></a>

*The SW Pro project inventory and the FDBF dispersion image for a hammer shot at −5 m.*

## Contents

Follow the first acquisition in order. The later sections reuse its setup for a second source, the transverse component, a method comparison and a sliding sub-array example.

| Chapter | Procedures |
| --- | --- |
| **SW Pro** | [Read the SW Pro project overview](#read-the-sw-pro-project-overview) · [Create and reopen a project](#create-and-reopen-a-project) · [Open SW_Transform from the Hub](#open-sw_transform-from-the-hub) |
| **Survey design** | [Read the SW_Transform workspace](#read-the-sw_transform-workspace) · [Create a dataset and an acquisition](#create-a-dataset-and-an-acquisition) · [Enter receiver geometry and source positions](#enter-receiver-geometry-and-source-positions) · [Load the hammer files and remove the centre shot](#load-the-hammer-files-and-remove-the-centre-shot) · [Confirm the full array and preview a record](#confirm-the-full-array-and-preview-a-record) |
| **Transformation** | [Read an FDBF spectrum](#read-an-fdbf-spectrum) · [Set the FDBF method and sampling](#set-the-fdbf-method-and-sampling) · [Run the Rayleigh hammer acquisition](#run-the-rayleigh-hammer-acquisition) · [Process Rayleigh vibroseis records](#process-rayleigh-vibroseis-records) · [Process the Love hammer records](#process-the-love-hammer-records) · [Read spectra from two acquisitions](#read-spectra-from-two-acquisitions) |
| **Method comparison** | [Compare four methods on one shot](#compare-four-methods-on-one-shot) · [Interpret the comparison figure](#interpret-the-comparison-figure) · [Locate the adaptive beamformer settings](#locate-the-adaptive-beamformer-settings) |
| **Results and figures** | [Inspect a saved run in Results](#inspect-a-saved-run-in-results) · [Review the saved figures](#review-the-saved-figures) |
| **Sliding sub-arrays** | [Create sliding sub-arrays from one shot](#create-sliding-sub-arrays-from-one-shot) · [Review the seven sub-arrays](#review-the-seven-sub-arrays) |
| **Files for SW Trim** | [Locate the inputs for SW Trim](#locate-the-inputs-for-sw-trim) |

**Starting materials**

The example uses three input folders. Use the corresponding field recordings from your survey when following the procedure.

| Acquisition | Recording files | Component |
| --- | --- | --- |
| `Rayleigh_Hammer` | SEG-2 | Vertical |
| `Rayleigh_Vibroseis` | MAT | Vertical |
| `Love_Hammer` | SEG-2 | Transverse |

The survey sections give the receiver geometry and signed position of each shot.

## Read the SW Pro project overview

*SW Pro › Project overview*

The Hub is the starting point for a surface-wave project. This overview shows the example after processing, so you can see where each result will appear.

<a href="images/02-hub-map.png"><img src="images/02-hub-map.png" width="900" alt="Hub overview with the project controls, modules, acquisition inventory and activity log outlined A to D."></a>

*The reopened Hub. The four outlined areas correspond to the letters below.*

- **A · Project controls.** The header identifies the current project. **Open folder** opens its directory. **Switch project** returns to the welcome page.
- **B · Modules.** SW_Transform processes the field records. SW Trim supports curve editing and averaging. The sidebar distinguishes an active module from one available to add.
- **C · Project data.** Each row identifies a dataset and acquisition. The SW_Transform column counts its runs and marks.
- **D · Activity.** The history records module launches, imports, completed runs and selections. Use it to trace a result.

**Check** · The project overview identifies the source acquisition for each set of transform runs.

[↑ Contents](#contents)

## Create and reopen a project

*SW Pro › Welcome*

Start in the Hub. One project folder holds the work of both surface-wave applications.

1. Enter `MASW_Example` in **Name**. Choose a writable parent folder in **Location**. The line below the fields shows the new project directory.
2. Choose **Create project**. The project overview opens. The project file and its module folders live together.
3. To resume later, choose the project card under **Recent projects**. If the card is absent, choose **Open an existing project** and browse to its folder.

<a href="images/03-create.png"><img src="images/03-create.png" width="726" alt="The new project form with Name and Location, followed by the saved MASW_Example card under Recent projects."></a>

*The welcome page supplies the project fields and a separate recent-project entry.*

**Check** · The Hub header displays `MASW_Example` after reopening.

[↑ Contents](#contents)

## Open SW_Transform from the Hub

*SW Pro › Project overview › SW_Transform*

SW Pro links two applications in this release. SW_Transform processes recordings into dispersion data. SW Trim uses those data for curve selection, editing and delivery.

1. In the left column choose SW_Transform. On first use, add/open the module. Subsequent visits show its project contents.
2. Choose **Open SW_Transform**. The second window opens on the module for this project. Keep the Hub available for returning to the inventory.
3. Read **Contents** from dataset to acquisition to run. **Files** opens the module directory tree. **History** lists the module’s recorded actions.

<a href="images/04-workspace.png"><img src="images/04-workspace.png" width="900" alt="SW_Transform inventory with acquisition runs, marks and the Open SW_Transform button."></a>

*The module inventory, marked runs and launch control in the released Hub.*

**Check** · SW_Transform opens with the teaching project in its tree.

[↑ Contents](#contents)

## Read the SW_Transform workspace

*SW_Transform › Project › Survey & Shots › Process*

One tree carries the dataset, acquisition and run through the workflow. The selected tab determines which controls and preview appear beside it.

<a href="images/05-transform-map.png"><img src="images/05-transform-map.png" width="900" alt="SW_Transform with the project tree, workflow tabs, method controls, aperture and waveform, shot list and log outlined A to F."></a>

*Release workspace with the full-spread hammer example. The following sections enlarge the relevant controls.*

- **A · Project tree.** Select the acquisition you intend to edit. A completed run is nested beneath that acquisition.
- **B · Workflow tabs.** **Project** and **Survey & Shots** establish the inputs. **Sub-Arrays** and **Review & Preview** establish the aperture. **Process**, **Results** and **Figures** use that definition.
- **C · Process controls.** Choose the transform, inspect its settings and run it.
- **D · Preview.** The shaded aperture and traces show the active shot.
- **E · Shot tree.** Check the sub-array and source.
- **F · Run log.** Progress and completion appear below the waveform.

**Check** · Before starting a run, you can identify its acquisition, sub-array, shot and processing method on one screen.

[↑ Contents](#contents)

## Create a dataset and an acquisition

*SW_Transform › Project tree*

A dataset identifies a wave type and recording component. An acquisition holds files, source type, geometry and its processing runs.

1. Right-click the project name and choose **New dataset…** and enter Rayleigh, choose rayleigh and vertical, then confirm.
2. Right-click Rayleigh and choose **New acquisition…** and enter Hammer, choose Hammer, and confirm.
3. Select Hammer and open **Survey & Shots**. Add the Rayleigh vibroseis acquisition and Love dataset when you reach those exercises.

<a href="images/06-hierarchy.png"><img src="images/06-hierarchy.png" width="900" alt="New dataset and New acquisition menus, with entries for vertical Rayleigh data and a hammer acquisition."></a>

*The two open context menus and the matching entry dialogs.*

**Check** · The project tree contains Rayleigh with Hammer directly beneath it.

[↑ Contents](#contents)

## Enter receiver geometry and source positions

*SW_Transform › Survey & Shots › Array Geometry*

Use one along-line coordinate system in metres. Receiver position, source position and source offset answer different questions.

1. Choose **Uniform**. Enter the channel count, spacing and first receiver position from the survey record.
2. For `24` receivers the spread has `23` intervals. The hammer spread ends at `46 m`. On that spread, a source at `+48 m` is `2 m` beyond the last receiver; a source at `−5 m` is `5 m` before the first.
3. Keep signed positions in the shot table. Confirm the end receivers and the midpoint in the schematic before selecting a sub-array.

<a href="images/07-geometry.png"><img src="images/07-geometry.png" width="900" alt="Uniform geometry for 24 receivers spaced 2 m apart, with the shot positions around the receiver line."></a>

*Uniform-array inputs and source markers along the receiver line.*

**Geometry used in the three acquisitions**

| Acquisition | Component | Receivers | Spacing | End positions | Midpoint |
| --- | --- | --- | --- | --- | --- |
| Rayleigh / Hammer | Vertical | `24` | `2 m` | `0 to 46 m` | `23 m` |
| Rayleigh / Vibroseis | Vertical | `24` | `4 m` | `0 to 92 m` | `46 m` |
| Love / Hammer | Transverse | `24` | `2 m` | `0 to 46 m` | `23 m` |

**Check** · Both hammer acquisitions span `0–46 m`. The vibroseis spread spans `0–92 m`.

[↑ Contents](#contents)

## Load the hammer files and remove the centre shot

*SW_Transform › Survey & Shots › Shot Files*

Shot numbers identify recordings. The signed distances come from the field geometry and can be checked against the software’s detection.

1. Choose **Load Files…** and select the Rayleigh hammer SEG-`2` files. If you load `1.dat` through `9.dat` together, the table initially contains nine rows.
2. Compare the **Source (m)** cells with the key below. Double-click a shot’s source cell to correct it. Select `5.dat` at `+23 m` and choose **Remove**. This edits the acquisition list.
3. Select `7.dat`. Locate the source to the left of receiver `1` and inspect its waveform. Keep the eight exterior sources for this full-spread example.

<a href="images/08-sources.png"><img src="images/08-sources.png" width="900" alt="Nine hammer records before removal of the centre shot and the eight retained records afterwards."></a>

*The before and after tables retain every data row. The selected centre shot is visible in the first table.*

**Rayleigh hammer field key**

| Rayleigh file | Source x (m) | Use |
| --- | --- | --- |
| `1.dat` | `+66` | Keep |
| `2.dat` | `+56` | Keep |
| `3.dat` | `+51` | Keep |
| `4.dat` | `+48` | Keep |
| `5.dat` | `+23` | **Remove** |
| `6.dat` | `−2` | Keep |
| `7.dat` | `−5` | Keep |
| `8.dat` | `−10` | Keep |
| `9.dat` | `−20` | Keep |

**Check** · Eight Rayleigh hammer records remain, with four forward and four reverse sources.

[↑ Contents](#contents)

## Confirm the full array and preview a record

*SW_Transform › Sub-Arrays › Review & Preview*

A sub-array identifies the receivers that contribute to each transform and the midpoint attached to its output.

1. Open **Sub-Arrays**. Choose **Single array**, use **All channels** and keep the **Single array** method. In **Shot assignment** use **All usable shots**.
2. Generate or regenerate if necessary, inspect the full row and choose **Confirm selection**. Confirm the `24`-channel aperture and its assigned shots.
3. In **Review & Preview** select the full array and a shot. Compare the shaded receiver span, source marker and record before opening **Process**.

<a href="images/09-array.png"><img src="images/09-array.png" width="900" alt="Single-array settings, Confirm selection and the shaded receiver aperture above the recorded waveforms."></a>

*Array selection, confirmation and a preview of the assigned record.*

**Check** · The hammer result will use channels `1–24` and a single midpoint of `23 m`.

[↑ Contents](#contents)

## Read an FDBF spectrum

*SW_Transform › Process › Processing Method*

Use FDBF (frequency-domain beamforming) as the starting method for this exercise. At each frequency the software tests trial phase velocities and measures how coherently the receiver signals align.

1. Read frequency in hertz horizontally and phase velocity in metres per second vertically. Colour gives normalized beam power. Warmer regions indicate greater coherence at that frequency.
2. White markers are automatic column picks. For `7.dat` the exported pick at `20.00 Hz` is `138.43 m/s`. Follow the picks’ continuity across neighbouring frequencies. Isolated maxima and abrupt jumps deserve inspection in the individual spectra.
3. For the nearby hammer sources choose cylindrical steering and square-root distance weighting. This release evaluates the cylindrical FDBF steering kernel at receiver-relative distances.

<a href="images/10-spectrum.png"><img src="images/10-spectrum.png" width="900" alt="White velocity picks on the Rayleigh FDBF spectrum for a hammer at −5 m and a 23 m midpoint."></a>

*Fresh release export for 7.dat, source −5 m, full spread, midpoint 23 m. The frequency axis is logarithmic.*

**Check** · A picked point gives phase velocity at one frequency. A shear-wave velocity profile requires later interpretation and inversion.

[↑ Contents](#contents)

## Set the FDBF method and sampling

*SW_Transform › Settings › Processing*

The **Process** selector can initially show `ps` for a hammer acquisition. Choose `fdbf` explicitly and inspect its settings for the active acquisition.

1. In **Processing Limits** enter `0 to 100 Hz` and `0 to 2,500 m/s`. Under **FDBF Options**, enable **Cylindrical steering (near-field)** and select **Sqrt distance**.
2. Use **Column peaks** for extraction. Expand **Advanced** and set **Velocity Grid** to `4,000` samples and log spacing. The on-screen note explains the effective lower bound of `1 m/s` for the entered zero.
3. For hammer SEG-`2,` enter `0 to 1 s`, enable downsampling, choose factor `16,` and set **FFT Size (numf)** to `4,000`. Save with **OK**.

> [!WARNING]
> Keep the other settings at their defaults unless your acquisition or analysis requires a specific change.

> [!NOTE]
> Grid size samples trial velocities. FFT size controls the frequency calculation for the time-domain recordings. These numbers happen to be equal in the hammer example.

<a href="images/11-sampling.png"><img src="images/11-sampling.png" width="736" alt="Cylindrical steering, square-root weighting, logarithmic velocity grid, time gate, downsampling and FFT size."></a>

*Method options and advanced sampling controls in the hammer processing profile.*

**Check** · The **Process** method reads `fdbf` and the active hammer profile has a `4,000`-sample logarithmic velocity grid.

[↑ Contents](#contents)

## Run the Rayleigh hammer acquisition

*Rayleigh / Hammer › Process › Run Workflow*

Each saved project run belongs to one acquisition. Run the complete eight-record acquisition using the confirmed full array.

1. Select Rayleigh / Hammer. In **Process**, verify `fdbf`, a single full sub-array and the eight exterior shots in the right-hand tree.
2. Choose **Run Workflow**. Read the **Log** and status beneath the preview. Wait for the completed run and its eight records before changing acquisition.
3. In the project tree, right-click the completed run and choose **Select** to mark it for SW Trim. The run is identified by its acquisition and run name together.

> [!NOTE]
> **Project**-mode execution reads the acquisition’s saved shot list in `0.1.0`. For a one-shot method check, use the dedicated one-record acquisition shown later.

<a href="images/12-run.png"><img src="images/12-run.png" width="662" alt="Run Workflow, eight selected hammer sources and the Select command in the saved run menu."></a>

*The Process controls, eight assigned shots and the saved run’s context menu.*

**Check** · Rayleigh / Hammer / `fdbf-cyl_001` contains eight records at midpoint `23 m`.

[↑ Contents](#contents)

## Process Rayleigh vibroseis records

*Rayleigh / Vibroseis › Survey & Shots › Process*

These four MAT files contain transfer functions sampled in frequency. They use a different receiver spread from the hammer data.

1. Under Rayleigh create Vibroseis with the vibroseis source type. Load `DPsv00001.mat` through `DPsv00004.mat`. Set their source positions in file order to `−5,` `−10,` `−20` and `−30 m`.
2. Open **Array Geometry** after switching acquisitions. Enter `24` channels, `4 m` spacing and first receiver at `0 m`. Confirm `92 m` end-to-end and midpoint `46 m` in the preview. Use one full sub-array.
3. Choose `fdbf`, cylindrical steering, **Sqrt distance**, **Column peaks** and the same frequency/velocity limits and `4,000`-value velocity grid. Run and mark the resulting run.

> [!NOTE]
> The MAT transform uses the frequency bins already in the transfer functions. The time gate, downsampling and FFT controls apply to SEG-`2` recordings.

<a href="images/13-vib.png"><img src="images/13-vib.png" width="900" alt="Four vibroseis transfer functions with signed source positions and a 92 m spread at 4 m spacing."></a>

*The geometry editor, the four MAT inputs and the extent of the receiver line.*

**Check** · Four forward records fall at midpoint `46 m` in Rayleigh / Vibroseis.

[↑ Contents](#contents)

## Process the Love hammer records

*Love / Hammer › Survey & Shots › Process*

Keep the transverse-component records in a Love dataset. Its Hammer acquisition can share a display name with the vertical acquisition because each belongs to its own dataset.

1. Create Love with wave love and component transverse. Add Hammer and choose the hammer source type. Load `10.dat` through `18.dat`.
2. Enter or verify the signed source positions below. **Remove** `14.dat` at `+23 m`. Use the `24`-channel, `2 m` array and confirm a single full sub-array.
3. Apply the same hammer FDBF settings, run the eight records and mark the completed run. Confirm the dataset name before reading the output directory.

<a href="images/14-love.png"><img src="images/14-love.png" width="900" alt="Love dataset with the transverse hammer acquisition and eight exterior sources after the centre shot was removed."></a>

*The Love acquisition and its exterior shots in the survey table.*

**Love hammer field key**

| Love file | Source x (m) | Use |
| --- | --- | --- |
| `10.dat` | `+66` | Keep |
| `11.dat` | `+56` | Keep |
| `12.dat` | `+51` | Keep |
| `13.dat` | `+48` | Keep |
| `14.dat` | `+23` | **Remove** |
| `15.dat` | `−2` | Keep |
| `16.dat` | `−5` | Keep |
| `17.dat` | `−10` | Keep |
| `18.dat` | `−20` | Keep |

**Check** · Love / Hammer has four forward and four reverse records at midpoint `23 m`.

[↑ Contents](#contents)

## Read spectra from two acquisitions

*SW_Transform › Figures › Individual spectra*

These independent products use the same nominal source coordinate. Their components, spread lengths and inputs differ.

<a href="images/15-spectra-pair.png"><img src="images/15-spectra-pair.png" width="900" alt="Rayleigh vibroseis and Love hammer spectra with picks at the same source position on different spreads."></a>

*Two native single-shot FDBF exports. Each source is at −5 m in its own acquisition.*

1. Read the title and midpoint before comparing images. The Rayleigh vibroseis example uses a `92 m` vertical-component spread. The Love hammer example uses a `46 m` transverse-component spread.
2. On these examples the frequency axes are logarithmic and their displayed lower limits differ. Use the white picks to locate the extracted values and the surrounding colour to judge how clearly each is expressed. The native figures retain the software’s axes and individual colour scales.

**Check** · The Rayleigh example reports midpoint `46 m` and the Love example reports midpoint `23 m`.

[↑ Contents](#contents)

## Compare four methods on one shot

*Rayleigh / Method check › Process › Compare*

Use a separate one-record hammer acquisition to hold the input fixed across the four panels. Leave the three production FDBF runs marked in the project.

1. Create Rayleigh / **Method** check as a hammer acquisition, load only `7.dat` and set source `−5 m`. Verify the same `24` receivers, `2 m` spacing and full array.
2. Choose compare in **Process**. In **Settings** › **Processing** add the `fdbf`, `fk`, `ps` and `ss` panels in that order. Choose time domain for `ss`. Keep the input, frequency limits and geometry common.
3. For this small comparison use `400` trial velocities, the same `0–1 s` time window and FFT size `4,000`. Choose **Run Workflow**. The log identifies `7.dat`. Leave the comparison run unmarked.

<a href="images/16-one.png"><img src="images/16-one.png" width="730" alt="Comparison panels ordered FDBF, FK, PS and SS, with a single checked recording, 7.dat."></a>

*Comparison panel order and the single saved source record.*

**Check** · The comparison uses one physical shot and produces four method records at midpoint `23 m`.

[↑ Contents](#contents)

## Interpret the comparison figure

*Rayleigh / Method check › Figures › Comparison image*

A method comparison tests how the transform changes an image of one recording. Start with bands that can be followed across panels.

1. Read from left to right. The top row shows frequency-domain beamforming (FDBF) and frequency–wavenumber (FK). The bottom row shows phase shift (PS) and slant stack (SS).
2. Compare the frequency and phase velocity of coherent ridges and the locations of automatic picks. Each method normalizes its own spectrum.
3. When you need only one alternative, select that method under **Process** for a separately saved run. Retain the acquisition geometry so the comparison remains interpretable.

<a href="images/17-compare.png"><img src="images/17-compare.png" width="900" alt="Four dispersion images for 7.dat. FDBF and FK appear above phase shift and slant stack."></a>

*Native four-panel comparison of 7.dat. The panels share the same acquisition and the comparison grid.*

**Check** · All four panels name the same midpoint, input source and spread.

[↑ Contents](#contents)

## Locate the adaptive beamformer settings

*SW_Transform › Settings › Processing › acb*

ACB is an optional adaptive beamformer. It uses a cross-spectral matrix and source-relative steering to evaluate trial velocities.

1. Select `acb` and expand **ACB Options**. **Capon** estimates spectral power. **MUSIC** uses a subspace pseudo-spectrum.
2. The illustrated **Capon** setting uses cylindrical (source-relative) steering and frequency smoothing over three bins. **Forward–backward averaging**, spatial smoothing and diagonal loading are visible below.
3. Use these controls for a focused method study. Vibroseis MAT supports FDBF, PS and ACB in this release. For the three primary runs in this tutorial, return to `fdbf` or select the existing FDBF run in the tree.

<a href="images/18-acb.png"><img src="images/18-acb.png" width="726" alt="Capon estimator and cylindrical steering with frequency smoothing and covariance controls."></a>

*The installed ACB controls. The four-panel field comparison on the preceding section uses FDBF, FK, PS and SS.*

**Check** · The active estimator and steering convention are visible together in **ACB Options**.

[↑ Contents](#contents)

## Inspect a saved run in Results

*SW_Transform › Results*

**Results** provides a spatial overview of the survey and its data. Use this view to confirm which acquisition and midpoint you opened.

1. Right-click the completed Rayleigh / Hammer run in the project tree and choose **Open in Results**. Check the active run name above the layers.
2. Use the layer tree to identify the array, shot positions and data for the midpoint. Use **Fit** or zoom to inspect the drawing.
3. Return to the project tree when you need another acquisition. Continue to **Figures** for the exported spectra at a readable scale.

<a href="images/19-results.png"><img src="images/19-results.png" width="900" alt="Results view linking the shot positions along the receiver line to their dispersion panels."></a>

*Results with the completed Rayleigh hammer run loaded.*

**Check** · The active run is the Rayleigh hammer full array, associated with the `23 m` midpoint.

[↑ Contents](#contents)

## Review the saved figures

*SW_Transform › Figures*

Use **Figures** to inspect the actual images produced by the run. The list follows the output folders and midpoint grouping.

1. Open **Figures** for the desired run. Expand `midpoint_23.0m` or `midpoint_46.0m` in the figure list and select an image.
2. Read the method, source position, offset and direction in the title. Use **Fit** for an overview and the zoom controls for close inspection.
3. Choose **Open in Explorer** to locate the run output. Keep the figure, picked curves and underlying spectrum together when transferring the project.

<a href="images/20-figures.png"><img src="images/20-figures.png" width="900" alt="The midpoint folder, selected shot image and the zoom and file controls in Figures."></a>

*The Figures tab showing a native saved spectrum with its figure list.*

**Check** · An individual exported spectrum can be traced to its run, midpoint and source position.

[↑ Contents](#contents)

## Create sliding sub-arrays from one shot

*Vibroseis_Sliding › Rayleigh / Vibroseis › Sub-Arrays*

Use one source and move a `12`-receiver window along the `24`-channel spread. Each move advances two geophones (`8 m`) and keeps ten receivers in common.

1. Create a separate project named `Vibroseis_Sliding`. Under Rayleigh / Vibroseis, load only `DPsv00001.mat` at `−5 m`. Set `24` receivers, `4 m` spacing and the first receiver at `0 m`.
2. In **Sub-Arrays**, keep all `24` geophones in **Effective array**. In **Method** choose **Sliding windows** and **+ Add row**. Set **Channels** to `12,` **Use every** to `1,` **Start at** to `1` and **Slide by** to `2`.
3. Choose vibroseis for **Source type** and **All usable shots** under **Shot assignment**. Click **Expand All** above the list. Check the assigned shot. Select the middle window, expand **Geophones** and then **Receivers (12)**. Click **Confirm selection**.

<a href="images/21-sliding-create.png"><img src="images/21-sliding-create.png" width="900" alt="Twelve-channel window moving by two receivers, with the seven assignments and middle receiver list expanded."></a>

*A sets the receiver window. B shows all seven assignments and their source offsets. C shows the twelve receivers at midpoint 46 m from two consecutive scroll positions.*

**Check** · The first window spans receivers `1–12` at `0–44 m`. The last spans receivers `13–24` at `48–92 m`. Each has a `44 m` aperture.

[↑ Contents](#contents)

## Review the seven sub-arrays

*Vibroseis_Sliding › Review & Preview › Navigator*

The source stays at `−5 m` as the receiver window moves. The green shading identifies the active aperture, and the red diamond marks the source.

1. Open **Review & Preview**. Choose a **Midpoint** or use **Prev** and **Next**. **Show Overview** restores the view of all seven windows.
2. Compare the first, middle and last selections. Use the channel numbers in **Details**. The small plot title in release `0.1.0` counts from zero.
3. In **Process**, choose `fdbf` and click **Run Workflow** to write seven spectra. Leave this run unmarked and reopen `MASW_Example` for Part II.

<a href="images/22-sliding-review.png"><img src="images/22-sliding-review.png" width="900" alt="Shaded receiver apertures at midpoints 22, 46 and 70 m, with a fixed source shown by a red diamond."></a>

*All three selections use the same distance scale. The Details card identifies the receivers and source at the 46 m midpoint.*

**Receiver channels and midpoint for each window**

| Window | Channels | Midpoint (m) |
| --- | --- | --- |
| `1` | `1–12` | `22` |
| `2` | `3–14` | `30` |
| `3` | `5–16` | `38` |
| `4` | `7–18` | `46` |
| `5` | `9–20` | `54` |
| `6` | `11–22` | `62` |
| `7` | `13–24` | `70` |

**Check** · One recording produces seven midpoint results, with the channel ranges shown below.

[↑ Contents](#contents)

## Locate the inputs for SW Trim

*SW Pro › SW_Transform › Marked runs*

For Part II, reopen `MASW_Example` in SW Pro. The three marked, full-spread FDBF runs listed below supply the dispersion curves and spectra for SW Trim.

1. In the project, right-click each full-acquisition FDBF run and choose **Select**. The Hub displays a mark beside it. Reopen the project to confirm the three marked runs.
2. To use the files directly, start under `sw_transform`. Open the dataset, acquisition, runs, `fdbf-cyl_001` and the midpoint folder in the table below.
3. Keep the combined CSV and its matching `_spectrum.npz` together. The CSV has separate frequency/phase-velocity columns per source series. The NPZ supplies the spectrum.

<a href="images/23-outputs.png"><img src="images/23-outputs.png" width="738" alt="Combined CSV and NPZ output settings alongside the three marked full-spread runs."></a>

*Output selections and the marks preserved in the project tree.*

**Each pair is local to its own acquisition and run**

| Dataset / acquisition | Midpoint folder | Combined picks | Companion spectrum |
| --- | --- | --- | --- |
| Rayleigh / Hammer | `midpoint_23.0m` | `combined_mid23.0m_fdbf.csv` | `combined_mid23.0m_fdbf_spectrum.npz` |
| Rayleigh / Vibroseis | `midpoint_46.0m` | `combined_mid46.0m_fdbf.csv` | `combined_mid46.0m_fdbf_spectrum.npz` |
| Love / Hammer | `midpoint_23.0m` | `combined_mid23.0m_fdbf.csv` | `combined_mid23.0m_fdbf_spectrum.npz` |

**Check** · Use these three acquisition-specific file pairs for SW Trim. The one-shot method comparison and sliding-array exercise are complete as separate examples.

[↑ Contents](#contents)

---

[← SW_Pro guides](../README.md) · [Contents](#contents) · [Continue to SW_Trim →](../sw_trim/README.md)
