<a name="chapter"></a>
# 07 · Control and storage reference

*HV_Pro › HVSR Analysis · Print pp. 58–62*

[← Diagnostics and figure composition](06-diagnostics-studio.md) · [Contents](../README.md#contents) · [HV_Pro guides →](../../README.md)

Use these five tables to trace a control to the record or display it affects. Return to the worked procedures for illustrated examples.

### In this chapter

- [Project, recording and station controls](#ref-setup)
- [Station Wizard controls by page](#ref-wizard)
- [Processing settings and their scope](#ref-process)
- [Results figure catalogue](#ref-gallery)
- [What each operation saves](#ref-storage)

<a name="ref-setup"></a>
## Project, recording and station controls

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

[↑ Chapter 7](#chapter) · [All procedures](../README.md#contents)

<a name="ref-wizard"></a>
## Station Wizard controls by page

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

[↑ Chapter 7](#chapter) · [All procedures](../README.md#contents)

<a name="ref-process"></a>
## Processing settings and their scope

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

[↑ Chapter 7](#chapter) · [All procedures](../README.md#contents)

<a name="ref-gallery"></a>
## Results figure catalogue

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

[↑ Chapter 7](#chapter) · [All procedures](../README.md#contents)

<a name="ref-storage"></a>
## What each operation saves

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

[↑ Chapter 7](#chapter) · [All procedures](../README.md#contents)

---

[← Diagnostics and figure composition](06-diagnostics-studio.md) · [Contents](../README.md#contents) · [HV_Pro guides →](../../README.md)

[Read PDF](../pdf/HV-Pro-HVSR-Analysis.pdf) · [Download PDF (62 pages)](../pdf/HV-Pro-HVSR-Analysis.pdf?raw=true)
