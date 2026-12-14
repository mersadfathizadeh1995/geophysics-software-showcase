<a name="chapter"></a>
# 05 · Delivery and independent verification

*HV_Pro › Bedrock Mapping · Print pp. 44–51*

[← Maps, logs and cross-sections](04-maps-sections.md) · [Contents](../README.md#contents) · [HV_Pro guides →](../../README.md)

Choose the product family, source and units. Reopen the delivered files and check numbers and geometry independently.

| Item | What to inspect |
| --- | --- |
| Section profile | 200 samples in the worked CSV |
| Named-surface XYZ | 2,468 valid nodes |
| Earth and CAD | KMZ archive and two DXF drawings read independently |

<a href="../images/46-report-station-results.png"><img src="../images/46-report-station-results.png" width="900" alt="Station results. Symbols mark the observations and label cards display the quantities selected for delivery."></a>

*Station results. Symbols mark the observations and label cards display the quantities selected for delivery. Imagery © 2026 Airbus via Google Earth.*

### In this chapter

- [Choose the contents of a delivery](#bm-export)
- [Choose labels and opening visibility in Google Earth](#bm-earth)
- [Produce publication figures and section sheets](#bm-figures)
- [Deliver tabular and CAD coordinates](#bm-cad)
- [Preview an output and verify its recipient file](#bm-preview)
- [Verify a delivery using its numbers](#bm-readback)
- [Read the finished depth map and trace discrepancies](#bm-trouble)

<a name="bm-export"></a>
## Choose the contents of a delivery

**Results → Export → Delivery** · *Worked example*

A delivery describes products to write and how they should open. The working map can remain arranged for interpretation while a package contains a smaller, deliberately styled set of results.

1. Choose the delivery preset or Custom. Review Google Earth, Figures and Data files individually. Select the exact named surface and section sources. Read availability and warnings for every requested item.
2. Choose export depth/elevation units and inspect the data coordinate settings separately. Record horizontal CRS and units for georeferenced products. Do not infer a CAD foot definition from the unit shown on a plot.
3. **Preview** the selection. Export to a new run folder and inspect its file list. If a requested quantity is missing, return to its producing page and check inputs, support and eligibility.

<a href="../images/47-export.png"><img src="../images/47-export.png" width="580" alt="Delivery controls identify the enabled output families and unit settings."></a>

*Delivery controls identify the enabled output families and unit settings.*

**Check.** The worked export wrote 84 files. The two numeric checks below use the section CSV and named-surface XYZ from that specific run.

[↑ Chapter 5](#chapter) · [All procedures](../README.md#contents)

<a name="bm-earth"></a>
## Choose labels and opening visibility in Google Earth

**Results → Export → Google Earth · Map → Delivery preview** · *Worked example*

The package tree controls what is written. Its initial visibility controls what the recipient sees on opening. A layer can be present in the package and initially hidden.

1. Select the ground-symbol layer and expand it to inspect its label definitions. Decide which points, labels, overlays and boundaries should be included. Check the initial visibility separately.
2. For supported labels choose native text or a graphic card. Native text follows the viewer’s label placement. A graphic card retains a designed multi-field appearance as an image. Inspect its footprint at different zoom levels.
3. Review package availability and use Delivery preview. After export, open the actual KMZ in the intended viewer, expand its folder tree, click one point and compare text, units and initial visibility.

<a href="../images/48-earth.png"><img src="../images/48-earth.png" width="872" alt="The selected Google Earth label has a dedicated rendering control. Its menu offers native text and graphic cards."></a>

*The selected Google Earth label has a dedicated rendering control. Its menu offers native text and graphic cards.*

<a href="../images/49-detail-station-results.png"><img src="../images/49-detail-station-results.png" width="780" alt="Field example. Each station card reports results at its ground marker."></a>

*Field example. Each station card reports results at its ground marker.*

**Check.** The preview is useful for selection and appearance. Client-specific placement, overlap and terrain behaviour require inspection in the recipient’s Google Earth client.

[↑ Chapter 5](#chapter) · [All procedures](../README.md#contents)

<a name="bm-figures"></a>
## Produce publication figures and section sheets

**Results → Export → Figures** · *Worked example*

Figure exports are reproducible when the quantity, named input, display units, limits and sheets are recorded. A technical figure should retain its full legend and axes after placement in a document.

1. Select the requested contour or relief map and section sheets. Check Surfaces in these figures for each applicable quantity. Read the figure format selector and paper settings.
2. **Preview** a representative section with a long legend or deep borehole. Confirm endpoint direction, horizontal scale and vertical exaggeration. Record any unit override.
3. Write the delivery. Reopen a produced image or PDF outside HV Pro at normal size. Check contour labels, colour-bar endpoints, scale, titles and the full depth column. Keep the companion profile CSV with its sheet.

<a href="../images/50-figs.png"><img src="../images/50-figs.png" width="644" alt="The Figures page separates requested products from figure targets and formatting."></a>

*The Figures page separates requested products from figure targets and formatting.*

<a href="../images/05-detail-depth.png"><img src="../images/05-detail-depth.png" width="730" alt="Field example. Depth contours use a 1 ft interval in the report map."></a>

*Field example. Depth contours use a 1 ft interval in the report map.*

**Check.** The worked extraction and export used the same selected section sources. A prior saved image with a similar title is insufficient for a numeric comparison.

[↑ Chapter 5](#chapter) · [All procedures](../README.md#contents)

<a name="bm-cad"></a>
## Deliver tabular and CAD coordinates

**Results → Export → Data files → data coordinates** · *Worked example*

Choose a product based on the downstream operation. A log or scalar table carries records. A section profile carries ordered samples. A surface XYZ contains georeferenced valid nodes. A DXF carries the geometry supported by the selected export item.

1. Select the desired data or CAD row. For a named surface inspect quantity, XY output frame and vertical convention for Z. Check availability before requesting contours, points or other geometry.
2. Specify the horizontal CRS and exact units agreed with the recipient. International foot equals 0.3048 m. US survey foot equals 1200/3937 m. Record which convention the file declares.
3. In the receiving application inspect headers or CAD layer names, extents and a known point. Keep accompanying metadata with the file. Distinguish depth below ground from a survey elevation before drawing a terrain surface.

<a href="../images/51-data.png"><img src="../images/51-data.png" width="728" alt="Native Data files delivery page. Eligibility depends on the active result catalogue."></a>

*Native Data files delivery page. Eligibility depends on the active result catalogue.*

**Check.** The worked named XYZ contained 2,468 rows, one per finite depth node. Masked nodes were omitted. Its declared coordinate convention was US survey feet.

[↑ Chapter 5](#chapter) · [All procedures](../README.md#contents)

<a name="bm-preview"></a>
## Preview an output and verify its recipient file

**Results → Export → Preview · Map window → Delivery preview** · *Worked example*

Delivery preview helps check what will be written. The product you send has its own format, coordinate conventions and initial display settings.

1. Choose a delivery family. Inspect the preview controls and the current status. A blank page or unavailable item warrants checking the selected family, included rows, source result and georeference.
2. Open the written package independently. The test Earth archive contained a readable KML document, 145 placemarks and 144 point geometries. This checked the geographic content and archive structure.
3. Open the DXF with a CAD reader. The independent audit found 513 model-space entities in one drawing and 43 in the other, with zero audit errors in both. Examine layer visibility and line/text sizing in the recipient application before handoff.

<a href="../images/52-preview.png"><img src="../images/52-preview.png" width="581" alt="The native delivery preview selector distinguishes the chosen output family and preview mode."></a>

*The native delivery preview selector distinguishes the chosen output family and preview mode.*

**Check.** Checking archive integrity does not establish how Google Earth will declutter labels. The KMZ and DXFs in the example stay with the private case because they contain real locations.

[↑ Chapter 5](#chapter) · [All procedures](../README.md#contents)

<a name="bm-readback"></a>
## Verify a delivery using its numbers

**Export folder → section profile CSV and named-surface XYZ** · *Worked example*

Begin with the exported files from the same delivery you intend to issue. Comparing two copies of a figure cannot detect a wrong coordinate transform or a wrong source grid.

1. Open the section CSV independently. Inspect the units in the headings and verify 200 profile samples. Its metric chainage runs from 0 to 216.50794 m. Convert the foot-valued profile columns using the international foot.
2. Compare ground, depth and bedrock elevation with the saved profile at each sample. Retain missing values. For the XYZ, transform valid grid coordinates into the declared output CRS and convert the Z values according to the writer’s metadata.
3. Compare row counts, coordinate values and ordering or matched coordinates at the precision of the writer. Archive the producing surface identity and the output metadata with the review.

<a href="../images/44-field-section.png"><img src="../images/44-field-section.png" width="900" alt="The reader figure uses local distances and metric elevations. The checked delivery uses its own declared units."></a>

*The reader figure uses local distances and metric elevations. The checked delivery uses its own declared units.*

**Check.** All 200 section samples agreed at writer precision. All 2,468 XYZ rows matched the transformed source grid. The largest coordinate or value discrepancy was below 0.00051 survey foot.

[↑ Chapter 5](#chapter) · [All procedures](../README.md#contents)

<a name="bm-trouble"></a>
## Read the finished depth map and trace discrepancies

**Results → Export → Google Earth** · *Control reference*

Compare the finished map with the selected numerical surface. This field-report plate shows modeled depth to bedrock over aerial imagery.

1. Read the legend in feet. Lines are 1 ft apart in depth. Closely spaced lines show a steeper change over distance. Beyond the colour fill, the map shows aerial imagery only.
2. If a value is missing, trace it back through the surface mask, source collection, peak and effective Vs. For a section, also check the profile location and its surface pair.
3. If an export differs from the working map, compare surface identity, units, contour interval and layer visibility. Reopen the written package to check its opening view.

<a href="../images/53-report-depth.png"><img src="../images/53-report-depth.png" width="900" alt="Finished depth-to-bedrock map from the field report. Its original legend, contour labels, north arrow and Google Earth imagery are retained."></a>

*Finished depth-to-bedrock map from the field report. Its original legend, contour labels, north arrow and Google Earth imagery are retained. Imagery © 2026 Airbus via Google Earth.*

**Check.** Record the collection, named surface, section source pair if applicable, and export run. These identify the inputs and presentation to reproduce.

[↑ Chapter 5](#chapter) · [All procedures](../README.md#contents)

---

[← Maps, logs and cross-sections](04-maps-sections.md) · [Contents](../README.md#contents) · [HV_Pro guides →](../../README.md)

[Read PDF](../pdf/HV-Bedrock-Mapping-Operator-Guide.pdf) · [Download PDF (51 pages)](../pdf/HV-Bedrock-Mapping-Operator-Guide.pdf?raw=true)
