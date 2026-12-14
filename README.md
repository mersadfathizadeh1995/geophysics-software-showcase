# Geophysics software

Seven illustrated tutorials cover three ways of investigating the subsurface. Each tutorial opens at a worked example and includes a printable PDF.

| Software | Tutorials |
| --- | --- |
| [HV_Pro](hv_pro/README.md) | [HVSR Analysis](hv_pro/hvsr_analysis/README.md) · [Bedrock Mapping](hv_pro/bedrock_mapping/README.md) · [HV Invert](hv_pro/hv_invert/README.md) · [HV Strip](hv_pro/hv_strip/README.md) |
| [SW_Pro](sw_pro/README.md) | [SW_Transform](sw_pro/sw_transform/README.md) · [SW_Trim](sw_pro/sw_trim/README.md) |
| FWI_Pro | [Full-waveform inversion](fwi_pro/README.md) |

## HV_Pro · From a station spectrum to a subsurface model

Open a project in **HV Hub** and inspect the time windows behind a station’s horizontal-to-vertical spectral ratio (H/V). Use the selected peaks to map depth to bedrock, or fit a velocity profile to the measured curve and examine the contribution of individual interfaces.

<a href="hv_pro/images/project-and-analysis.png"><img src="hv_pro/images/project-and-analysis.png" width="900" alt="HV Hub module selector beside the HVSR Analysis processing workspace with individual window curves, a primary peak and display controls"></a>

*HV Hub lists the four modules at left. HVSR Analysis shows the individual windows and the primary peak at 16.31 Hz for Station A.*

**[Explore the four HV_Pro tutorials](hv_pro/README.md)** · [Start with a Hub project](hv_pro/hvsr_analysis/README.md#hub-create)

## SW_Pro · Surface-wave dispersion

Organize field acquisitions in **SW_Pro**, transform shot records into dispersion images in **SW_Transform** and review phase velocities in **SW_Trim**. Combine active and passive measurements and save group averages for Dinver.

<a href="sw_pro/images/project-and-tools.png"><img src="sw_pro/images/project-and-tools.png" width="900" alt="SW Pro project inventory above the SW Transform receiver geometry and waveforms and the SW Trim frequency canvas with its Layers panel"></a>

*The project manager lists the marked runs. Below, SW_Transform shows the receiver array and traces, and SW_Trim displays the dispersion spectrum and picks by source offset.*

**[Explore both SW_Pro tutorials](sw_pro/README.md)** · [SW_Transform](sw_pro/sw_transform/README.md) · [SW_Trim](sw_pro/sw_trim/README.md)

## FWI_Pro · Full-waveform inversion

Follow [one receiver through the workspaces](fwi_pro/README.md). Compare the proposed fitting interval with late motion, inspect the inversion settings and check predictions for a shot excluded from fitting.

<a href="fwi_pro/images/17-model-change.png"><img src="fwi_pro/images/17-model-change.png" width="850" alt="Signed shear-wave velocity change with a vertical cursor and the selected depth profile"></a>

*A section through the model update at 22 m. Red indicates an increase in shear-wave speed and blue a decrease.*

[Inspect model changes](fwi_pro/README.md#model-change) · [Compare the waveforms](fwi_pro/README.md#waveform-fit)
