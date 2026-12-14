<a name="chapter"></a>
# 05 · Fit comparison, transfer recipe and glossary

*HV_Pro › HV Invert · Print pp. 41–43*

[← Results and profile transfer](04-results.md) · [Contents](../README.md#contents) · [HV_Pro guides →](../../README.md)

Use the same ranked candidate for both fit evaluations and the transfer. The example preserves the input layer order and the terminal half-space.

### In this chapter

- [Fit comparison](#fit-comparison)
- [Profile transfer recipe](#transfer-recipe)
- [Glossary](#glossary)

## Fit comparison

The same retained profile was evaluated twice over the measured station frequencies. The left panel reproduces the objective used in the inversion. The right panel shows a separate forward evaluation in absolute H/V units.

<a href="../images/39-fit-comparison.png"><img src="../images/39-fit-comparison.png" width="900" alt="Normalized and absolute Station A responses with the observed amplitude uncertainty"></a>

*The shaded interval is based on the per-frequency standard deviation of the station observation. The vertical dotted line marks the target peak.*

| Evaluation | Inside ±σ | Below | Above |
| --- | --- | --- | --- |
| Max-normalized | 31 / 148 | 117 | 0 |
| Absolute diagnostic | 10 / 148 | 0 | 138 |

**Peak.** Target 16.3094 Hz. Calculated 16.30872 Hz. The best model follows the location of the resonance but underpredicts the normalized shoulders.

**Full-band fit.** The normalized RMS residual is 3.58 σ and the maximum is 5.85 σ. Replaying the model with its saved solver settings gave the same normalized response at all 148 frequencies.

**Absolute amplitudes.** The unnormalized evaluation did not enter the search. A physical amplitude comparison requires confirmation that the observation and forward model use compatible horizontal-component conventions.

> [!IMPORTANT]
> A close peak frequency is compatible with poor agreement across the rest of the band. For this profile, only 31 of the 148 normalized samples lie inside ±σ.

[Return to the uncertainty procedure](04-results.md#results-sigma-readback)

[↑ Chapter 5](#chapter) · [All procedures](../README.md#contents)

<a name="transfer-recipe"></a>
## Profile transfer recipe

Use the ordered layers in the retained model to prepare the four-column table. Execute this Python example in the directory containing the selected `model.json`.

```python
import csv, json
from pathlib import Path

layers = json.loads(Path("model.json").read_text())["layers"]
with open("retained-profile.csv", "w", newline="") as target:
    out = csv.writer(target)
    out.writerow(["Thickness (m)", "Vp (m/s)", "Vs (m/s)",
                  "Density (kg/m3)"])
    for layer in layers:
        out.writerow([layer[k] for k in
                      ("thickness", "vp", "vs", "rho")])
```

| Layer | H (m) | Vp (m/s) | Vs (m/s) | ρ (kg/m³) |
| --- | --- | --- | --- | --- |
| 1 | 2.19922 | 526.873 | 193.594 | 1930.923 |
| 2 | 1.80753 | 616.607 | 312.844 | 1973.298 |
| Half-space | 0 | 1646.916 | 975.439 | 2396.748 |

**Readback.** The values above are rounded for display. Full-precision CSV values matched all twelve numeric entries after saving and reopening in HV Strip. The rock interface lies 4.00675 m below the surface.

**Scope.** The transfer covers thickness, Vp, Vs and density. HV Strip may show a rounded Poisson ratio derived from its own profile settings.

[Return to the retained model](04-results.md#results-strip-handoff) · [Check the imported columns in HV Strip](../../hv_strip/chapters/01-project.md#profile-receive)

[↑ Chapter 5](#chapter) · [All procedures](../README.md#contents)

## Glossary

| Term | Meaning in this guide |
| --- | --- |
| Observed H/V | The measured horizontal-to-vertical spectral ratio as a function of frequency. A station curve and a combined observation can have different frequency grids, peaks and uncertainty. |
| Primary peak | The resonance identified for the inversion. A stronger local maximum may belong to a different interface. |
| Frequency tolerance | The uncertainty or tolerance in the position of a picked peak, expressed in hertz. |
| Observed amplitude σ | The measured spread of the H/V amplitude at a given frequency. For a normalized comparison, the amplitude and its uncertainty must be expressed on the same scale. |
| Search bound | An admissible range or structural restriction used to generate candidate profiles. Preparation can fail if these restrictions have no common solution. |
| Hard constraint and soft penalty | A hard constraint can disqualify a candidate. A soft constraint can increase its objective according to the weighted discrepancy. |
| Optimization phase | One step of the search, such as the global swarm or refinement. Phase 3 in the workbench displays derived site parameters. |
| Half-space | The final layer extends downward indefinitely. Its zero thickness in an exchange table identifies the half-space convention. |
| Numerical convergence | A solver check on the modeled response at the requested resolution. The observed fit is evaluated separately using frequency, amplitude and residuals. |
| Vs30 | Shear-wave travel-time average through the upper 30 m, including the half-space where it occurs above 30 m. |

[↑ Chapter 5](#chapter) · [All procedures](../README.md#contents)

---

[← Results and profile transfer](04-results.md) · [Contents](../README.md#contents) · [HV_Pro guides →](../../README.md)

[Read PDF](../pdf/HV-Invert-Operator-Guide.pdf) · [Download PDF (43 pages)](../pdf/HV-Invert-Operator-Guide.pdf?raw=true)
