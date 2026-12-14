<a name="chapter"></a>
# 04 · Maps, logs and cross-sections

*HV_Pro › Bedrock Mapping · Print pp. 32–43*

[← Interpolation, extraction and quality control](03-surfaces.md) · [Contents](../README.md#contents) · [Delivery and independent verification →](05-delivery.md)

Use the separate Map window to inspect the plan, contour lines, relief, sections and original logs.

| Item | What to inspect |
| --- | --- |
| Plan | Local distances and depth-positive-down colour |
| Profile | Chainage and elevation along the selected line |
| Contact check | Modeled depth minus logged depth at the same chainage |

<a href="../images/34-report-rock.png"><img src="../images/34-report-rock.png" width="900" alt="Bedrock elevation. Contours connect positions with equal modeled elevation."></a>

*Bedrock elevation. Contours connect positions with equal modeled elevation. Imagery © 2026 Airbus via Google Earth.*

### In this chapter

- [Control a layer without changing its data](#bm-layers)
- [Configure shared labels and per-point display](#bm-labels)
- [Inspect contours on a plan map](#bm-map)
- [Separate relief, colour and exaggeration](#bm-3d)
- [Inspect the native 3D scene and its scale](#bm-camera)
- [Define a section and choose its source surfaces](#bm-sections)
- [Bind a section to a specific model](#bm-pin)
- [Read an observation’s chainage and offset](#bm-projection)
- [Compare the profile with and without observations](#bm-plain)
- [Compare a modeled section with a logged contact](#bm-log)
- [Inspect a log and compose a section sheet](#bm-sheet)

<a name="bm-layers"></a>
## Control a layer without changing its data

**Results → Layers · View → Show Map Window** · *Control reference*

The main Layers catalogue organizes shared items. The Map tree lets you inspect source groups and individual stations or boreholes beside the map. Highlighting a row and changing its check state are distinct actions.

1. Select a source or named result. Expand it to see its available presentations, such as icons, labels, fill, lines or 3D surface. Read **Properties** for the selected item.
2. Use the visibility check or group selection to show a representation. If an individual item stays hidden, check its parent group, its own state and whether the selected view supports it.
3. For removal, use the management action on the owning object and inspect dependencies. Deleting a shared label affects its instances. Scientific inclusion is set at the observation or collection. Package inclusion is set in Export.

<a href="../images/35-native-contours.png"><img src="../images/35-native-contours.png" width="900" alt="The Contours tab shows the saved RBF depth surface in feet. Contour fill and Contour lines are checked in Layers. The selected line layer’s Properties identify its source and visibility."></a>

*The Contours tab shows the saved RBF depth surface in feet. Contour fill and Contour lines are checked in Layers. The selected line layer’s Properties identify its source and visibility.*

**Check.** Turning off a working-map layer should remove its drawing while the stored collection remains available for interpolation. Verify the same named result in the model inventory.

[↑ Chapter 4](#chapter) · [All procedures](../README.md#contents)

<a name="bm-labels"></a>
## Configure shared labels and per-point display

**Results → Layers → source group → shared label** · *Control reference*

Compact on-map text identifies a point without opening its detail balloon. Give each label a purpose, such as station ID, peak plus depth, or borehole contact. Choose fields meaningful for that source.

1. Select the label beneath its source. Inspect the text or fields and the appearance editor. **Preview** a row with both valid values and a row with a missing value.
2. For value-dependent colour choose a numeric field and a tone direction. Check the legend, scale, missing-value colour and readability against the basemap. Inspect text size and placement at more than one zoom level.
3. In the working Map expand an individual station and toggle its label representation. Other instances should still follow the shared definition. Configure click details separately when the persistent label should stay brief.

<a href="../images/36-labels.png"><img src="../images/36-labels.png" width="712" alt="Native appearance controls for the selected shared definition. Field contents, visibility and presentation have different editing scopes."></a>

*Native appearance controls for the selected shared definition. Field contents, visibility and presentation have different editing scopes.*

**Check.** Removing a definition has wider scope than hiding its instance. Inspect the selected row title before using Delete. Google Earth text and graphic labels also have different rendering behaviour.

[↑ Chapter 4](#chapter) · [All procedures](../README.md#contents)

<a name="bm-map"></a>
## Inspect contours on a plan map

**Map window → Map · Contours** · *Control reference*

First identify the mapped quantity and its unit. Ground and rock elevations increase upward. Depth below the ground increases downward. The same palette can mean different things on two layers.

1. Open Map and fit to the data. For overlapping fills, inspect visibility, order and opacity. An opaque upper fill can conceal a lower surface even when both are enabled.
2. Open Contours. Select the named surface, set fill and line presentation, interval or levels as available, and the label setting. Read a numbered line against the colour scale at the same location.
3. If linework and colour disagree, compare source identity, unit, clip, level interval and whether both layers are draws of the same grid. Increase interval when labels are too dense.

<a href="../images/37-contour.png"><img src="../images/37-contour.png" width="900" alt="The native Contours controls select a result and its line display. The worked map in the grid chapter shows the corresponding scientific quantity."></a>

*The native Contours controls select a result and its line display. The worked map in the grid chapter shows the corresponding scientific quantity.*

<a href="../images/04-detail-rock.png"><img src="../images/04-detail-rock.png" width="730" alt="Field example. Bedrock-elevation contours are drawn every 2 ft."></a>

*Field example. Bedrock-elevation contours are drawn every 2 ft.*

**Check.** Adjusting a contour interval changes how existing values are displayed. Rebuilding an interpolation changes values. Check which operation you intended before repeating the fit.

[↑ Chapter 4](#chapter) · [All procedures](../README.md#contents)

<a name="bm-3d"></a>
## Separate relief, colour and exaggeration

**Map window → 3D** · *Worked example*

A surface rendered as height needs an elevation reference. A depth grid may instead control colour or be used with ground elevation to calculate the height of the rock interface.

1. Enable the ground and bedrock elevation representations you want. Select a camera position and inspect opacity where the ground hides the underlying interface.
2. Set a vertical exaggeration and read the quantity controlling colour. For comparisons keep the camera, horizontal extent, colour limits and exaggeration fixed.
3. Inspect numbered contours in a plan view when a camera angle hides labels. If the 3D view reports unavailable graphics support, use the plan view and a section for numerical inspection.

<a href="../images/38-field-relief.png"><img src="../images/38-field-relief.png" width="900" alt="Independent rendering from the worked arrays. Shaded colour measures depth, while the plotted elevation comes from ground minus depth."></a>

*Independent rendering from the worked arrays. Shaded colour measures depth, while the plotted elevation comes from ground minus depth.*

**Check.** The illustration uses modeled bedrock elevation for height and positive-down depth for colour at 6× vertical exaggeration. The multiplier changes apparent relief only.

[↑ Chapter 4](#chapter) · [All procedures](../README.md#contents)

<a name="bm-camera"></a>
## Inspect the native 3D scene and its scale

**Map window → 3D → Camera · Vertical exaggeration** · *Control reference*

Use the native scene to compare the spatial relationship between two surfaces. The ground surface can mask a lower interface if its fill is opaque.

1. Choose a camera orientation and a fixed exaggeration. Read the annotation identifying the plotted quantity and multiplier. Rotate to a low angle to inspect separation.
2. In Layers, expand the relevant named surface, enable Surface (3D), then choose the second surface. Check both the colour scales and the coordinate or height units.
3. For a reproducible view, note camera orientation, multiplier, quantities and colour limits. The independent figure on the preceding procedure uses a different, explicitly stated 6× scale.

<a href="../images/39-camera.png"><img src="../images/39-camera.png" width="900" alt="The native camera and annotation identify the view direction, vertical exaggeration and plotted height."></a>

*The native camera and annotation identify the view direction, vertical exaggeration and plotted height.*

<a href="../images/02-native-relief.png"><img src="../images/02-native-relief.png" width="900" alt="The native 3D scene uses separate colour scales for ground and bedrock and a ×10 vertical scale."></a>

*The native 3D scene uses separate colour scales for ground and bedrock and a ×10 vertical scale.*

**Check.** The native capture displayed elevations in feet, from the southeast, at 10×. The apparent dip on this view is exaggerated. Read elevations and horizontal distances when assessing a gradient.

[↑ Chapter 4](#chapter) · [All procedures](../README.md#contents)

<a name="bm-sections"></a>
## Define a section and choose its source surfaces

**Model → Sections → Add** · *Worked example*

A section line determines the horizontal path and the origin of chainage. A computed profile also needs the intended ground and bedrock sources. Preserve these choices when comparing versions.

1. Open Add. Choose From points, Between stations on the map, Draw on map or Suggest as appropriate. Verify endpoint order on the plan before naming the line.
2. Select the source surfaces, review sampling and projection distance, and compute the profile. Check source identity again when several surfaces have similar names.
3. Open the line in Map → Sections. Compare endpoint chainage with line length. Gaps can occur where a source is masked even if the line itself is continuous.

<a href="../images/40-sectionadd.png"><img src="../images/40-sectionadd.png" width="597" alt="The actual Add menu offers four geometric routes. Choose the route based on how the section should be located in plan."></a>

*The actual Add menu offers four geometric routes. Choose the route based on how the section should be located in plan.*

**Check.** Twenty-three profiles were recomputed on the copy. One candidate line had only 11 of 200 finite bedrock samples. E–E′ provided all 200 and was therefore used for the comparison.

[↑ Chapter 4](#chapter) · [All procedures](../README.md#contents)

<a name="bm-pin"></a>
## Bind a section to a specific model

**Model → Sections → Ground and Bedrock** · *Worked example*

A line can follow the common pair shown in the controls or keep a specific pair. This distinction matters when two models share a footprint but use different measurements.

1. In the section list, select a line. Read the ground and bedrock selectors. Verify source identity, quantity and coverage, particularly when the bedrock source stores depth rather than absolute elevation.
2. Choose Use for selected section to pin an intentional comparison, or Follow the rail when sections should use the common pair. Set sample count and projection distance.
3. Recompute sections after changing sources or sampling. Open the saved profile and verify its length, sample count and first and last finite stations. Record any declared ground-reference assumption.

<a href="../images/41-pin.png"><img src="../images/41-pin.png" width="604" alt="Ground and bedrock can be chosen separately. Sampling and use for the selected line are explicit controls."></a>

*Ground and bedrock can be chosen separately. Sampling and use for the selected line are explicit controls.*

**Check.** The worked profiles used the same survey ground surface and freshly computed depth. A delta between two profiles is meaningful only when its source pair, line and sample positions can be identified.

[↑ Chapter 4](#chapter) · [All procedures](../README.md#contents)

<a name="bm-projection"></a>
## Read an observation’s chainage and offset

**Map window → Sections → Observations** · *Control reference*

Chainage measures travel along the line. Offset is horizontal distance from an observation to the section geometry. An off-line observation projected onto a section keeps its original location in plan.

1. Start with the profile alone. Then show only on-section observations. Finally enable observations within projection distance and inspect what appears.
2. Read location and offset in the observation detail. Keep a measured depth below ground distinct from an absolute elevation. If shown below modeled section ground, the vertical reference follows that plotted ground.
3. Keep the locator plan or endpoint direction visible when reviewing near-line boreholes. Narrow the projection distance where adjacent features would make attribution ambiguous.

<a href="../images/42-sectionmode.png"><img src="../images/42-sectionmode.png" width="601" alt="Native observation filter with On the section selected. Changing this filter changes the annotation set."></a>

*Native observation filter with On the section selected. Changing this filter changes the annotation set.*

**Check.** The E–E′ borehole used below had offset 0 m. Projected points from either side of a line can share a chainage without being at the same physical location.

[↑ Chapter 4](#chapter) · [All procedures](../README.md#contents)

<a name="bm-plain"></a>
## Compare the profile with and without observations

**Map window → Sections → Observations → None — section only** · *Control reference*

Begin with the surfaces alone to see which portions of the line actually have modeled support. Then add the observations relevant to the interpretation.

1. Choose E–E′ and set Observations to None — section only. Identify the ground and rock curves and check the plotted horizontal and vertical units.
2. Change to On the section and inspect the contact at its chainage. Use Within projection distance to include nearby evidence and check the reported offset for each projected observation.
3. Keep the same line, source pair, camera limits and exaggeration while comparing states. Inspect the Location plan to relate the profile direction to the map.

<a href="../images/43-plain.png"><img src="../images/43-plain.png" width="774" alt="Native section view with observations suppressed. The profile and its axes remain available for inspection."></a>

*Native section view with observations suppressed. The profile and its axes remain available for inspection.*

**Check.** Hiding observations changes the overlays. It does not remove the source borehole or station from the project or recompute either surface.

[↑ Chapter 4](#chapter) · [All procedures](../README.md#contents)

<a name="bm-log"></a>
## Compare a modeled section with a logged contact

**Map window → Sections → E–E′ · Boreholes** · *Worked example*

Compare at a shared chainage and in the same unit. First decide whether the borehole was a contributor, an external check, or only a depth limit.

1. Open E–E′ and locate the on-line borehole at 198.47 m along the 216.51 m line. Confirm that its record describes a logged rock contact and read its depth.
2. Read modeled depth at the same chainage. Interpolating between the two bounding profile samples gave 1.605 m. The logged contact was 1.524 m below the local ground reference.
3. Compute modeled minus logged depth: +0.081 m. The working fit used HVSR observations only. This is one local check and has neither survey-wide coverage nor an independently established absolute ground datum.

<a href="../images/44-field-section.png"><img src="../images/44-field-section.png" width="900" alt="E–E′ from the actual computed profile. The marker places logged depth below modeled section ground at its chainage."></a>

*E–E′ from the actual computed profile. The marker places logged depth below modeled section ground at its chainage.*

**Check.** Read the numbers in the common reference before judging agreement visually. A vertically exaggerated sheet can make a small depth difference appear large.

[↑ Chapter 4](#chapter) · [All procedures](../README.md#contents)

<a name="bm-sheet"></a>
## Inspect a log and compose a section sheet

**Map window → Boreholes · Sections → Sheet setup** · *Control reference*

The Boreholes view exposes the vertical sequence in an individual log. A section sheet combines profile, annotations and a locator or log according to the selected settings.

1. Select a borehole and follow the depth axis downward. Inspect the layer boundaries, legend and contact status. Check whether the displayed reference is depth or elevation.
2. Return to Sections and select the same borehole’s line. Adjust the vertical multiplier, labels and locator placement. Keep profile axes, legend and complete log intervals visible.
3. Open sheet setup from the figure delivery workflow before exporting several sections. Check paper orientation, text size and whether the last row or deepest log interval fits at normal viewing size.

<a href="../images/45-log.png"><img src="../images/45-log.png" width="642" alt="Native borehole log view, showing the stratigraphic column. The identifying header and absolute location are excluded."></a>

*Native borehole log view, showing the stratigraphic column. The identifying header and absolute location are excluded.*

**Check.** A log below the end of drilling is unobserved. A section curve can continue there as a modeled interface. Label it accordingly in any shared figure.

[↑ Chapter 4](#chapter) · [All procedures](../README.md#contents)

---

[← Interpolation, extraction and quality control](03-surfaces.md) · [Contents](../README.md#contents) · [Delivery and independent verification →](05-delivery.md)

[Read PDF](../pdf/HV-Bedrock-Mapping-Operator-Guide.pdf) · [Download PDF (51 pages)](../pdf/HV-Bedrock-Mapping-Operator-Guide.pdf?raw=true)
