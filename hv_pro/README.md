# HV_Pro · Illustrated tutorials

[All software](../README.md) · [Create a Hub project](hvsr_analysis/chapters/01-project.md#hub-create) · [Choose a module](hvsr_analysis/chapters/01-project.md#hub-modules)

HV Hub keeps station records and saved results together. Choose the guide that matches the input you have.

| Starting point | Open | Result to inspect |
| --- | --- | --- |
| Three-component recordings | [HVSR Analysis](hvsr_analysis/README.md) | Station H/V, directional spectra, window diagnostics and peaks |
| Station peaks, boreholes and ground observations | [Bedrock Mapping](bedrock_mapping/README.md) | Depth estimates, gridded surfaces and sections |
| A measured station or combined H/V curve | [HV Invert](hv_invert/README.md) | Ranked velocity models and their fit to the selected band |
| A retained or independently supplied velocity profile | [HV Strip](hv_strip/README.md) | Changes in response after removing an interface |

<a href="hvsr_analysis/images/23-proc-map.png"><img src="hvsr_analysis/images/23-proc-map.png" width="900" alt="HVSR Analysis showing a station curve, picked frequencies and result controls"></a>

*The station and its selected peak provide the starting context. Check the measured curve and accepted windows before using a result elsewhere.*

## From recordings to station results

Use [direct assignment](hvsr_analysis/chapters/01-project.md#assign-recording) or the [Station Wizard](hvsr_analysis/chapters/02-wizard.md#wiz-open). [Assign processing settings](hvsr_analysis/chapters/03-processing.md#proc-run), then check the [primary peak in HV Hub](hvsr_analysis/chapters/03-processing.md#hub-readback).

## From station observations to a map

Pair a peak with its effective shear-wave velocity to [estimate depth](bedrock_mapping/chapters/02-collections.md#bm-depth). Choose the observations for a [point collection](bedrock_mapping/chapters/02-collections.md#bm-points), evaluate the [surface](bedrock_mapping/chapters/03-surfaces.md#bm-method) and [check the contact along a section](bedrock_mapping/chapters/04-maps-sections.md#bm-log).

## From an H/V curve to a velocity profile

In [HV Invert](hv_invert/README.md), confirm the target curve and [compare model assumptions](hv_invert/chapters/02-models.md#bounds-four-scenarios). Inspect the [peak and full-band fit](hv_invert/chapters/05-reference.md#fit-comparison) together. Use [the four-column transfer](hv_invert/chapters/05-reference.md#transfer-recipe) to move a selected profile into HV Strip.

## From a profile to an interface test

Start with the retained model or [import a separate profile](hv_strip/chapters/01-project.md#profile-receive). Compare [successive responses](hv_strip/chapters/03-stripping.md#strip-peel) and [identify the contributing interfaces](hv_strip/chapters/03-stripping.md#strip-ledger).

<a href="hv_strip/images/24-step-curves.png"><img src="hv_strip/images/24-step-curves.png" width="900" alt="Two response curves before and after the deeper interface is removed"></a>

*One modeled response before and after a change to the layer structure. Read the comparison alongside the procedure and the interface ledger.*
