<a name="chapter"></a>
# 03 · Progressive stripping

*HV_Pro › HV Strip · Print pp. 17–23*

[← Forward response](02-forward.md) · [Contents](../README.md#contents) · [Engine comparison and field evidence →](04-research.md)

Begin with the full profile. Read each child relative to its parent and distinguish a computed resonance from an interpreted interface.

### In this chapter

- [Choose workflow or engine only](#strip-setup)
- [Read the new model after one peel](#strip-peel)
- [Navigate the modeled steps](#strip-wizard)
- [Identify the interfaces contributing to a peak](#strip-ledger)
- [Check a detection rule](#strip-method)
- [Compare an identified peak across steps](#strip-tracks)
- [Edit and finish on a separate copy](#strip-manual)
- [Read the overlay, summary and figures](#strip-outputs)
- [Check a reopened folder](#strip-recover)

---

## Configure the stripping run

<a name="strip-setup"></a>
### Choose workflow or engine only

In HV Strip → Setup, choose the retained profile and Strip workflow (recommended). Check the engine, requested band, run scope and output root. The workflow includes guided picks and publishes results automatically. Engine only permits a separate manual review and **Finish** when automatic finishing is disabled. Preserve a separate run folder for alternate picks.

<a href="../images/23-strip-map.png"><img src="../images/23-strip-map.png" width="900" alt="A Setup and picking controls. B Step Wizard, spectrum and Vs. C Layer and Properties panels."></a>

*Figure 23 · A Setup and picking controls. B Step Wizard, spectrum and Vs. C Layer and Properties panels.*

Here the saved run_info.json identifies workflow and diffuse_field. For both short Station A models, Strip extended the requested upper limit from 60 to approximately 120 Hz and used 128 linearly spaced frequencies. The short-profile calculation can do this even when adaptive rescanning is disabled. Verify the effective band in each step’s saved curve.

[↑ Chapter 3](#chapter) · [All procedures](../README.md#contents)

---

## Remove one interface

<a name="strip-peel"></a>
### Read the new model after one peel

**Run** the workflow, open Step Wizard and compare Step0_2-layer with Step1_1-layer. The surface datum and first layer remain fixed. The deeper finite layer becomes the new half-space with its Vp, Vs and density preserved. The interface with the original half-space therefore disappears.

| Interval below surface | Step 0 · Vs (m/s) | Step 1 · Vs (m/s) |
| --- | --- | --- |
| 0–2.20 m | 193.6 | 193.6 |
| 2.20–4.01 m | 312.8 | 312.8 · new half-space |
| Below 4.01 m | 975.4 | 312.8 · continuation |

<a href="../images/24-step-curves.png"><img src="../images/24-step-curves.png" width="900" alt="Both lines use the same axes and come from the saved step curves. Dots mark the displayed, refined f₀."></a>

*Figure 24 · Both lines use the same axes and come from the saved step curves. Dots mark the displayed, refined f₀.*

The interface at 4.01 m disappears. The modeled principal peak shifts from 16.50 to 18.57 Hz and decreases from H/V 11.30 to 2.22. The model files retain 2.20 and 1.81 m after serialization. Their rounded geometry explains the slight difference from the full-precision project depth of 4.006750 m.

[↑ Chapter 3](#chapter) · [All procedures](../README.md#contents)

---

## Follow a step into the interface ledger

<a name="strip-wizard"></a>
### Navigate the modeled steps

Choose a profile in the Step Wizard. Select a step row or use Back and Next. The first displayed item, 1 of 2, corresponds to Step0_2-layer. Inspect the spectrum, Vs and selected peak before advancing. Show Vs, Interfaces and Previous step provide complementary context.

<a href="../images/25-step-wizard.png"><img src="../images/25-step-wizard.png" width="900" alt="The step selector, spectrum and velocity profile refer to the same run and step."></a>

*Figure 25 · The step selector, spectrum and velocity profile refer to the same run and step.*

Read the selection state in the step list. Auto identifies a calculated pick. A manual or confirmed pick and an absent pick have separate states. Use Auto-detect this step to recompute one selection or Auto-detect all to revisit the set. Work on a separate run copy when preserving earlier decisions.

To compare adjacent models, enable Previous step. The broken curve supplies the earlier response. Show Vs reveals the velocity column. Check the active bedrock interface before reporting VsAvg or depth. Choose Interfaces for the current step’s attribution.

[↑ Chapter 3](#chapter) · [All procedures](../README.md#contents)

---

## Read the exported interface ledger

<a name="strip-ledger"></a>
### Identify the interfaces contributing to a peak

With Step 0 selected, open Interfaces. The modeled fundamental is shared between the contrasts at 2.20 and 4.01 m. The saved primary share is 0.534 for the shallower contrast. Return to the wizard, choose Step 1 and reopen Interfaces. Only the 2.20 m contrast remains and its assigned share is 1.000.

<a href="../images/26-ledger-export.png"><img src="../images/26-ledger-export.png" width="900" alt="Step 0 native ledger. The 16.50 Hz principal peak is shared by both interfaces. The 73 Hz secondary has a different attribution."></a>

*Figure 26 · Step 0 native ledger. The 16.50 Hz principal peak is shared by both interfaces. The 73 Hz secondary has a different attribution.*

Read the geometric depth separately from the interface selected as bedrock in the wizard. For Step 0 the run report lists 4.01 m as the deepest interface, while the selected bedrock-depth field is 2.20 m. For Step 1 the two depths coincide.

[↑ Chapter 3](#chapter) · [All procedures](../README.md#contents)

---

## Distinguish modes, tracks and secondary peaks

<a name="strip-method"></a>
### Check a detection rule

Open Pick peaks and expand Peak picking. Select Strip workflow for model-guided picking or Lowest clear peak only for a simpler rule. Review the marked f₀ and the number and ordering of secondaries after running detection. A theoretical mode may be broad, weak or unexpressed. Report that state if the curve supports no accepted peak.

<a name="strip-tracks"></a>
### Compare an identified peak across steps

In the Summary Table, follow P1 along the two ordered models. P identifies an original track. A newly exposed track can receive an H label. The model guide, an SH cross-check and a possible higher mode supply context. A frequency ratio by itself does not demonstrate a harmonic.

<a href="../images/27-summary.png"><img src="../images/27-summary.png" width="900" alt="The native Summary Table records step-specific picks and track identity."></a>

*Figure 27 · The native Summary Table records step-specific picks and track identity.*

| Saved quantity | Step 0 | Step 1 |
| --- | --- | --- |
| Guided f₀ (Hz) | 16.5013 | 18.5667 |
| Guided secondary (Hz) | 73.0018 | 71.0226 |
| Primary attribution | Shared · 53% / 47% | Clear · 100% |

The independent dual-resonance calculation returned different sampled primary values and did not resolve two separate resonances here. Keep its table distinct from the wizard picks. The Summary Table’s bedrock field reflects the current interface choice. The original model’s deepest interface is read from the layer geometry.

[↑ Chapter 3](#chapter) · [All procedures](../README.md#contents)

---

## Save an explicit manual pick

<a name="strip-manual"></a>
### Edit and finish on a separate copy

Choose Engine only on a separate run copy and disable automatic **Finish**. In the Step Wizard, select Step 0, choose the f₀ tool and click at the desired frequency. A band drag selects a sampled maximum. Check the step and marked value, change steps and return, then choose **Finish**. Choose Secondary to add another marker. Right-click an existing pick to remove it. Undo or Clear changes the working selection before **Finish**. Keep the numerical curve and the pick sidecar together.

<a href="../images/28-manual.png"><img src="../images/28-manual.png" width="900" alt="The separate practice run retains a manually chosen Step 0 frequency of 16.70 Hz."></a>

*Figure 28 · The separate practice run retains a manually chosen Step 0 frequency of 16.70 Hz.*

| Run | Shown Step 0 f₀ (Hz) | H/V | Source |
| --- | --- | --- | --- |
| Workflow baseline | 16.5013 | 11.3022 | auto |
| Manual copy | 16.7000 | 11.2060 | manual |

After reopening the manual run, the marker was still 16.70 Hz and the saved source was manual. The original and manual runs retained identical sampled curve files. Editing the marker changed the interpretation without recalculating the model.

[↑ Chapter 3](#chapter) · [All procedures](../README.md#contents)

---

## Export and reopen the results

<a name="strip-outputs"></a>
### Read the overlay, summary and figures

Choose All Steps and check the legend against the two step keys. In Summary Table compare the reported frequencies and amplitudes. In Figure Studio choose the run and figure. For a per-step plate, select the step first in Step Wizard. Use Export for an individual PNG, PDF or SVG, or Export all for the run’s set.

<a href="../images/29-studio.png"><img src="../images/29-studio.png" width="900" alt="Figure Studio has its own run and figure list. The per-step ledger follows the Step Wizard selection."></a>

*Figure 29 · Figure Studio has its own run and figure list. The per-step ledger follows the Step Wizard selection.*

<a name="strip-recover"></a>
### Check a reopened folder

Use Project → Setup → Earlier strip runs → Re-open strip run. Reopen the published run and select its profile. The automatic workflow used HVf throughout. If a different run uses an SH fallback, report the engine recorded in run_info.json. Verify each step has a nonempty curve. A partial copy missing its second hv_curve.csv still listed both step names. Restore the intact folder, or rerun into a new folder if the source model and settings are available.

Compare the wizard pick with picked_peaks.json, the step summary, interfaces.csv and the printed report. Rounding can differ between the screen, CSV and report. The baseline step summaries reproduce 16.501 and 18.567 Hz at three decimals.

[↑ Chapter 3](#chapter) · [All procedures](../README.md#contents)

---

[← Forward response](02-forward.md) · [Contents](../README.md#contents) · [Engine comparison and field evidence →](04-research.md)

[Read PDF](../pdf/HV-Strip-Operator-Guide.pdf) · [Download PDF (28 pages)](../pdf/HV-Strip-Operator-Guide.pdf?raw=true)
