# HV_Pro · HV Strip

[Start the guide](chapters/01-project.md#hub-launch) · [Contents](#contents) · [Read PDF](pdf/HV-Strip-Operator-Guide.pdf) · [Download PDF (28 pages)](pdf/HV-Strip-Operator-Guide.pdf?raw=true) · [HV_Pro](../README.md)

Start with a velocity profile, calculate its forward response and remove one interface at a time. Compare successive models to see how the peak frequency and amplitude change.

<a href="images/01-cover.png"><img src="images/01-cover.png" width="900" alt="HV Strip Project workspace with checked profiles, layer table, velocity versus depth and Console."></a>

*Figure 1 · The Project workspace. Check the layer order and the last row before running a model.*

- **A** · Tools
- **B** · Files and checked run set
- **C** · Controls
- **D** · Layer table and depth profile
- **E** · Console

**Quick review**  
[Import a profile](chapters/01-project.md#profile-receive)  →  [Check the peak](chapters/02-forward.md#forward-wizard)  →  [Remove an interface](chapters/03-stripping.md#strip-peel)  →  [Read the ledger](chapters/03-stripping.md#strip-ledger)  →  [Compare engines](chapters/04-research.md#research-metrics)

In this example, removing the interface at 4.01 m changes the modeled peak from 16.50 to 18.57 Hz. The response amplitude falls from 11.30 to 2.22. The [step comparison](chapters/03-stripping.md#strip-peel) shows both curves on the same axes.

## Contents

| Chapter | Print pages |
| --- | --- |
| [01 · Projects and velocity profiles](chapters/01-project.md) | 4–12 |
| [02 · Forward response](chapters/02-forward.md) | 13–16 |
| [03 · Progressive stripping](chapters/03-stripping.md) | 17–23 |
| [04 · Engine comparison and field evidence](chapters/04-research.md) | 24–26 |
| [05 · Saved files and interpretation](chapters/05-reference.md) | 27–28 |

### [01 · Projects and velocity profiles](chapters/01-project.md)

- [Open from HV Hub](chapters/01-project.md#hub-launch)
- [Open a standalone session](chapters/01-project.md#standalone-start)
- [Switch tools and recover a hidden panel](chapters/01-project.md#workspace-tools)
- [Set the output folder](chapters/01-project.md#project-create)
- [Restore the project](chapters/01-project.md#project-reopen)
- [Open only an existing Strip result](chapters/01-project.md#run-folder-open)
- [Map the four supplied columns](chapters/01-project.md#profile-receive)
- [Resolve an invalid mapping](chapters/01-project.md#profile-mapping)
- [Queue files and choose a worksheet](chapters/01-project.md#profile-file-queue)
- [Choose the intended Geopsy model](chapters/01-project.md#profile-multiple-models)
- [Assemble separate Vs, Vp and density profiles](chapters/01-project.md#profile-property-set)
- [Select eligible sources from a directory](chapters/01-project.md#profile-folder)
- [Create a model from layers or a pasted table](chapters/01-project.md#profile-manual-paste)
- [Distinguish focus from checked profiles](chapters/01-project.md#profile-scope)
- [Assign a configuration to specific profiles](chapters/01-project.md#profile-assign-settings)
- [Apply or revert a layer edit](chapters/01-project.md#profile-edit)
- [Export a model or remove a duplicate](chapters/01-project.md#profile-export-remove)
- [Inspect external engine paths](chapters/01-project.md#app-preferences)
- [Locate an error or a completed operation](chapters/01-project.md#jobs-console)

### [02 · Forward response](chapters/02-forward.md)

- [Select an engine in Setup](chapters/02-forward.md#forward-engine)
- [Specify the requested band](chapters/02-forward.md#forward-band)
- [Run the focused model](chapters/02-forward.md#forward-run)
- [Read a guided or manual pick](chapters/02-forward.md#forward-wizard)
- [Write the curve and shown picks](chapters/02-forward.md#forward-save)
- [Inspect All Profiles and its spread](chapters/02-forward.md#forward-ensemble)

### [03 · Progressive stripping](chapters/03-stripping.md)

- [Choose workflow or engine only](chapters/03-stripping.md#strip-setup)
- [Read the new model after one peel](chapters/03-stripping.md#strip-peel)
- [Navigate the modeled steps](chapters/03-stripping.md#strip-wizard)
- [Identify the interfaces contributing to a peak](chapters/03-stripping.md#strip-ledger)
- [Check a detection rule](chapters/03-stripping.md#strip-method)
- [Compare an identified peak across steps](chapters/03-stripping.md#strip-tracks)
- [Edit and finish on a separate copy](chapters/03-stripping.md#strip-manual)
- [Read the overlay, summary and figures](chapters/03-stripping.md#strip-outputs)
- [Check a reopened folder](chapters/03-stripping.md#strip-recover)

### [04 · Engine comparison and field evidence](chapters/04-research.md)

- [Set the study population and engines](chapters/04-research.md#research-inputs)
- [Read each phase outcome](chapters/04-research.md#research-phases)
- [Compare corresponding detected peaks](chapters/04-research.md#research-metrics)
- [Check field-validation availability](chapters/04-research.md#research-field)

### [05 · Saved files and interpretation](chapters/05-reference.md)

- [Locate the numerical source](chapters/05-reference.md#output-files)
- [Use the label and evidence together](chapters/05-reference.md#interpretation-key)

---

[↑ Contents](#contents) · [HV_Pro guides](../README.md) · [All software](../../README.md)
