# Geophysics software

Seven illustrated tutorials cover three ways of investigating the subsurface. Each tutorial opens at a worked example and includes a printable PDF.

| Software | Tutorials |
| --- | --- |
| [HV_Pro](hv_pro/README.md) | [HVSR Analysis](hv_pro/hvsr_analysis/README.md) · [Bedrock Mapping](hv_pro/bedrock_mapping/README.md) · [HV Invert](hv_pro/hv_invert/README.md) · [HV Strip](hv_pro/hv_strip/README.md) |
| [SW_Pro](sw_pro/README.md) | [SW_Transform](sw_pro/sw_transform/README.md) · [SW_Trim](sw_pro/sw_trim/README.md) |
| FWI_Pro | [Full-waveform inversion](fwi_pro/README.md) |

## HV_Pro · From a station spectrum to a subsurface model

Calculate [horizontal-to-vertical spectral ratios](hv_pro/hvsr_analysis/README.md) and inspect the peaks. Follow station observations into a [bedrock map](hv_pro/bedrock_mapping/README.md), or [invert a curve](hv_pro/hv_invert/README.md) and [test the contribution of individual interfaces](hv_pro/hv_strip/README.md).

<a href="hv_pro/bedrock_mapping/images/44-field-section.png"><img src="hv_pro/bedrock_mapping/images/44-field-section.png" width="850" alt="Cross-section with a green ground surface, a brown modeled rock surface and a logged contact"></a>

*The field section compares modeled bedrock elevation with a borehole contact at the same position.*

[Inspect the section and contact](hv_pro/bedrock_mapping/chapters/04-maps-sections.md#bm-log) · [Choose an HV_Pro workflow](hv_pro/README.md)

## SW_Pro · Surface-wave dispersion

Use [SW_Transform](sw_pro/sw_transform/README.md) to estimate phase velocity from field recordings. In [SW_Trim](sw_pro/sw_trim/README.md), compare the measurements, group compatible curves and save the averages for Dinver.

<a href="sw_pro/sw_transform/images/10-spectrum.png"><img src="sw_pro/sw_transform/images/10-spectrum.png" width="790" alt="Rayleigh dispersion image with measured phase velocities along the energy ridge"></a>

*White picks trace phase velocity as frequency changes. Check the underlying spectrum before combining curves.*

[Read the two-part workflow](sw_pro/README.md) · [Inspect the grouped output](sw_pro/sw_trim/README.md#save-the-group-averages-for-dinver)

## FWI_Pro · Full-waveform inversion

Follow [one receiver through the workspaces](fwi_pro/README.md). Compare the proposed fitting interval with late motion, inspect the inversion settings and check predictions for a shot excluded from fitting.

<a href="fwi_pro/images/17-model-change.png"><img src="fwi_pro/images/17-model-change.png" width="850" alt="Signed shear-wave velocity change with a vertical cursor and the selected depth profile"></a>

*A section through the model update at 22 m. Red indicates an increase in shear-wave speed and blue a decrease.*

[Inspect model changes](fwi_pro/README.md#model-change) · [Compare the waveforms](fwi_pro/README.md#waveform-fit)
