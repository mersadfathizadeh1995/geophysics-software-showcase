<a name="chapter"></a>
# 01 · Project and observations

*HV_Pro › HV Invert · Print pp. 4–11*

[← HV Invert](../README.md) · [Contents](../README.md#contents) · [Bounds and model assumptions →](02-models.md)

Start from a project or select a station file directly. Confirm which H/V curve is loaded, then check the measured frequency band, uncertainty and peaks.

### In this chapter

- [Launch for an HV Pro project](#entry-hv-hub)
- [Identify the workbench regions](#entry-workbench)
- [Open the standalone workbench](#entry-standalone)
- [Open a saved inversion folder](#entry-saved-folder)
- [Load an observed H/V curve](#data-observed-file)
- [Select the inversion frequency band](#data-fit-band)
- [Select observed-scale or uniform uncertainty](#data-uncertainty)
- [Review imported, detected and manually picked peaks](#data-peak-evidence)

<a name="entry-hv-hub"></a>
## Launch for an HV Pro project

**HV Hub → HV Invert → Open HV Invert**

A Hub project provides a place to store inversion work. It can also provide a combined H/V observation. Check the observation identity before designing a model for an individual station.

1. Open the teaching project in HV Hub. Select HV Invert in the module list and inspect the Combined H/V table.
2. Choose **Open HV Invert**. In Data & Project, read the H/V curve filename, project name and output folder.
3. For this example, use **Browse…** to choose Station A.json. Confirm 300 frequency samples before continuing.

<a href="../images/02-entry-hv-hub.png"><img src="../images/02-entry-hv-hub.png" width="900" alt="Launch for an HV Pro project. The Hub reports one Combined curve ready for inversion. Open HV Invert loads that curve for the project."></a>

*Figure 01 · The Hub reports one Combined curve ready for inversion. Open HV Invert loads that curve for the project.*

**Check.** In the worked project, **Open HV Invert** first loads the 200-point Combined observation. After browsing to Station A, the count changes to 300.

The example Hub combination contains 200 samples. Double-clicking its row also launches the workbench. Use the results-folder command to resume inspection of a completed inversion.

[↑ Chapter 1](#chapter) · [All procedures](../README.md#contents)

<a name="entry-workbench"></a>
## Identify the workbench regions

**Stage ribbon → Data, Bounds, Inversion, Results, Phase 3   ·   View → panel controls**

The ribbon follows the calculation from Data through Phase 3. The active stage determines what appears in the controls and the central canvas.

1. Select Data, then Observed H/V. Use Controls on the left to edit the target and Layers to select what the chart displays.
2. Select a layer and open **Properties** to inspect its presentation settings. Use View to restore a collapsed panel.
3. Open Console and select Progress while a job runs. Problems contains operation errors. Collapse the console when more plotting space is needed.

<a href="../images/03-entry-workbench.png"><img src="../images/03-entry-workbench.png" width="900" alt="Identify the workbench regions. Selecting the observed H/V layer exposes its display properties. The expandable Console provides Log, Problems and Progress."></a>

*Figure 02 · Selecting the observed H/V layer exposes its display properties. The expandable Console provides Log, Problems and Progress.*

**Check.** With the observation selected under Layers, **Properties** displays its colour, line style, width and opacity. The Console opens beneath the workspace.

Controls change the session or its configuration. Hiding a plotted layer changes the view.

[↑ Chapter 1](#chapter) · [All procedures](../README.md#contents)

<a name="entry-standalone"></a>
## Open the standalone workbench

`python -m invert_hvsr.app`

Use the standalone workbench when the observation and output location are available independently of HV Hub.

1. Start HV Invert in its configured application environment. For a package installation, the entry command is python -m invert_hvsr.app.
2. In Data & Project enter a project name, choose the observed curve with **Browse…** and select a writable output folder.
3. Inspect Metadata. Advance to Observed H/V once the curve has loaded.

<a href="../images/04-entry-standalone.png"><img src="../images/04-entry-standalone.png" width="900" alt="Open the standalone workbench. A projectless workbench opens with empty fields. The populated controls show the station file, an output folder and the 300-sample readback."></a>

*Figure 03 · A projectless workbench opens with empty fields. The populated controls show the station file, an output folder and the 300-sample readback.*

**Check.** At standalone startup the input fields are empty. After the station file loads, Data displays 300 samples over 5–100 Hz.

An empty workbench has no active frequency samples. Choosing an empty directory as the output is sufficient for a new run.

[↑ Chapter 1](#chapter) · [All procedures](../README.md#contents)

<a name="entry-saved-folder"></a>
## Open a saved inversion folder

**File → Open project folder… or Open results folder…**

Choose the reopening route from the contents of the folder you received.

1. For a saved configuration, find the directory containing hpc_config.json and Model. Choose File → **Open project** folder….
2. For completed candidates, find the run containing the phase directories, or the comparison directory above its runs. Choose File → Open results folder….
3. Inspect the restored target in Data or the candidates in Results. Extract a ZIP into a separate directory before selecting its folder.

<a href="../images/05-entry-saved-folder.png"><img src="../images/05-entry-saved-folder.png" width="900" alt="Open a saved inversion folder. Open project folder restores a saved input configuration. Open results folder reads a completed run’s ranked candidates."></a>

*Figure 04 · Open project folder restores a saved input configuration. Open results folder reads a completed run’s ranked candidates.*

**Check.** A configuration folder restores the target and settings. A completed results folder opens ranked models for inspection.

A configuration-only bundle can open with zero ranked models. A set of result images alone cannot restore the candidate layers.

[↑ Chapter 1](#chapter) · [All procedures](../README.md#contents)

<a name="data-observed-file"></a>
## Load an observed H/V curve

**Data → Data & Project → H/V curve file → Browse…**

An observation supplies frequency in Hz and an H/V amplitude ratio at each sample. For Station A the input is the saved result from HVSR Analysis.

1. Browse to Station A.json. Expand Metadata and check the frequency range and sample count.
2. Confirm the intended statistic. The JSON reader uses median_hvsr when available and otherwise reads mean_hvsr. It also expects aligned frequencies and std_hvsr.
3. Inspect the full observation before narrowing the band. Compare the station identity and the high-frequency peak with the Analysis result.

<a href="../images/06-data-observed-file.png"><img src="../images/06-data-observed-file.png" width="900" alt="Load an observed H/V curve. Station A.json contains 300 samples from 5 to 100 Hz. The imported metadata reports zero picked peaks."></a>

*Figure 05 · Station A.json contains 300 samples from 5 to 100 Hz. The imported metadata reports zero picked peaks.*

**Check.** Metadata shows 300 frequencies spanning 5–100 Hz. The example JSON contains per-frequency standard deviations and no saved peak rows.

Plain text accepts whitespace-delimited frequency, amplitude and an optional uncertainty column. A comma-separated file may appear in the picker but needs conversion to the supported layout.

[↑ Chapter 1](#chapter) · [All procedures](../README.md#contents)

<a name="data-fit-band"></a>
## Select the inversion frequency band

**Data → Observed H/V → Frequency range → Apply range**

The fitting interval determines which *measured* amplitudes enter the curve objective. It can target an interface while retaining both flanks of its peak.

1. In Observed H/V, enter 8 and 35 Hz in Frequency range. Choose Apply range.
2. Inspect the active curve and verify the sample count. The first and last retained observations are approximately 8.0072 and 34.9234 Hz.
3. Use this band in the **Run** configuration. Inspect the full observation again whenever a different peak or geological question is under consideration.

<a href="../images/07-data-fit-band.png"><img src="../images/07-data-fit-band.png" width="900" alt="Select the inversion frequency band. Apply range changes the fitting interval from 5–100 Hz to 8–35 Hz. The selected interval contains 148 measured frequencies."></a>

*Figure 06 · Apply range changes the fitting interval from 5–100 Hz to 8–35 Hz. The selected interval contains 148 measured frequencies.*

**Check.** The active band contains 148 samples. The first measured bin is 8.00718 Hz and the last is 34.92340 Hz.

The 84.54 Hz secondary lies outside this example. Its height on the full curve has no bearing on the selected 148 amplitudes.

**Related** · [Review imported, detected and manually picked peaks](01-observations.md#data-peak-evidence)

[↑ Chapter 1](#chapter) · [All procedures](../README.md#contents)

<a name="data-uncertainty"></a>
## Select observed-scale or uniform uncertainty

**Data → Observed H/V → Uncertainty (σ) → Apply σ**

The amplitude spread saved at each frequency gives broad and narrow parts of the curve different tolerances.

1. Under Uncertainty (σ), retain the supplied values with scale 1 and choose Apply σ.
2. To explore a fixed tolerance, enable Uniform σ, enter a positive amplitude value and apply it. Observe the envelope across the band.
3. Return to the supplied values and apply scale 1 before running the Station A example.

<a href="../images/08-data-uncertainty.png"><img src="../images/08-data-uncertainty.png" width="900" alt="Select observed-scale or uniform uncertainty. Scale factor 1.00 retains the measured variation at each frequency. Uniform σ assigns 0.150 to every selected frequency in this alternative."></a>

*Figure 07 · Scale factor 1.00 retains the measured variation at each frequency. Uniform σ assigns 0.150 to every selected frequency in this alternative.*

**Check.** With Uniform off and scale 1, the applied amplitude uncertainty varies with frequency. With a 0.150 uniform value, all 148 amplitudes use that same tolerance.

Uniform σ is an assumption. The percentile band reported by Analysis and the frequency uncertainty of an individual peak are separate quantities.

[↑ Chapter 1](#chapter) · [All procedures](../README.md#contents)

<a name="data-peak-evidence"></a>
## Review imported, detected and manually picked peaks

**Data → Observed H/V → Peak detection and H/V canvas**

The strongest maximum need not be the primary peak selected in Analysis. Station A illustrates the difference.

1. Inspect the curve over its full range. Auto-detect peaks to see the proposed maxima. Compare these with the saved Analysis picks.
2. Select or enter the approximately 16.3094 Hz primary. Use the peak table to check its role and frequency. A secondary near 84.54 Hz has a larger amplitude.
3. On the canvas, click to add a pick, double-click to promote it and right-click a marker to remove it. Restore the saved primary before applying the band, then check it in Inversion → Peak.

<a href="../images/09-data-peak-evidence.png"><img src="../images/09-data-peak-evidence.png" width="900" alt="Review imported, detected and manually picked peaks. The peak table restores the saved Analysis roles. The primary is 16.309 Hz and the higher-amplitude secondary is 84.538 Hz."></a>

*Figure 08 · The peak table restores the saved Analysis roles. The primary is 16.309 Hz and the higher-amplitude secondary is 84.538 Hz.*

**Check.** Full-range detection proposes 84.339 Hz first. After editing, the primary row should read approximately 16.309 Hz and the stronger secondary approximately 84.538 Hz.

The Station A interchange contains curve arrays without pick rows. Recover the intended primary from the saved Analysis record.

[↑ Chapter 1](#chapter) · [All procedures](../README.md#contents)

---

[← HV Invert](../README.md) · [Contents](../README.md#contents) · [Bounds and model assumptions →](02-models.md)

[Read PDF](../pdf/HV-Invert-Operator-Guide.pdf) · [Download PDF (43 pages)](../pdf/HV-Invert-Operator-Guide.pdf?raw=true)
