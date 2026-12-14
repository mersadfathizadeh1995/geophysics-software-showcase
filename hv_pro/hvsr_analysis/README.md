# HV_Pro · HVSR Analysis

[Start the guide](#hub-workspace) · [Contents](#contents) · [Read PDF](pdf/HV-Pro-HVSR-Analysis.pdf) · [Download PDF (62 pages)](pdf/HV-Pro-HVSR-Analysis.pdf?raw=true) · [HV_Pro](../README.md)

Compute horizontal-to-vertical spectral ratios from three-component recordings. The worked example follows the recording interval, processing settings and accepted windows through to the primary peak stored in HV Hub.

<a href="images/23-proc-map.png"><img src="images/23-proc-map.png" width="900" alt="Annotated HVSR Analysis workspace with the station list, processing settings, H/V curves, inspector and peak table."></a>

*The selected station sets the context. The checked stations receive the settings. Open the image to inspect the controls and plotted peaks.*

**Quick review**  
[Create a project](#hub-create)  →  [Batch assignment](#wiz-open)  →  [Process](#proc-run)  →  [Compare H/V curves](#proc-views)  →  [Check spectra](#diag-evidence)

For a single recording, use [direct assignment](#assign-recording). For several stations, use the [Station Wizard](#wiz-open). Both routes end with a recording and a saved time interval.

## Contents

| Chapter | Print pages |
| --- | --- |
| [01 · Project and direct station assignment](#chapter-01) | 4–16 |
| [02 · Station Wizard](#chapter-02) | 17–25 |
| [03 · Conventional H/V processing](#chapter-03) | 26–40 |
| [04 · Azimuthal processing](#chapter-04) | 41–45 |
| [05 · Station and combined results](#chapter-05) | 46–51 |
| [06 · Diagnostics and figure composition](#chapter-06) | 52–57 |
| [07 · Control and storage reference](#chapter-07) | 58–62 |

<a name="chapter-01"></a>
## 01 · Project and direct station assignment

*HV_Pro › HVSR Analysis · Print pp. 4–16*

Begin in HV Hub with a new or reopened project and a three-component recording. A file in the project pool becomes station data only after assignment. Reopen the project and check the saved time interval in Preview.

<details>
<summary><strong>In this chapter</strong></summary>

- [The project workspace](#hub-workspace)
- [Create a project](#hub-create)
- [Reopen the same project](#hub-reopen)
- [Choose a module](#hub-modules)
- [The Analysis Setup workspace](#analysis-entry)
- [Load recordings into Data Files](#files-load)
- [Read the channel assignments](#files-mapping)
- [Create and identify the station](#station-workspace)
- [Assign one recording](#assign-recording)
- [Set the interval in UTC](#time-interval)
- [Locate the interval in the full recording](#preview-full)
- [Verify after closing and reopening](#preview-reopen)
- [Check the station assignment table](#station-ledger)

</details>

<a name="hub-workspace"></a>
### The project workspace

*HV Hub*

HV Hub holds the active project. Choose a module at the left to view its project summary and available actions.

The top bar identifies Example and its status. The module list changes the summary in the main pane. Within HVSR Analysis, Table lists stations and Files shows project content. **Open HVSR Analysis** launches the editor for this project.

<a href="images/01-hub-workspace.png"><img src="images/01-hub-workspace.png" width="900" alt="The project workspace"></a>

*The project workspace.*

**Check.** Verify the project name in the top bar before launching a module. Table and Files belong to the currently selected module.

[↑ Chapter 1](#chapter-01) · [Contents](#contents)

<a name="hub-create"></a>
### Create a project

*HV Hub*

From Welcome, choose **New project**. Enter the project name and select an existing parent folder.

For this example, enter Example in Project name and select Projects as the parent folder. Author and Description are optional. Choose Create. HV Pro creates an Example subfolder. Check that the Hub header now reads Example.

<a href="images/02-hub-create.png"><img src="images/02-hub-create.png" width="900" alt="Create a project"></a>

*Create a project.*

**Check.** The Hub returns with Example as the active project. The manifest is inside the project subfolder.

[↑ Chapter 1](#chapter-01) · [Contents](#contents)

<a name="hub-reopen"></a>
### Reopen the same project

*HV Hub*

At the next launch, use **Open project**… in Welcome to select Example.hvpro. The same project is also available under Recents.

**Open project**… opens the file chooser. Select the .hvpro inside the project folder and choose Open. Alternatively, activate its entry under Recents. Both routes were verified here. Read the project name at the top of the returned Hub before launching a module.

<a href="images/03-hub-reopen.png"><img src="images/03-hub-reopen.png" width="900" alt="Reopen the same project"></a>

*Reopen the same project.*

**Check.** After reopening, confirm the header and module context before starting the editor.

[↑ Chapter 1](#chapter-01) · [Contents](#contents)

<a name="hub-modules"></a>
### Choose a module

*HV Hub*

Each module works on a different part of the investigation. The four entries below were opened in the Hub with the same new project.

HVSR Analysis prepares recordings, calculates horizontal-to-vertical spectral ratios and stores station results. Bedrock Mapping builds spatial interpretations from station results and other observations. HV Invert searches layered shear-wave velocity models against an H/V target. HV Strip examines how removing interfaces affects a modeled H/V curve.

<a href="images/04-hub-modules.png"><img src="images/04-hub-modules.png" width="900" alt="Choose a module"></a>

*Choose a module.*

**Check.** HVSR Analysis is the entry point for recordings. The other three modules remain available from the Hub when their prerequisites are met.

[↑ Chapter 1](#chapter-01) · [Contents](#contents)

<a name="analysis-entry"></a>
### The Analysis Setup workspace

*HVSR Analysis → Setup*

Choose **Open HVSR Analysis** in the Hub. Setup opens in the same project. The populated view below shows where recordings appear after loading.

The upper strip contains Setup, Process and Results. Within Setup, Data Files works with individual recordings, **Station Assignment** links files and time intervals to stations, and **Preview** shows the selected station’s waveforms. In Data Files, the file selection controls the center plot. The Log control is at the lower right.

<a href="images/05-analysis-entry.png"><img src="images/05-analysis-entry.png" width="900" alt="The Analysis Setup workspace"></a>

*The Analysis Setup workspace.*

**Check.** The three Setup tabs are Data Files, **Station Assignment** and **Preview**. The Log control is on the lower right edge.

[↑ Chapter 1](#chapter-01) · [Contents](#contents)

<a name="files-load"></a>
### Load recordings into Data Files

*Setup → Data Files*

Open Setup → Data Files and choose **Load files**…. Select the two source recordings, then choose Open.

Check that the count changes from 0 files to 2 files. Select Recording A.saf or Recording B.saf to display its traces. At this point the project contains two files and zero assigned stations. **Station Assignment** is the next operation after input inspection.

<a href="images/06-files-load.png"><img src="images/06-files-load.png" width="900" alt="Load recordings into Data Files"></a>

*Load recordings into Data Files.*

**Check.** The list count changes to two while the station list remains empty. **Load files** accepts one or several supported recordings.

[↑ Chapter 1](#chapter-01) · [Contents](#contents)

<a name="files-mapping"></a>
### Read the channel assignments

*Setup → Data Files*

In Data Files, right-click the selected recording and choose **Component mapping**…. Read the detected role, sampling rate and full sample count for each channel.

Recording A contains vertical, north and east traces sampled at 256 Hz. Each has 709,632 samples, equivalent to 46 min 12 s of recording at that rate. Recording B has 844,800 samples per component, equivalent to 55 min. The full count comes from the header. The SAF header specifies mm/s. In this build the SAF preview uses the start of the trace across the displayed span. Use the miniSEED example in **Station Assignment** to verify a time interval. Close the dialog with **Cancel** after inspection.

<a href="images/07-files-mapping.png"><img src="images/07-files-mapping.png" width="900" alt="Read the channel assignments"></a>

*Read the channel assignments.*

**Check.** The SAF headers in this example declare mm/s. A manual role override reverted in this build. Verify detected orientations independently before relying on a changed role.

[↑ Chapter 1](#chapter-01) · [Contents](#contents)

<a name="station-workspace"></a>
### Create and identify the station

*Setup → Station Assignment*

In HVSR Analysis, open Setup → **Station Assignment**. A station is the record that links a recording to a location and a time interval. These pages use timestamped miniSEED copies of the two SAF recordings. The three component arrays, rate and start time were verified after conversion. Load the miniSEED files in Data Files for this route.

Select New station. With the new row selected, enter Station A in the Identity panel’s Name field and press Enter. In this example its generated Station ID is S001. The same procedure created Station B (S002).

<a href="images/08-station-workspace.png"><img src="images/08-station-workspace.png" width="900" alt="Create and identify the station. Station Assignment with the selected station, its file count and its identity enlarged."></a>

*Station Assignment with the selected station, its file count and its identity enlarged.*

**Check.** The highlighted row is the target. Station A shows 0 files. Station B already has its own recording and will retain its whole-record setting.

[↑ Chapter 1](#chapter-01) · [Contents](#contents)

<a name="assign-recording"></a>
### Assign one recording

*Setup → Station Assignment*

Select Station A first. In Available files, select Recording A.mseed and choose « Assign.

Check two places after the click. Recording A.mseed appears under Assigned files, and the Station A row changes from 0 files to 1 file. Leave Allow file in multiple stations clear for this example.

<a href="images/09-assign-recording.png"><img src="images/09-assign-recording.png" width="900" alt="Assign one recording. The file selection and Assign command before the click, followed by the assigned row for Station A."></a>

*The file selection and Assign command before the click, followed by the assigned row for Station A.*

**Check.** To correct an assignment, select the file under Assigned files and choose Unassign ». It returns to the available pool. Removing a row in Data Files has a different effect and left the station association intact in this build.

[↑ Chapter 1](#chapter-01) · [Contents](#contents)

<a name="time-interval"></a>
### Set the interval in UTC

*Setup → Station Assignment*

Keep Station A selected. Open the **Time window** section in Station Details. Collapse Identity if the time controls extend below the visible panel.

Choose UTC under **Display timezone**, then **Manual range** under **Time window**. On 15 January 2020 enter 09:05:00 for Start and 09:25:00 for End. Choose **Apply to selected station**, then File → Save.

<a href="images/10-time-interval.png"><img src="images/10-time-interval.png" width="900" alt="Set the interval in UTC. The inspector with its display time zone, manual start and end, and Apply control enlarged."></a>

*The inspector with its display time zone, manual start and end, and Apply control enlarged.*

**Check.** End minus start is 20 min. Valid edits already update the current station before Apply in this build. Check the target row before typing. Re-read times from files replaces a manual interval with the file times.

[↑ Chapter 1](#chapter-01) · [Contents](#contents)

<a name="preview-full"></a>
### Locate the interval in the full recording

*Setup → Station Assignment*

Open Setup → **Preview** and select Station A. Read the UTC interval above the traces, then choose **Fit all** to show the complete recording.

The shaded band should begin 300 s after recording start and end at 1,500 s. Read elapsed seconds along the horizontal axis. The panels show the vertical, north and east components of the same recording.

<a href="images/11-preview-full.png"><img src="images/11-preview-full.png" width="900" alt="Locate the interval in the full recording. Full-record Preview with the selected time band and an enlargement of the time caption and view controls."></a>

*Full-record Preview with the selected time band and an enlargement of the time caption and view controls.*

**Check.** Use **Fit window** to magnify the interval with context on either side. It changes the view. **Fit all** restores the full extent and switches off trimming.

[↑ Chapter 1](#chapter-01) · [Contents](#contents)

<a name="preview-reopen"></a>
### Verify after closing and reopening

*Setup → Station Assignment*

Close the project, reopen the same .hvpro in the Hub, and launch HVSR Analysis again. In Setup → **Preview**, select Station A.

Read Manual window · 20m 00s and 09:05:00 → 09:25:00 UTC. With Trim to window active, the traces show only that interval. Select Station B as a control. Its caption should read **Whole record** (no manual window set).

<a href="images/12-preview-reopen.png"><img src="images/12-preview-reopen.png" width="900" alt="Verify after closing and reopening. The reopened project with the saved interval active and the three component waveforms shown in Preview."></a>

*The reopened project with the saved interval active and the three component waveforms shown in Preview.*

**Check.** The saved associations and UTC bounds were checked in a fresh process. All three displayed traces were compared with the source recording. The controls change the display without rewriting either recording.

[↑ Chapter 1](#chapter-01) · [Contents](#contents)

<a name="station-ledger"></a>
### Check the station assignment table

*Setup → Station Assignment*

Read both the Files and Window columns before moving on to processing. Select a station to inspect its saved association.

Compare the two rows below. Station A uses a manual interval on its recording. Station B uses its whole recording. A station can have one file in each case, so the file count alone cannot distinguish these settings.

<a href="images/13-station-ledger.png"><img src="images/13-station-ledger.png" width="900" alt="Check the station assignment table. Expanded Station Assignment table. Both station rows and the full manual time interval are visible."></a>

*Expanded Station Assignment table. Both station rows and the full manual time interval are visible.*

**Check.** Check the complete interval in the table, then check the UTC bounds in **Preview**. Continue to the **Station Wizard** for the alternative batch workflow, or go directly to Process for an already assigned project.

[↑ Chapter 1](#chapter-01) · [Contents](#contents)

**Continue with your assigned station** · [Process a recording](#proc-run) or [use the batch wizard](#wiz-open).

<a name="chapter-02"></a>
## 02 · Station Wizard

*HV_Pro › HVSR Analysis · Print pp. 17–25*

Use a station sheet and a set of recordings for batch assignment. The five pages cover the input table, recorder groups, files, time and review. The examples also show how to repair one assignment and verify it after reopening.

<details>
<summary><strong>In this chapter</strong></summary>

- [Start a batch of stations](#wiz-open)
- [Map the station sheet](#wiz-input)
- [Group stations by recorder or matching rule](#wiz-sensor)
- [Review and accept proposed recordings](#wiz-files)
- [Choose a source for one station](#wiz-pin)
- [Choose whole-record or station-specific time](#wiz-time)
- [Use different intervals of one continuous recording](#wiz-share)
- [Resolve a blocker and apply the reviewed changes](#wiz-review)
- [Verify the batch assignments after reopening](#wiz-reopen)

</details>

<a name="wiz-open"></a>
### Start a batch of stations

*Setup → Station Wizard*

Use the wizard when identities, sensors or recording times are available as a table. Start from a project containing the two recordings and no saved station rows for this alternate route.

In Setup → **Station Assignment**, choose Advanced… → Station wizard…. The five page tabs work on one draft. Use Back and Next to inspect the rules and their consequences.

<a href="images/14-wiz-open.png"><img src="images/14-wiz-open.png" width="900" alt="Start a batch of stations. Station Assignment and the open Advanced menu."></a>

*Station Assignment and the open Advanced menu.*

**Check.** Highlighting a row identifies an editing target. The Apply checkbox determines whether that row contributes to the final change list. **Cancel** on an edited draft offers a discard confirmation. The cancelled example left zero stations in the project.

[↑ Chapter 2](#chapter-02) · [Contents](#contents)

<a name="wiz-input"></a>
### Map the station sheet

*Setup → Station Wizard*

Choose Stations → Import table. Map the source columns before importing rows into the draft.

For the teaching sheet, map Station ID, Name and the time columns. Set the input time zone to UTC. Read the sample start and end in the interpretation panel. When elevations are present, specify the unit used in the file.

<a href="images/15-wiz-input.png"><img src="images/15-wiz-input.png" width="900" alt="Map the station sheet. Column mapping and the station rows created in the draft."></a>

*Column mapping and the station rows created in the draft.*

**Check.** Inspect the rows on Stations. S001 is Station A, S002 is Station B. The third training row stays outside the commit with Apply cleared. For an existing project, review how duplicate IDs, matched rows, and blanks will be handled before accepting the import.

[↑ Chapter 2](#chapter-02) · [Contents](#contents)

<a name="wiz-sensor"></a>
### Group stations by recorder or matching rule

*Setup → Station Wizard*

On Sensors, groups determine how the wizard searches for recordings. A group can serve several stations.

Add or select a group, highlight the station rows in the lower table, choose the target group, then Assign. In the example, both applied stations belong to Field pair. Open Edit pattern to inspect the matching rule.

<a href="images/16-wiz-sensor.png"><img src="images/16-wiz-sensor.png" width="900" alt="Group stations by recorder or matching rule. Assigning group membership and inspecting a sensor rule."></a>

*Assigning group membership and inspecting a sensor rule.*

**Check.** Per-station, Continuous and Pattern cover different recording arrangements. Select the kind that describes the acquisition. Inspect the member count and rule before proposing files. Sensor membership and Z/N/E component orientation are separate inputs.

[↑ Chapter 2](#chapter-02) · [Contents](#contents)

<a name="wiz-files"></a>
### Review and accept proposed recordings

*Setup → Station Wizard*

On Recordings, select the group to compare candidate files with proposed station assignments.

Read the candidate file, target station and proposal status. A match on screen is still a proposal. Use the Assign N stations action for the intended rows. Use Pick files or Choose recording when the match is absent or ambiguous.

<a href="images/17-wiz-files.png"><img src="images/17-wiz-files.png" width="900" alt="Review and accept proposed recordings. The recording group, proposed matches and explicit assignment action."></a>

*The recording group, proposed matches and explicit assignment action.*

**Check.** For the per-station example, check Recording A.mseed against S001 and Recording B.mseed against S002. Check each assignment before proceeding to Time.

[↑ Chapter 2](#chapter-02) · [Contents](#contents)

<a name="wiz-pin"></a>
### Choose a source for one station

*Setup → Station Wizard*

Use a manual source when an individual station needs a different file from the group proposal.

On Recordings, select the station, choose Pick files and inspect its pinned source. To return it to automatic matching, choose **Use the proposal**. Review the resulting candidate and accept the intended assignment.

<a href="images/18-wiz-pin.png"><img src="images/18-wiz-pin.png" width="900" alt="Choose a source for one station. A The selected station has a pinned source. B After Use the proposal, both station intervals show Covered in the proposal table."></a>

- **A** · The selected station has a pinned source.
- **B** · After Use the proposal, both station intervals show Covered in the proposal table.

**Check.** The preference belongs to the selected station. Compare the other station before and after pinning. A displayed proposal still requires acceptance in the draft and the final Review step.

[↑ Chapter 2](#chapter-02) · [Contents](#contents)

<a name="wiz-time"></a>
### Choose whole-record or station-specific time

*Setup → Station Wizard*

On Time, highlight the station to edit. Apply the station-sheet time or specify start and end in the time editor.

For S001 use **From sheet** or set 09:05–09:25 UTC on 15 January 2020. Leave S002 on **Whole record** for this per-station case. Confirm the UTC interpretation before accepting an edited local time.

<a href="images/19-wiz-time.png"><img src="images/19-wiz-time.png" width="900" alt="Choose whole-record or station-specific time. Station time assignments and the date/time editor."></a>

*Station time assignments and the date/time editor.*

**Check.** A station can have the correct filename and the wrong interval. Compare its time range with recording coverage. If a range exceeds that coverage, return to Time, correct the row and inspect Review again.

[↑ Chapter 2](#chapter-02) · [Contents](#contents)

<a name="wiz-share"></a>
### Use different intervals of one continuous recording

*Setup → Station Wizard*

A single recorder can cover several station occupations. Assign its files to the group and keep the station intervals distinct.

In the shared-recorder example, two rows use Recording A.mseed. The first uses 09:03–09:09 UTC and the second uses 09:25–09:35 UTC. On Recordings, inspect the group-wide file proposal and accept it into the draft.

<a href="images/20-wiz-share.png"><img src="images/20-wiz-share.png" width="900" alt="Use different intervals of one continuous recording. A continuous recording proposed for two separate station intervals."></a>

*A continuous recording proposed for two separate station intervals.*

**Check.** Use Time to inspect both rows. **Whole record** is unavailable for this shared case. The example draft was discarded after verification so it would not overwrite the per-station project.

[↑ Chapter 2](#chapter-02) · [Contents](#contents)

<a name="wiz-review"></a>
### Resolve a blocker and apply the reviewed changes

*Setup → Station Wizard*

On Review, inspect the issue filter and the affected row before committing the draft.

An interval later than its assigned recording blocked **Finish** for one row. Return to Time, restore the correct range from the sheet and check Review again. Open the change list to inspect the applied IDs and counts.

<a href="images/21-wiz-review.png"><img src="images/21-wiz-review.png" width="900" alt="Resolve a blocker and apply the reviewed changes. Review with a blocking time issue and the final confirmation after correction."></a>

*Review with a blocking time issue and the final confirmation after correction.*

**Check.** Choose **Finish**, inspect the confirmation and choose Apply. The saved project contained S001 and S002. S003 stayed excluded. If removal of existing IDs is proposed, review the IDs and the separate confirmation before proceeding.

[↑ Chapter 2](#chapter-02) · [Contents](#contents)

<a name="wiz-reopen"></a>
### Verify the batch assignments after reopening

*Setup → Station Assignment → Preview*

Reopen the same project through the Hub. Select the saved station under Setup → **Preview**.

For Station A, verify its three components and the UTC caption from 09:05 to 09:25. **Fit all** locates the interval from 300 to 1,500 s after recording start. Select Station B and confirm **Whole record**.

<a href="images/22-wiz-reopen.png"><img src="images/22-wiz-reopen.png" width="900" alt="Verify the batch assignments after reopening. The reopened wizard project in station-level Preview."></a>

*The reopened wizard project in station-level Preview.*

**Check.** The two routes produced the same file memberships and intervals in separate projects. The wizard also retained the sensor group and last imported station table. Processing can start once an assigned station is available.

[↑ Chapter 2](#chapter-02) · [Contents](#contents)

[Compare the direct assignment](#preview-reopen) · [Run a station](#proc-run)

<a name="chapter-03"></a>
## 03 · Conventional H/V processing

*HV_Pro › HVSR Analysis · Print pp. 26–40*

Begin with an assigned recording. The workspace overview uses a saved result. The next procedure starts a fresh run on Station A. Keep the window count and primary peak tied to the result you are inspecting.

<details>
<summary><strong>In this chapter</strong></summary>

- [Read the processing workspace](#proc-map)
- [Assign settings and run Station A](#proc-run)
- [Read the fresh station result](#proc-result)
- [Configure the frequency grid and spectral processing](#proc-spectrum)
- [Review time-domain and spectral rejection settings](#proc-qc)
- [Configure frequency-domain window rejection](#proc-fdwra)
- [Inspect the application’s advanced settings](#proc-advanced)
- [Inspect one curve in both renderers](#proc-views)
- [Change which windows contribute to H/V](#proc-windows)
- [Detect candidate peaks and add a manual pick](#proc-detect)
- [Set peak roles and verify the Hub table](#proc-roles)
- [Read the SESAME assessment and the activity log](#proc-assess)
- [Measure the effect of excluding one window](#window-delta)
- [Compare the edited peak with the Hub record](#hub-readback)
- [Locate processing messages](#process-log)

</details>

<a name="proc-map"></a>
### Read the processing workspace

*Process → HVSR*

Open Process → HVSR and select a station. This overview uses a saved result so the spectrum, peaks and Inspector are populated.

The left station list sets the target, **Settings** defines the processing recipe, and the centre displays the result. Open Inspector → **Properties** to inspect visible layers. The Peaks panel occupies the lower part of the workspace.

<a href="images/23-proc-map.png"><img src="images/23-proc-map.png" width="900" alt="Read the processing workspace. A Menus and stages B Analysis tabs C Run D Stations E Settings F Spectrum G Inspector H Peaks I Status and Log"></a>

- **A** · Menus and stages
- **B** · Analysis tabs
- **C** · Run
- **D** · Stations
- **E** · Settings
- **F** · Spectrum
- **G** · Inspector
- **H** · Peaks
- **I** · Status and Log

**Check.** The name in **Settings** follows focus. The boxes beside station names determine which stations receive an assignment or a run. Use the bottom-right Log control to read run messages.

[↑ Chapter 3](#chapter-03) · [Contents](#contents)

<a name="proc-run"></a>
### Assign settings and run Station A

*Process → HVSR*

Use the reopened 20-minute Station A project. A fresh run starts here. Station B is retained for an independent check.

In the station list, check Station A only. Set Window length to 60 s and Overlap to 0. Choose **Assign to checked stations** and confirm the Set indicator for A. Click **Run** in the HVSR toolbar. Parallel and Cores configure concurrent jobs when needed.

<a href="images/24-proc-run.png"><img src="images/24-proc-run.png" width="900" alt="Assign settings and run Station A. Settings assigned to the checked station immediately before a fresh calculation."></a>

*Settings assigned to the checked station immediately before a fresh calculation.*

**Check.** Wait for Done (1/1). The run produced twenty active windows. Station B still had no result. Cancelling a running job or selecting an unassigned station cannot verify a completed result.

[↑ Chapter 3](#chapter-03) · [Contents](#contents)

<a name="proc-result"></a>
### Read the fresh station result

*Process → HVSR*

The waveform interval and processing recipe determine the result displayed for the focused station.

After Done, inspect the station spectrum and Peaks. In this run the returned candidates were near 0.861, 0.683 and 16.194 Hz. Check the selected processing band, peak basis and peak role before interpreting a frequency.

<a href="images/25-proc-result.png"><img src="images/25-proc-result.png" width="900" alt="Read the fresh station result. Recording-backed result from the assigned twenty-minute window."></a>

*Recording-backed result from the assigned twenty-minute window.*

**Check.** The result reopened with status Done. An automatically ranked peak is a candidate for review. The 16.309 Hz pick in the later editing example belongs to a different saved analysis.

[↑ Chapter 3](#chapter-03) · [Contents](#contents)

<a name="proc-spectrum"></a>
### Configure the frequency grid and spectral processing

*Process → HVSR*

Expand Spectral in the station settings before assigning the configuration.

Choose the smoothing method and bandwidth. Set minimum frequency, maximum frequency and the number of frequency samples. Choose the horizontal-component method and taper. For a Tukey taper, set α. Distinguish these processing settings from the display-axis limits under **Properties**.

<a href="images/26-proc-spectrum.png"><img src="images/26-proc-spectrum.png" width="900" alt="Configure the frequency grid and spectral processing. Spectral controls for the grid, smoothing, combination and taper."></a>

*Spectral controls for the grid, smoothing, combination and taper.*

**Check.** Under Statistics, choose the estimator, peak basis, minimum prominence and minimum amplitude. Enable the SESAME assessment if required. Reassign edited settings before running the selected stations.

[↑ Chapter 3](#chapter-03) · [Contents](#contents)

<a name="proc-qc"></a>
### Review time-domain and spectral rejection settings

*Process → HVSR*

Expand Quality Control. Choose the preset and inspect the active phase before changing limits.

With the custom preset, review Phase 1 amplitude/clipping and minimum RMS, STA/LTA lengths and ratio limits, statistical outliers and frequency-domain spikes. Phase 2 tests calculated curves using curve-outlier iterations, H/V amplitude and flat-peak criteria.

<a href="images/27-proc-qc.png"><img src="images/27-proc-qc.png" width="900" alt="Review time-domain and spectral rejection settings. Pre-HVSR window tests and post-HVSR curve tests."></a>

*Pre-HVSR window tests and post-HVSR curve tests.*

**Check.** A threshold applies when its test and phase are enabled. Read the enabled fields together with the preset. After the run, inspect the individual window decisions and retained count.

[↑ Chapter 3](#chapter-03) · [Contents](#contents)

<a name="proc-fdwra"></a>
### Configure frequency-domain window rejection

*Process → HVSR*

Open FDWRA when the analysis calls for iterative frequency-domain window rejection.

Enable the method, then inspect the σ threshold, distribution and permitted iterations. Consensus uses the set of window peaks. Seeded mode exposes a target frequency. Use selected peak takes its value from the current peak selection when available.

<a href="images/28-proc-fdwra.png"><img src="images/28-proc-fdwra.png" width="900" alt="Configure frequency-domain window rejection. FDWRA and the separate sampling-rate override."></a>

*FDWRA and the separate sampling-rate override.*

**Check.** Under the separate sidebar group Advanced, Manual sampling rate requires Override. Confirm the actual recording rate before using it. The teaching example uses the header rate of 256 Hz.

[↑ Chapter 3](#chapter-03) · [Contents](#contents)

<a name="proc-advanced"></a>
### Inspect the application’s advanced settings

*Process → HVSR*

Choose File → **Advanced settings**… for the spectral implementation, Cox FDWRA and peak-detection defaults.

Inspect Spectral for detrending, FFT padding and taper, amplitude scaling, combination order and decimation. Open FDWRA (Cox) for rejection controls. On Peak detection inspect peak count, median basis and frequency tolerance.

<a href="images/29-proc-advanced.png"><img src="images/29-proc-advanced.png" width="900" alt="Inspect the application’s advanced settings. Advanced spectral settings and peak-detection options."></a>

*Advanced spectral settings and peak-detection options.*

**Check.** Review the affected settings before accepting or using a reset. The station sidebar’s Advanced group has a different job: a station-level sampling-rate override.

[↑ Chapter 3](#chapter-03) · [Contents](#contents)

<a name="proc-views"></a>
### Inspect one curve in both renderers

*Process → HVSR*

Figure uses Matplotlib. Interactive uses PyQtGraph. The saved example shows individual window spectra around the aggregate.

In Figure use its navigation toolbar for pan, zoom, view history and figure export. In Interactive use the wheel to zoom, drag to pan and double-click to reset. Select a marker for its peak or move its annotation clear of neighbouring peaks.

<a href="images/30-proc-views.png"><img src="images/30-proc-views.png" width="900" alt="Inspect one curve in both renderers. The same saved result in Figure and Interactive with matching frequency and H/V limits."></a>

*The same saved result in Figure and Interactive with matching frequency and H/V limits.*

**Check.** In **Properties** → Layers, turn on Individual windows and Color individually. Distinct colours identify traces. The retained count and median stayed fixed when only appearance changed.

[↑ Chapter 3](#chapter-03) · [Contents](#contents)

<a name="proc-windows"></a>
### Change which windows contribute to H/V

*Process → HVSR*

Use Inspector → Windows to review membership. The saved editing example starts with 11 retained windows out of 23.

Show changes visibility. Keep changes membership in the spectrum estimate. Inspect window 4 and clear its Keep state. Compare the recomputed median with the previous curve on the same axes.

<a href="images/31-proc-windows.png"><img src="images/31-proc-windows.png" width="900" alt="Change which windows contribute to H/V. The same window before and after changing Keep."></a>

*The same window before and after changing Keep.*

**Check.** The retained count fell from 11 to 10. At 81.0258 Hz the median went from 3.3305 to 3.2870. Toggling only the visible window layer does not produce that change.

[↑ Chapter 3](#chapter-03) · [Contents](#contents)

<a name="proc-detect"></a>
### Detect candidate peaks and add a manual pick

*Process → HVSR*

Use the Peaks panel for the focused station. The table links frequency and amplitude to a peak source, rank and role.

Expand **Detection settings**, choose the candidate policy, maximum count, thresholds and curve basis, then **Auto detect**. To add a pick, choose **Pick on canvas** and select a point on the Interactive curve. Use Undo or Redo to inspect the edit. Delete removes selected picks. Clear all affects the whole station list.

<a href="images/32-proc-detect.png"><img src="images/32-proc-detect.png" width="900" alt="Detect candidate peaks and add a manual pick. Detector configuration and a manually picked frequency in the Peaks table."></a>

*Detector configuration and a manually picked frequency in the Peaks table.*

**Check.** The manual example snapped to a sampled frequency of 30.0502 Hz and remained after redetection. This is a demonstration of the editing and persistence controls.

[↑ Chapter 3](#chapter-03) · [Contents](#contents)

<a name="proc-roles"></a>
### Set peak roles and verify the Hub table

*Process → HVSR*

Rank 1 designates the primary peak. A secondary peak can receive the explicit f₂ role.

Right-click a secondary peak to use **Make primary** or Mark as f2. Double-click Rank to change ordering. In the saved example, 30.0502 Hz became primary and 16.3094 Hz received the explicit f₂ designation. Open HV Hub → HVSR Analysis → Table and choose **Refresh**.

<a href="images/33-proc-roles.png"><img src="images/33-proc-roles.png" width="900" alt="Set peak roles and verify the Hub table. The peak row menu and the resulting ranks and roles."></a>

*The peak row menu and the resulting ranks and roles.*

**Check.** The refreshed Hub displayed f₀ = 30.05 Hz and f₂ = 16.309 Hz. They persisted after reopening the SQLite-backed project. Remaining secondary picks appear under Other peaks. The current Hub has no dedicated f₁ column.

[↑ Chapter 3](#chapter-03) · [Contents](#contents)

<a name="proc-assess"></a>
### Read the SESAME assessment and the activity log

*Process → HVSR*

In Inspector → SESAME, select Show criteria. Use Assess existing result to evaluate an existing station result when the needed data are present.

Read reliability and clarity separately and inspect insufficient or unknown criteria. In the saved example, reliability was 3/3 and clarity 4/6, with two unknown. The named criteria and acquisition context matter when interpreting those counts.

<a href="images/34-proc-assess.png"><img src="images/34-proc-assess.png" width="900" alt="Read the SESAME assessment and the activity log. SESAME assessment and the display settings used to distinguish window spectra."></a>

*SESAME assessment and the display settings used to distinguish window spectra.*

**Check.** Click Log at the bottom-right edge to open the activity dock. Use its messages and the station status to investigate failures or incomplete inputs. Click Log again to close the dock.

[↑ Chapter 3](#chapter-03) · [Contents](#contents)

<a name="window-delta"></a>
### Measure the effect of excluding one window

*Process → HVSR*

In the saved editing example, compare the same 300 frequencies before and after changing window 4. Use a common frequency grid and scale for both median curves.

Read the left panel for the median H/V and the right panel for after minus before. The change at 81.0258 Hz is −0.0435 H/V. Other frequencies can move by a different amount or in a different direction.

<a href="images/35-window-delta.png"><img src="images/35-window-delta.png" width="900" alt="Measure the effect of excluding one window. Measured median H/V and its sample-by-sample change following a single window exclusion."></a>

*Measured median H/V and its sample-by-sample change following a single window exclusion.*

**Check.** The retained count changed from 11 to 10. All 300 median samples changed. Curve styling alone produced no change in membership or median values.

[↑ Chapter 3](#chapter-03) · [Contents](#contents)

<a name="hub-readback"></a>
### Compare the edited peak with the Hub record

*HV Hub → HVSR Analysis → Table*

Keep the same teaching project open in Analysis and the Hub. A previously displayed Hub table can still show the older primary frequency.

Read Station A in HV Hub → HVSR Analysis → Table. **Refresh** the project table after changing rank or f₂ in Analysis. Compare the primary and explicit f₂ columns with their roles in the Peaks panel.

<a href="images/36-hub-readback.png"><img src="images/36-hub-readback.png" width="900" alt="Compare the edited peak with the Hub record. The Hub’s earlier station row and its refreshed values after the Analysis edit."></a>

*The Hub’s earlier station row and its refreshed values after the Analysis edit.*

**Check.** After refresh and reopen, the edited example showed 30.05 Hz as f₀ and 16.309 Hz as f₂. Frequencies are rounded for display. Project records are stored in SQLite.

[↑ Chapter 3](#chapter-03) · [Contents](#contents)

<a name="process-log"></a>
### Locate processing messages

*Process → HVSR*

The lower-right Log control remains on the window edge when the dock is collapsed.

Click Log to open the activity dock across the bottom of the editor. Match the message and station to the operation you just performed. Read the station status alongside the log, especially after a rejected input or cancelled run.

<a href="images/37-process-log.png"><img src="images/37-process-log.png" width="900" alt="Locate processing messages. The bottom-right control and the corresponding expanded Log dock."></a>

*The bottom-right control and the corresponding expanded Log dock.*

**Check.** Close the dock using the same control when you need more vertical space for the spectrum. Check the saved result and station identity before passing it to Results.

[↑ Chapter 3](#chapter-03) · [Contents](#contents)

<a name="chapter-04"></a>
## 04 · Azimuthal processing

*HV_Pro › HVSR Analysis · Print pp. 41–45*

Start with a station that has an assigned recording. Read the azimuth and frequency axes together, then compare the directional curves, polar plot and exported grid.

<details>
<summary><strong>In this chapter</strong></summary>

- [Run the directional calculation](#az-run)
- [Read the directional H/V surfaces](#az-summary)
- [Inspect the frequency–azimuth surface](#az-surface)
- [Compare peak amplitudes and directional curves](#az-polar)
- [Export the directional grid and figures](#az-export)

</details>

<a name="az-run"></a>
### Run the directional calculation

*Process → Azimuthal*

Open Process → Azimuthal after an H/V run has retained usable cached windows. Check Station A and confirm that it is eligible in the settings pane.

Set Start to 0°, End to 180° and Step to 15°. Read the count before running. The exclusive end gives 12 directions from 0° to 165°. Review the spectral band, K–O bandwidth, frequency count, taper and distribution. **Run** azimuthal starts the calculation. **Cancel** and worker settings are available in the same pane.

<a href="images/38-az-run.png"><img src="images/38-az-run.png" width="900" alt="Run the directional calculation. Azimuth range, spectral settings and the eligible station before the directional run."></a>

*Azimuth range, spectral settings and the eligible station before the directional run.*

**Check.** This example returned 12 directional curves on 100 frequency samples. The open project retained the directional result after reopening. A curve imported without its window cache may still be ineligible to run.

[↑ Chapter 4](#chapter-04) · [Contents](#contents)

<a name="az-summary"></a>
### Read the directional H/V surfaces

*Process → Azimuthal*

Select the completed station and open the inspector’s View tab. Summary displays the 3D surface, a plan view and curves from the same directional array.

Choose 3D Surface to inspect H/V amplitude over frequency and azimuth. Switch to 2D Contour to compare directions at a fixed frequency. The colour bar encodes H/V amplitude. A peak displayed in the contour is a property of the directional spectrum.

<a href="images/39-az-summary.png"><img src="images/39-az-summary.png" width="900" alt="Read the directional H/V surfaces. A Summary in the Azimuthal workspace. B Complete 2D contour from its exported report."></a>

- **A** · Summary in the Azimuthal workspace.
- **B** · Complete 2D contour from its exported report.

**Check.** Read the frequency, angle and amplitude axes together. The display grid contains directional spectra of the selected station. It represents neither a map of stations nor a subsurface elevation surface.

[↑ Chapter 4](#chapter-04) · [Contents](#contents)

<a name="az-surface"></a>
### Inspect the frequency–azimuth surface

*Process → Azimuthal*

Choose 3D Surface to examine how H/V amplitude varies jointly with azimuth and frequency. Use the same station as in the 2D contour.

Locate a ridge on the 3D surface. Trace its frequency and azimuth on the 2D contour before reading its amplitude from the colour scale. Changing the view uses the existing directional grid.

<a href="images/40-az-surface.png"><img src="images/40-az-surface.png" width="900" alt="Inspect the frequency–azimuth surface. A The 3D Surface workspace. B The complete 3D figure from the generated report."></a>

- **A** · The 3D Surface workspace.
- **B** · The complete 3D figure from the generated report.

**Check.** Both plots correspond to the same 12 directional spectra. The horizontal axes describe frequency and rotation angle. The vertical axis in the 3D view gives H/V amplitude.

[↑ Chapter 4](#chapter-04) · [Contents](#contents)

<a name="az-polar"></a>
### Compare peak amplitudes and directional curves

*Process → Azimuthal*

Use the Polar and Curves views to examine changes in peak amplitude and the shape of the full spectrum with rotation.

Read the angle labels on the polar plot. Switch to Curves for the underlying spectra and compare their peaks with the common mean. Where supported, toggle per-azimuth peaks or individual curves. Use Plot style for fonts, legend and colours.

<a href="images/41-az-polar.png"><img src="images/41-az-polar.png" width="900" alt="Compare peak amplitudes and directional curves. A Peak amplitude by azimuth. B Directional H/V curves, mean, standard deviation and peak. Both figures come from the same report."></a>

- **A** · Peak amplitude by azimuth.
- **B** · Directional H/V curves, mean, standard deviation and peak. Both figures come from the same report.

**Check.** The sweep covers one half-turn. Switching figures or changing a colormap preserves the 12 calculated directions. A change of calculation parameters requires a new run.

[↑ Chapter 4](#chapter-04) · [Contents](#contents)

<a name="az-export"></a>
### Export the directional grid and figures

*Process → Azimuthal*

In the Azimuthal inspector, switch to Export. Choose the current plot, a numerical grid, or the report package according to the intended use.

Choose Export data (CSV) for a numerical check. The first column contains frequency_hz, followed by az_0.0 through az_165.0 in 15° steps. Plot formats include PNG, PDF and SVG. The report command writes files beneath the selected directory. This report produced six PNGs, one CSV and one JSON.

<a href="images/42-az-export.png"><img src="images/42-az-export.png" width="900" alt="Export the directional grid and figures. Directional export options beside the selected station’s curves."></a>

*Directional export options beside the selected station’s curves.*

**Check.** The exported CSV reopened with 100 data rows and 12 azimuth columns. All 1,200 H/V entries agreed with the in-memory directional mean curves within 0.0000005, the rounding precision of the CSV.

[↑ Chapter 4](#chapter-04) · [Contents](#contents)

<a name="chapter-05"></a>
## 05 · Station and combined results

*HV_Pro › HVSR Analysis · Print pp. 46–51*

Start with completed results for the stations you want to compare. Check the station set and aggregation rule before interpreting a combined peak.

<details>
<summary><strong>In this chapter</strong></summary>

- [Choose a station figure](#res-individual)
- [Select the figure that answers the question](#res-gallery)
- [Export an individual figure or station package](#res-export)
- [Build a combined station curve](#res-combined)
- [Read combined peaks and their distribution](#res-peaks)
- [Save a combined result and export its table](#res-combined-export)

</details>

<a name="res-individual"></a>
### Choose a station figure

*Results → Individual*

Open Results → Individual and select a processed station. The gallery adapts to the arrays and records stored for that station.

Choose Group, then Figure. In HVSR Curves, start with Process HVSR (windows + peaks). Follow the curve, station name, units and marker to the peak row. Use the Layers rail and Context inspector for the selected figure. Global controls shared presentation.

<a href="images/43-res-individual.png"><img src="images/43-res-individual.png" width="900" alt="Choose a station figure. Individual workspace and the five figure families."></a>

*Individual workspace and the five figure families.*

**Check.** An entry marked (n/a) lacks a required input. Hover over the entry to inspect the reason. On the separate two-station example, conventional processing had been completed for both stations and directional processing had not.

[↑ Chapter 5](#chapter-05) · [Contents](#contents)

<a name="res-gallery"></a>
### Select the figure that answers the question

*Results → Individual*

Choose the figure family according to the observation you need to inspect.

Use HVSR Curves for the central estimate, individual windows, statistics, mean and median, components or peaks. Use Windows & QC for the time line, waveform or spectrogram windows, metric grids and histograms. Comparison & Rejection includes raw/adjusted and pre/post QC or FDWRA views. Dashboards groups several plots.

<a href="images/44-res-gallery.png"><img src="images/44-res-gallery.png" width="900" alt="Select the figure that answers the question. Dashboard for a processed station and the H/V figure selector."></a>

*Dashboard for a processed station and the H/V figure selector.*

**Check.** Azimuthal provides curves, polar, 2D contour, 3D surface and summary after a directional result is available. A separate saved-directional example confirms the positive route. A comparison requiring an unsaved raw counterpart can remain unavailable even after an H/V calculation.

[↑ Chapter 5](#chapter-05) · [Contents](#contents)

<a name="res-export"></a>
### Export an individual figure or station package

*Results → Individual*

Open the Export inspector for the processed station. Choose the output scope before setting formats and dimensions.

For a single image use Export the displayed figure only…, choose its format and filename, and inspect the saved image. For a station package choose current, checked or all processed stations as appropriate. Select figures, data, destination, sizing and DPI before exporting.

<a href="images/45-res-export.png"><img src="images/45-res-export.png" width="900" alt="Export an individual figure or station package. Single-figure and station-package export controls."></a>

*Single-figure and station-package export controls.*

**Check.** The displayed-figure route produced a readable 1,074 × 1,011 PNG. A bulk package can contain several files. Check the destination and completion message for the scope you selected.

[↑ Chapter 5](#chapter-05) · [Contents](#contents)

<a name="res-combined"></a>
### Build a combined station curve

*Results → Combined*

Open Results → Combined. Check the stations that should contribute. A multi-station calculation requires more than one participating station to teach a site comparison.

Choose a frequency range covered by the contributing curves, a sampling grid and an aggregation method. In this example two stations contribute to a 200-frequency lognormal median between 0.2 and 50 Hz. Inspect the legend for station curves and the grand statistic.

<a href="images/46-res-combined.png"><img src="images/46-res-combined.png" width="900" alt="Build a combined station curve. The two-station Combined workspace with the grand-median result."></a>

*The two-station Combined workspace with the grand-median result.*

**Check.** Wait for recomputation after changing inputs. Save Combined records the current combined snapshot. Changing a line colour or visibility in Layers alters presentation. Membership in the calculation belongs to the station/group selection.

[↑ Chapter 5](#chapter-05) · [Contents](#contents)

<a name="res-peaks"></a>
### Read combined peaks and their distribution

*Results → Combined*

Use the centre tabs to move between the Figure, Peaks Table and Peak Distribution.

Inspect the peak rows by station and role, then view their frequency distribution. Compare peaks picked on station curves with peaks calculated on a combined curve. Use group and grand layers to control which traces and symbols are displayed.

<a href="images/47-res-peaks.png"><img src="images/47-res-peaks.png" width="900" alt="Read combined peaks and their distribution. Peak table and distribution for the same combined result."></a>

*Peak table and distribution for the same combined result.*

**Check.** For the two-station example the persisted database contained two H/V curves and six station peaks. Changing a histogram view does not edit those station peak records.

[↑ Chapter 5](#chapter-05) · [Contents](#contents)

<a name="res-combined-export"></a>
### Save a combined result and export its table

*Results → Combined*

In Combined, use Save Combined for the current project snapshot. Use Export to create deliverable files.

Select the data table, settings or report and destination. For Bedrock CSV, inspect Configure columns… to check order, flags, names and precision. Confirm the selected outputs and run Export.

<a href="images/48-res-combined-export.png"><img src="images/48-res-combined-export.png" width="900" alt="Save a combined result and export its table. Combined output controls and destination settings."></a>

*Combined output controls and destination settings.*

**Check.** The verified explicit export returned 100% — done. HVSR_Results_Table.csv contained two station rows. The same folder contained settings.json and README.md. Reopen the table to check station identities and the selected columns.

[↑ Chapter 5](#chapter-05) · [Contents](#contents)

**Related workflows** · [Map station observations](../bedrock_mapping/README.md) · [Fit a selected curve](../hv_invert/README.md)

<a name="chapter-06"></a>
## 06 · Diagnostics and figure composition

*HV_Pro › HVSR Analysis · Print pp. 52–57*

Choose a processed station. Follow its spectra and windows into the diagnostic report. The final two procedures use HV Studio to compose a separate figure.

<details>
<summary><strong>In this chapter</strong></summary>

- [Configure station diagnostics](#diag-run)
- [Inspect the spectral evidence at a target peak](#diag-evidence)
- [Audit window acceptance and rejection](#diag-window)
- [Open a diagnostic report and verify delivery](#diag-report)
- [Compose a figure in HV Studio](#studio-figure)
- [Export a composed figure](#studio-export)

</details>

<a name="diag-run"></a>
### Configure station diagnostics

*HV Diag*

Open Results → Diagnostics. Select a station with a conventional result. Choose the module and check its input availability before running.

Spectral Evidence / SESAME uses a target peak for the guided evidence run. Window & Rejection Audit works from the processed windows. Configure the intended module, apply its settings to the selected station or selection, then choose **Run** focused or **Run** selected.

<a href="images/49-diag-run.png"><img src="images/49-diag-run.png" width="900" alt="Configure station diagnostics. Stations, diagnostic module settings and the workspace before a diagnostic run."></a>

*Stations, diagnostic module settings and the workspace before a diagnostic run.*

**Check.** The settings and outputs belong to the selected module and station. Read the resulting status and run selection before interpreting an earlier result. A changed setting can make a previous run stale.

[↑ Chapter 6](#chapter-06) · [Contents](#contents)

<a name="diag-evidence"></a>
### Inspect the spectral evidence at a target peak

*HV Diag*

Select a completed Spectral Evidence / SESAME run. Summary identifies the target and reports availability. Switch to Figures and choose a diagnostic in the list.

Inspect the component overlay and panels, absolute log spectra, peak-support zoom, selected-window audit, accepted/rejected comparison, H/V heatmap and mean/median comparison. Compare evidence near the chosen frequency rather than treating a single large amplitude as a unique interface.

<a href="images/50-diag-evidence.png"><img src="images/50-diag-evidence.png" width="900" alt="Inspect the spectral evidence at a target peak. Spectral diagnostic figure selection and the component plots."></a>

*Spectral diagnostic figure selection and the component plots.*

**Check.** This run produced eight figures and six tables. In Tables, choose an artifact to inspect the corresponding values or open its CSV. Read unavailable criteria in the context of the acquisition and window data.

[↑ Chapter 6](#chapter-06) · [Contents](#contents)

<a name="diag-window"></a>
### Audit window acceptance and rejection

*HV Diag*

Select Window & Rejection Audit, run it, and open its Summary, Figures and Tables. Use it to account for the retained station windows.

Start with acceptance counts, reason breakdown and the time line. Inspect the accepted/rejected curves, the shadow-median comparison and the window H/V heatmap. A Cox-FDWRA audit requires the associated rejection evidence.

<a href="images/51-diag-window.png"><img src="images/51-diag-window.png" width="900" alt="Audit window acceptance and rejection. Window-audit figures and the table of window decisions."></a>

*Window-audit figures and the table of window decisions.*

**Check.** The example package contained seven figures and four tables. Inspect a row’s window index and decision alongside the figure. Changes to scientific membership are made in Process. These diagnostic tables document the run.

[↑ Chapter 6](#chapter-06) · [Contents](#contents)

<a name="diag-report"></a>
### Open a diagnostic report and verify delivery

*HV Diag*

On the Summary page of the intended diagnostic run, select Open HTML report. Open run folder locates its associated files.

Follow a figure or table link inside the local report. Check the station, module, run and target before sending an artifact. If an AI packet was requested, it is a separate local output. The report and the editable project serve different purposes.

<a href="images/52-diag-report.png"><img src="images/52-diag-report.png" width="900" alt="Open a diagnostic report and verify delivery. The diagnostic Summary and a local HTML report from the same run."></a>

*The diagnostic Summary and a local HTML report from the same run.*

**Check.** Both report actions returned local HTML files. All 14 relative links in the spectral package and all 11 in the window-audit package resolved. Reopen the project in the Hub and check its station table before beginning another module.

[↑ Chapter 6](#chapter-06) · [Contents](#contents)

<a name="studio-figure"></a>
### Compose a figure in HV Studio

*HV Studio*

From Results → Individual, select Open **HV Studio**. The new workspace starts empty. Open + Figure to select a figure type and a station.

Choose HV curve + windows + peaks and Station A. Adding the figure creates the first sheet. For an aggregate, return to Results → Combined and use Open **HV Studio** there. That route first saves Combined current. Select Combined HV curve and the two-station combined source.

<a href="images/53-studio-figure.png"><img src="images/53-studio-figure.png" width="900" alt="Compose a figure in HV Studio. The station figure on its first sheet and the source selector used to create it."></a>

*The station figure on its first sheet and the source selector used to create it.*

**Check.** Use the canvas toolbar button Fit All to see the sheet. Closing Studio returns to the Results tab that launched it.

[↑ Chapter 6](#chapter-06) · [Contents](#contents)

<a name="studio-export"></a>
### Export a composed figure

*HV Studio*

In **HV Studio** select the composed figure, then open **Properties** → Export. Enter the output settings and use Export Figure.

Open the exported image and check its axis labels, legend and page margins. The combined figure in the example produced a 1,390 × 970 PNG. Keep the Results snapshot and any source data needed to rebuild the figure.

<a href="images/54-studio-export.png"><img src="images/54-studio-export.png" width="900" alt="Export a composed figure. HV Studio export settings for the two-station combined figure."></a>

*HV Studio export settings for the two-station combined figure.*

**Check.** In the tested build, Save project as… created a .hvstudio directory. **Open project**… entered that directory and did not reopen the sheet. The package reader recovered one subplot. Retain the exported figure for delivery.

[↑ Chapter 6](#chapter-06) · [Contents](#contents)

<a name="chapter-07"></a>
## 07 · Control and storage reference

*HV_Pro › HVSR Analysis · Print pp. 58–62*

Use these five tables to trace a control to the record or display it affects. Return to the worked procedures for illustrated examples.

<details>
<summary><strong>In this chapter</strong></summary>

- [Project, recording and station controls](#ref-setup)
- [Station Wizard controls by page](#ref-wizard)
- [Processing settings and their scope](#ref-process)
- [Results figure catalogue](#ref-gallery)
- [What each operation saves](#ref-storage)

</details>

<a name="ref-setup"></a>
### Project, recording and station controls

*Reference*

Use this reference when an item is visible in one panel and absent from the next.

| Control | Operation and consequence |
| --- | --- |
| Hub → project | Create or reopen the .hvpro manifest. The current project determines the station table, files and available module actions. |
| Setup → Data Files | Load files or drop them into the pool. Click a file for a waveform preview. Open Component mapping to compare the file headers with vertical, north and east assignments. |
| Data Files context menu | Show in canvas, inspect component mapping, remove selected entries, or locate a source in Explorer. Removing a pool entry leaves the recording on disk. |
| Setup → Station Assignment | Create or select a station, assign its recordings and choose whole record or a UTC interval. Read the Files and Window columns for each station. |
| Station Preview | Use the full waveform to locate the requested bounds. Check the assigned interval on its own and verify the same station after reopening. |
| File / View / Help | File provides project creation, opening, recent projects, Save, Close, analysis-state loading, Advanced settings and Quit. View controls Log and layout reset. Help includes About. |

**Check.** A file in the pool, an assigned recording and a station with a saved H/V result describe three different project states.

[↑ Chapter 7](#chapter-07) · [Contents](#contents)

<a name="ref-wizard"></a>
### Station Wizard controls by page

*Reference*

Start in **Station Assignment**. Plan the matching rule before accepting a batch.

| Control | Operation and consequence |
| --- | --- |
| 1 · Stations | Import the sheet, map its identifiers and optional fields, and inspect the interpreted records. Check the station count and duplicate identifiers. |
| 2 · Sensors | Create or review recorder groups and membership. Use a matching rule when file naming encodes the station. Verify group membership independently of component orientation. |
| 3 · Recordings | Change folder or add files. Inspect proposed matches, accept the eligible proposals, or use Pick files for a single station. Use the proposal restores automatic matching for that station. |
| 4 · Time | Use whole recordings or enter start and end bounds per station. For a shared recorder check the overlap separately for each station. Confirm UTC in the preview. |
| 5 · Review | Resolve blocking rows before applying. Inspect each change and the final count. Cancel leaves the existing project intact. Finish commits the reviewed assignments. |
| After Finish | Reopen direct Station Assignment and inspect station, recording, window and waveform together. Two stations can legitimately share a recording while retaining different intervals. |

**Check.** The direct and batch routes were checked against the reopened assignments. The shared-recorder example was tested independently.

[↑ Chapter 7](#chapter-07) · [Contents](#contents)

<a name="ref-process"></a>
### Processing settings and their scope

*Reference*

Before **Run**, identify the focused station, the checked stations and which settings they have received.

| Control | Operation and consequence |
| --- | --- |
| Windowing | Set the window length in seconds and overlap fraction. A change here alters the available windows on a new run. |
| Spectral | Set smoothing and bandwidth, frequency limits and count, horizontal combination and taper. The taper choice determines whether Tukey α applies. |
| Statistics | Choose the central estimate and peak basis. Review minimum peak prominence, minimum amplitude and whether to assess SESAME criteria. |
| Quality Control | Inspect enabled pre- and post-processing tests and thresholds. Inspect the resulting rejection reasons in Windows or Diagnostics. |
| FDWRA | Set the rejection multiplier, distribution and iteration limits. Choose consensus or a seeded target. Use selected peak supplies a seed from the current selection. |
| Advanced | The sidebar can override sampling rate. File → Advanced settings contains separate Spectral, FDWRA (Cox) and Peak detection tabs, with default and legacy reset options. |
| Station scope | Apply to checked stations or explicitly assign to the focused station. Check each assignment indicator before selecting targets for Run. |

**Check.** Changing a setting, assigning a setting and computing a new station result are separate operations.

[↑ Chapter 7](#chapter-07) · [Contents](#contents)

<a name="ref-gallery"></a>
### Results figure catalogue

*Reference*

In Results → Individual use Group and Figure. Availability depends on the data saved for the selected station.

| Control | Operation and consequence |
| --- | --- |
| HVSR Curves | HVSR Curve • HVSR + Window Curves • HVSR Statistics • Mean vs Median • Components Spectra • Peak Analysis (zoom) • Peak Details • Process HVSR (windows + peaks). |
| Windows & QC | Window Timeline • Quality Metrics Grid • QC Metric Histograms • Selected QC Metrics • Waveform with Windows • Spectrogram with Windows • Rejection Timeline • 3-Component Waveforms. |
| Comparison & Rejection | Raw vs Adjusted HVSR • Waveform Rejection • Pre/Post Rejection Panel • Pre/Post QC • Pre/Post FDWRA • Pre/Post QC + FDWRA. |
| Dashboards | Complete Dashboard combines views of one station. |
| Azimuthal | Azimuthal Curves • Polar • Contour (2D) • Surface (3D) • Summary. A saved directional result supplies this group. |
| Layers / Context / Global | Select a layer to see its controls in Context. Global governs common presentation. Inspect the tooltip of an unavailable figure for its required input. |

**Check.** A directional sweep, original waveform, window cache, comparison array or peak selection may be required for a particular figure.

[↑ Chapter 7](#chapter-07) · [Contents](#contents)

<a name="ref-storage"></a>
### What each operation saves

*Reference*

Use the project, report package or exported image according to what you need to reproduce.

| Control | Operation and consequence |
| --- | --- |
| Hub / Analysis | The project manifest identifies the workspace. Saved station results and peak records are read through project storage, including the SQLite database. Refresh the Hub station table to inspect the edited primary peak. |
| Window and peak edits | Check displayed counts and the updated curve after a retention edit. Check roles and the Hub table after a primary-peak edit. A fresh calculation can change the candidate peaks. |
| Azimuthal export | CSV gives frequency and directional H/V values. The verified report contained a CSV, JSON and six PNGs. Reopen these files independently of the live plot. |
| Combined | Save Combined stores Combined current. An exported results table, settings JSON and README are separate files. Record the included stations and frequency grid. |
| Diagnostics | Generate the selected module and station. The HTML report links to its figures and tables. Keep relative files together when distributing it. |
| HV Studio | Export Figure writes the composed image. The tested build saved a Studio project directory but could not reopen it through its file picker. |

**Check.** For scientific reuse retain the selected stations, processing settings, numerical tables and any required original recordings alongside the presentation figure.

[↑ Chapter 7](#chapter-07) · [Contents](#contents) · [Download PDF](pdf/HV-Pro-HVSR-Analysis.pdf?raw=true) · [HV_Pro tutorials](../README.md) · [All software](../../README.md)
