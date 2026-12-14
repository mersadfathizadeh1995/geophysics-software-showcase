# HV_Pro · HVSR Analysis

[Start the guide](chapters/01-project.md#hub-workspace) · [Contents](#contents) · [Read PDF](pdf/HV-Pro-HVSR-Analysis.pdf) · [Download PDF (62 pages)](pdf/HV-Pro-HVSR-Analysis.pdf?raw=true) · [HV_Pro](../README.md)

Compute horizontal-to-vertical spectral ratios from three-component recordings. The worked example follows the recording interval, processing settings and accepted windows through to the primary peak stored in HV Hub.

<a href="images/23-proc-map.png"><img src="images/23-proc-map.png" width="900" alt="Annotated HVSR Analysis workspace with the station list, processing settings, H/V curves, inspector and peak table."></a>

*The selected station sets the context. The checked stations receive the settings. Open the image to inspect the controls and plotted peaks.*

**Quick review**  
[Create a project](chapters/01-project.md#hub-create)  →  [Batch assignment](chapters/02-wizard.md#wiz-open)  →  [Process](chapters/03-processing.md#proc-run)  →  [Compare H/V curves](chapters/03-processing.md#proc-views)  →  [Check spectra](chapters/06-diagnostics-studio.md#diag-evidence)

For a single recording, use [direct assignment](chapters/01-project.md#assign-recording). For several stations, use the [Station Wizard](chapters/02-wizard.md#wiz-open). Both routes end with a recording and a saved time interval.

## Contents

| Chapter | Print pages |
| --- | --- |
| [01 · Project and direct station assignment](chapters/01-project.md) | 4–16 |
| [02 · Station Wizard](chapters/02-wizard.md) | 17–25 |
| [03 · Conventional H/V processing](chapters/03-processing.md) | 26–40 |
| [04 · Azimuthal processing](chapters/04-directional.md) | 41–45 |
| [05 · Station and combined results](chapters/05-results.md) | 46–51 |
| [06 · Diagnostics and figure composition](chapters/06-diagnostics-studio.md) | 52–57 |
| [07 · Control and storage reference](chapters/07-reference.md) | 58–62 |

### [01 · Project and direct station assignment](chapters/01-project.md)

- [The project workspace](chapters/01-project.md#hub-workspace)
- [Create a project](chapters/01-project.md#hub-create)
- [Reopen the same project](chapters/01-project.md#hub-reopen)
- [Choose a module](chapters/01-project.md#hub-modules)
- [The Analysis Setup workspace](chapters/01-project.md#analysis-entry)
- [Load recordings into Data Files](chapters/01-project.md#files-load)
- [Read the channel assignments](chapters/01-project.md#files-mapping)
- [Create and identify the station](chapters/01-project.md#station-workspace)
- [Assign one recording](chapters/01-project.md#assign-recording)
- [Set the interval in UTC](chapters/01-project.md#time-interval)
- [Locate the interval in the full recording](chapters/01-project.md#preview-full)
- [Verify after closing and reopening](chapters/01-project.md#preview-reopen)
- [Check the station assignment table](chapters/01-project.md#station-ledger)

### [02 · Station Wizard](chapters/02-wizard.md)

- [Start a batch of stations](chapters/02-wizard.md#wiz-open)
- [Map the station sheet](chapters/02-wizard.md#wiz-input)
- [Group stations by recorder or matching rule](chapters/02-wizard.md#wiz-sensor)
- [Review and accept proposed recordings](chapters/02-wizard.md#wiz-files)
- [Choose a source for one station](chapters/02-wizard.md#wiz-pin)
- [Choose whole-record or station-specific time](chapters/02-wizard.md#wiz-time)
- [Use different intervals of one continuous recording](chapters/02-wizard.md#wiz-share)
- [Resolve a blocker and apply the reviewed changes](chapters/02-wizard.md#wiz-review)
- [Verify the batch assignments after reopening](chapters/02-wizard.md#wiz-reopen)

### [03 · Conventional H/V processing](chapters/03-processing.md)

- [Read the processing workspace](chapters/03-processing.md#proc-map)
- [Assign settings and run Station A](chapters/03-processing.md#proc-run)
- [Read the fresh station result](chapters/03-processing.md#proc-result)
- [Configure the frequency grid and spectral processing](chapters/03-processing.md#proc-spectrum)
- [Review time-domain and spectral rejection settings](chapters/03-processing.md#proc-qc)
- [Configure frequency-domain window rejection](chapters/03-processing.md#proc-fdwra)
- [Inspect the application’s advanced settings](chapters/03-processing.md#proc-advanced)
- [Inspect one curve in both renderers](chapters/03-processing.md#proc-views)
- [Change which windows contribute to H/V](chapters/03-processing.md#proc-windows)
- [Detect candidate peaks and add a manual pick](chapters/03-processing.md#proc-detect)
- [Set peak roles and verify the Hub table](chapters/03-processing.md#proc-roles)
- [Read the SESAME assessment and the activity log](chapters/03-processing.md#proc-assess)
- [Measure the effect of excluding one window](chapters/03-processing.md#window-delta)
- [Compare the edited peak with the Hub record](chapters/03-processing.md#hub-readback)
- [Locate processing messages](chapters/03-processing.md#process-log)

### [04 · Azimuthal processing](chapters/04-directional.md)

- [Run the directional calculation](chapters/04-directional.md#az-run)
- [Read the directional H/V surfaces](chapters/04-directional.md#az-summary)
- [Inspect the frequency–azimuth surface](chapters/04-directional.md#az-surface)
- [Compare peak amplitudes and directional curves](chapters/04-directional.md#az-polar)
- [Export the directional grid and figures](chapters/04-directional.md#az-export)

### [05 · Station and combined results](chapters/05-results.md)

- [Choose a station figure](chapters/05-results.md#res-individual)
- [Select the figure that answers the question](chapters/05-results.md#res-gallery)
- [Export an individual figure or station package](chapters/05-results.md#res-export)
- [Build a combined station curve](chapters/05-results.md#res-combined)
- [Read combined peaks and their distribution](chapters/05-results.md#res-peaks)
- [Save a combined result and export its table](chapters/05-results.md#res-combined-export)

### [06 · Diagnostics and figure composition](chapters/06-diagnostics-studio.md)

- [Configure station diagnostics](chapters/06-diagnostics-studio.md#diag-run)
- [Inspect the spectral evidence at a target peak](chapters/06-diagnostics-studio.md#diag-evidence)
- [Audit window acceptance and rejection](chapters/06-diagnostics-studio.md#diag-window)
- [Open a diagnostic report and verify delivery](chapters/06-diagnostics-studio.md#diag-report)
- [Compose a figure in HV Studio](chapters/06-diagnostics-studio.md#studio-figure)
- [Export a composed figure](chapters/06-diagnostics-studio.md#studio-export)

### [07 · Control and storage reference](chapters/07-reference.md)

- [Project, recording and station controls](chapters/07-reference.md#ref-setup)
- [Station Wizard controls by page](chapters/07-reference.md#ref-wizard)
- [Processing settings and their scope](chapters/07-reference.md#ref-process)
- [Results figure catalogue](chapters/07-reference.md#ref-gallery)
- [What each operation saves](chapters/07-reference.md#ref-storage)

---

[↑ Contents](#contents) · [HV_Pro guides](../README.md) · [All software](../../README.md)
