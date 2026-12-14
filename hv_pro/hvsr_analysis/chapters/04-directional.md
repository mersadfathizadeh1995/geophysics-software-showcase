<a name="chapter"></a>
# 04 · Azimuthal processing

*HV_Pro › HVSR Analysis · Print pp. 41–45*

[← Conventional H/V processing](03-processing.md) · [Contents](../README.md#contents) · [Station and combined results →](05-results.md)

Start with a station that has an assigned recording. Read the azimuth and frequency axes together, then compare the directional curves, polar plot and exported grid.

### In this chapter

- [Run the directional calculation](#az-run)
- [Read the directional H/V surfaces](#az-summary)
- [Inspect the frequency–azimuth surface](#az-surface)
- [Compare peak amplitudes and directional curves](#az-polar)
- [Export the directional grid and figures](#az-export)

<a name="az-run"></a>
## Run the directional calculation

*Process → Azimuthal*

Open Process → Azimuthal after an H/V run has retained usable cached windows. Check Station A and confirm that it is eligible in the settings pane.

Set Start to 0°, End to 180° and Step to 15°. Read the count before running. The exclusive end gives 12 directions from 0° to 165°. Review the spectral band, K–O bandwidth, frequency count, taper and distribution. **Run** azimuthal starts the calculation. **Cancel** and worker settings are available in the same pane.

<a href="../images/38-az-run.png"><img src="../images/38-az-run.png" width="900" alt="Run the directional calculation. Azimuth range, spectral settings and the eligible station before the directional run."></a>

*Azimuth range, spectral settings and the eligible station before the directional run.*

**Check.** This example returned 12 directional curves on 100 frequency samples. The open project retained the directional result after reopening. A curve imported without its window cache may still be ineligible to run.

[↑ Chapter 4](#chapter) · [All procedures](../README.md#contents)

<a name="az-summary"></a>
## Read the directional H/V surfaces

*Process → Azimuthal*

Select the completed station and open the inspector’s View tab. Summary displays the 3D surface, a plan view and curves from the same directional array.

Choose 3D Surface to inspect H/V amplitude over frequency and azimuth. Switch to 2D Contour to compare directions at a fixed frequency. The colour bar encodes H/V amplitude. A peak displayed in the contour is a property of the directional spectrum.

<a href="../images/39-az-summary.png"><img src="../images/39-az-summary.png" width="900" alt="Read the directional H/V surfaces. A Summary in the Azimuthal workspace. B Complete 2D contour from its exported report."></a>

- **A** · Summary in the Azimuthal workspace.
- **B** · Complete 2D contour from its exported report.

**Check.** Read the frequency, angle and amplitude axes together. The display grid contains directional spectra of the selected station. It represents neither a map of stations nor a subsurface elevation surface.

[↑ Chapter 4](#chapter) · [All procedures](../README.md#contents)

<a name="az-surface"></a>
## Inspect the frequency–azimuth surface

*Process → Azimuthal*

Choose 3D Surface to examine how H/V amplitude varies jointly with azimuth and frequency. Use the same station as in the 2D contour.

Locate a ridge on the 3D surface. Trace its frequency and azimuth on the 2D contour before reading its amplitude from the colour scale. Changing the view uses the existing directional grid.

<a href="../images/40-az-surface.png"><img src="../images/40-az-surface.png" width="900" alt="Inspect the frequency–azimuth surface. A The 3D Surface workspace. B The complete 3D figure from the generated report."></a>

- **A** · The 3D Surface workspace.
- **B** · The complete 3D figure from the generated report.

**Check.** Both plots correspond to the same 12 directional spectra. The horizontal axes describe frequency and rotation angle. The vertical axis in the 3D view gives H/V amplitude.

[↑ Chapter 4](#chapter) · [All procedures](../README.md#contents)

<a name="az-polar"></a>
## Compare peak amplitudes and directional curves

*Process → Azimuthal*

Use the Polar and Curves views to examine changes in peak amplitude and the shape of the full spectrum with rotation.

Read the angle labels on the polar plot. Switch to Curves for the underlying spectra and compare their peaks with the common mean. Where supported, toggle per-azimuth peaks or individual curves. Use Plot style for fonts, legend and colours.

<a href="../images/41-az-polar.png"><img src="../images/41-az-polar.png" width="900" alt="Compare peak amplitudes and directional curves. A Peak amplitude by azimuth. B Directional H/V curves, mean, standard deviation and peak. Both figures come from the same report."></a>

- **A** · Peak amplitude by azimuth.
- **B** · Directional H/V curves, mean, standard deviation and peak. Both figures come from the same report.

**Check.** The sweep covers one half-turn. Switching figures or changing a colormap preserves the 12 calculated directions. A change of calculation parameters requires a new run.

[↑ Chapter 4](#chapter) · [All procedures](../README.md#contents)

<a name="az-export"></a>
## Export the directional grid and figures

*Process → Azimuthal*

In the Azimuthal inspector, switch to Export. Choose the current plot, a numerical grid, or the report package according to the intended use.

Choose Export data (CSV) for a numerical check. The first column contains frequency_hz, followed by az_0.0 through az_165.0 in 15° steps. Plot formats include PNG, PDF and SVG. The report command writes files beneath the selected directory. This report produced six PNGs, one CSV and one JSON.

<a href="../images/42-az-export.png"><img src="../images/42-az-export.png" width="900" alt="Export the directional grid and figures. Directional export options beside the selected station’s curves."></a>

*Directional export options beside the selected station’s curves.*

**Check.** The exported CSV reopened with 100 data rows and 12 azimuth columns. All 1,200 H/V entries agreed with the in-memory directional mean curves within 0.0000005, the rounding precision of the CSV.

[↑ Chapter 4](#chapter) · [All procedures](../README.md#contents)

---

[← Conventional H/V processing](03-processing.md) · [Contents](../README.md#contents) · [Station and combined results →](05-results.md)

[Read PDF](../pdf/HV-Pro-HVSR-Analysis.pdf) · [Download PDF (62 pages)](../pdf/HV-Pro-HVSR-Analysis.pdf?raw=true)
