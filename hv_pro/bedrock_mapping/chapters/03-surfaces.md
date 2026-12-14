<a name="chapter"></a>
# 03 · Interpolation, extraction and quality control

*HV_Pro › Bedrock Mapping · Print pp. 23–31*

[← Boundaries, depths and point collections](02-collections.md) · [Contents](../README.md#contents) · [Maps, logs and cross-sections →](04-maps-sections.md)

Keep input identity, grid domain, quantity and mask visible from preflight through point sampling and validation.

| Item | What to inspect |
| --- | --- |
| Grid | 65 × 65 nodes · 2,468 valid |
| Held-out predictions | 143 of 143 finite |
| Mean absolute error | 0.642 m |

<a href="../images/25-report-ground.png"><img src="../images/25-report-ground.png" width="900" alt="Ground elevation. The colour fill represents the ground surface within its modeled footprint."></a>

*Ground elevation. The colour fill represents the ground surface within its modeled footprint. Imagery © 2026 Airbus via Google Earth.*

### In this chapter

- [Configure an interpolation and inspect preflight](#bm-interp)
- [Inspect dependencies before updating or deleting](#bm-update)
- [Compare a saved model with a new build](#bm-method)
- [Read the grid limit and the valid footprint](#bm-mask)
- [Sample a surface at pasted locations](#bm-extract)
- [Derive a second physical quantity](#bm-difference)
- [Evaluate held-out predictions](#bm-qc)
- [Distinguish point checks from drilled lower bounds](#bm-checks)

<a name="bm-interp"></a>
## Configure an interpolation and inspect preflight

**Model → Interpolation → Interpolate** · *Worked example*

Select an input collection and a quantity before adjusting grid resolution. A chosen depth quantity will produce positive-down values. A grid of elevations requires an appropriate elevation basis.

1. Select Worked observations in the saved collection table. Choose bedrock depth and IDW (inverse distance weighting), power 2. Enter a distinctive surface name. For this example generate the depth surface alone.
2. Set the extent from inputs, a 10% margin, 65 nodes per axis and a data-hull mask. Inspect input count, CRS, quantity and method in preflight. Resolve each blocking condition before building.
3. Choose Build and wait for the named result to appear in Saved surfaces. Re-select it and inspect the stored recipe, valid cells and support. A green completion state describes computation, not predictive accuracy.

<a href="../images/26-build.png"><img src="../images/26-build.png" width="580" alt="Native Interpolation controls immediately before a second GUI build on the isolated copy."></a>

*Native Interpolation controls immediately before a second GUI build on the isolated copy.*

**Check.** The example produced 65 × 65 nodes with approximate east and north spacing of 7.42 and 7.22 m. Node count controls sampling density. It cannot improve measurement coverage.

[↑ Chapter 3](#chapter) · [All procedures](../README.md#contents)

<a name="bm-update"></a>
## Inspect dependencies before updating or deleting

**Model → Interpolation → Saved surfaces → Used by** · *Control reference*

A stored result can be a source for a difference, section or delivery. The safest edit is one whose scope you can name before applying it.

1. Select the specific result in Saved surfaces. Inspect its quantity and input collection. Choose Used by to see recorded dependencies before changing or deleting it.
2. If a section uses that result, select the replacement source in Model → Sections, or retain the original result if comparison is the goal. Recompute the affected derived item and inspect the new source pair.
3. If Delete is unavailable, read the dependency or state message. Remove only an unwanted reference or resolve the dependent result through its owner. Avoid deleting files behind the app.

<a href="../images/27-manage.png"><img src="../images/27-manage.png" width="613" alt="The saved-surface toolbar groups Show on Map, Rename, Used by and Delete around the selected result."></a>

*The saved-surface toolbar groups Show on Map, Rename, Used by and Delete around the selected result.*

**Check.** A visibility change is reversible in the layer tree and has no reason to invalidate a scientific surface. Deleting a source has a different scope.

[↑ Chapter 3](#chapter) · [All procedures](../README.md#contents)

<a name="bm-method"></a>
## Compare a saved model with a new build

**Model → Interpolation → Saved surfaces** · *Worked example*

Compare the same quantity using a common coordinate frame, map extent and colour scale. Record each collection, mask and grid size alongside its method.

1. Select the saved RBF surface and inspect its recipe. This depth result used thin-plate RBF, zero smoothing and 64 neighbours on a 200 × 200 grid.
2. Compare it with the fresh IDW surface. The saved RBF had 40,000 finite nodes, spanning 0.54–4.63 m. The new hull-clipped IDW had 2,468 finite nodes spanning 0.86–4.28 m.
3. To compare algorithms scientifically, repeat with identical source rows, grid and mask. For kriging, review variogram and neighbourhood settings and method diagnostics. Review cross-validation alongside the image.

<a href="../images/28-field-compare.png"><img src="../images/28-field-compare.png" width="900" alt="Two real stored depth grids on common axes and colour limits. Blank space identifies missing support."></a>

*Two real stored depth grids on common axes and colour limits. Blank space identifies missing support.*

**Check.** This comparison also changes one observation, grid resolution and clipping. Differences near the edge cannot be attributed to the choice of interpolation algorithm alone.

[↑ Chapter 3](#chapter) · [All procedures](../README.md#contents)

<a name="bm-mask"></a>
## Read the grid limit and the valid footprint

**Model → Interpolation → grid domain and clipping** · *Worked example*

The rectangle shows where the app attempted predictions. The mask shows which predictions were retained. The displayed boundary of colour can be much smaller than the requested extent.

1. Inspect the input spread and choose an extent before applying a mask. For a polygon clip, check the selected boundary. For a hull, check the actual contributing points.
2. Compare total and finite node counts. In this example 1,757 of 4,225 nodes had no retained value. Inspect an interior point and a second point outside the grid.
3. If a margin appears ineffective, determine whether the rectangle grew while the valid footprint stayed fixed. Inspect support and extrapolation risk before removing any mask.

<a href="../images/29-field-depth-plan.png"><img src="../images/29-field-depth-plan.png" width="900" alt="The worked IDW model in local metres. Observation positions show the relationship between sampling geometry and the retained footprint."></a>

*The worked IDW model in local metres. Observation positions show the relationship between sampling geometry and the retained footprint.*

**Check.** A missing point value is not a computed zero. Preserve it in maps, sections, exports and downstream arithmetic.

[↑ Chapter 3](#chapter) · [All procedures](../README.md#contents)

<a name="bm-extract"></a>
## Sample a surface at pasted locations

**Model → Interpolation → Sample surfaces** · *Worked example*

Point sampling returns values from a named saved surface at requested positions. It does not modify the receiving station, borehole or source collection.

1. Select the desired surface in the inventory and open the sampling tool. Check the input coordinate frame, axis order and unit. Copy one identifier and one pair of coordinates per row into the worksheet.
2. **Run** the extraction. Compare the output heading, unit and row status with the selected quantity. Test one known interior node and a position outside the grid before sampling the full table.
3. Copy the output cells with their identifiers. In the destination verify row order and check the first and last matches. For a borehole collar use a ground-elevation grid. For peak Vs use a compatible velocity grid.

<a href="../images/30-sampleout.png"><img src="../images/30-sampleout.png" width="900" alt="The actual metric worksheet shows one valid interior sample and one unavailable exterior sample."></a>

*The actual metric worksheet shows one valid interior sample and one unavailable exterior sample.*

**Check.** With project display set to feet, the interior cell showed 7.6469652 while its visible heading still began “Value (m)”. Switching Options → Units to metres gave 2.330795, matching the stored grid. For this version, switch to metres and check a known depth before copying values. The distant point returned outside_extent.

[↑ Chapter 3](#chapter) · [All procedures](../README.md#contents)

<a name="bm-difference"></a>
## Derive a second physical quantity

**Model → Interpolation → Surface difference** · *Worked example*

Use subtraction only where it has a physical interpretation. For compatible absolute vertical references, ground elevation minus bedrock elevation gives positive-down depth. Ground elevation minus positive-down depth gives bedrock elevation.

1. Select the upper and lower inputs in the intended order. Confirm names, quantities and vertical reference. A ground model and a collar elevation from an unrelated datum cannot be subtracted directly.
2. Inspect target grid, overlap and clipping. Where either source is missing, the derived value should remain missing. Different resolutions can require resampling.
3. Name the result with quantity and inputs, build it, then read a common location in both source surfaces and the derived result. Record the reference assumption if it is local.

<a href="../images/31-difference.png"><img src="../images/31-difference.png" width="580" alt="The surface-difference tool exposes two input selectors and a target-grid choice."></a>

*The surface-difference tool exposes two input selectors and a target-grid choice.*

**Check.** A fresh subtraction of the saved ground and rock elevations produced a bedrock-depth surface. Its recorded basis explicitly treated two undeclared vertical datums as equal. That assumption needs field confirmation before external use.

[↑ Chapter 3](#chapter) · [All procedures](../README.md#contents)

<a name="bm-qc"></a>
## Evaluate held-out predictions

**Model → QC → Cross-validation** · *Worked example*

A map that looks smooth may still predict poorly between observations. Cross-validation removes a contributor group for prediction before calculating an error against its measured or estimated value.

1. Select the worked IDW depth result. **Run** cross-validation and inspect how coincident or related contributors are grouped. Report the number successfully evaluated as well as the total.
2. Read observed, predicted and signed residual side by side. One observed depth was 1.52385 m and its held-out prediction 1.92871 m. Predicted minus observed was +0.40486 m.
3. Inspect the error distribution and large residuals. Compare them with input uncertainty, spatial gaps and the practical depth scale. Change one modeling decision at a time for any further comparison.

<a href="../images/32-field-qc.png"><img src="../images/32-field-qc.png" width="900" alt="Held-out predicted versus observed depths and their signed residuals. A point above the diagonal is a depth overestimate."></a>

*Held-out predicted versus observed depths and their signed residuals. A point above the diagonal is a depth overestimate.*

**Check.** All 143 groups in this run yielded predictions. RMSE was 0.761 m and MAE 0.642 m. These scores assess agreement with the contributing type of observation, not independent rock-depth truth.

[↑ Chapter 3](#chapter) · [All procedures](../README.md#contents)

<a name="bm-checks"></a>
## Distinguish point checks from drilled lower bounds

**Model → QC → Hard-point checks · Minimum depths** · *Control reference*

Different observations test different hypotheses. A measured top of rock can test a predicted depth directly. A borehole ending in soil supplies only a lower bound.

1. In Hard-point checks identify an independent observation and confirm its source was excluded from fitting. Match location, units and quantity before interpreting the signed error.
2. In Minimum depths choose the appropriate evidence. Compare a predicted rock depth with the known drilled minimum. A prediction shallower than that minimum can violate the bound. A deeper prediction is compatible but does not prove the interface.
3. Report unavailable rows separately. Inspect horizontal coverage, vertical reference and contact status before explaining a blank result or rerunning.

<a href="../images/33-qc.png"><img src="../images/33-qc.png" width="697" alt="Native QC tabs distinguish residual validation, held-out observations and minimum depths."></a>

*Native QC tabs distinguish residual validation, held-out observations and minimum depths.*

**Check.** The worked check in the Sections chapter uses one on-line rock contact outside the HVSR-only fit. Its local discrepancy and the cross-validation summary answer different questions.

[↑ Chapter 3](#chapter) · [All procedures](../README.md#contents)

---

[← Boundaries, depths and point collections](02-collections.md) · [Contents](../README.md#contents) · [Maps, logs and cross-sections →](04-maps-sections.md)

[Read PDF](../pdf/HV-Bedrock-Mapping-Operator-Guide.pdf) · [Download PDF (51 pages)](../pdf/HV-Bedrock-Mapping-Operator-Guide.pdf?raw=true)
