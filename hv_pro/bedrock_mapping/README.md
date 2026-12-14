# HV_Pro · Bedrock Mapping

[Start the guide](chapters/01-observations.md#bm-open) · [Contents](#contents) · [Read PDF](pdf/HV-Bedrock-Mapping-Operator-Guide.pdf) · [Download PDF (51 pages)](pdf/HV-Bedrock-Mapping-Operator-Guide.pdf?raw=true) · [HV_Pro](../README.md)

Follow station peaks and borehole contacts into a point collection, an interpolated surface and a cross-section. Compare the mapped quantity with observed data before preparing figures or exchange files.

| Results · layer properties | Map · 3D elevation |
| --- | --- |
| <a href="images/01-native-results.png"><img src="images/01-native-results.png" width="445" alt="Selected surface properties"></a> | <a href="images/02-native-relief.png"><img src="images/02-native-relief.png" width="445" alt="Ground and bedrock in 3D"></a> |

*Select a saved surface in Results and inspect it in the Map window. The south-east view uses ×10 vertical exaggeration. Select either illustration to open it at full size.*

| Quantity | Contour detail |
| --- | --- |
| **Ground elevation (ft)** · Height of the ground surface above the vertical datum. | <a href="images/03-detail-ground.png"><img src="images/03-detail-ground.png" width="355" alt="Ground elevation detail"></a> |
| **Bedrock elevation (ft)** · Height of the modeled rock contact above the same datum. | <a href="images/04-detail-rock.png"><img src="images/04-detail-rock.png" width="355" alt="Bedrock elevation detail"></a> |
| **Depth to bedrock (ft)** · Distance down from ground to rock at the same position. | <a href="images/05-detail-depth.png"><img src="images/05-detail-depth.png" width="355" alt="Depth to bedrock detail"></a> |

**Quick review**  
[Open the project](chapters/01-observations.md#bm-open)  →  [Check the inputs](chapters/02-collections.md#bm-review)  →  [Compare surfaces](chapters/03-surfaces.md#bm-method)  →  [Check a contact](chapters/04-maps-sections.md#bm-log)  →  [Read the finished map](chapters/05-delivery.md#bm-trouble)

> [!NOTE]
> **Worked example** marks an operation exercised in the guide. **Control reference** describes settings or a route inspected in the application. The field-report maps illustrate finished products. The 143-observation interpolation exercise has its own selection, mask and validation results.

## Contents

| Chapter | Print pages |
| --- | --- |
| [01 · Project and observations](chapters/01-observations.md) | 4–15 |
| [02 · Boundaries, depths and point collections](chapters/02-collections.md) | 16–22 |
| [03 · Interpolation, extraction and quality control](chapters/03-surfaces.md) | 23–31 |
| [04 · Maps, logs and cross-sections](chapters/04-maps-sections.md) | 32–43 |
| [05 · Delivery and independent verification](chapters/05-delivery.md) | 44–51 |

### [01 · Project and observations](chapters/01-observations.md)

- [Open the mapping workspace](chapters/01-observations.md#bm-open)
- [Locate the controls, results and log](chapters/01-observations.md#bm-shell)
- [Save edits and identify derived results](chapters/01-observations.md#bm-save)
- [Establish the coordinate and unit references](chapters/01-observations.md#bm-site)
- [Set up an interpreted horizon](chapters/01-observations.md#bm-horizon)
- [Inspect stations, peaks and assigned velocity](chapters/01-observations.md#bm-stations)
- [Import boreholes and read their contacts](chapters/01-observations.md#bm-holes)
- [Work with a station or borehole’s nested table](chapters/01-observations.md#bm-nested)
- [Calculate a velocity from layered records](chapters/01-observations.md#bm-workbook)
- [Review a tabular import before accepting it](chapters/01-observations.md#bm-known)
- [Add ground observations and inspect coverage](chapters/01-observations.md#bm-ground)

### [02 · Boundaries, depths and point collections](chapters/02-collections.md)

- [Define the footprint and select a clipping boundary](chapters/02-collections.md#bm-boundary)
- [Calculate peak-based depth and check the arithmetic](chapters/02-collections.md#bm-depth)
- [Compare depth methods and calibrate with boreholes](chapters/02-collections.md#bm-calibrate)
- [Choose a preset or define a quantity](chapters/02-collections.md#bm-points)
- [Review, save and verify a collection](chapters/02-collections.md#bm-review)
- [Collect and transfer a scalar such as Vs](chapters/02-collections.md#bm-scalar)

### [03 · Interpolation, extraction and quality control](chapters/03-surfaces.md)

- [Configure an interpolation and inspect preflight](chapters/03-surfaces.md#bm-interp)
- [Inspect dependencies before updating or deleting](chapters/03-surfaces.md#bm-update)
- [Compare a saved model with a new build](chapters/03-surfaces.md#bm-method)
- [Read the grid limit and the valid footprint](chapters/03-surfaces.md#bm-mask)
- [Sample a surface at pasted locations](chapters/03-surfaces.md#bm-extract)
- [Derive a second physical quantity](chapters/03-surfaces.md#bm-difference)
- [Evaluate held-out predictions](chapters/03-surfaces.md#bm-qc)
- [Distinguish point checks from drilled lower bounds](chapters/03-surfaces.md#bm-checks)

### [04 · Maps, logs and cross-sections](chapters/04-maps-sections.md)

- [Control a layer without changing its data](chapters/04-maps-sections.md#bm-layers)
- [Configure shared labels and per-point display](chapters/04-maps-sections.md#bm-labels)
- [Inspect contours on a plan map](chapters/04-maps-sections.md#bm-map)
- [Separate relief, colour and exaggeration](chapters/04-maps-sections.md#bm-3d)
- [Inspect the native 3D scene and its scale](chapters/04-maps-sections.md#bm-camera)
- [Define a section and choose its source surfaces](chapters/04-maps-sections.md#bm-sections)
- [Bind a section to a specific model](chapters/04-maps-sections.md#bm-pin)
- [Read an observation’s chainage and offset](chapters/04-maps-sections.md#bm-projection)
- [Compare the profile with and without observations](chapters/04-maps-sections.md#bm-plain)
- [Compare a modeled section with a logged contact](chapters/04-maps-sections.md#bm-log)
- [Inspect a log and compose a section sheet](chapters/04-maps-sections.md#bm-sheet)

### [05 · Delivery and independent verification](chapters/05-delivery.md)

- [Choose the contents of a delivery](chapters/05-delivery.md#bm-export)
- [Choose labels and opening visibility in Google Earth](chapters/05-delivery.md#bm-earth)
- [Produce publication figures and section sheets](chapters/05-delivery.md#bm-figures)
- [Deliver tabular and CAD coordinates](chapters/05-delivery.md#bm-cad)
- [Preview an output and verify its recipient file](chapters/05-delivery.md#bm-preview)
- [Verify a delivery using its numbers](chapters/05-delivery.md#bm-readback)
- [Read the finished depth map and trace discrepancies](chapters/05-delivery.md#bm-trouble)

---

[↑ Contents](#contents) · [HV_Pro guides](../README.md) · [All software](../../README.md)
