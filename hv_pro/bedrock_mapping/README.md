# HV_Pro · Bedrock Mapping

[Start the guide](#bm-open) · [Contents](#contents) · [Read PDF](pdf/HV-Bedrock-Mapping-Operator-Guide.pdf) · [Download PDF (51 pages)](pdf/HV-Bedrock-Mapping-Operator-Guide.pdf?raw=true) · [HV_Pro](../README.md)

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
[Open the project](#bm-open)  →  [Check the inputs](#bm-review)  →  [Compare surfaces](#bm-method)  →  [Check a contact](#bm-log)  →  [Read the finished map](#bm-trouble)

> [!NOTE]
> **Worked example** marks an operation exercised in the guide. **Control reference** describes settings or a route inspected in the application. The field-report maps illustrate finished products. The 143-observation interpolation exercise has its own selection, mask and validation results.

## Contents

| Chapter | Print pages |
| --- | --- |
| [01 · Project and observations](#chapter-01) | 4–15 |
| [02 · Boundaries, depths and point collections](#chapter-02) | 16–22 |
| [03 · Interpolation, extraction and quality control](#chapter-03) | 23–31 |
| [04 · Maps, logs and cross-sections](#chapter-04) | 32–43 |
| [05 · Delivery and independent verification](#chapter-05) | 44–51 |

<a name="chapter-01"></a>
## 01 · Project and observations

*HV_Pro › Bedrock Mapping · Print pp. 4–15*

Identify the project map, coordinate reference, station peaks, logged contacts and ground observations.

| Item | What to inspect |
| --- | --- |
| Station | Location, peak frequency and effective Vs |
| Borehole | Collar, intervals and encounter status |
| Ground | Elevation observation and vertical reference |

<a href="images/06-report-survey.png"><img src="images/06-report-survey.png" width="900" alt="Survey geometry. Station and borehole symbols identify the sampled locations."></a>

*Survey geometry. Station and borehole symbols identify the sampled locations. Imagery © 2026 Airbus via Google Earth.*

<details>
<summary><strong>In this chapter</strong></summary>

- [Open the mapping workspace](#bm-open)
- [Locate the controls, results and log](#bm-shell)
- [Save edits and identify derived results](#bm-save)
- [Establish the coordinate and unit references](#bm-site)
- [Set up an interpreted horizon](#bm-horizon)
- [Inspect stations, peaks and assigned velocity](#bm-stations)
- [Import boreholes and read their contacts](#bm-holes)
- [Work with a station or borehole’s nested table](#bm-nested)
- [Calculate a velocity from layered records](#bm-workbook)
- [Review a tabular import before accepting it](#bm-known)
- [Add ground observations and inspect coverage](#bm-ground)

</details>

<a name="bm-open"></a>
### Open the mapping workspace

**HV Hub → Open project → Bedrock Mapping** · *Worked example*

The Hub associates recordings, station results and mapping work with a project. Begin with a teaching copy of the entire project folder so that its database and saved map travel together.

1. Open the project’s .hvpro file in HV Hub. Select Bedrock Mapping and inspect the project summary before choosing **Open Bedrock Mapping**.
2. In the main Mapping window, identify the map identifier at the upper right. A project can contain more than one map. A familiar project title alone does not identify the model.
3. To reopen from inside Mapping, use File → **Open Project** and select the project folder. Revisit Model → Interpolation and compare the saved surface names with those recorded at close.

<a href="images/07-hub.png"><img src="images/07-hub.png" width="580" alt="The Hub module selector and Open Bedrock Mapping button identify the entry point for the selected project."></a>

*The Hub module selector and Open Bedrock Mapping button identify the entry point for the selected project.*

**Check.** The teaching snapshot reopened with four saved surfaces before the worked example was added. An empty new map will have a different inventory.

[↑ Chapter 1](#chapter-01) · [Contents](#contents)

<a name="bm-shell"></a>
### Locate the controls, results and log

**Main window → Data · Model · Results** · *Worked example*

Data holds observations. Model turns eligible observations into collections, surfaces and sampled sections. Results manages their presentation and delivery. Keep the separate Map window available for spatial inspection.

1. Select a stage in the top row, then a page in the row beneath it. The left controls act on the table or item selected in the main area.
2. Read the Log at the bottom when an operation finishes or a button remains unavailable. Expand it for details and collapse it to recover vertical space.
3. Use View → Show Map Window to restore a hidden Map. Its Layers and **Properties** panels act on the highlighted map item. Return to Results → Layers for shared definitions and their editing scope.

<a href="images/08-shell.png"><img src="images/08-shell.png" width="900" alt="The populated Results workspace locates stage navigation, page tabs, controls, the result area and the lower log."></a>

*The populated Results workspace locates stage navigation, page tabs, controls, the result area and the lower log.*

**Check.** On a small display, a collapsed pane can make a control appear missing. Check the View menu and the pane dividers before reopening the project.

[↑ Chapter 1](#chapter-01) · [Contents](#contents)

<a name="bm-save"></a>
### Save edits and identify derived results

**File → Save Now · Update all** · *Control reference*

A source edit, a stored calculation, a saved surface and an exported package have different lifetimes. Keep the source collection and surface name in your notes before revising a model.

1. Use Save Now after a deliberate edit. Close and reopen the same map to check the persistent value or saved result.
2. After changing a peak, velocity or coordinate, check the current depth and inspect the affected collection. Verify the dependencies and requested actions in **Update all** before running the update.
3. Name an alternative surface separately when you want to compare it with an earlier build. Inspect its input, method and mask after saving. A previously written export still describes its original run.

<a href="images/09-file.png"><img src="images/09-file.png" width="570" alt="The application lists Save Now, Re-create the model and Start over as distinct commands. Availability depends on project state."></a>

*The application lists Save Now, Re-create the model and Start over as distinct commands. Availability depends on project state.*

**Check.** Start over and dependency-aware removal need a different decision from Save Now. Practise them only on a disposable copy after reviewing the scope displayed by the app.

[↑ Chapter 1](#chapter-01) · [Contents](#contents)

<a name="bm-site"></a>
### Establish the coordinate and unit references

**Data → Site · Options → Units** · *Control reference*

A horizontal location, a ground elevation and a depth below ground describe different things. Establish their coordinate system, vertical reference and units before combining observations.

1. Inspect the site and input inventory. Identify geographic longitude/latitude versus projected easting/northing and the declared source CRS. A local Cartesian project can be valid without an online basemap.
2. Open Options → Units and read the project display units. On import, declare each file’s actual units. Selecting feet for display cannot repair a length imported with the wrong source unit.
3. For a surface difference, record whether the two inputs share a vertical reference. If absolute collar elevation is unknown, keep that value missing. A valid depth measurement can still exist.

<a href="images/10-site.png"><img src="images/10-site.png" width="580" alt="Unit preferences are accessible from Options. Export units and delivery coordinates are chosen separately in Results."></a>

*Unit preferences are accessible from Options. Export units and delivery coordinates are chosen separately in Results.*

**Check.** Inspect two positions and a known magnitude. A transposed latitude/longitude pair or an unconverted foot can produce plausible numbers at the wrong location.

[↑ Chapter 1](#chapter-01) · [Contents](#contents)

<a name="bm-horizon"></a>
### Set up an interpreted horizon

**Data → Site → Horizons** · *Control reference*

A horizon identifies an interpreted interface. A station may supply candidates for several interfaces. Decide which one you intend to map before pooling peaks.

1. Inspect the site’s horizon list. Select the relevant entry and check its name and colour. Use Add horizon only when the interpretation actually distinguishes another interface.
2. In Stations and HVSR depths, inspect which peak or estimate is assigned to the target. An excluded or different-horizon estimate may still be present for reference.
3. Review the point collection’s horizon rule and number of eligible records. If many records disappear, inspect one example from the source through its effective horizon before changing any measurements.

<a href="images/11-horizon.png"><img src="images/11-horizon.png" width="580" alt="The Site page manages horizon names and colours independently of map-layer visibility."></a>

*The Site page manages horizon names and colours independently of map-layer visibility.*

**Check.** An apparent missing point can be a valid exclusion. Read the recorded reason before selecting a different peak merely to increase coverage.

[↑ Chapter 1](#chapter-01) · [Contents](#contents)

<a name="bm-stations"></a>
### Inspect stations, peaks and assigned velocity

**Data → Stations → station details** · *Control reference*

The selected row identifies the station under inspection. A station may have several peaks. Each peak can describe a different impedance contrast and can carry a different effective velocity.

1. Choose a station. Expand its details and compare the peak frequency, horizon or role, and assigned Vs with the station summary. Verify the intended peak before editing.
2. In the editable velocity cell for that peak, enter the effective Vs of the material above the interpreted interface. Use the cell’s displayed unit. For a multirow operation, inspect the selected rows and the scope first.
3. Check the resulting value in the peak detail and revisit Model → HVSR depths. Check the link to the Analysis result before changing a field supplied by Analysis or importing independent observations.

<a href="images/12-station.png"><img src="images/12-station.png" width="580" alt="The Stations controls identify the import and link workflow. Station identifiers and coordinates are omitted from this detail."></a>

*The Stations controls identify the import and link workflow. Station identifiers and coordinates are omitted from this detail.*

**Check.** If a Vs profile is hidden, enable Vs Profile in the detail header. Distinguish an interval measurement from a travel-time average above an interface, even when both use m/s.

[↑ Chapter 1](#chapter-01) · [Contents](#contents)

<a name="bm-holes"></a>
### Import boreholes and read their contacts

**Data → Boreholes → Import** · *Control reference*

Borehole logs can supply independently observed contacts, ground elevations and layer information. Keep bottom-of-hole depth, refusal and interpreted top of rock distinct.

1. Open Import. Choose a single log or the folder route appropriate to the source. Get template provides a starting file. Review mappings, units, borehole identifiers and the coordinate reference.
2. In the inventory, check total drilled depth, collar elevation, bedrock depth and encounter status. Expand the selected borehole’s details and compare the layer intervals with the contact.
3. If the borehole ended without reaching rock, retain that status. It can support a lower-bound check. Treat refusal as a bedrock contact only when the field interpretation supports it.

<a href="images/13-holes.png"><img src="images/13-holes.png" width="580" alt="The borehole import menu provides single-log, folder and template routes."></a>

*The borehole import menu provides single-log, folder and template routes.*

**Check.** A valid collar plus contact depth can give contact elevation. Depth alone cannot establish an absolute elevation. Reopen the selected log to verify both fields independently.

[↑ Chapter 1](#chapter-01) · [Contents](#contents)

<a name="bm-nested"></a>
### Work with a station or borehole’s nested table

**Data → Stations or Boreholes → expand details** · *Control reference*

Each details section belongs to the selected parent. Peak rows and depth intervals are repeatable observations. A scalar property that describes one whole borehole belongs at the borehole level.

1. Select one parent and expand its details. In Stations inspect the peaks table and the Vs Profile tab. In Boreholes compare Summary, layer records and the available profile view.
2. Read the column header before editing. A velocity assigned to a peak describes the overburden for that interface. A velocity assigned to a profile interval describes the material within that interval.
3. When using a worksheet calculation, retain the target parent and output unit. Verify the first interval, a crossing interval and the final depth manually. Collapse details to return space to the main table.

<a href="images/14-nested.png"><img src="images/14-nested.png" width="580" alt="The station table records one row per peak. The borehole table records one row per drilled interval. Both crops include their complete row sets for these examples."></a>

*The station table records one row per peak. The borehole table records one row per drilled interval. Both crops include their complete row sets for these examples.*

**Check.** A travel-time average above the first layer’s top is undefined. One average to rock is a single value per borehole. A running average to each layer top produces a different value per eligible row.

[↑ Chapter 1](#chapter-01) · [Contents](#contents)

<a name="bm-workbook"></a>
### Calculate a velocity from layered records

**Tools → Calculations → New** · *Control reference*

Choose the output by the question it answers. An average to rock gives one result per borehole. A running average gives one result per ordered interval.

1. Create a calculation workbook for the teaching map or open its saved workbook. Use Open read-only to inspect a previous calculation. New offers blank group summaries, running calculations and velocity templates.
2. Choose Vs above contact / target for a single contact value, Vs above each layer for a value at the top of every layer, or Vs through each layer for a value at each layer base. Select the applicable parents, ordering and physical inputs.
3. Hand-check two intervals. For 2 m at 180 m/s followed by 3 m at 300 m/s, the average above the second layer is 180 m/s. Through both layers it is 5/(2/180 + 3/300) = 236.84 m/s. **Refresh** inputs and recalculate after a profile change, then save the calculation.

<a href="images/15-workbook.png"><img src="images/15-workbook.png" width="900" alt="The native Calculations window offers workbook creation, saved and read-only access, input refresh and save."></a>

*The native Calculations window offers workbook creation, saved and read-only access, input refresh and save.*

**Check.** The numeric example is an illustrative hand calculation. Check the actual workbook for zero or missing thickness, missing velocity, the position of the contact and the selected parent before using its results in a collection.

[↑ Chapter 1](#chapter-01) · [Contents](#contents)

<a name="bm-known"></a>
### Review a tabular import before accepting it

**Data → Known bedrock → Import → CSV** · *Worked example*

Use known points for discrete observations with a defined quantity. Review the coordinate columns and depth or elevation columns explicitly. Preserve a reference to the measurement.

1. In a disposable map import two example rows with depths of 10 and 12 international feet. Map the identifier, location and measured value and specify the incoming units.
2. Examine the preview. **Cancel** once and confirm the table count did not change. Repeat the same mapping and accept the two rows.
3. Switch to metres and reopen the map. Compare the values with 10 × 0.3048 and 12 × 0.3048. Display rounding gives 3.05 and 3.66 m.

<a href="images/16-import.png"><img src="images/16-import.png" width="900" alt="Native import review for the practice file. The mapping and unit declaration precede insertion."></a>

*Native import review for the practice file. The mapping and unit declaration precede insertion.*

**Check.** This acquisition test used a small synthetic file. Both rows survived reopen. A zero or blank cell should be resolved from source information before fitting.

[↑ Chapter 1](#chapter-01) · [Contents](#contents)

<a name="bm-ground"></a>
### Add ground observations and inspect coverage

**Data → Surface · Model → Point collections** · *Control reference*

An imported terrain file is a source of observations. A saved ground collection identifies the usable rows. A ground-elevation surface is a subsequent interpolation result.

1. Add or replace the elevation dataset on Data → Surface. Check source unit, CRS, imported point count and any rejected rows in the log.
2. In Point collections, inspect the eligible elevation sources. Use measured station elevations or borehole collars only when they have the intended vertical basis.
3. Review the saved collection and create the ground surface in Interpolation. Use its name when deriving rock elevation or drawing a section.

<a href="images/17-ground.png"><img src="images/17-ground.png" width="582" alt="The Surface controls manage the imported data; the named grid is created later in Model."></a>

*The Surface controls manage the imported data; the named grid is created later in Model.*

**Check.** Removing a source affects more than hiding points on the map. Read the dependency summary before removing it. Inspect related collections and surfaces afterward.

[↑ Chapter 1](#chapter-01) · [Contents](#contents)

<a name="chapter-02"></a>
## 02 · Boundaries, depths and point collections

*HV_Pro › Bedrock Mapping · Print pp. 16–22*

Define the interface and decide which measurement at each location is eligible for the target quantity.

| Item | What to inspect |
| --- | --- |
| Depth example | 252.4 m/s at 41.40837 Hz → 1.52385 m |
| Source collection | 144 included of 171 captured rows |
| Worked collection | 143 included of 171 captured rows |

<a href="images/18-report-velocity.png"><img src="images/18-report-velocity.png" width="900" alt="Interpolated shear-wave velocity. Read the velocity scale before comparing this map with depth or elevation."></a>

*Interpolated shear-wave velocity. Read the velocity scale before comparing this map with depth or elevation. Imagery © 2026 Airbus via Google Earth.*

<details>
<summary><strong>In this chapter</strong></summary>

- [Define the footprint and select a clipping boundary](#bm-boundary)
- [Calculate peak-based depth and check the arithmetic](#bm-depth)
- [Compare depth methods and calibrate with boreholes](#bm-calibrate)
- [Choose a preset or define a quantity](#bm-points)
- [Review, save and verify a collection](#bm-review)
- [Collect and transfer a scalar such as Vs](#bm-scalar)

</details>

<a name="bm-boundary"></a>
### Define the footprint and select a clipping boundary

**Model → Boundary → Draw · Derive** · *Control reference*

A boundary is a saved geometry. The active geometry under inspection and the geometry assigned to clip a grid serve different purposes.

1. Use Draw to define a polygon, rectangle or circle on the working map. Complete the drawing and inspect its shape or vertices. Name it for the area it represents.
2. Derive can start from available geometry such as a point hull or the extent of an existing grid. Inspect that boundary against the inputs before adopting it. Some derivations require a computed surface.
3. In the interpolation controls set the grid extent and clipping rules separately. If a boundary is selected for clipping, confirm its identity in the preflight summary.

<a href="images/19-boundary.png"><img src="images/19-boundary.png" width="580" alt="Native Draw and Derive menus. Disabled commands indicate that their required input is unavailable in this state."></a>

*Native Draw and Derive menus. Disabled commands indicate that their required input is unavailable in this state.*

**Check.** Extent supplies the rectangular grid coordinates. Clipping determines where its nodes may carry values. Increasing a rectangle’s margin will not extend coverage beyond a retained hull mask.

[↑ Chapter 2](#chapter-02) · [Contents](#contents)

<a name="bm-depth"></a>
### Calculate peak-based depth and check the arithmetic

**Model → HVSR depths → method and peak table** · *Worked example*

With the quarter-wavelength method, estimated depth H = Vs/(4f₀). Here Vs is an effective shear-wave velocity in m/s and f₀ is the interpreted frequency in Hz. The result is depth below ground in metres.

1. Select the target horizon and applicable peak rows. Identify the source of Vs and the enabled method. Inspect unavailable and wrong-horizon rows separately.
2. **Run** the depth calculation. Compare one row with a hand calculation. In this edition a checked peak used 41.40837 Hz and 252.4 m/s, giving 1.524 m after rounding.
3. Read the method and uncertainty beside the estimate. Use the calculated depth only if the peak is scientifically appropriate. A plausible value alone does not identify bedrock.

<a href="images/20-depth.png"><img src="images/20-depth.png" width="580" alt="The method controls identify which transformation generates the depths. The nested peak records preserve the source observation."></a>

*The method controls identify which transformation generates the depths. The nested peak records preserve the source observation.*

**Check.** The computed depth for the worked arithmetic example was 1.52385 m. Do not substitute a site-wide average velocity without documenting that assumption.

[↑ Chapter 2](#chapter-02) · [Contents](#contents)

<a name="bm-calibrate"></a>
### Compare depth methods and calibrate with boreholes

**Model → HVSR depths → Evaluate → Compare or Calibrate** · *Control reference*

A published frequency–depth relation carries assumptions from its calibration site. Before adopting an alternative, inspect its eligible targets and evidence in the depth workbench.

1. Select the target estimates. In Compare, add candidate methods, select a preset or coefficients and preview the comparison. Read differences in predicted depth for the same peaks. A preview lets you inspect a candidate before adoption.
2. In Calibrate, choose the relation, such as a power law or effective Vs. Set a spatial pairing radius in metres and select the training peaks and boreholes. Check that each pair represents the same interface.
3. Inspect the training pairs and preview the fit. Keep independent contacts aside for a check. Adopt the selected relation only for the intended targets, then inspect their updated estimates.

<a href="images/21-calibration.png"><img src="images/21-calibration.png" width="580" alt="Comparison offers multiple candidate relations. Calibration separately sets the fit relation and pairing radius."></a>

*Comparison offers multiple candidate relations. Calibration separately sets the fit relation and pairing radius.*

**Check.** A large radius can match measurements across a geological change. A small training residual alone cannot validate a fit. The field IDW exercise used its original quarter-wavelength estimates.

[↑ Chapter 2](#chapter-02) · [Contents](#contents)

<a name="bm-points"></a>
### Choose a preset or define a quantity

**Model → Point collections → New** · *Control reference*

A collection is a saved selection of geolocated values with a single physical interpretation. Begin with what one row should represent, then choose a source and aggregation rule that actually produce it.

1. Use a physical preset for ground observations or bedrock observations when its source rules match the task. Inspect the source counts and requested output quantity before capturing the rows.
2. Under Sources, select the contributing table. Under Features, inspect the value and unit. For a scalar such as Vs, specify which peak or log interval supplies it. The worked source inventory contained 58,788 elevation-file rows, 147 station records and 27 boreholes before filtering.
3. Review source and Use filters, the point details and co-located locations. Several measurements at one coordinate can remain distinct in the collection. Inspect the interpolation preflight to see how they enter the fit.

<a href="images/22-collections.png"><img src="images/22-collections.png" width="580" alt="The collection menu provides Edit, Duplicate, Rename and Delete for the selected saved definition."></a>

*The collection menu provides Edit, Duplicate, Rename and Delete for the selected saved definition.*

**Check.** Combining 12 valid Vs values with a table containing 144 candidates does not create 144 measurements. Inspect the effective included count.

[↑ Chapter 2](#chapter-02) · [Contents](#contents)

<a name="bm-review"></a>
### Review, save and verify a collection

**Model → Point collections → saved collections and captured rows** · *Worked example*

Review the list before fitting. The count of rows captured, the count enabled for use and the eventual count admitted by the interpolation method can differ.

1. Duplicate the source bedrock collection and give the copy a distinct name. Retain its observation type, source identities and selection rules.
2. Change one included row for a documented reason. Review the candidate and included counts. Save the collection, select a different row in the inventory, then reopen the saved selection.
3. In Interpolation select this named collection. Confirm the preflight agrees with the reviewed selection and inspect exclusions such as invalid locations or coincident inputs.

<a href="images/23-draft.png"><img src="images/23-draft.png" width="724" alt="The saved-collection actions are distinct from checking an observation for scientific use."></a>

*The saved-collection actions are distinct from checking an observation for scientific use.*

**Check.** The original had 144 included of 171 rows. The worked collection retained 143 of 171. Only HVSR observations were included in the new fit. Its borehole comparison is therefore meaningful as a separate observation.

[↑ Chapter 2](#chapter-02) · [Contents](#contents)

<a name="bm-scalar"></a>
### Collect and transfer a scalar such as Vs

**Model → Point collections → Interpolation → Sample surfaces** · *Control reference*

Before interpolating a velocity, describe the measurement. Layer Vs, an average above a contact and Vs30 should have separate collection definitions.

1. Choose a consistent source field for each eligible borehole or station. For a layered vertical profile extending to depth H, a travel-time average is H divided by the sum of hᵢ/Vsᵢ over the included thickness. Truncate a crossing layer at H. Require positive velocities and complete coverage.
2. Review the calculated or measured field and its unit in the parent or nested dataset. Save the quantity-aware collection, build a velocity surface and check where it has support.
3. In Sample surfaces paste the receiving station locations, preserving their identifiers and coordinate order. Copy results back to the corresponding editable Vs cells only after matching station and intended peak.

<a href="images/24-sampling.png"><img src="images/24-sampling.png" width="900" alt="The sampling controls act on a selected surface; extraction can return velocity just as it can return depth or elevation."></a>

*The sampling controls act on a selected surface; extraction can return velocity just as it can return depth or elevation.*

**Check.** The saved example velocity grid ranged from 190.46 to 316.69 m/s. A sampled value is an estimate. Preserve the distinction from a measured downhole velocity in subsequent depth calculations.

[↑ Chapter 2](#chapter-02) · [Contents](#contents)

<a name="chapter-03"></a>
## 03 · Interpolation, extraction and quality control

*HV_Pro › Bedrock Mapping · Print pp. 23–31*

Keep input identity, grid domain, quantity and mask visible from preflight through point sampling and validation.

| Item | What to inspect |
| --- | --- |
| Grid | 65 × 65 nodes · 2,468 valid |
| Held-out predictions | 143 of 143 finite |
| Mean absolute error | 0.642 m |

<a href="images/25-report-ground.png"><img src="images/25-report-ground.png" width="900" alt="Ground elevation. The colour fill represents the ground surface within its modeled footprint."></a>

*Ground elevation. The colour fill represents the ground surface within its modeled footprint. Imagery © 2026 Airbus via Google Earth.*

<details>
<summary><strong>In this chapter</strong></summary>

- [Configure an interpolation and inspect preflight](#bm-interp)
- [Inspect dependencies before updating or deleting](#bm-update)
- [Compare a saved model with a new build](#bm-method)
- [Read the grid limit and the valid footprint](#bm-mask)
- [Sample a surface at pasted locations](#bm-extract)
- [Derive a second physical quantity](#bm-difference)
- [Evaluate held-out predictions](#bm-qc)
- [Distinguish point checks from drilled lower bounds](#bm-checks)

</details>

<a name="bm-interp"></a>
### Configure an interpolation and inspect preflight

**Model → Interpolation → Interpolate** · *Worked example*

Select an input collection and a quantity before adjusting grid resolution. A chosen depth quantity will produce positive-down values. A grid of elevations requires an appropriate elevation basis.

1. Select Worked observations in the saved collection table. Choose bedrock depth and IDW (inverse distance weighting), power 2. Enter a distinctive surface name. For this example generate the depth surface alone.
2. Set the extent from inputs, a 10% margin, 65 nodes per axis and a data-hull mask. Inspect input count, CRS, quantity and method in preflight. Resolve each blocking condition before building.
3. Choose Build and wait for the named result to appear in Saved surfaces. Re-select it and inspect the stored recipe, valid cells and support. A green completion state describes computation, not predictive accuracy.

<a href="images/26-build.png"><img src="images/26-build.png" width="580" alt="Native Interpolation controls immediately before a second GUI build on the isolated copy."></a>

*Native Interpolation controls immediately before a second GUI build on the isolated copy.*

**Check.** The example produced 65 × 65 nodes with approximate east and north spacing of 7.42 and 7.22 m. Node count controls sampling density. It cannot improve measurement coverage.

[↑ Chapter 3](#chapter-03) · [Contents](#contents)

<a name="bm-update"></a>
### Inspect dependencies before updating or deleting

**Model → Interpolation → Saved surfaces → Used by** · *Control reference*

A stored result can be a source for a difference, section or delivery. The safest edit is one whose scope you can name before applying it.

1. Select the specific result in Saved surfaces. Inspect its quantity and input collection. Choose Used by to see recorded dependencies before changing or deleting it.
2. If a section uses that result, select the replacement source in Model → Sections, or retain the original result if comparison is the goal. Recompute the affected derived item and inspect the new source pair.
3. If Delete is unavailable, read the dependency or state message. Remove only an unwanted reference or resolve the dependent result through its owner. Avoid deleting files behind the app.

<a href="images/27-manage.png"><img src="images/27-manage.png" width="613" alt="The saved-surface toolbar groups Show on Map, Rename, Used by and Delete around the selected result."></a>

*The saved-surface toolbar groups Show on Map, Rename, Used by and Delete around the selected result.*

**Check.** A visibility change is reversible in the layer tree and has no reason to invalidate a scientific surface. Deleting a source has a different scope.

[↑ Chapter 3](#chapter-03) · [Contents](#contents)

<a name="bm-method"></a>
### Compare a saved model with a new build

**Model → Interpolation → Saved surfaces** · *Worked example*

Compare the same quantity using a common coordinate frame, map extent and colour scale. Record each collection, mask and grid size alongside its method.

1. Select the saved RBF surface and inspect its recipe. This depth result used thin-plate RBF, zero smoothing and 64 neighbours on a 200 × 200 grid.
2. Compare it with the fresh IDW surface. The saved RBF had 40,000 finite nodes, spanning 0.54–4.63 m. The new hull-clipped IDW had 2,468 finite nodes spanning 0.86–4.28 m.
3. To compare algorithms scientifically, repeat with identical source rows, grid and mask. For kriging, review variogram and neighbourhood settings and method diagnostics. Review cross-validation alongside the image.

<a href="images/28-field-compare.png"><img src="images/28-field-compare.png" width="900" alt="Two real stored depth grids on common axes and colour limits. Blank space identifies missing support."></a>

*Two real stored depth grids on common axes and colour limits. Blank space identifies missing support.*

**Check.** This comparison also changes one observation, grid resolution and clipping. Differences near the edge cannot be attributed to the choice of interpolation algorithm alone.

[↑ Chapter 3](#chapter-03) · [Contents](#contents)

<a name="bm-mask"></a>
### Read the grid limit and the valid footprint

**Model → Interpolation → grid domain and clipping** · *Worked example*

The rectangle shows where the app attempted predictions. The mask shows which predictions were retained. The displayed boundary of colour can be much smaller than the requested extent.

1. Inspect the input spread and choose an extent before applying a mask. For a polygon clip, check the selected boundary. For a hull, check the actual contributing points.
2. Compare total and finite node counts. In this example 1,757 of 4,225 nodes had no retained value. Inspect an interior point and a second point outside the grid.
3. If a margin appears ineffective, determine whether the rectangle grew while the valid footprint stayed fixed. Inspect support and extrapolation risk before removing any mask.

<a href="images/29-field-depth-plan.png"><img src="images/29-field-depth-plan.png" width="900" alt="The worked IDW model in local metres. Observation positions show the relationship between sampling geometry and the retained footprint."></a>

*The worked IDW model in local metres. Observation positions show the relationship between sampling geometry and the retained footprint.*

**Check.** A missing point value is not a computed zero. Preserve it in maps, sections, exports and downstream arithmetic.

[↑ Chapter 3](#chapter-03) · [Contents](#contents)

<a name="bm-extract"></a>
### Sample a surface at pasted locations

**Model → Interpolation → Sample surfaces** · *Worked example*

Point sampling returns values from a named saved surface at requested positions. It does not modify the receiving station, borehole or source collection.

1. Select the desired surface in the inventory and open the sampling tool. Check the input coordinate frame, axis order and unit. Copy one identifier and one pair of coordinates per row into the worksheet.
2. **Run** the extraction. Compare the output heading, unit and row status with the selected quantity. Test one known interior node and a position outside the grid before sampling the full table.
3. Copy the output cells with their identifiers. In the destination verify row order and check the first and last matches. For a borehole collar use a ground-elevation grid. For peak Vs use a compatible velocity grid.

<a href="images/30-sampleout.png"><img src="images/30-sampleout.png" width="900" alt="The actual metric worksheet shows one valid interior sample and one unavailable exterior sample."></a>

*The actual metric worksheet shows one valid interior sample and one unavailable exterior sample.*

**Check.** With project display set to feet, the interior cell showed 7.6469652 while its visible heading still began “Value (m)”. Switching Options → Units to metres gave 2.330795, matching the stored grid. For this version, switch to metres and check a known depth before copying values. The distant point returned outside_extent.

[↑ Chapter 3](#chapter-03) · [Contents](#contents)

<a name="bm-difference"></a>
### Derive a second physical quantity

**Model → Interpolation → Surface difference** · *Worked example*

Use subtraction only where it has a physical interpretation. For compatible absolute vertical references, ground elevation minus bedrock elevation gives positive-down depth. Ground elevation minus positive-down depth gives bedrock elevation.

1. Select the upper and lower inputs in the intended order. Confirm names, quantities and vertical reference. A ground model and a collar elevation from an unrelated datum cannot be subtracted directly.
2. Inspect target grid, overlap and clipping. Where either source is missing, the derived value should remain missing. Different resolutions can require resampling.
3. Name the result with quantity and inputs, build it, then read a common location in both source surfaces and the derived result. Record the reference assumption if it is local.

<a href="images/31-difference.png"><img src="images/31-difference.png" width="580" alt="The surface-difference tool exposes two input selectors and a target-grid choice."></a>

*The surface-difference tool exposes two input selectors and a target-grid choice.*

**Check.** A fresh subtraction of the saved ground and rock elevations produced a bedrock-depth surface. Its recorded basis explicitly treated two undeclared vertical datums as equal. That assumption needs field confirmation before external use.

[↑ Chapter 3](#chapter-03) · [Contents](#contents)

<a name="bm-qc"></a>
### Evaluate held-out predictions

**Model → QC → Cross-validation** · *Worked example*

A map that looks smooth may still predict poorly between observations. Cross-validation removes a contributor group for prediction before calculating an error against its measured or estimated value.

1. Select the worked IDW depth result. **Run** cross-validation and inspect how coincident or related contributors are grouped. Report the number successfully evaluated as well as the total.
2. Read observed, predicted and signed residual side by side. One observed depth was 1.52385 m and its held-out prediction 1.92871 m. Predicted minus observed was +0.40486 m.
3. Inspect the error distribution and large residuals. Compare them with input uncertainty, spatial gaps and the practical depth scale. Change one modeling decision at a time for any further comparison.

<a href="images/32-field-qc.png"><img src="images/32-field-qc.png" width="900" alt="Held-out predicted versus observed depths and their signed residuals. A point above the diagonal is a depth overestimate."></a>

*Held-out predicted versus observed depths and their signed residuals. A point above the diagonal is a depth overestimate.*

**Check.** All 143 groups in this run yielded predictions. RMSE was 0.761 m and MAE 0.642 m. These scores assess agreement with the contributing type of observation, not independent rock-depth truth.

[↑ Chapter 3](#chapter-03) · [Contents](#contents)

<a name="bm-checks"></a>
### Distinguish point checks from drilled lower bounds

**Model → QC → Hard-point checks · Minimum depths** · *Control reference*

Different observations test different hypotheses. A measured top of rock can test a predicted depth directly. A borehole ending in soil supplies only a lower bound.

1. In Hard-point checks identify an independent observation and confirm its source was excluded from fitting. Match location, units and quantity before interpreting the signed error.
2. In Minimum depths choose the appropriate evidence. Compare a predicted rock depth with the known drilled minimum. A prediction shallower than that minimum can violate the bound. A deeper prediction is compatible but does not prove the interface.
3. Report unavailable rows separately. Inspect horizontal coverage, vertical reference and contact status before explaining a blank result or rerunning.

<a href="images/33-qc.png"><img src="images/33-qc.png" width="697" alt="Native QC tabs distinguish residual validation, held-out observations and minimum depths."></a>

*Native QC tabs distinguish residual validation, held-out observations and minimum depths.*

**Check.** The worked check in the Sections chapter uses one on-line rock contact outside the HVSR-only fit. Its local discrepancy and the cross-validation summary answer different questions.

[↑ Chapter 3](#chapter-03) · [Contents](#contents)

<a name="chapter-04"></a>
## 04 · Maps, logs and cross-sections

*HV_Pro › Bedrock Mapping · Print pp. 32–43*

Use the separate Map window to inspect the plan, contour lines, relief, sections and original logs.

| Item | What to inspect |
| --- | --- |
| Plan | Local distances and depth-positive-down colour |
| Profile | Chainage and elevation along the selected line |
| Contact check | Modeled depth minus logged depth at the same chainage |

<a href="images/34-report-rock.png"><img src="images/34-report-rock.png" width="900" alt="Bedrock elevation. Contours connect positions with equal modeled elevation."></a>

*Bedrock elevation. Contours connect positions with equal modeled elevation. Imagery © 2026 Airbus via Google Earth.*

<details>
<summary><strong>In this chapter</strong></summary>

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

</details>

<a name="bm-layers"></a>
### Control a layer without changing its data

**Results → Layers · View → Show Map Window** · *Control reference*

The main Layers catalogue organizes shared items. The Map tree lets you inspect source groups and individual stations or boreholes beside the map. Highlighting a row and changing its check state are distinct actions.

1. Select a source or named result. Expand it to see its available presentations, such as icons, labels, fill, lines or 3D surface. Read **Properties** for the selected item.
2. Use the visibility check or group selection to show a representation. If an individual item stays hidden, check its parent group, its own state and whether the selected view supports it.
3. For removal, use the management action on the owning object and inspect dependencies. Deleting a shared label affects its instances. Scientific inclusion is set at the observation or collection. Package inclusion is set in Export.

<a href="images/35-native-contours.png"><img src="images/35-native-contours.png" width="900" alt="The Contours tab shows the saved RBF depth surface in feet. Contour fill and Contour lines are checked in Layers. The selected line layer’s Properties identify its source and visibility."></a>

*The Contours tab shows the saved RBF depth surface in feet. Contour fill and Contour lines are checked in Layers. The selected line layer’s Properties identify its source and visibility.*

**Check.** Turning off a working-map layer should remove its drawing while the stored collection remains available for interpolation. Verify the same named result in the model inventory.

[↑ Chapter 4](#chapter-04) · [Contents](#contents)

<a name="bm-labels"></a>
### Configure shared labels and per-point display

**Results → Layers → source group → shared label** · *Control reference*

Compact on-map text identifies a point without opening its detail balloon. Give each label a purpose, such as station ID, peak plus depth, or borehole contact. Choose fields meaningful for that source.

1. Select the label beneath its source. Inspect the text or fields and the appearance editor. **Preview** a row with both valid values and a row with a missing value.
2. For value-dependent colour choose a numeric field and a tone direction. Check the legend, scale, missing-value colour and readability against the basemap. Inspect text size and placement at more than one zoom level.
3. In the working Map expand an individual station and toggle its label representation. Other instances should still follow the shared definition. Configure click details separately when the persistent label should stay brief.

<a href="images/36-labels.png"><img src="images/36-labels.png" width="712" alt="Native appearance controls for the selected shared definition. Field contents, visibility and presentation have different editing scopes."></a>

*Native appearance controls for the selected shared definition. Field contents, visibility and presentation have different editing scopes.*

**Check.** Removing a definition has wider scope than hiding its instance. Inspect the selected row title before using Delete. Google Earth text and graphic labels also have different rendering behaviour.

[↑ Chapter 4](#chapter-04) · [Contents](#contents)

<a name="bm-map"></a>
### Inspect contours on a plan map

**Map window → Map · Contours** · *Control reference*

First identify the mapped quantity and its unit. Ground and rock elevations increase upward. Depth below the ground increases downward. The same palette can mean different things on two layers.

1. Open Map and fit to the data. For overlapping fills, inspect visibility, order and opacity. An opaque upper fill can conceal a lower surface even when both are enabled.
2. Open Contours. Select the named surface, set fill and line presentation, interval or levels as available, and the label setting. Read a numbered line against the colour scale at the same location.
3. If linework and colour disagree, compare source identity, unit, clip, level interval and whether both layers are draws of the same grid. Increase interval when labels are too dense.

<a href="images/37-contour.png"><img src="images/37-contour.png" width="900" alt="The native Contours controls select a result and its line display. The worked map in the grid chapter shows the corresponding scientific quantity."></a>

*The native Contours controls select a result and its line display. The worked map in the grid chapter shows the corresponding scientific quantity.*

<a href="images/04-detail-rock.png"><img src="images/04-detail-rock.png" width="730" alt="Field example. Bedrock-elevation contours are drawn every 2 ft."></a>

*Field example. Bedrock-elevation contours are drawn every 2 ft.*

**Check.** Adjusting a contour interval changes how existing values are displayed. Rebuilding an interpolation changes values. Check which operation you intended before repeating the fit.

[↑ Chapter 4](#chapter-04) · [Contents](#contents)

<a name="bm-3d"></a>
### Separate relief, colour and exaggeration

**Map window → 3D** · *Worked example*

A surface rendered as height needs an elevation reference. A depth grid may instead control colour or be used with ground elevation to calculate the height of the rock interface.

1. Enable the ground and bedrock elevation representations you want. Select a camera position and inspect opacity where the ground hides the underlying interface.
2. Set a vertical exaggeration and read the quantity controlling colour. For comparisons keep the camera, horizontal extent, colour limits and exaggeration fixed.
3. Inspect numbered contours in a plan view when a camera angle hides labels. If the 3D view reports unavailable graphics support, use the plan view and a section for numerical inspection.

<a href="images/38-field-relief.png"><img src="images/38-field-relief.png" width="900" alt="Independent rendering from the worked arrays. Shaded colour measures depth, while the plotted elevation comes from ground minus depth."></a>

*Independent rendering from the worked arrays. Shaded colour measures depth, while the plotted elevation comes from ground minus depth.*

**Check.** The illustration uses modeled bedrock elevation for height and positive-down depth for colour at 6× vertical exaggeration. The multiplier changes apparent relief only.

[↑ Chapter 4](#chapter-04) · [Contents](#contents)

<a name="bm-camera"></a>
### Inspect the native 3D scene and its scale

**Map window → 3D → Camera · Vertical exaggeration** · *Control reference*

Use the native scene to compare the spatial relationship between two surfaces. The ground surface can mask a lower interface if its fill is opaque.

1. Choose a camera orientation and a fixed exaggeration. Read the annotation identifying the plotted quantity and multiplier. Rotate to a low angle to inspect separation.
2. In Layers, expand the relevant named surface, enable Surface (3D), then choose the second surface. Check both the colour scales and the coordinate or height units.
3. For a reproducible view, note camera orientation, multiplier, quantities and colour limits. The independent figure on the preceding procedure uses a different, explicitly stated 6× scale.

<a href="images/39-camera.png"><img src="images/39-camera.png" width="900" alt="The native camera and annotation identify the view direction, vertical exaggeration and plotted height."></a>

*The native camera and annotation identify the view direction, vertical exaggeration and plotted height.*

<a href="images/02-native-relief.png"><img src="images/02-native-relief.png" width="900" alt="The native 3D scene uses separate colour scales for ground and bedrock and a ×10 vertical scale."></a>

*The native 3D scene uses separate colour scales for ground and bedrock and a ×10 vertical scale.*

**Check.** The native capture displayed elevations in feet, from the southeast, at 10×. The apparent dip on this view is exaggerated. Read elevations and horizontal distances when assessing a gradient.

[↑ Chapter 4](#chapter-04) · [Contents](#contents)

<a name="bm-sections"></a>
### Define a section and choose its source surfaces

**Model → Sections → Add** · *Worked example*

A section line determines the horizontal path and the origin of chainage. A computed profile also needs the intended ground and bedrock sources. Preserve these choices when comparing versions.

1. Open Add. Choose From points, Between stations on the map, Draw on map or Suggest as appropriate. Verify endpoint order on the plan before naming the line.
2. Select the source surfaces, review sampling and projection distance, and compute the profile. Check source identity again when several surfaces have similar names.
3. Open the line in Map → Sections. Compare endpoint chainage with line length. Gaps can occur where a source is masked even if the line itself is continuous.

<a href="images/40-sectionadd.png"><img src="images/40-sectionadd.png" width="597" alt="The actual Add menu offers four geometric routes. Choose the route based on how the section should be located in plan."></a>

*The actual Add menu offers four geometric routes. Choose the route based on how the section should be located in plan.*

**Check.** Twenty-three profiles were recomputed on the copy. One candidate line had only 11 of 200 finite bedrock samples. E–E′ provided all 200 and was therefore used for the comparison.

[↑ Chapter 4](#chapter-04) · [Contents](#contents)

<a name="bm-pin"></a>
### Bind a section to a specific model

**Model → Sections → Ground and Bedrock** · *Worked example*

A line can follow the common pair shown in the controls or keep a specific pair. This distinction matters when two models share a footprint but use different measurements.

1. In the section list, select a line. Read the ground and bedrock selectors. Verify source identity, quantity and coverage, particularly when the bedrock source stores depth rather than absolute elevation.
2. Choose Use for selected section to pin an intentional comparison, or Follow the rail when sections should use the common pair. Set sample count and projection distance.
3. Recompute sections after changing sources or sampling. Open the saved profile and verify its length, sample count and first and last finite stations. Record any declared ground-reference assumption.

<a href="images/41-pin.png"><img src="images/41-pin.png" width="604" alt="Ground and bedrock can be chosen separately. Sampling and use for the selected line are explicit controls."></a>

*Ground and bedrock can be chosen separately. Sampling and use for the selected line are explicit controls.*

**Check.** The worked profiles used the same survey ground surface and freshly computed depth. A delta between two profiles is meaningful only when its source pair, line and sample positions can be identified.

[↑ Chapter 4](#chapter-04) · [Contents](#contents)

<a name="bm-projection"></a>
### Read an observation’s chainage and offset

**Map window → Sections → Observations** · *Control reference*

Chainage measures travel along the line. Offset is horizontal distance from an observation to the section geometry. An off-line observation projected onto a section keeps its original location in plan.

1. Start with the profile alone. Then show only on-section observations. Finally enable observations within projection distance and inspect what appears.
2. Read location and offset in the observation detail. Keep a measured depth below ground distinct from an absolute elevation. If shown below modeled section ground, the vertical reference follows that plotted ground.
3. Keep the locator plan or endpoint direction visible when reviewing near-line boreholes. Narrow the projection distance where adjacent features would make attribution ambiguous.

<a href="images/42-sectionmode.png"><img src="images/42-sectionmode.png" width="601" alt="Native observation filter with On the section selected. Changing this filter changes the annotation set."></a>

*Native observation filter with On the section selected. Changing this filter changes the annotation set.*

**Check.** The E–E′ borehole used below had offset 0 m. Projected points from either side of a line can share a chainage without being at the same physical location.

[↑ Chapter 4](#chapter-04) · [Contents](#contents)

<a name="bm-plain"></a>
### Compare the profile with and without observations

**Map window → Sections → Observations → None — section only** · *Control reference*

Begin with the surfaces alone to see which portions of the line actually have modeled support. Then add the observations relevant to the interpretation.

1. Choose E–E′ and set Observations to None — section only. Identify the ground and rock curves and check the plotted horizontal and vertical units.
2. Change to On the section and inspect the contact at its chainage. Use Within projection distance to include nearby evidence and check the reported offset for each projected observation.
3. Keep the same line, source pair, camera limits and exaggeration while comparing states. Inspect the Location plan to relate the profile direction to the map.

<a href="images/43-plain.png"><img src="images/43-plain.png" width="774" alt="Native section view with observations suppressed. The profile and its axes remain available for inspection."></a>

*Native section view with observations suppressed. The profile and its axes remain available for inspection.*

**Check.** Hiding observations changes the overlays. It does not remove the source borehole or station from the project or recompute either surface.

[↑ Chapter 4](#chapter-04) · [Contents](#contents)

<a name="bm-log"></a>
### Compare a modeled section with a logged contact

**Map window → Sections → E–E′ · Boreholes** · *Worked example*

Compare at a shared chainage and in the same unit. First decide whether the borehole was a contributor, an external check, or only a depth limit.

1. Open E–E′ and locate the on-line borehole at 198.47 m along the 216.51 m line. Confirm that its record describes a logged rock contact and read its depth.
2. Read modeled depth at the same chainage. Interpolating between the two bounding profile samples gave 1.605 m. The logged contact was 1.524 m below the local ground reference.
3. Compute modeled minus logged depth: +0.081 m. The working fit used HVSR observations only. This is one local check and has neither survey-wide coverage nor an independently established absolute ground datum.

<a href="images/44-field-section.png"><img src="images/44-field-section.png" width="900" alt="E–E′ from the actual computed profile. The marker places logged depth below modeled section ground at its chainage."></a>

*E–E′ from the actual computed profile. The marker places logged depth below modeled section ground at its chainage.*

**Check.** Read the numbers in the common reference before judging agreement visually. A vertically exaggerated sheet can make a small depth difference appear large.

[↑ Chapter 4](#chapter-04) · [Contents](#contents)

<a name="bm-sheet"></a>
### Inspect a log and compose a section sheet

**Map window → Boreholes · Sections → Sheet setup** · *Control reference*

The Boreholes view exposes the vertical sequence in an individual log. A section sheet combines profile, annotations and a locator or log according to the selected settings.

1. Select a borehole and follow the depth axis downward. Inspect the layer boundaries, legend and contact status. Check whether the displayed reference is depth or elevation.
2. Return to Sections and select the same borehole’s line. Adjust the vertical multiplier, labels and locator placement. Keep profile axes, legend and complete log intervals visible.
3. Open sheet setup from the figure delivery workflow before exporting several sections. Check paper orientation, text size and whether the last row or deepest log interval fits at normal viewing size.

<a href="images/45-log.png"><img src="images/45-log.png" width="642" alt="Native borehole log view, showing the stratigraphic column. The identifying header and absolute location are excluded."></a>

*Native borehole log view, showing the stratigraphic column. The identifying header and absolute location are excluded.*

**Check.** A log below the end of drilling is unobserved. A section curve can continue there as a modeled interface. Label it accordingly in any shared figure.

[↑ Chapter 4](#chapter-04) · [Contents](#contents)

<a name="chapter-05"></a>
## 05 · Delivery and independent verification

*HV_Pro › Bedrock Mapping · Print pp. 44–51*

Choose the product family, source and units. Reopen the delivered files and check numbers and geometry independently.

| Item | What to inspect |
| --- | --- |
| Section profile | 200 samples in the worked CSV |
| Named-surface XYZ | 2,468 valid nodes |
| Earth and CAD | KMZ archive and two DXF drawings read independently |

<a href="images/46-report-station-results.png"><img src="images/46-report-station-results.png" width="900" alt="Station results. Symbols mark the observations and label cards display the quantities selected for delivery."></a>

*Station results. Symbols mark the observations and label cards display the quantities selected for delivery. Imagery © 2026 Airbus via Google Earth.*

<details>
<summary><strong>In this chapter</strong></summary>

- [Choose the contents of a delivery](#bm-export)
- [Choose labels and opening visibility in Google Earth](#bm-earth)
- [Produce publication figures and section sheets](#bm-figures)
- [Deliver tabular and CAD coordinates](#bm-cad)
- [Preview an output and verify its recipient file](#bm-preview)
- [Verify a delivery using its numbers](#bm-readback)
- [Read the finished depth map and trace discrepancies](#bm-trouble)

</details>

<a name="bm-export"></a>
### Choose the contents of a delivery

**Results → Export → Delivery** · *Worked example*

A delivery describes products to write and how they should open. The working map can remain arranged for interpretation while a package contains a smaller, deliberately styled set of results.

1. Choose the delivery preset or Custom. Review Google Earth, Figures and Data files individually. Select the exact named surface and section sources. Read availability and warnings for every requested item.
2. Choose export depth/elevation units and inspect the data coordinate settings separately. Record horizontal CRS and units for georeferenced products. Do not infer a CAD foot definition from the unit shown on a plot.
3. **Preview** the selection. Export to a new run folder and inspect its file list. If a requested quantity is missing, return to its producing page and check inputs, support and eligibility.

<a href="images/47-export.png"><img src="images/47-export.png" width="580" alt="Delivery controls identify the enabled output families and unit settings."></a>

*Delivery controls identify the enabled output families and unit settings.*

**Check.** The worked export wrote 84 files. The two numeric checks below use the section CSV and named-surface XYZ from that specific run.

[↑ Chapter 5](#chapter-05) · [Contents](#contents)

<a name="bm-earth"></a>
### Choose labels and opening visibility in Google Earth

**Results → Export → Google Earth · Map → Delivery preview** · *Worked example*

The package tree controls what is written. Its initial visibility controls what the recipient sees on opening. A layer can be present in the package and initially hidden.

1. Select the ground-symbol layer and expand it to inspect its label definitions. Decide which points, labels, overlays and boundaries should be included. Check the initial visibility separately.
2. For supported labels choose native text or a graphic card. Native text follows the viewer’s label placement. A graphic card retains a designed multi-field appearance as an image. Inspect its footprint at different zoom levels.
3. Review package availability and use Delivery preview. After export, open the actual KMZ in the intended viewer, expand its folder tree, click one point and compare text, units and initial visibility.

<a href="images/48-earth.png"><img src="images/48-earth.png" width="872" alt="The selected Google Earth label has a dedicated rendering control. Its menu offers native text and graphic cards."></a>

*The selected Google Earth label has a dedicated rendering control. Its menu offers native text and graphic cards.*

<a href="images/49-detail-station-results.png"><img src="images/49-detail-station-results.png" width="780" alt="Field example. Each station card reports results at its ground marker."></a>

*Field example. Each station card reports results at its ground marker.*

**Check.** The preview is useful for selection and appearance. Client-specific placement, overlap and terrain behaviour require inspection in the recipient’s Google Earth client.

[↑ Chapter 5](#chapter-05) · [Contents](#contents)

<a name="bm-figures"></a>
### Produce publication figures and section sheets

**Results → Export → Figures** · *Worked example*

Figure exports are reproducible when the quantity, named input, display units, limits and sheets are recorded. A technical figure should retain its full legend and axes after placement in a document.

1. Select the requested contour or relief map and section sheets. Check Surfaces in these figures for each applicable quantity. Read the figure format selector and paper settings.
2. **Preview** a representative section with a long legend or deep borehole. Confirm endpoint direction, horizontal scale and vertical exaggeration. Record any unit override.
3. Write the delivery. Reopen a produced image or PDF outside HV Pro at normal size. Check contour labels, colour-bar endpoints, scale, titles and the full depth column. Keep the companion profile CSV with its sheet.

<a href="images/50-figs.png"><img src="images/50-figs.png" width="644" alt="The Figures page separates requested products from figure targets and formatting."></a>

*The Figures page separates requested products from figure targets and formatting.*

<a href="images/05-detail-depth.png"><img src="images/05-detail-depth.png" width="730" alt="Field example. Depth contours use a 1 ft interval in the report map."></a>

*Field example. Depth contours use a 1 ft interval in the report map.*

**Check.** The worked extraction and export used the same selected section sources. A prior saved image with a similar title is insufficient for a numeric comparison.

[↑ Chapter 5](#chapter-05) · [Contents](#contents)

<a name="bm-cad"></a>
### Deliver tabular and CAD coordinates

**Results → Export → Data files → data coordinates** · *Worked example*

Choose a product based on the downstream operation. A log or scalar table carries records. A section profile carries ordered samples. A surface XYZ contains georeferenced valid nodes. A DXF carries the geometry supported by the selected export item.

1. Select the desired data or CAD row. For a named surface inspect quantity, XY output frame and vertical convention for Z. Check availability before requesting contours, points or other geometry.
2. Specify the horizontal CRS and exact units agreed with the recipient. International foot equals 0.3048 m. US survey foot equals 1200/3937 m. Record which convention the file declares.
3. In the receiving application inspect headers or CAD layer names, extents and a known point. Keep accompanying metadata with the file. Distinguish depth below ground from a survey elevation before drawing a terrain surface.

<a href="images/51-data.png"><img src="images/51-data.png" width="728" alt="Native Data files delivery page. Eligibility depends on the active result catalogue."></a>

*Native Data files delivery page. Eligibility depends on the active result catalogue.*

**Check.** The worked named XYZ contained 2,468 rows, one per finite depth node. Masked nodes were omitted. Its declared coordinate convention was US survey feet.

[↑ Chapter 5](#chapter-05) · [Contents](#contents)

<a name="bm-preview"></a>
### Preview an output and verify its recipient file

**Results → Export → Preview · Map window → Delivery preview** · *Worked example*

Delivery preview helps check what will be written. The product you send has its own format, coordinate conventions and initial display settings.

1. Choose a delivery family. Inspect the preview controls and the current status. A blank page or unavailable item warrants checking the selected family, included rows, source result and georeference.
2. Open the written package independently. The test Earth archive contained a readable KML document, 145 placemarks and 144 point geometries. This checked the geographic content and archive structure.
3. Open the DXF with a CAD reader. The independent audit found 513 model-space entities in one drawing and 43 in the other, with zero audit errors in both. Examine layer visibility and line/text sizing in the recipient application before handoff.

<a href="images/52-preview.png"><img src="images/52-preview.png" width="581" alt="The native delivery preview selector distinguishes the chosen output family and preview mode."></a>

*The native delivery preview selector distinguishes the chosen output family and preview mode.*

**Check.** Checking archive integrity does not establish how Google Earth will declutter labels. The KMZ and DXFs in the example stay with the private case because they contain real locations.

[↑ Chapter 5](#chapter-05) · [Contents](#contents)

<a name="bm-readback"></a>
### Verify a delivery using its numbers

**Export folder → section profile CSV and named-surface XYZ** · *Worked example*

Begin with the exported files from the same delivery you intend to issue. Comparing two copies of a figure cannot detect a wrong coordinate transform or a wrong source grid.

1. Open the section CSV independently. Inspect the units in the headings and verify 200 profile samples. Its metric chainage runs from 0 to 216.50794 m. Convert the foot-valued profile columns using the international foot.
2. Compare ground, depth and bedrock elevation with the saved profile at each sample. Retain missing values. For the XYZ, transform valid grid coordinates into the declared output CRS and convert the Z values according to the writer’s metadata.
3. Compare row counts, coordinate values and ordering or matched coordinates at the precision of the writer. Archive the producing surface identity and the output metadata with the review.

<a href="images/44-field-section.png"><img src="images/44-field-section.png" width="900" alt="The reader figure uses local distances and metric elevations. The checked delivery uses its own declared units."></a>

*The reader figure uses local distances and metric elevations. The checked delivery uses its own declared units.*

**Check.** All 200 section samples agreed at writer precision. All 2,468 XYZ rows matched the transformed source grid. The largest coordinate or value discrepancy was below 0.00051 survey foot.

[↑ Chapter 5](#chapter-05) · [Contents](#contents)

<a name="bm-trouble"></a>
### Read the finished depth map and trace discrepancies

**Results → Export → Google Earth** · *Control reference*

Compare the finished map with the selected numerical surface. This field-report plate shows modeled depth to bedrock over aerial imagery.

1. Read the legend in feet. Lines are 1 ft apart in depth. Closely spaced lines show a steeper change over distance. Beyond the colour fill, the map shows aerial imagery only.
2. If a value is missing, trace it back through the surface mask, source collection, peak and effective Vs. For a section, also check the profile location and its surface pair.
3. If an export differs from the working map, compare surface identity, units, contour interval and layer visibility. Reopen the written package to check its opening view.

<a href="images/53-report-depth.png"><img src="images/53-report-depth.png" width="900" alt="Finished depth-to-bedrock map from the field report. Its original legend, contour labels, north arrow and Google Earth imagery are retained."></a>

*Finished depth-to-bedrock map from the field report. Its original legend, contour labels, north arrow and Google Earth imagery are retained. Imagery © 2026 Airbus via Google Earth.*

**Check.** Record the collection, named surface, section source pair if applicable, and export run. These identify the inputs and presentation to reproduce.

[↑ Chapter 5](#chapter-05) · [Contents](#contents) · [Download PDF](pdf/HV-Bedrock-Mapping-Operator-Guide.pdf?raw=true) · [HV_Pro tutorials](../README.md) · [All software](../../README.md)
