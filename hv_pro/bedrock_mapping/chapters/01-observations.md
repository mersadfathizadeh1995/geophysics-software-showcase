<a name="chapter"></a>
# 01 · Project and observations

*HV_Pro › Bedrock Mapping · Print pp. 4–15*

[← Bedrock Mapping](../README.md) · [Contents](../README.md#contents) · [Boundaries, depths and point collections →](02-collections.md)

Identify the project map, coordinate reference, station peaks, logged contacts and ground observations.

| Item | What to inspect |
| --- | --- |
| Station | Location, peak frequency and effective Vs |
| Borehole | Collar, intervals and encounter status |
| Ground | Elevation observation and vertical reference |

<a href="../images/06-report-survey.png"><img src="../images/06-report-survey.png" width="900" alt="Survey geometry. Station and borehole symbols identify the sampled locations."></a>

*Survey geometry. Station and borehole symbols identify the sampled locations. Imagery © 2026 Airbus via Google Earth.*

### In this chapter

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

<a name="bm-open"></a>
## Open the mapping workspace

**HV Hub → Open project → Bedrock Mapping** · *Worked example*

The Hub associates recordings, station results and mapping work with a project. Begin with a teaching copy of the entire project folder so that its database and saved map travel together.

1. Open the project’s .hvpro file in HV Hub. Select Bedrock Mapping and inspect the project summary before choosing **Open Bedrock Mapping**.
2. In the main Mapping window, identify the map identifier at the upper right. A project can contain more than one map. A familiar project title alone does not identify the model.
3. To reopen from inside Mapping, use File → **Open Project** and select the project folder. Revisit Model → Interpolation and compare the saved surface names with those recorded at close.

<a href="../images/07-hub.png"><img src="../images/07-hub.png" width="580" alt="The Hub module selector and Open Bedrock Mapping button identify the entry point for the selected project."></a>

*The Hub module selector and Open Bedrock Mapping button identify the entry point for the selected project.*

**Check.** The teaching snapshot reopened with four saved surfaces before the worked example was added. An empty new map will have a different inventory.

[↑ Chapter 1](#chapter) · [All procedures](../README.md#contents)

<a name="bm-shell"></a>
## Locate the controls, results and log

**Main window → Data · Model · Results** · *Worked example*

Data holds observations. Model turns eligible observations into collections, surfaces and sampled sections. Results manages their presentation and delivery. Keep the separate Map window available for spatial inspection.

1. Select a stage in the top row, then a page in the row beneath it. The left controls act on the table or item selected in the main area.
2. Read the Log at the bottom when an operation finishes or a button remains unavailable. Expand it for details and collapse it to recover vertical space.
3. Use View → Show Map Window to restore a hidden Map. Its Layers and **Properties** panels act on the highlighted map item. Return to Results → Layers for shared definitions and their editing scope.

<a href="../images/08-shell.png"><img src="../images/08-shell.png" width="900" alt="The populated Results workspace locates stage navigation, page tabs, controls, the result area and the lower log."></a>

*The populated Results workspace locates stage navigation, page tabs, controls, the result area and the lower log.*

**Check.** On a small display, a collapsed pane can make a control appear missing. Check the View menu and the pane dividers before reopening the project.

[↑ Chapter 1](#chapter) · [All procedures](../README.md#contents)

<a name="bm-save"></a>
## Save edits and identify derived results

**File → Save Now · Update all** · *Control reference*

A source edit, a stored calculation, a saved surface and an exported package have different lifetimes. Keep the source collection and surface name in your notes before revising a model.

1. Use Save Now after a deliberate edit. Close and reopen the same map to check the persistent value or saved result.
2. After changing a peak, velocity or coordinate, check the current depth and inspect the affected collection. Verify the dependencies and requested actions in **Update all** before running the update.
3. Name an alternative surface separately when you want to compare it with an earlier build. Inspect its input, method and mask after saving. A previously written export still describes its original run.

<a href="../images/09-file.png"><img src="../images/09-file.png" width="570" alt="The application lists Save Now, Re-create the model and Start over as distinct commands. Availability depends on project state."></a>

*The application lists Save Now, Re-create the model and Start over as distinct commands. Availability depends on project state.*

**Check.** Start over and dependency-aware removal need a different decision from Save Now. Practise them only on a disposable copy after reviewing the scope displayed by the app.

[↑ Chapter 1](#chapter) · [All procedures](../README.md#contents)

<a name="bm-site"></a>
## Establish the coordinate and unit references

**Data → Site · Options → Units** · *Control reference*

A horizontal location, a ground elevation and a depth below ground describe different things. Establish their coordinate system, vertical reference and units before combining observations.

1. Inspect the site and input inventory. Identify geographic longitude/latitude versus projected easting/northing and the declared source CRS. A local Cartesian project can be valid without an online basemap.
2. Open Options → Units and read the project display units. On import, declare each file’s actual units. Selecting feet for display cannot repair a length imported with the wrong source unit.
3. For a surface difference, record whether the two inputs share a vertical reference. If absolute collar elevation is unknown, keep that value missing. A valid depth measurement can still exist.

<a href="../images/10-site.png"><img src="../images/10-site.png" width="580" alt="Unit preferences are accessible from Options. Export units and delivery coordinates are chosen separately in Results."></a>

*Unit preferences are accessible from Options. Export units and delivery coordinates are chosen separately in Results.*

**Check.** Inspect two positions and a known magnitude. A transposed latitude/longitude pair or an unconverted foot can produce plausible numbers at the wrong location.

[↑ Chapter 1](#chapter) · [All procedures](../README.md#contents)

<a name="bm-horizon"></a>
## Set up an interpreted horizon

**Data → Site → Horizons** · *Control reference*

A horizon identifies an interpreted interface. A station may supply candidates for several interfaces. Decide which one you intend to map before pooling peaks.

1. Inspect the site’s horizon list. Select the relevant entry and check its name and colour. Use Add horizon only when the interpretation actually distinguishes another interface.
2. In Stations and HVSR depths, inspect which peak or estimate is assigned to the target. An excluded or different-horizon estimate may still be present for reference.
3. Review the point collection’s horizon rule and number of eligible records. If many records disappear, inspect one example from the source through its effective horizon before changing any measurements.

<a href="../images/11-horizon.png"><img src="../images/11-horizon.png" width="580" alt="The Site page manages horizon names and colours independently of map-layer visibility."></a>

*The Site page manages horizon names and colours independently of map-layer visibility.*

**Check.** An apparent missing point can be a valid exclusion. Read the recorded reason before selecting a different peak merely to increase coverage.

[↑ Chapter 1](#chapter) · [All procedures](../README.md#contents)

<a name="bm-stations"></a>
## Inspect stations, peaks and assigned velocity

**Data → Stations → station details** · *Control reference*

The selected row identifies the station under inspection. A station may have several peaks. Each peak can describe a different impedance contrast and can carry a different effective velocity.

1. Choose a station. Expand its details and compare the peak frequency, horizon or role, and assigned Vs with the station summary. Verify the intended peak before editing.
2. In the editable velocity cell for that peak, enter the effective Vs of the material above the interpreted interface. Use the cell’s displayed unit. For a multirow operation, inspect the selected rows and the scope first.
3. Check the resulting value in the peak detail and revisit Model → HVSR depths. Check the link to the Analysis result before changing a field supplied by Analysis or importing independent observations.

<a href="../images/12-station.png"><img src="../images/12-station.png" width="580" alt="The Stations controls identify the import and link workflow. Station identifiers and coordinates are omitted from this detail."></a>

*The Stations controls identify the import and link workflow. Station identifiers and coordinates are omitted from this detail.*

**Check.** If a Vs profile is hidden, enable Vs Profile in the detail header. Distinguish an interval measurement from a travel-time average above an interface, even when both use m/s.

[↑ Chapter 1](#chapter) · [All procedures](../README.md#contents)

<a name="bm-holes"></a>
## Import boreholes and read their contacts

**Data → Boreholes → Import** · *Control reference*

Borehole logs can supply independently observed contacts, ground elevations and layer information. Keep bottom-of-hole depth, refusal and interpreted top of rock distinct.

1. Open Import. Choose a single log or the folder route appropriate to the source. Get template provides a starting file. Review mappings, units, borehole identifiers and the coordinate reference.
2. In the inventory, check total drilled depth, collar elevation, bedrock depth and encounter status. Expand the selected borehole’s details and compare the layer intervals with the contact.
3. If the borehole ended without reaching rock, retain that status. It can support a lower-bound check. Treat refusal as a bedrock contact only when the field interpretation supports it.

<a href="../images/13-holes.png"><img src="../images/13-holes.png" width="580" alt="The borehole import menu provides single-log, folder and template routes."></a>

*The borehole import menu provides single-log, folder and template routes.*

**Check.** A valid collar plus contact depth can give contact elevation. Depth alone cannot establish an absolute elevation. Reopen the selected log to verify both fields independently.

[↑ Chapter 1](#chapter) · [All procedures](../README.md#contents)

<a name="bm-nested"></a>
## Work with a station or borehole’s nested table

**Data → Stations or Boreholes → expand details** · *Control reference*

Each details section belongs to the selected parent. Peak rows and depth intervals are repeatable observations. A scalar property that describes one whole borehole belongs at the borehole level.

1. Select one parent and expand its details. In Stations inspect the peaks table and the Vs Profile tab. In Boreholes compare Summary, layer records and the available profile view.
2. Read the column header before editing. A velocity assigned to a peak describes the overburden for that interface. A velocity assigned to a profile interval describes the material within that interval.
3. When using a worksheet calculation, retain the target parent and output unit. Verify the first interval, a crossing interval and the final depth manually. Collapse details to return space to the main table.

<a href="../images/14-nested.png"><img src="../images/14-nested.png" width="580" alt="The station table records one row per peak. The borehole table records one row per drilled interval. Both crops include their complete row sets for these examples."></a>

*The station table records one row per peak. The borehole table records one row per drilled interval. Both crops include their complete row sets for these examples.*

**Check.** A travel-time average above the first layer’s top is undefined. One average to rock is a single value per borehole. A running average to each layer top produces a different value per eligible row.

[↑ Chapter 1](#chapter) · [All procedures](../README.md#contents)

<a name="bm-workbook"></a>
## Calculate a velocity from layered records

**Tools → Calculations → New** · *Control reference*

Choose the output by the question it answers. An average to rock gives one result per borehole. A running average gives one result per ordered interval.

1. Create a calculation workbook for the teaching map or open its saved workbook. Use Open read-only to inspect a previous calculation. New offers blank group summaries, running calculations and velocity templates.
2. Choose Vs above contact / target for a single contact value, Vs above each layer for a value at the top of every layer, or Vs through each layer for a value at each layer base. Select the applicable parents, ordering and physical inputs.
3. Hand-check two intervals. For 2 m at 180 m/s followed by 3 m at 300 m/s, the average above the second layer is 180 m/s. Through both layers it is 5/(2/180 + 3/300) = 236.84 m/s. **Refresh** inputs and recalculate after a profile change, then save the calculation.

<a href="../images/15-workbook.png"><img src="../images/15-workbook.png" width="900" alt="The native Calculations window offers workbook creation, saved and read-only access, input refresh and save."></a>

*The native Calculations window offers workbook creation, saved and read-only access, input refresh and save.*

**Check.** The numeric example is an illustrative hand calculation. Check the actual workbook for zero or missing thickness, missing velocity, the position of the contact and the selected parent before using its results in a collection.

[↑ Chapter 1](#chapter) · [All procedures](../README.md#contents)

<a name="bm-known"></a>
## Review a tabular import before accepting it

**Data → Known bedrock → Import → CSV** · *Worked example*

Use known points for discrete observations with a defined quantity. Review the coordinate columns and depth or elevation columns explicitly. Preserve a reference to the measurement.

1. In a disposable map import two example rows with depths of 10 and 12 international feet. Map the identifier, location and measured value and specify the incoming units.
2. Examine the preview. **Cancel** once and confirm the table count did not change. Repeat the same mapping and accept the two rows.
3. Switch to metres and reopen the map. Compare the values with 10 × 0.3048 and 12 × 0.3048. Display rounding gives 3.05 and 3.66 m.

<a href="../images/16-import.png"><img src="../images/16-import.png" width="900" alt="Native import review for the practice file. The mapping and unit declaration precede insertion."></a>

*Native import review for the practice file. The mapping and unit declaration precede insertion.*

**Check.** This acquisition test used a small synthetic file. Both rows survived reopen. A zero or blank cell should be resolved from source information before fitting.

[↑ Chapter 1](#chapter) · [All procedures](../README.md#contents)

<a name="bm-ground"></a>
## Add ground observations and inspect coverage

**Data → Surface · Model → Point collections** · *Control reference*

An imported terrain file is a source of observations. A saved ground collection identifies the usable rows. A ground-elevation surface is a subsequent interpolation result.

1. Add or replace the elevation dataset on Data → Surface. Check source unit, CRS, imported point count and any rejected rows in the log.
2. In Point collections, inspect the eligible elevation sources. Use measured station elevations or borehole collars only when they have the intended vertical basis.
3. Review the saved collection and create the ground surface in Interpolation. Use its name when deriving rock elevation or drawing a section.

<a href="../images/17-ground.png"><img src="../images/17-ground.png" width="582" alt="The Surface controls manage the imported data; the named grid is created later in Model."></a>

*The Surface controls manage the imported data; the named grid is created later in Model.*

**Check.** Removing a source affects more than hiding points on the map. Read the dependency summary before removing it. Inspect related collections and surfaces afterward.

[↑ Chapter 1](#chapter) · [All procedures](../README.md#contents)

---

[← Bedrock Mapping](../README.md) · [Contents](../README.md#contents) · [Boundaries, depths and point collections →](02-collections.md)

[Read PDF](../pdf/HV-Bedrock-Mapping-Operator-Guide.pdf) · [Download PDF (51 pages)](../pdf/HV-Bedrock-Mapping-Operator-Guide.pdf?raw=true)
