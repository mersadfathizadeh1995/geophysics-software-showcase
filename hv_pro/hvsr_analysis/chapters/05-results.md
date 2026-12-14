<a name="chapter"></a>
# 05 · Station and combined results

*HV_Pro › HVSR Analysis · Print pp. 46–51*

[← Azimuthal processing](04-directional.md) · [Contents](../README.md#contents) · [Diagnostics and figure composition →](06-diagnostics-studio.md)

Start with completed results for the stations you want to compare. Check the station set and aggregation rule before interpreting a combined peak.

### In this chapter

- [Choose a station figure](#res-individual)
- [Select the figure that answers the question](#res-gallery)
- [Export an individual figure or station package](#res-export)
- [Build a combined station curve](#res-combined)
- [Read combined peaks and their distribution](#res-peaks)
- [Save a combined result and export its table](#res-combined-export)

<a name="res-individual"></a>
## Choose a station figure

*Results → Individual*

Open Results → Individual and select a processed station. The gallery adapts to the arrays and records stored for that station.

Choose Group, then Figure. In HVSR Curves, start with Process HVSR (windows + peaks). Follow the curve, station name, units and marker to the peak row. Use the Layers rail and Context inspector for the selected figure. Global controls shared presentation.

<a href="../images/43-res-individual.png"><img src="../images/43-res-individual.png" width="900" alt="Choose a station figure. Individual workspace and the five figure families."></a>

*Individual workspace and the five figure families.*

**Check.** An entry marked (n/a) lacks a required input. Hover over the entry to inspect the reason. On the separate two-station example, conventional processing had been completed for both stations and directional processing had not.

[↑ Chapter 5](#chapter) · [All procedures](../README.md#contents)

<a name="res-gallery"></a>
## Select the figure that answers the question

*Results → Individual*

Choose the figure family according to the observation you need to inspect.

Use HVSR Curves for the central estimate, individual windows, statistics, mean and median, components or peaks. Use Windows & QC for the time line, waveform or spectrogram windows, metric grids and histograms. Comparison & Rejection includes raw/adjusted and pre/post QC or FDWRA views. Dashboards groups several plots.

<a href="../images/44-res-gallery.png"><img src="../images/44-res-gallery.png" width="900" alt="Select the figure that answers the question. Dashboard for a processed station and the H/V figure selector."></a>

*Dashboard for a processed station and the H/V figure selector.*

**Check.** Azimuthal provides curves, polar, 2D contour, 3D surface and summary after a directional result is available. A separate saved-directional example confirms the positive route. A comparison requiring an unsaved raw counterpart can remain unavailable even after an H/V calculation.

[↑ Chapter 5](#chapter) · [All procedures](../README.md#contents)

<a name="res-export"></a>
## Export an individual figure or station package

*Results → Individual*

Open the Export inspector for the processed station. Choose the output scope before setting formats and dimensions.

For a single image use Export the displayed figure only…, choose its format and filename, and inspect the saved image. For a station package choose current, checked or all processed stations as appropriate. Select figures, data, destination, sizing and DPI before exporting.

<a href="../images/45-res-export.png"><img src="../images/45-res-export.png" width="900" alt="Export an individual figure or station package. Single-figure and station-package export controls."></a>

*Single-figure and station-package export controls.*

**Check.** The displayed-figure route produced a readable 1,074 × 1,011 PNG. A bulk package can contain several files. Check the destination and completion message for the scope you selected.

[↑ Chapter 5](#chapter) · [All procedures](../README.md#contents)

<a name="res-combined"></a>
## Build a combined station curve

*Results → Combined*

Open Results → Combined. Check the stations that should contribute. A multi-station calculation requires more than one participating station to teach a site comparison.

Choose a frequency range covered by the contributing curves, a sampling grid and an aggregation method. In this example two stations contribute to a 200-frequency lognormal median between 0.2 and 50 Hz. Inspect the legend for station curves and the grand statistic.

<a href="../images/46-res-combined.png"><img src="../images/46-res-combined.png" width="900" alt="Build a combined station curve. The two-station Combined workspace with the grand-median result."></a>

*The two-station Combined workspace with the grand-median result.*

**Check.** Wait for recomputation after changing inputs. Save Combined records the current combined snapshot. Changing a line colour or visibility in Layers alters presentation. Membership in the calculation belongs to the station/group selection.

[↑ Chapter 5](#chapter) · [All procedures](../README.md#contents)

<a name="res-peaks"></a>
## Read combined peaks and their distribution

*Results → Combined*

Use the centre tabs to move between the Figure, Peaks Table and Peak Distribution.

Inspect the peak rows by station and role, then view their frequency distribution. Compare peaks picked on station curves with peaks calculated on a combined curve. Use group and grand layers to control which traces and symbols are displayed.

<a href="../images/47-res-peaks.png"><img src="../images/47-res-peaks.png" width="900" alt="Read combined peaks and their distribution. Peak table and distribution for the same combined result."></a>

*Peak table and distribution for the same combined result.*

**Check.** For the two-station example the persisted database contained two H/V curves and six station peaks. Changing a histogram view does not edit those station peak records.

[↑ Chapter 5](#chapter) · [All procedures](../README.md#contents)

<a name="res-combined-export"></a>
## Save a combined result and export its table

*Results → Combined*

In Combined, use Save Combined for the current project snapshot. Use Export to create deliverable files.

Select the data table, settings or report and destination. For Bedrock CSV, inspect Configure columns… to check order, flags, names and precision. Confirm the selected outputs and run Export.

<a href="../images/48-res-combined-export.png"><img src="../images/48-res-combined-export.png" width="900" alt="Save a combined result and export its table. Combined output controls and destination settings."></a>

*Combined output controls and destination settings.*

**Check.** The verified explicit export returned 100% — done. HVSR_Results_Table.csv contained two station rows. The same folder contained settings.json and README.md. Reopen the table to check station identities and the selected columns.

[↑ Chapter 5](#chapter) · [All procedures](../README.md#contents)

**Related workflows** · [Map station observations](../../bedrock_mapping/README.md) · [Fit a selected curve](../../hv_invert/README.md)

---

[← Azimuthal processing](04-directional.md) · [Contents](../README.md#contents) · [Diagnostics and figure composition →](06-diagnostics-studio.md)

[Read PDF](../pdf/HV-Pro-HVSR-Analysis.pdf) · [Download PDF (62 pages)](../pdf/HV-Pro-HVSR-Analysis.pdf?raw=true)
