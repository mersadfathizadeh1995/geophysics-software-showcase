<a name="chapter"></a>
# 04 · Engine comparison and field evidence

*HV_Pro › HV Strip · Print pp. 24–26*

[← Progressive stripping](03-stripping.md) · [Contents](../README.md#contents) · [Saved files and interpretation →](05-reference.md)

Use a checked candidate to compare response calculations. Engine agreement, report completion and independent field validation are separate checks.

### In this chapter

- [Set the study population and engines](#research-inputs)
- [Read each phase outcome](#research-phases)
- [Compare corresponding detected peaks](#research-metrics)
- [Check field-validation availability](#research-field)

---

## Compare engines on one checked profile

<a name="research-inputs"></a>
### Set the study population and engines

Check only Station A in Files. In Research → Setup select Study the project’s CHECKED profiles. Choose diffuse_field and sh_wave and set the study band to 2–60 Hz with 128 frequencies. Use a clean research output folder so an older exported profile cannot enter the comparison.

<a href="../images/30-research-map.png"><img src="../images/30-research-map.png" width="900" alt="A Checked profile. B Source, engines and study band. C Figures, metrics and report."></a>

*Figure 30 · A Checked profile. B Source, engines and study band. C Figures, metrics and report.*

The checked profile is exported as a model before the comparison. To study a supplied model, first import it in Project. Clearing the checked-profile option exposes synthetic settings and a SoilGen directory. Here the local generator returned zero models for one requested random profile. Inspect the reported profile count before continuing. Use the checked-model route for this exercise.

[↑ Chapter 4](#chapter) · [All procedures](../README.md#contents)

---

## Run the phases and inspect an incomplete study

<a name="research-phases"></a>
### Read each phase outcome

Open **Run** & report and choose **Run** full study. The workbench loads profiles, runs the engines, computes metrics, checks field validation and writes the report. **Run** one phase allows a retry after the predecessor has completed. **Cancel** is cooperative between phases. An attempt to run Metrics before Comparison reports that comparison data are missing.

<a href="../images/31-research-status.png"><img src="../images/31-research-status.png" width="694" alt="Separate SH-only study. All five phase outcomes are visible, including zero field sites."></a>

*Figure 31 · Separate SH-only study. All five phase outcomes are visible, including zero field sites.*

> [!WARNING]
> In the two-engine run, both responses were calculated. Metrics then stopped on an array-condition error. This build consequently produced no native two-engine metrics table or report for that run. Preserve the calculation outcome before another run. For a native per-engine table, start a separate study with one checked engine. The SH-only run completed and wrote 16 files. Three optional plot types failed during rendering, including the curve-overlay grid.

<a href="../images/32-research-table.png"><img src="../images/32-research-table.png" width="900" alt="The SH-only native Metrics Tables view reports one successful model and two detected peaks."></a>

*Figure 32 · The SH-only native Metrics Tables view reports one successful model and two detected peaks.*

[↑ Chapter 4](#chapter) · [All procedures](../README.md#contents)

---

## Check peak agreement and field evidence

<a name="research-metrics"></a>
### Compare corresponding detected peaks

> [!WARNING]
> The native two-engine Metrics stage stopped after the responses were computed. This comparison uses an independent readback of the retained detector values and numerical arrays. Only the separate single-engine run produced its native report.

Research uses the first detected peak of each successful engine result. Both first peaks fell in the same grid bin near 16.5909 Hz. The absolute difference was 0.000006 Hz. This one eligible pair met the 0.5 Hz or 15% agreement rule. The independent readback used the returned detector values. It cannot establish performance across sites.

<a href="../images/33-engine-pair.png"><img src="../images/33-engine-pair.png" width="900" alt="Calculated Research responses, plotted from the retained numerical arrays. The two panels have the same frequency and amplitude limits."></a>

*Figure 33 · Calculated Research responses, plotted from the retained numerical arrays. The two panels have the same frequency and amplitude limits.*

<a name="research-field"></a>
### Check field-validation availability

Read the Field validation phase status. This example reported No field sites configured and zero sites. A report image named field_validation can exist even in that state. Independent validation requires a measured site curve or peak with its own provenance and a matched model. The modeled agreement above measures agreement between engines.

The one-engine report’s f0_comparison.csv retains 16.59087157 Hz for SH. Its engine_statistics.csv records one successful result and zero failures. The comparison dataset stores detected peaks and timings. Preserve raw numerical arrays separately when a curve-level readback is needed.

[↑ Chapter 4](#chapter) · [All procedures](../README.md#contents)

---

[← Progressive stripping](03-stripping.md) · [Contents](../README.md#contents) · [Saved files and interpretation →](05-reference.md)

[Read PDF](../pdf/HV-Strip-Operator-Guide.pdf) · [Download PDF (28 pages)](../pdf/HV-Strip-Operator-Guide.pdf?raw=true)
