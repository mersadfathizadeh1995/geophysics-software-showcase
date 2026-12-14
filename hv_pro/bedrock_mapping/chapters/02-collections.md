<a name="chapter"></a>
# 02 · Boundaries, depths and point collections

*HV_Pro › Bedrock Mapping · Print pp. 16–22*

[← Project and observations](01-observations.md) · [Contents](../README.md#contents) · [Interpolation, extraction and quality control →](03-surfaces.md)

Define the interface and decide which measurement at each location is eligible for the target quantity.

| Item | What to inspect |
| --- | --- |
| Depth example | 252.4 m/s at 41.40837 Hz → 1.52385 m |
| Source collection | 144 included of 171 captured rows |
| Worked collection | 143 included of 171 captured rows |

<a href="../images/18-report-velocity.png"><img src="../images/18-report-velocity.png" width="900" alt="Interpolated shear-wave velocity. Read the velocity scale before comparing this map with depth or elevation."></a>

*Interpolated shear-wave velocity. Read the velocity scale before comparing this map with depth or elevation. Imagery © 2026 Airbus via Google Earth.*

### In this chapter

- [Define the footprint and select a clipping boundary](#bm-boundary)
- [Calculate peak-based depth and check the arithmetic](#bm-depth)
- [Compare depth methods and calibrate with boreholes](#bm-calibrate)
- [Choose a preset or define a quantity](#bm-points)
- [Review, save and verify a collection](#bm-review)
- [Collect and transfer a scalar such as Vs](#bm-scalar)

<a name="bm-boundary"></a>
## Define the footprint and select a clipping boundary

**Model → Boundary → Draw · Derive** · *Control reference*

A boundary is a saved geometry. The active geometry under inspection and the geometry assigned to clip a grid serve different purposes.

1. Use Draw to define a polygon, rectangle or circle on the working map. Complete the drawing and inspect its shape or vertices. Name it for the area it represents.
2. Derive can start from available geometry such as a point hull or the extent of an existing grid. Inspect that boundary against the inputs before adopting it. Some derivations require a computed surface.
3. In the interpolation controls set the grid extent and clipping rules separately. If a boundary is selected for clipping, confirm its identity in the preflight summary.

<a href="../images/19-boundary.png"><img src="../images/19-boundary.png" width="580" alt="Native Draw and Derive menus. Disabled commands indicate that their required input is unavailable in this state."></a>

*Native Draw and Derive menus. Disabled commands indicate that their required input is unavailable in this state.*

**Check.** Extent supplies the rectangular grid coordinates. Clipping determines where its nodes may carry values. Increasing a rectangle’s margin will not extend coverage beyond a retained hull mask.

[↑ Chapter 2](#chapter) · [All procedures](../README.md#contents)

<a name="bm-depth"></a>
## Calculate peak-based depth and check the arithmetic

**Model → HVSR depths → method and peak table** · *Worked example*

With the quarter-wavelength method, estimated depth H = Vs/(4f₀). Here Vs is an effective shear-wave velocity in m/s and f₀ is the interpreted frequency in Hz. The result is depth below ground in metres.

1. Select the target horizon and applicable peak rows. Identify the source of Vs and the enabled method. Inspect unavailable and wrong-horizon rows separately.
2. **Run** the depth calculation. Compare one row with a hand calculation. In this edition a checked peak used 41.40837 Hz and 252.4 m/s, giving 1.524 m after rounding.
3. Read the method and uncertainty beside the estimate. Use the calculated depth only if the peak is scientifically appropriate. A plausible value alone does not identify bedrock.

<a href="../images/20-depth.png"><img src="../images/20-depth.png" width="580" alt="The method controls identify which transformation generates the depths. The nested peak records preserve the source observation."></a>

*The method controls identify which transformation generates the depths. The nested peak records preserve the source observation.*

**Check.** The computed depth for the worked arithmetic example was 1.52385 m. Do not substitute a site-wide average velocity without documenting that assumption.

[↑ Chapter 2](#chapter) · [All procedures](../README.md#contents)

<a name="bm-calibrate"></a>
## Compare depth methods and calibrate with boreholes

**Model → HVSR depths → Evaluate → Compare or Calibrate** · *Control reference*

A published frequency–depth relation carries assumptions from its calibration site. Before adopting an alternative, inspect its eligible targets and evidence in the depth workbench.

1. Select the target estimates. In Compare, add candidate methods, select a preset or coefficients and preview the comparison. Read differences in predicted depth for the same peaks. A preview lets you inspect a candidate before adoption.
2. In Calibrate, choose the relation, such as a power law or effective Vs. Set a spatial pairing radius in metres and select the training peaks and boreholes. Check that each pair represents the same interface.
3. Inspect the training pairs and preview the fit. Keep independent contacts aside for a check. Adopt the selected relation only for the intended targets, then inspect their updated estimates.

<a href="../images/21-calibration.png"><img src="../images/21-calibration.png" width="580" alt="Comparison offers multiple candidate relations. Calibration separately sets the fit relation and pairing radius."></a>

*Comparison offers multiple candidate relations. Calibration separately sets the fit relation and pairing radius.*

**Check.** A large radius can match measurements across a geological change. A small training residual alone cannot validate a fit. The field IDW exercise used its original quarter-wavelength estimates.

[↑ Chapter 2](#chapter) · [All procedures](../README.md#contents)

<a name="bm-points"></a>
## Choose a preset or define a quantity

**Model → Point collections → New** · *Control reference*

A collection is a saved selection of geolocated values with a single physical interpretation. Begin with what one row should represent, then choose a source and aggregation rule that actually produce it.

1. Use a physical preset for ground observations or bedrock observations when its source rules match the task. Inspect the source counts and requested output quantity before capturing the rows.
2. Under Sources, select the contributing table. Under Features, inspect the value and unit. For a scalar such as Vs, specify which peak or log interval supplies it. The worked source inventory contained 58,788 elevation-file rows, 147 station records and 27 boreholes before filtering.
3. Review source and Use filters, the point details and co-located locations. Several measurements at one coordinate can remain distinct in the collection. Inspect the interpolation preflight to see how they enter the fit.

<a href="../images/22-collections.png"><img src="../images/22-collections.png" width="580" alt="The collection menu provides Edit, Duplicate, Rename and Delete for the selected saved definition."></a>

*The collection menu provides Edit, Duplicate, Rename and Delete for the selected saved definition.*

**Check.** Combining 12 valid Vs values with a table containing 144 candidates does not create 144 measurements. Inspect the effective included count.

[↑ Chapter 2](#chapter) · [All procedures](../README.md#contents)

<a name="bm-review"></a>
## Review, save and verify a collection

**Model → Point collections → saved collections and captured rows** · *Worked example*

Review the list before fitting. The count of rows captured, the count enabled for use and the eventual count admitted by the interpolation method can differ.

1. Duplicate the source bedrock collection and give the copy a distinct name. Retain its observation type, source identities and selection rules.
2. Change one included row for a documented reason. Review the candidate and included counts. Save the collection, select a different row in the inventory, then reopen the saved selection.
3. In Interpolation select this named collection. Confirm the preflight agrees with the reviewed selection and inspect exclusions such as invalid locations or coincident inputs.

<a href="../images/23-draft.png"><img src="../images/23-draft.png" width="724" alt="The saved-collection actions are distinct from checking an observation for scientific use."></a>

*The saved-collection actions are distinct from checking an observation for scientific use.*

**Check.** The original had 144 included of 171 rows. The worked collection retained 143 of 171. Only HVSR observations were included in the new fit. Its borehole comparison is therefore meaningful as a separate observation.

[↑ Chapter 2](#chapter) · [All procedures](../README.md#contents)

<a name="bm-scalar"></a>
## Collect and transfer a scalar such as Vs

**Model → Point collections → Interpolation → Sample surfaces** · *Control reference*

Before interpolating a velocity, describe the measurement. Layer Vs, an average above a contact and Vs30 should have separate collection definitions.

1. Choose a consistent source field for each eligible borehole or station. For a layered vertical profile extending to depth H, a travel-time average is H divided by the sum of hᵢ/Vsᵢ over the included thickness. Truncate a crossing layer at H. Require positive velocities and complete coverage.
2. Review the calculated or measured field and its unit in the parent or nested dataset. Save the quantity-aware collection, build a velocity surface and check where it has support.
3. In Sample surfaces paste the receiving station locations, preserving their identifiers and coordinate order. Copy results back to the corresponding editable Vs cells only after matching station and intended peak.

<a href="../images/24-sampling.png"><img src="../images/24-sampling.png" width="900" alt="The sampling controls act on a selected surface; extraction can return velocity just as it can return depth or elevation."></a>

*The sampling controls act on a selected surface; extraction can return velocity just as it can return depth or elevation.*

**Check.** The saved example velocity grid ranged from 190.46 to 316.69 m/s. A sampled value is an estimate. Preserve the distinction from a measured downhole velocity in subsequent depth calculations.

[↑ Chapter 2](#chapter) · [All procedures](../README.md#contents)

---

[← Project and observations](01-observations.md) · [Contents](../README.md#contents) · [Interpolation, extraction and quality control →](03-surfaces.md)

[Read PDF](../pdf/HV-Bedrock-Mapping-Operator-Guide.pdf) · [Download PDF (51 pages)](../pdf/HV-Bedrock-Mapping-Operator-Guide.pdf?raw=true)
