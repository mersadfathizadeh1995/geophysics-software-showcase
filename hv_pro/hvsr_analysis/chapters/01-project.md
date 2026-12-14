<a name="chapter"></a>
# 01 · Project and direct station assignment

*HV_Pro › HVSR Analysis · Print pp. 4–16*

[← HVSR Analysis](../README.md) · [Contents](../README.md#contents) · [Station Wizard →](02-wizard.md)

Begin in HV Hub with a new or reopened project and a three-component recording. A file in the project pool becomes station data only after assignment. Reopen the project and check the saved time interval in Preview.

### In this chapter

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

<a name="hub-workspace"></a>
## The project workspace

*HV Hub*

HV Hub holds the active project. Choose a module at the left to view its project summary and available actions.

The top bar identifies Example and its status. The module list changes the summary in the main pane. Within HVSR Analysis, Table lists stations and Files shows project content. **Open HVSR Analysis** launches the editor for this project.

<a href="../images/01-hub-workspace.png"><img src="../images/01-hub-workspace.png" width="900" alt="The project workspace"></a>

*The project workspace.*

**Check.** Verify the project name in the top bar before launching a module. Table and Files belong to the currently selected module.

[↑ Chapter 1](#chapter) · [All procedures](../README.md#contents)

<a name="hub-create"></a>
## Create a project

*HV Hub*

From Welcome, choose **New project**. Enter the project name and select an existing parent folder.

For this example, enter Example in Project name and select Projects as the parent folder. Author and Description are optional. Choose Create. HV Pro creates an Example subfolder. Check that the Hub header now reads Example.

<a href="../images/02-hub-create.png"><img src="../images/02-hub-create.png" width="900" alt="Create a project"></a>

*Create a project.*

**Check.** The Hub returns with Example as the active project. The manifest is inside the project subfolder.

[↑ Chapter 1](#chapter) · [All procedures](../README.md#contents)

<a name="hub-reopen"></a>
## Reopen the same project

*HV Hub*

At the next launch, use **Open project**… in Welcome to select Example.hvpro. The same project is also available under Recents.

**Open project**… opens the file chooser. Select the .hvpro inside the project folder and choose Open. Alternatively, activate its entry under Recents. Both routes were verified here. Read the project name at the top of the returned Hub before launching a module.

<a href="../images/03-hub-reopen.png"><img src="../images/03-hub-reopen.png" width="900" alt="Reopen the same project"></a>

*Reopen the same project.*

**Check.** After reopening, confirm the header and module context before starting the editor.

[↑ Chapter 1](#chapter) · [All procedures](../README.md#contents)

<a name="hub-modules"></a>
## Choose a module

*HV Hub*

Each module works on a different part of the investigation. The four entries below were opened in the Hub with the same new project.

HVSR Analysis prepares recordings, calculates horizontal-to-vertical spectral ratios and stores station results. Bedrock Mapping builds spatial interpretations from station results and other observations. HV Invert searches layered shear-wave velocity models against an H/V target. HV Strip examines how removing interfaces affects a modeled H/V curve.

<a href="../images/04-hub-modules.png"><img src="../images/04-hub-modules.png" width="900" alt="Choose a module"></a>

*Choose a module.*

**Check.** HVSR Analysis is the entry point for recordings. The other three modules remain available from the Hub when their prerequisites are met.

[↑ Chapter 1](#chapter) · [All procedures](../README.md#contents)

<a name="analysis-entry"></a>
## The Analysis Setup workspace

*HVSR Analysis → Setup*

Choose **Open HVSR Analysis** in the Hub. Setup opens in the same project. The populated view below shows where recordings appear after loading.

The upper strip contains Setup, Process and Results. Within Setup, Data Files works with individual recordings, **Station Assignment** links files and time intervals to stations, and **Preview** shows the selected station’s waveforms. In Data Files, the file selection controls the center plot. The Log control is at the lower right.

<a href="../images/05-analysis-entry.png"><img src="../images/05-analysis-entry.png" width="900" alt="The Analysis Setup workspace"></a>

*The Analysis Setup workspace.*

**Check.** The three Setup tabs are Data Files, **Station Assignment** and **Preview**. The Log control is on the lower right edge.

[↑ Chapter 1](#chapter) · [All procedures](../README.md#contents)

<a name="files-load"></a>
## Load recordings into Data Files

*Setup → Data Files*

Open Setup → Data Files and choose **Load files**…. Select the two source recordings, then choose Open.

Check that the count changes from 0 files to 2 files. Select Recording A.saf or Recording B.saf to display its traces. At this point the project contains two files and zero assigned stations. **Station Assignment** is the next operation after input inspection.

<a href="../images/06-files-load.png"><img src="../images/06-files-load.png" width="900" alt="Load recordings into Data Files"></a>

*Load recordings into Data Files.*

**Check.** The list count changes to two while the station list remains empty. **Load files** accepts one or several supported recordings.

[↑ Chapter 1](#chapter) · [All procedures](../README.md#contents)

<a name="files-mapping"></a>
## Read the channel assignments

*Setup → Data Files*

In Data Files, right-click the selected recording and choose **Component mapping**…. Read the detected role, sampling rate and full sample count for each channel.

Recording A contains vertical, north and east traces sampled at 256 Hz. Each has 709,632 samples, equivalent to 46 min 12 s of recording at that rate. Recording B has 844,800 samples per component, equivalent to 55 min. The full count comes from the header. The SAF header specifies mm/s. In this build the SAF preview uses the start of the trace across the displayed span. Use the miniSEED example in **Station Assignment** to verify a time interval. Close the dialog with **Cancel** after inspection.

<a href="../images/07-files-mapping.png"><img src="../images/07-files-mapping.png" width="900" alt="Read the channel assignments"></a>

*Read the channel assignments.*

**Check.** The SAF headers in this example declare mm/s. A manual role override reverted in this build. Verify detected orientations independently before relying on a changed role.

[↑ Chapter 1](#chapter) · [All procedures](../README.md#contents)

<a name="station-workspace"></a>
## Create and identify the station

*Setup → Station Assignment*

In HVSR Analysis, open Setup → **Station Assignment**. A station is the record that links a recording to a location and a time interval. These pages use timestamped miniSEED copies of the two SAF recordings. The three component arrays, rate and start time were verified after conversion. Load the miniSEED files in Data Files for this route.

Select New station. With the new row selected, enter Station A in the Identity panel’s Name field and press Enter. In this example its generated Station ID is S001. The same procedure created Station B (S002).

<a href="../images/08-station-workspace.png"><img src="../images/08-station-workspace.png" width="900" alt="Create and identify the station. Station Assignment with the selected station, its file count and its identity enlarged."></a>

*Station Assignment with the selected station, its file count and its identity enlarged.*

**Check.** The highlighted row is the target. Station A shows 0 files. Station B already has its own recording and will retain its whole-record setting.

[↑ Chapter 1](#chapter) · [All procedures](../README.md#contents)

<a name="assign-recording"></a>
## Assign one recording

*Setup → Station Assignment*

Select Station A first. In Available files, select Recording A.mseed and choose « Assign.

Check two places after the click. Recording A.mseed appears under Assigned files, and the Station A row changes from 0 files to 1 file. Leave Allow file in multiple stations clear for this example.

<a href="../images/09-assign-recording.png"><img src="../images/09-assign-recording.png" width="900" alt="Assign one recording. The file selection and Assign command before the click, followed by the assigned row for Station A."></a>

*The file selection and Assign command before the click, followed by the assigned row for Station A.*

**Check.** To correct an assignment, select the file under Assigned files and choose Unassign ». It returns to the available pool. Removing a row in Data Files has a different effect and left the station association intact in this build.

[↑ Chapter 1](#chapter) · [All procedures](../README.md#contents)

<a name="time-interval"></a>
## Set the interval in UTC

*Setup → Station Assignment*

Keep Station A selected. Open the **Time window** section in Station Details. Collapse Identity if the time controls extend below the visible panel.

Choose UTC under **Display timezone**, then **Manual range** under **Time window**. On 15 January 2020 enter 09:05:00 for Start and 09:25:00 for End. Choose **Apply to selected station**, then File → Save.

<a href="../images/10-time-interval.png"><img src="../images/10-time-interval.png" width="900" alt="Set the interval in UTC. The inspector with its display time zone, manual start and end, and Apply control enlarged."></a>

*The inspector with its display time zone, manual start and end, and Apply control enlarged.*

**Check.** End minus start is 20 min. Valid edits already update the current station before Apply in this build. Check the target row before typing. Re-read times from files replaces a manual interval with the file times.

[↑ Chapter 1](#chapter) · [All procedures](../README.md#contents)

<a name="preview-full"></a>
## Locate the interval in the full recording

*Setup → Station Assignment*

Open Setup → **Preview** and select Station A. Read the UTC interval above the traces, then choose **Fit all** to show the complete recording.

The shaded band should begin 300 s after recording start and end at 1,500 s. Read elapsed seconds along the horizontal axis. The panels show the vertical, north and east components of the same recording.

<a href="../images/11-preview-full.png"><img src="../images/11-preview-full.png" width="900" alt="Locate the interval in the full recording. Full-record Preview with the selected time band and an enlargement of the time caption and view controls."></a>

*Full-record Preview with the selected time band and an enlargement of the time caption and view controls.*

**Check.** Use **Fit window** to magnify the interval with context on either side. It changes the view. **Fit all** restores the full extent and switches off trimming.

[↑ Chapter 1](#chapter) · [All procedures](../README.md#contents)

<a name="preview-reopen"></a>
## Verify after closing and reopening

*Setup → Station Assignment*

Close the project, reopen the same .hvpro in the Hub, and launch HVSR Analysis again. In Setup → **Preview**, select Station A.

Read Manual window · 20m 00s and 09:05:00 → 09:25:00 UTC. With Trim to window active, the traces show only that interval. Select Station B as a control. Its caption should read **Whole record** (no manual window set).

<a href="../images/12-preview-reopen.png"><img src="../images/12-preview-reopen.png" width="900" alt="Verify after closing and reopening. The reopened project with the saved interval active and the three component waveforms shown in Preview."></a>

*The reopened project with the saved interval active and the three component waveforms shown in Preview.*

**Check.** The saved associations and UTC bounds were checked in a fresh process. All three displayed traces were compared with the source recording. The controls change the display without rewriting either recording.

[↑ Chapter 1](#chapter) · [All procedures](../README.md#contents)

<a name="station-ledger"></a>
## Check the station assignment table

*Setup → Station Assignment*

Read both the Files and Window columns before moving on to processing. Select a station to inspect its saved association.

Compare the two rows below. Station A uses a manual interval on its recording. Station B uses its whole recording. A station can have one file in each case, so the file count alone cannot distinguish these settings.

<a href="../images/13-station-ledger.png"><img src="../images/13-station-ledger.png" width="900" alt="Check the station assignment table. Expanded Station Assignment table. Both station rows and the full manual time interval are visible."></a>

*Expanded Station Assignment table. Both station rows and the full manual time interval are visible.*

**Check.** Check the complete interval in the table, then check the UTC bounds in **Preview**. Continue to the **Station Wizard** for the alternative batch workflow, or go directly to Process for an already assigned project.

[↑ Chapter 1](#chapter) · [All procedures](../README.md#contents)

**Continue with your assigned station** · [Process a recording](03-processing.md#proc-run) or [use the batch wizard](02-wizard.md#wiz-open).

---

[← HVSR Analysis](../README.md) · [Contents](../README.md#contents) · [Station Wizard →](02-wizard.md)

[Read PDF](../pdf/HV-Pro-HVSR-Analysis.pdf) · [Download PDF (62 pages)](../pdf/HV-Pro-HVSR-Analysis.pdf?raw=true)
