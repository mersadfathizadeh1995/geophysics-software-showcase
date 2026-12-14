<a name="chapter"></a>
# 03 · Conventional H/V processing

*HV_Pro › HVSR Analysis · Print pp. 26–40*

[← Station Wizard](02-wizard.md) · [Contents](../README.md#contents) · [Azimuthal processing →](04-directional.md)

Begin with an assigned recording. The workspace overview uses a saved result. The next procedure starts a fresh run on Station A. Keep the window count and primary peak tied to the result you are inspecting.

### In this chapter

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

<a name="proc-map"></a>
## Read the processing workspace

*Process → HVSR*

Open Process → HVSR and select a station. This overview uses a saved result so the spectrum, peaks and Inspector are populated.

The left station list sets the target, **Settings** defines the processing recipe, and the centre displays the result. Open Inspector → **Properties** to inspect visible layers. The Peaks panel occupies the lower part of the workspace.

<a href="../images/23-proc-map.png"><img src="../images/23-proc-map.png" width="900" alt="Read the processing workspace. A Menus and stages B Analysis tabs C Run D Stations E Settings F Spectrum G Inspector H Peaks I Status and Log"></a>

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

[↑ Chapter 3](#chapter) · [All procedures](../README.md#contents)

<a name="proc-run"></a>
## Assign settings and run Station A

*Process → HVSR*

Use the reopened 20-minute Station A project. A fresh run starts here. Station B is retained for an independent check.

In the station list, check Station A only. Set Window length to 60 s and Overlap to 0. Choose **Assign to checked stations** and confirm the Set indicator for A. Click **Run** in the HVSR toolbar. Parallel and Cores configure concurrent jobs when needed.

<a href="../images/24-proc-run.png"><img src="../images/24-proc-run.png" width="900" alt="Assign settings and run Station A. Settings assigned to the checked station immediately before a fresh calculation."></a>

*Settings assigned to the checked station immediately before a fresh calculation.*

**Check.** Wait for Done (1/1). The run produced twenty active windows. Station B still had no result. Cancelling a running job or selecting an unassigned station cannot verify a completed result.

[↑ Chapter 3](#chapter) · [All procedures](../README.md#contents)

<a name="proc-result"></a>
## Read the fresh station result

*Process → HVSR*

The waveform interval and processing recipe determine the result displayed for the focused station.

After Done, inspect the station spectrum and Peaks. In this run the returned candidates were near 0.861, 0.683 and 16.194 Hz. Check the selected processing band, peak basis and peak role before interpreting a frequency.

<a href="../images/25-proc-result.png"><img src="../images/25-proc-result.png" width="900" alt="Read the fresh station result. Recording-backed result from the assigned twenty-minute window."></a>

*Recording-backed result from the assigned twenty-minute window.*

**Check.** The result reopened with status Done. An automatically ranked peak is a candidate for review. The 16.309 Hz pick in the later editing example belongs to a different saved analysis.

[↑ Chapter 3](#chapter) · [All procedures](../README.md#contents)

<a name="proc-spectrum"></a>
## Configure the frequency grid and spectral processing

*Process → HVSR*

Expand Spectral in the station settings before assigning the configuration.

Choose the smoothing method and bandwidth. Set minimum frequency, maximum frequency and the number of frequency samples. Choose the horizontal-component method and taper. For a Tukey taper, set α. Distinguish these processing settings from the display-axis limits under **Properties**.

<a href="../images/26-proc-spectrum.png"><img src="../images/26-proc-spectrum.png" width="900" alt="Configure the frequency grid and spectral processing. Spectral controls for the grid, smoothing, combination and taper."></a>

*Spectral controls for the grid, smoothing, combination and taper.*

**Check.** Under Statistics, choose the estimator, peak basis, minimum prominence and minimum amplitude. Enable the SESAME assessment if required. Reassign edited settings before running the selected stations.

[↑ Chapter 3](#chapter) · [All procedures](../README.md#contents)

<a name="proc-qc"></a>
## Review time-domain and spectral rejection settings

*Process → HVSR*

Expand Quality Control. Choose the preset and inspect the active phase before changing limits.

With the custom preset, review Phase 1 amplitude/clipping and minimum RMS, STA/LTA lengths and ratio limits, statistical outliers and frequency-domain spikes. Phase 2 tests calculated curves using curve-outlier iterations, H/V amplitude and flat-peak criteria.

<a href="../images/27-proc-qc.png"><img src="../images/27-proc-qc.png" width="900" alt="Review time-domain and spectral rejection settings. Pre-HVSR window tests and post-HVSR curve tests."></a>

*Pre-HVSR window tests and post-HVSR curve tests.*

**Check.** A threshold applies when its test and phase are enabled. Read the enabled fields together with the preset. After the run, inspect the individual window decisions and retained count.

[↑ Chapter 3](#chapter) · [All procedures](../README.md#contents)

<a name="proc-fdwra"></a>
## Configure frequency-domain window rejection

*Process → HVSR*

Open FDWRA when the analysis calls for iterative frequency-domain window rejection.

Enable the method, then inspect the σ threshold, distribution and permitted iterations. Consensus uses the set of window peaks. Seeded mode exposes a target frequency. Use selected peak takes its value from the current peak selection when available.

<a href="../images/28-proc-fdwra.png"><img src="../images/28-proc-fdwra.png" width="900" alt="Configure frequency-domain window rejection. FDWRA and the separate sampling-rate override."></a>

*FDWRA and the separate sampling-rate override.*

**Check.** Under the separate sidebar group Advanced, Manual sampling rate requires Override. Confirm the actual recording rate before using it. The teaching example uses the header rate of 256 Hz.

[↑ Chapter 3](#chapter) · [All procedures](../README.md#contents)

<a name="proc-advanced"></a>
## Inspect the application’s advanced settings

*Process → HVSR*

Choose File → **Advanced settings**… for the spectral implementation, Cox FDWRA and peak-detection defaults.

Inspect Spectral for detrending, FFT padding and taper, amplitude scaling, combination order and decimation. Open FDWRA (Cox) for rejection controls. On Peak detection inspect peak count, median basis and frequency tolerance.

<a href="../images/29-proc-advanced.png"><img src="../images/29-proc-advanced.png" width="900" alt="Inspect the application’s advanced settings. Advanced spectral settings and peak-detection options."></a>

*Advanced spectral settings and peak-detection options.*

**Check.** Review the affected settings before accepting or using a reset. The station sidebar’s Advanced group has a different job: a station-level sampling-rate override.

[↑ Chapter 3](#chapter) · [All procedures](../README.md#contents)

<a name="proc-views"></a>
## Inspect one curve in both renderers

*Process → HVSR*

Figure uses Matplotlib. Interactive uses PyQtGraph. The saved example shows individual window spectra around the aggregate.

In Figure use its navigation toolbar for pan, zoom, view history and figure export. In Interactive use the wheel to zoom, drag to pan and double-click to reset. Select a marker for its peak or move its annotation clear of neighbouring peaks.

<a href="../images/30-proc-views.png"><img src="../images/30-proc-views.png" width="900" alt="Inspect one curve in both renderers. The same saved result in Figure and Interactive with matching frequency and H/V limits."></a>

*The same saved result in Figure and Interactive with matching frequency and H/V limits.*

**Check.** In **Properties** → Layers, turn on Individual windows and Color individually. Distinct colours identify traces. The retained count and median stayed fixed when only appearance changed.

[↑ Chapter 3](#chapter) · [All procedures](../README.md#contents)

<a name="proc-windows"></a>
## Change which windows contribute to H/V

*Process → HVSR*

Use Inspector → Windows to review membership. The saved editing example starts with 11 retained windows out of 23.

Show changes visibility. Keep changes membership in the spectrum estimate. Inspect window 4 and clear its Keep state. Compare the recomputed median with the previous curve on the same axes.

<a href="../images/31-proc-windows.png"><img src="../images/31-proc-windows.png" width="900" alt="Change which windows contribute to H/V. The same window before and after changing Keep."></a>

*The same window before and after changing Keep.*

**Check.** The retained count fell from 11 to 10. At 81.0258 Hz the median went from 3.3305 to 3.2870. Toggling only the visible window layer does not produce that change.

[↑ Chapter 3](#chapter) · [All procedures](../README.md#contents)

<a name="proc-detect"></a>
## Detect candidate peaks and add a manual pick

*Process → HVSR*

Use the Peaks panel for the focused station. The table links frequency and amplitude to a peak source, rank and role.

Expand **Detection settings**, choose the candidate policy, maximum count, thresholds and curve basis, then **Auto detect**. To add a pick, choose **Pick on canvas** and select a point on the Interactive curve. Use Undo or Redo to inspect the edit. Delete removes selected picks. Clear all affects the whole station list.

<a href="../images/32-proc-detect.png"><img src="../images/32-proc-detect.png" width="900" alt="Detect candidate peaks and add a manual pick. Detector configuration and a manually picked frequency in the Peaks table."></a>

*Detector configuration and a manually picked frequency in the Peaks table.*

**Check.** The manual example snapped to a sampled frequency of 30.0502 Hz and remained after redetection. This is a demonstration of the editing and persistence controls.

[↑ Chapter 3](#chapter) · [All procedures](../README.md#contents)

<a name="proc-roles"></a>
## Set peak roles and verify the Hub table

*Process → HVSR*

Rank 1 designates the primary peak. A secondary peak can receive the explicit f₂ role.

Right-click a secondary peak to use **Make primary** or Mark as f2. Double-click Rank to change ordering. In the saved example, 30.0502 Hz became primary and 16.3094 Hz received the explicit f₂ designation. Open HV Hub → HVSR Analysis → Table and choose **Refresh**.

<a href="../images/33-proc-roles.png"><img src="../images/33-proc-roles.png" width="900" alt="Set peak roles and verify the Hub table. The peak row menu and the resulting ranks and roles."></a>

*The peak row menu and the resulting ranks and roles.*

**Check.** The refreshed Hub displayed f₀ = 30.05 Hz and f₂ = 16.309 Hz. They persisted after reopening the SQLite-backed project. Remaining secondary picks appear under Other peaks. The current Hub has no dedicated f₁ column.

[↑ Chapter 3](#chapter) · [All procedures](../README.md#contents)

<a name="proc-assess"></a>
## Read the SESAME assessment and the activity log

*Process → HVSR*

In Inspector → SESAME, select Show criteria. Use Assess existing result to evaluate an existing station result when the needed data are present.

Read reliability and clarity separately and inspect insufficient or unknown criteria. In the saved example, reliability was 3/3 and clarity 4/6, with two unknown. The named criteria and acquisition context matter when interpreting those counts.

<a href="../images/34-proc-assess.png"><img src="../images/34-proc-assess.png" width="900" alt="Read the SESAME assessment and the activity log. SESAME assessment and the display settings used to distinguish window spectra."></a>

*SESAME assessment and the display settings used to distinguish window spectra.*

**Check.** Click Log at the bottom-right edge to open the activity dock. Use its messages and the station status to investigate failures or incomplete inputs. Click Log again to close the dock.

[↑ Chapter 3](#chapter) · [All procedures](../README.md#contents)

<a name="window-delta"></a>
## Measure the effect of excluding one window

*Process → HVSR*

In the saved editing example, compare the same 300 frequencies before and after changing window 4. Use a common frequency grid and scale for both median curves.

Read the left panel for the median H/V and the right panel for after minus before. The change at 81.0258 Hz is −0.0435 H/V. Other frequencies can move by a different amount or in a different direction.

<a href="../images/35-window-delta.png"><img src="../images/35-window-delta.png" width="900" alt="Measure the effect of excluding one window. Measured median H/V and its sample-by-sample change following a single window exclusion."></a>

*Measured median H/V and its sample-by-sample change following a single window exclusion.*

**Check.** The retained count changed from 11 to 10. All 300 median samples changed. Curve styling alone produced no change in membership or median values.

[↑ Chapter 3](#chapter) · [All procedures](../README.md#contents)

<a name="hub-readback"></a>
## Compare the edited peak with the Hub record

*HV Hub → HVSR Analysis → Table*

Keep the same teaching project open in Analysis and the Hub. A previously displayed Hub table can still show the older primary frequency.

Read Station A in HV Hub → HVSR Analysis → Table. **Refresh** the project table after changing rank or f₂ in Analysis. Compare the primary and explicit f₂ columns with their roles in the Peaks panel.

<a href="../images/36-hub-readback.png"><img src="../images/36-hub-readback.png" width="900" alt="Compare the edited peak with the Hub record. The Hub’s earlier station row and its refreshed values after the Analysis edit."></a>

*The Hub’s earlier station row and its refreshed values after the Analysis edit.*

**Check.** After refresh and reopen, the edited example showed 30.05 Hz as f₀ and 16.309 Hz as f₂. Frequencies are rounded for display. Project records are stored in SQLite.

[↑ Chapter 3](#chapter) · [All procedures](../README.md#contents)

<a name="process-log"></a>
## Locate processing messages

*Process → HVSR*

The lower-right Log control remains on the window edge when the dock is collapsed.

Click Log to open the activity dock across the bottom of the editor. Match the message and station to the operation you just performed. Read the station status alongside the log, especially after a rejected input or cancelled run.

<a href="../images/37-process-log.png"><img src="../images/37-process-log.png" width="900" alt="Locate processing messages. The bottom-right control and the corresponding expanded Log dock."></a>

*The bottom-right control and the corresponding expanded Log dock.*

**Check.** Close the dock using the same control when you need more vertical space for the spectrum. Check the saved result and station identity before passing it to Results.

[↑ Chapter 3](#chapter) · [All procedures](../README.md#contents)

---

[← Station Wizard](02-wizard.md) · [Contents](../README.md#contents) · [Azimuthal processing →](04-directional.md)

[Read PDF](../pdf/HV-Pro-HVSR-Analysis.pdf) · [Download PDF (62 pages)](../pdf/HV-Pro-HVSR-Analysis.pdf?raw=true)
