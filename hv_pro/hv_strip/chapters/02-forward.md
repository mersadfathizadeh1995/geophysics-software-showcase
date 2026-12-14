<a name="chapter"></a>
# 02 · Forward response

*HV_Pro › HV Strip · Print pp. 13–16*

[← Projects and velocity profiles](01-project.md) · [Contents](../README.md#contents) · [Progressive stripping →](03-stripping.md)

Select a profile and verify the checked run set. Keep the calculation engine and the frequency grid with the curves you save.

### In this chapter

- [Select an engine in Setup](#forward-engine)
- [Specify the requested band](#forward-band)
- [Run the focused model](#forward-run)
- [Read a guided or manual pick](#forward-wizard)
- [Write the curve and shown picks](#forward-save)
- [Inspect All Profiles and its spread](#forward-ensemble)

---

## Choose the modeled response

<a name="forward-engine"></a>
### Select an engine in Setup

Focus the retained profile. In Forward Model → Setup expand Engine. Select diffuse_field to compute the diffuse-field spectral ratio. sh_wave calculates vertical-incidence SH transfer and ellipticity evaluates Rayleigh-wave ellipticity through gpell. Each represents a different physical response. Use separate amplitude labels when comparing engines.

<a href="../images/16-forward-map.png"><img src="../images/16-forward-map.png" width="900" alt="A Engine and frequency controls. B Forward review and model. C Layers and Properties."></a>

*Figure 16 · A Engine and frequency controls. B Forward review and model. C Layers and Properties.*

<a href="../images/17-engine.png"><img src="../images/17-engine.png" width="694" alt="The primary diffuse-field run used stabilization with 1% damping and 50 body-wave points."></a>

*Figure 17 · The primary diffuse-field run used stabilization with 1% damping and 50 body-wave points.*

The inversion from which this profile was retained had a 16.3094 Hz target. Its normalized response lay within the measured spread at 31 of 148 selected frequencies. Strip takes the model as input and computes a response without fitting the observed curve. Use the engine named in the run record when describing a curve. The primary Forward and Strip calculations in this guide both completed with HVf. SH was run separately in Research.

[↑ Chapter 2](#chapter) · [All procedures](../README.md#contents)

---

## Set the grid and calculate

<a name="forward-band"></a>
### Specify the requested band

Expand Frequency band. For this profile set 2 and 60 Hz, 128 HVf points and log-spaced diffuse-field frequencies. Auto band from the model was enabled. Record the requested values and check the returned minimum, maximum and count in the saved curve.

<a href="../images/18-band.png"><img src="../images/18-band.png" width="694" alt="Setup distinguishes HVf point count, the setting for SH/ellipticity samples, and HVf frequency spacing."></a>

*Figure 18 · Setup distinguishes HVf point count, the setting for SH/ellipticity samples, and HVf frequency spacing.*

<a name="forward-run"></a>
### Run the focused model

Select Focused at the bottom of Setup and choose **Run** forward. Wait for the completion state for Station A. In Review, select Profile Wizard. The returned curve has 128 finite ordinates over approximately 2–60 Hz. Its largest sampled H/V is 11.372 at 16.591 Hz.

<a href="../images/19-focused.png"><img src="../images/19-focused.png" width="471" alt="The run bar identifies the target and completion status. The lower frame illustrates a two-profile alternative."></a>

*Figure 19 · The run bar identifies the target and completion status. The lower frame illustrates a two-profile alternative.*

Ten Rayleigh and ten Love modes were requested for the baseline. The independently retained curve and the saved CSV agree to the precision of the file. In a separate test a 20–25 Hz request with 96 samples expanded to 5–70 Hz and 1,136 samples when model-based band selection was enabled.

[↑ Chapter 2](#chapter) · [All procedures](../README.md#contents)

---

## Review and save the forward peak

<a name="forward-wizard"></a>
### Read a guided or manual pick

In Review → Profile Wizard, inspect the curve beside the velocity model. With Strip workflow (recommended), the guided refined peak was 16.4500 Hz at H/V 11.3897. The column SH-mode guide was approximately 16.62 Hz. Both the sampled maximum and refined pick can be valid outputs of different operations.

<a href="../images/20-curve.png"><img src="../images/20-curve.png" width="900" alt="The red marker identifies the displayed refined pick. The raw maximum falls at a nearby grid frequency."></a>

*Figure 20 · The red marker identifies the displayed refined pick. The raw maximum falls at a nearby grid frequency.*

<a name="forward-save"></a>
### Write the curve and shown picks

On a practice copy, choose Select f₀ or Secondary. Click on the curve for an interpolated value or drag across a band to select its sampled maximum. Review the displayed marker. Use Save outputs and inspect the profile’s forward folder. Read the frequency–amplitude columns in hv_curve.csv and compare peak_info.txt with the shown pick. Save the project to reopen its forward review.

<a href="../images/21-save.png"><img src="../images/21-save.png" width="632" alt="The save control publishes forward products for the calculated profiles. The file values below were read from the saved output."></a>

*Figure 21 · The save control publishes forward products for the calculated profiles. The file values below were read from the saved output.*

[↑ Chapter 2](#chapter) · [All procedures](../README.md#contents)

---

## Compare two candidate profiles

<a name="forward-ensemble"></a>
### Inspect All Profiles and its spread

Check and calculate both retained candidates. In Review → All Profiles, display both curves, the median and ±1σ. The two members here are distinct inversion hypotheses for Station A. The spread is calculated between model curves on a common grid. The observed station’s window-to-window uncertainty is a separate quantity.

<a href="../images/22-ensemble.png"><img src="../images/22-ensemble.png" width="900" alt="Both candidates have a resonance near 16.5 Hz. Their modeled responses form the displayed envelope."></a>

*Figure 22 · Both candidates have a resonance near 16.5 Hz. Their modeled responses form the displayed envelope.*

| Member or summary | Refined frequency (Hz) |
| --- | --- |
| Retained model 1 | 16.4500 |
| Retained model 2 | 16.5691 |
| Median modeled curve | 16.5207 |

Use Save all outputs and inspect the combined summary and median_hv_curve.csv in all_profile_output. Identify which members contributed before interpreting the median or its spread.

[↑ Chapter 2](#chapter) · [All procedures](../README.md#contents)

---

[← Projects and velocity profiles](01-project.md) · [Contents](../README.md#contents) · [Progressive stripping →](03-stripping.md)

[Read PDF](../pdf/HV-Strip-Operator-Guide.pdf) · [Download PDF (28 pages)](../pdf/HV-Strip-Operator-Guide.pdf?raw=true)
