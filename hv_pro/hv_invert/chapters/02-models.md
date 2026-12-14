<a name="chapter"></a>
# 02 · Bounds and model assumptions

*HV_Pro › HV Invert · Print pp. 12–21*

[← Project and observations](01-observations.md) · [Contents](../README.md#contents) · [Inversion and monitoring →](03-inversion.md)

Choose a target observation first. Explore the four depth scenarios or define a layered model. Inspect the generated bounds before copying any constraints to inversion.

### In this chapter

- [Review the four starting depth scenarios](#bounds-four-scenarios)
- [Build or revise a layered setup](#bounds-custom-layered)
- [Add different structural assumptions](#bounds-structural-alternatives)
- [Load or enter known shallow Vs layers](#bounds-known-vs-profile)
- [Constrain parameterization and inspect effective limits](#bounds-search-constraints)
- [Use a supplied Param Studio document](#bounds-import-parameterization)
- [Create, review and apply a Param Studio setup](#bounds-author-parameterization)
- [Use supplied bounds JSON](#bounds-import-json)
- [Set inversion acceptance and scoring rules](#bounds-scored-constraints)
- [Prepare checked setups and sample their feasible starting models](#bounds-prepare-preview)

<a name="bounds-four-scenarios"></a>
## Review the four starting depth scenarios

**Bounds → Model setups → Definition. More → Review data…**

The four starting scenarios express alternative depth and velocity assumptions. A single H/V peak can admit several combinations of thickness and velocity.

1. Select Shallow, Medium Shallow, Medium Deep and Deep in the Model setups table. Read the definition and depth basis for each row.
2. Compare the assumed average Vs ranges and resulting depth limits. Where a peak-based estimate is used, its basis is approximately H = average Vs / (4 f₀).
3. For the worked inversion, edit Shallow to two soil layers above a half-space and keep the peak-based depth estimate. Check only Shallow. A highlighted row alone selects it for inspection.

<a href="../images/10-bounds-four-scenarios.png"><img src="../images/10-bounds-four-scenarios.png" width="900" alt="Review the four starting depth scenarios. The catalogue identifies the checked setup. In the structural source picker, the same four scenarios have six finite layers and overlapping average-Vs ranges."></a>

*Figure 09 · The catalogue identifies the checked setup. In the structural source picker, the same four scenarios have six finite layers and overlapping average-Vs ranges.*

**Check.** The catalogue lists Shallow, Medium Shallow, Medium Deep and Deep. Check only Shallow for the worked inversion.

A best fit in one range is conditional on the alternatives and search budget you evaluated.

[↑ Chapter 2](#chapter) · [All procedures](../README.md#contents)

<a name="bounds-custom-layered"></a>
## Build or revise a layered setup

**Bounds → Add → From scenario…. More → New range setup…. Edit…**

A layered setup specifies the finite soil layers and the underlying half-space. Every finite layer requires an admissible positive thickness.

1. Under Add choose From scenario… or use More → New range setup…. Give the setup a descriptive name.
2. Choose the layer count and total soil-depth mode. Enter the applicable thickness, Vs, Poisson’s ratio and density limits.
3. Save and inspect Definition. Check the count of finite layers and the separately represented half-space.

<a href="../images/11-bounds-custom-layered.png"><img src="../images/11-bounds-custom-layered.png" width="900" alt="Build or revise a layered setup. The example uses three finite soil layers above a half-space. Selecting Set a depth range enables the 5 m and 12 m total-depth limits."></a>

*Figure 10 · The example uses three finite soil layers above a half-space. Selecting Set a depth range enables the 5 m and 12 m total-depth limits.*

**Check.** Reopen the example definition. Its finite-layer count is three and its total soil-depth range is 5–12 m.

The 5–12 m range illustrates manual setup editing. For the Station A run, choose the peak-based estimate and two finite layers. Its Shallow average-Vs range is 120–350 m/s and half-space Vs range is 300–2500 m/s.

[↑ Chapter 2](#chapter) · [All procedures](../README.md#contents)

<a name="bounds-structural-alternatives"></a>
## Add different structural assumptions

**Bounds → Add → Structural alternatives…**

Use a structural alternative when the arrangement of material matters in addition to the search range.

1. Under Add open Structural alternatives…. Choose a source range and a weathered transition, multiple interfaces or possible low-velocity layer.
2. Add the alternative and inspect its definition. New alternatives enter the table unchecked.
3. For an intentional velocity reversal, inspect any conflict with increasing Vs. Review the local ordering rule, choose its scope and record why the exception is appropriate.

<a href="../images/12-bounds-structural-alternatives.png"><img src="../images/12-bounds-structural-alternatives.png" width="900" alt="Add different structural assumptions. Three structural alternatives are selected. The low-velocity option permits a local reversal after review of its ordering rule."></a>

*Figure 11 · Three structural alternatives are selected. The low-velocity option permits a local reversal after review of its ordering rule.*

**Check.** Each accepted structural alternative has its own catalogue row. Inspect the allowed velocity reversal before preparing the low-velocity example.

An exception changes a specified transition in its selected setup. Inspect the effective constraints before preparing it.

[↑ Chapter 2](#chapter) · [All procedures](../README.md#contents)

<a name="bounds-known-vs-profile"></a>
## Load or enter known shallow Vs layers

**Bounds → Parameterization constraints… → Known Vs layers. Edit… → Extend known Vs layers**

A measured upper profile can restrict which shallow layers the search may construct. Preserve the measurement units and the meaning of its depth column.

1. Open Parameterization constraints… and expand Known Vs layers. Load a compatible profile or use Manual entry.
2. Identify whether geometry is thickness or interface depth and whether Vs is given by limits or mean and uncertainty. Check every measured row.
3. Apply the appropriate extension or mapping in the selected setup. Recheck the mapping if the layer count or geometry changes.

<a href="../images/13-bounds-known-vs-profile.png"><img src="../images/13-bounds-known-vs-profile.png" width="900" alt="Load or enter known shallow Vs layers. The CSV supplies a fixed 1 m layer with mean Vs of 180 m/s and standard deviation of 5 m/s. Top and bottom depths are displayed in the final two columns."></a>

*Figure 12 · The CSV supplies a fixed 1 m layer with mean Vs of 180 m/s and standard deviation of 5 m/s. Top and bottom depths are displayed in the final two columns.*

**Check.** The known-layer example contains a 1 m interval at 180 m/s above the deeper search. The final model row identifies the half-space.

A tolerance on a thickness and an interval on a bottom depth describe different sets of admissible models. A prior’s Vs uncertainty is expressed in velocity units or as a stated percentage.

[↑ Chapter 2](#chapter) · [All procedures](../README.md#contents)

<a name="bounds-search-constraints"></a>
## Constrain parameterization and inspect effective limits

**Bounds → Parameterization constraints…. Model setups → Constraints → Effective limits…**

Search constraints describe where the optimizer may look. Enter them in the generation scope before preparing a model.

1. Open Parameterization constraints…. Enable only the quantities supported by field information. For each value specify the units and limits.
2. Inspect the effective treatment for the selected setup. In particular, verify any change to the depth basis and whether an ordering rule limits a layer.
3. Prepare the checked setup again. Resolve incompatible ranges or measured-layer assignments before starting a job.

<a href="../images/14-bounds-search-constraints.png"><img src="../images/14-bounds-search-constraints.png" width="900" alt="Constrain parameterization and inspect effective limits. Selecting Range under Bedrock depth restricts the search to 5–12 m. This control belongs to the parameterization scope."></a>

*Figure 13 · Selecting Range under Bedrock depth restricts the search to 5–12 m. This control belongs to the parameterization scope.*

**Check.** In the worked branch, the 5–12 m depth range appears in parameterization constraints. The inversion depth rule remains unset until explicitly configured.

A constraint can narrow an admissible interval without supplying the value of any deeper interface.

**Related** · [Set inversion acceptance and scoring rules](02-models.md#bounds-scored-constraints)

[↑ Chapter 2](#chapter) · [All procedures](../README.md#contents)

<a name="bounds-import-parameterization"></a>
## Use a supplied Param Studio document

**Bounds → Add → Import parameterization…**

Use a supplied .param file when its author has already defined the layer ranges. It can be an independent starting point outside the four scenarios.

1. In Bounds choose Add → Import parameterization…. Select the document and a project storage location if prompted.
2. Inspect the imported definition and reported compatibility. Review units, layers, fixed parameters, material linkages and the half-space.
3. Review and apply any changes in the editor. Check the row and prepare it only when its effective definition is ready to use.

<a href="../images/15-bounds-import-parameterization.png"><img src="../images/15-bounds-import-parameterization.png" width="900" alt="Use a supplied Param Studio document. The supplied Param Studio file opens with two finite layers above a half-space. Horizontal bounds indicate the allowed Vs range and vertical bounds show the interface-depth windows."></a>

*Figure 14 · The supplied Param Studio file opens with two finite layers above a half-space. Horizontal bounds indicate the allowed Vs range and vertical bounds show the interface-depth windows.*

**Check.** The supplied example opens with two finite layers above a half-space. After import, review the limits and confirm whether its row is checked for calculation.

Some authored features cannot be translated into this inversion. Read the compatibility finding before changing an assumption to make a file usable.

[↑ Chapter 2](#chapter) · [All procedures](../README.md#contents)

<a name="bounds-author-parameterization"></a>
## Create, review and apply a Param Studio setup

**Bounds → Add → Create in Param Studio… or More → Edit a copy in Param Studio…**

A Param Studio setup separates the working draft from the definition used for a run.

1. Choose Add → Create in Param Studio…, or edit an independent copy of a supported layered setup. Enter a name, layer count and initial limits.
2. Edit a range. Review the minimum-thickness policy and any mapped known layers. Save draft if you intend to resume editing.
3. Choose Review…, examine the effective limits and constraint scopes, then Apply to setup. Verify the applied revision before preparation.

<a href="../images/16-bounds-author-parameterization.png"><img src="../images/16-bounds-author-parameterization.png" width="900" alt="Create, review and apply a Param Studio setup. Review compares the authored and effective limits. After a Ready review, Apply to setup commits the revision with the selected 0.50 m minimum."></a>

*Figure 15 · Review compares the authored and effective limits. After a Ready review, Apply to setup commits the revision with the selected 0.50 m minimum.*

**Check.** The revised setup records the reviewed minimum thickness. Changing a shared rule requires another review before Apply is available.

A very thin first layer can look horizontal at ordinary plot scale. Read its stored thickness before interpreting the profile, and set a justified minimum for a new search if needed.

[↑ Chapter 2](#chapter) · [All procedures](../README.md#contents)

<a name="bounds-import-json"></a>
## Use supplied bounds JSON

**Bounds → Parameterization constraints… → Import JSON…**

Bounds JSON describes numeric limits. The detached import route is distinct from adding a revisioned .param document to the model setup catalogue.

1. Open Parameterization constraints… and choose Import JSON…. Select the bounds document.
2. Inspect the detached definition and its layer limits in the controls. Use Initial Models to review the source being previewed.
3. Return to Model setups and inspect **Run** plan. Confirm that the actual checked job uses the definition you intend.

<a href="../images/17-bounds-import-json.png"><img src="../images/17-bounds-import-json.png" width="900" alt="Use supplied bounds JSON. External limits is the selected detached table. Its first row fixes thickness at 1 m and bounds Vs at 175–185 m/s. The fourth row is the half-space."></a>

*Figure 16 · External limits is the selected detached table. Its first row fixes thickness at 1 m and bounds Vs at 175–185 m/s. The fourth row is the half-space.*

**Check.** The detached example shows a 1 m first layer and Vs limits of 175–185 m/s. Check the **Run** plan before launching from this preview.

A successful file import establishes a readable bounds definition. **Run**-plan membership must be checked independently.

[↑ Chapter 2](#chapter) · [All procedures](../README.md#contents)

<a name="bounds-scored-constraints"></a>
## Set inversion acceptance and scoring rules

**Bounds → Constraints → Edit inversion constraints…. Inversion → Model**

Inversion → Model controls how physical information contributes to candidate acceptance and scoring. This scope is independent of the generation limits.

1. Review the hard and soft choices for the measured quantities you intend to use.
2. To reuse generation rules, choose Copy parameterization constraints… and select the relevant categories. Read the destination mode before confirming.
3. Inspect the copied limits and weights in Model. For the Station A run, enable increasing Vs and density with depth. Leave measured-profile, bedrock-depth and Vs30 constraints unset.

<a href="../images/18-bounds-scored-constraints.png"><img src="../images/18-bounds-scored-constraints.png" width="893" alt="Set inversion acceptance and scoring rules. Only Bedrock depth is checked for copying into Inversion · Model. Soft penalties apply to the copied rule."></a>

*Figure 17 · Only Bedrock depth is checked for copying into Inversion · Model. Soft penalties apply to the copied rule.*

**Check.** After copying Bedrock depth as a soft penalty, compare the limits under Model with those under Bounds. Changing a search limit does not revise the copied penalty.

A hard constraint can reject a candidate, while a soft penalty contributes to its score. Later edits to either scope require a fresh review of the other.

**Related** · [Constrain parameterization and inspect effective limits](02-models.md#bounds-search-constraints)

[↑ Chapter 2](#chapter) · [All procedures](../README.md#contents)

<a name="bounds-prepare-preview"></a>
## Prepare checked setups and sample their feasible starting models

**Bounds → Prepare checked setups. Preview → Sample profiles / Forward responses (up to 3)**

Feasible initial profiles provide a direct check on thickness and velocity assumptions before an inversion starts.

1. Check the intended rows and choose Prepare checked setups. Inspect any refusal and fix the identified conflict.
2. Select a prepared setup. Under **Preview** choose a sample count and seed, then Sample profiles. Use Forward responses for a small preview of starting curves.
3. Open **Run** plan. Check the setup name, current revision, repeat count and readiness.

<a href="../images/19-bounds-prepare-preview.png"><img src="../images/19-bounds-prepare-preview.png" width="900" alt="Prepare checked setups and sample their feasible starting models. Preview is configured for one sampled model at seed 42. Its red forward H/V response can be compared with the black observation before starting the inversion."></a>

*Figure 18 · Preview is configured for one sampled model at seed 42. Its red forward H/V response can be compared with the black observation before starting the inversion.*

**Check.** The preview shows sampled starting profiles. The worked run plan contains one ready Shallow case.

Starting profiles and their computed forward curves show the consequences of the bounds. They carry no inversion rank.

[↑ Chapter 2](#chapter) · [All procedures](../README.md#contents)

---

[← Project and observations](01-observations.md) · [Contents](../README.md#contents) · [Inversion and monitoring →](03-inversion.md)

[Read PDF](../pdf/HV-Invert-Operator-Guide.pdf) · [Download PDF (43 pages)](../pdf/HV-Invert-Operator-Guide.pdf?raw=true)
