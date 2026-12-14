# HV_Pro · HV Invert

[Start the guide](chapters/01-observations.md#entry-hv-hub) · [Contents](#contents) · [Read PDF](pdf/HV-Invert-Operator-Guide.pdf) · [Download PDF (43 pages)](pdf/HV-Invert-Operator-Guide.pdf?raw=true) · [HV_Pro](../README.md)

Fit a layered shear-wave velocity model to a measured H/V curve. The Station A example follows the chosen observation through parameterization, search, model ranking and transfer of a retained profile.

<a href="images/01-overview.png"><img src="images/01-overview.png" width="900" alt="HV Invert showing the observed station spectrum, picked peaks, uncertainty band, layer list and properties."></a>

*Start in Data with the observed H/V curve. Check the target station and the selected frequency range before preparing models.*

- **A** · Stage navigation
- **B** · Controls
- **C** · Observed H/V
- **D** · Layers
- **E** · Properties

**Quick review**  
[Select the band](chapters/01-observations.md#data-fit-band)  →  [Compare scenarios](chapters/02-models.md#bounds-four-scenarios)  →  [Watch a run](chapters/03-inversion.md#run-watch-live)  →  [Evaluate the fit](chapters/05-reference.md#fit-comparison)  →  [Transfer a profile](chapters/05-reference.md#transfer-recipe)

> [!NOTE]
> The calculated peak is 16.30872 Hz for a 16.3094 Hz target. The full-curve comparison tells a different story. Only 31 of 148 normalized samples lie within ±σ. Read the [two evaluations](chapters/05-reference.md#fit-comparison) before interpreting the profile.

## Contents

| Chapter | Print pages |
| --- | --- |
| [01 · Project and observations](chapters/01-observations.md) | 4–11 |
| [02 · Bounds and model assumptions](chapters/02-models.md) | 12–21 |
| [03 · Inversion and monitoring](chapters/03-inversion.md) | 22–31 |
| [04 · Results and profile transfer](chapters/04-results.md) | 32–40 |
| [05 · Fit comparison, transfer recipe and glossary](chapters/05-reference.md) | 41–43 |

### [01 · Project and observations](chapters/01-observations.md)

- [Launch for an HV Pro project](chapters/01-observations.md#entry-hv-hub)
- [Identify the workbench regions](chapters/01-observations.md#entry-workbench)
- [Open the standalone workbench](chapters/01-observations.md#entry-standalone)
- [Open a saved inversion folder](chapters/01-observations.md#entry-saved-folder)
- [Load an observed H/V curve](chapters/01-observations.md#data-observed-file)
- [Select the inversion frequency band](chapters/01-observations.md#data-fit-band)
- [Select observed-scale or uniform uncertainty](chapters/01-observations.md#data-uncertainty)
- [Review imported, detected and manually picked peaks](chapters/01-observations.md#data-peak-evidence)

### [02 · Bounds and model assumptions](chapters/02-models.md)

- [Review the four starting depth scenarios](chapters/02-models.md#bounds-four-scenarios)
- [Build or revise a layered setup](chapters/02-models.md#bounds-custom-layered)
- [Add different structural assumptions](chapters/02-models.md#bounds-structural-alternatives)
- [Load or enter known shallow Vs layers](chapters/02-models.md#bounds-known-vs-profile)
- [Constrain parameterization and inspect effective limits](chapters/02-models.md#bounds-search-constraints)
- [Use a supplied Param Studio document](chapters/02-models.md#bounds-import-parameterization)
- [Create, review and apply a Param Studio setup](chapters/02-models.md#bounds-author-parameterization)
- [Use supplied bounds JSON](chapters/02-models.md#bounds-import-json)
- [Set inversion acceptance and scoring rules](chapters/02-models.md#bounds-scored-constraints)
- [Prepare checked setups and sample their feasible starting models](chapters/02-models.md#bounds-prepare-preview)

### [03 · Inversion and monitoring](chapters/03-inversion.md)

- [Configure the primary and secondary peak terms](chapters/03-inversion.md#run-peak-objective)
- [Choose the curve objective and roughness terms](chapters/03-inversion.md#run-curve-objective)
- [Choose normalized or absolute fit before running](chapters/03-inversion.md#run-normalization)
- [Set the HVf solver and frequency grid](chapters/03-inversion.md#run-forward-preferences)
- [Set Phase 1 particle-swarm search](chapters/03-inversion.md#run-phase-one)
- [Choose Phase 2 refinement and optional polish](chapters/03-inversion.md#run-refinement)
- [Review checked cases, seeds and worker budget](chapters/03-inversion.md#run-review-jobs)
- [Start the checked jobs](chapters/03-inversion.md#run-start-sequential)
- [Use live fit, Vs and convergence together](chapters/03-inversion.md#run-watch-live)
- [Cancel a run or diagnose an unsuccessful case](chapters/03-inversion.md#run-recover)

### [04 · Results and profile transfer](chapters/04-results.md)

- [Inspect rankings and choose a comparison group](chapters/04-results.md#results-rank-group)
- [Inspect individual curves and the Vs ensemble](chapters/04-results.md#results-show-models)
- [Verify what ±σ means](chapters/04-results.md#results-sigma-readback)
- [Recompute site parameters for the best-ranked profile](chapters/04-results.md#results-site-parameters)
- [Export a calculation bundle with Save config](chapters/04-results.md#run-save-config)
- [Restore input project/bundle settings and any packaged results](chapters/04-results.md#results-reopen-project)
- [Reopen completed or partial results from disk](chapters/04-results.md#results-reopen-folder)
- [Return to the Hub and refresh project evidence](chapters/04-results.md#hub-invert-refresh)
- [Transfer one retained profile into HV Strip](chapters/04-results.md#results-strip-handoff)

### [05 · Fit comparison, transfer recipe and glossary](chapters/05-reference.md)

- [Fit comparison](chapters/05-reference.md#fit-comparison)
- [Profile transfer recipe](chapters/05-reference.md#transfer-recipe)
- [Glossary](chapters/05-reference.md#glossary)

---

[↑ Contents](#contents) · [HV_Pro guides](../README.md) · [All software](../../README.md)
