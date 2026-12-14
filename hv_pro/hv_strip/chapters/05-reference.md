<a name="chapter"></a>
# 05 · Saved files and interpretation

*HV_Pro › HV Strip · Print pp. 27–28*

[← Engine comparison and field evidence](04-research.md) · [Contents](../README.md#contents) · [HV_Pro guides →](../../README.md)

Use the saved project and its run folders to identify the recorded quantity. Refer to the interpretation key when comparing the full profile and the reduced models.

### In this chapter

- [Locate the numerical source](#output-files)
- [Use the label and evidence together](#interpretation-key)

---

## Read the saved output

<a name="output-files"></a>
### Locate the numerical source

Begin with the profile name and producing tool. For Strip, also record the step directory and mode. A project file can reference external runs. Copy its associated run folders when a result must remain portable.

| Location or file | Content and check |
| --- | --- |
| hvstrip_project.json | Saved layers, configuration, forward results and references to Strip run folders. |
| forward / profile / hv_curve.csv | Frequency and amplitude. Compare the selected pick with peak_info.txt. Read vs_profile.csv for the saved model. |
| forward / all_profile_output | Combined summaries and, where available, the median curve and between-model spread. |
| strip / profile / strip / Step… | Effective model text, hv_curve.csv and the per-step numerical summary. Inspect thickness, units, last row and frequency support. |
| strip / profile / strip | run_info.json identifies engine and mode. picked_peaks.json retains f₀, secondaries and their source. |
| strip / profile | interfaces.csv, progressive_stripping_summary.csv, figures and the progressive stripping report. |
| research / report | f0_comparison.csv, engine_statistics.csv, metrics.json and available figures. The paired metric requires a successful Metrics phase. |

Forward and Strip Step 0 used the same candidate and engine, with different grids. Linear interpolation of Step 0 onto all 128 Forward frequencies over their shared support gave an RMS amplitude difference of 0.0544 and a maximum absolute difference of 0.505. The comparison quantifies the effect of differing sampling and solver inputs over their common support.

[↑ Chapter 5](#chapter) · [All procedures](../README.md#contents)

---

## Interpretation key

### Use the label and evidence together

The following terms refer to this worked example. Keep the distinction between a model property, a computed curve, a reviewed pick and a field observation when reporting a result.

| Term | Meaning in this guide |
| --- | --- |
| Surface datum | Depth origin shared by all step models. Peeling preserves the shallow geometry. |
| Half-space | Final material continues indefinitely. A zero thickness in the exchange file identifies this terminal row. |
| Peel | Remove the deepest finite-layer boundary by promoting that finite material to half-space. The next response is computed for the changed model. |
| f₀ and secondary | Primary and additional peaks under the selected detection or manual-picking rule. A refined peak can lie between sampled frequencies. |
| Model guide | A predicted resonance of the model column. The curve can express it sharply, weakly or ambiguously. |
| Track and interface share | A track connects peak evidence across steps. A share describes the modeled attribution to a contrast. It is not a probability of field geology. |
| Diffuse-field H/V | Modeled horizontal-to-vertical spectral ratio for the selected model and forward settings. |
| SH transfer and ellipticity | Vertical-incidence SH transfer magnitude and Rayleigh-motion ellipticity. Their amplitude interpretations differ. |
| Ensemble spread | Variation across included model curves. Measured H/V uncertainty comes from observations. |
| Field validation | An independent comparison to measured site evidence. A saved model or agreement between engines alone cannot provide it. |

[↑ Chapter 5](#chapter) · [All procedures](../README.md#contents)

---

[← Engine comparison and field evidence](04-research.md) · [Contents](../README.md#contents) · [HV_Pro guides →](../../README.md)

[Read PDF](../pdf/HV-Strip-Operator-Guide.pdf) · [Download PDF (28 pages)](../pdf/HV-Strip-Operator-Guide.pdf?raw=true)
