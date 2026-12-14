# HV_Pro · Illustrated tutorials

[All software](../README.md) · [Create a Hub project](hvsr_analysis/README.md#hub-create) · [Choose a module](hvsr_analysis/README.md#hub-modules)

HV Hub keeps station records and saved results together. Open a complete tutorial below or expand its contents to jump to an individual procedure.

| Starting point | Tutorial |
| --- | --- |
| Three-component recordings | [HVSR Analysis](hvsr_analysis/README.md) |
| Station peaks, boreholes and surface observations | [Bedrock Mapping](bedrock_mapping/README.md) |
| A measured H/V curve | [HV Invert](hv_invert/README.md) |
| A layered velocity profile | [HV Strip](hv_strip/README.md) |

## [HVSR Analysis](hvsr_analysis/README.md)

Assign three-component recordings to stations, choose processing settings and check the accepted time windows. Review conventional and azimuthal H/V, edit peak assignments and verify the saved station results in HV Hub.

<a href="images/analysis.png"><img src="images/analysis.png" width="900" alt="Interactive HVSR Analysis window with station selection, windowing controls, individual spectra, Properties and the peak table"></a>

*Station A uses 11 of 23 windows. The red star marks the primary peak, while the orange circles identify secondary peaks.*

**[Open the complete HVSR Analysis tutorial](hvsr_analysis/README.md)** · [Download PDF (62 pages)](hvsr_analysis/pdf/HV-Pro-HVSR-Analysis.pdf?raw=true)

<details>
<summary><strong>HVSR Analysis contents · 7 chapters · 59 topics</strong></summary>

**[01 · Project and direct station assignment](hvsr_analysis/README.md#chapter-01)**

- [The project workspace](hvsr_analysis/README.md#hub-workspace)
- [Create a project](hvsr_analysis/README.md#hub-create)
- [Reopen the same project](hvsr_analysis/README.md#hub-reopen)
- [Choose a module](hvsr_analysis/README.md#hub-modules)
- [The Analysis Setup workspace](hvsr_analysis/README.md#analysis-entry)
- [Load recordings into Data Files](hvsr_analysis/README.md#files-load)
- [Read the channel assignments](hvsr_analysis/README.md#files-mapping)
- [Create and identify the station](hvsr_analysis/README.md#station-workspace)
- [Assign one recording](hvsr_analysis/README.md#assign-recording)
- [Set the interval in UTC](hvsr_analysis/README.md#time-interval)
- [Locate the interval in the full recording](hvsr_analysis/README.md#preview-full)
- [Verify after closing and reopening](hvsr_analysis/README.md#preview-reopen)
- [Check the station assignment table](hvsr_analysis/README.md#station-ledger)

**[02 · Station Wizard](hvsr_analysis/README.md#chapter-02)**

- [Start a batch of stations](hvsr_analysis/README.md#wiz-open)
- [Map the station sheet](hvsr_analysis/README.md#wiz-input)
- [Group stations by recorder or matching rule](hvsr_analysis/README.md#wiz-sensor)
- [Review and accept proposed recordings](hvsr_analysis/README.md#wiz-files)
- [Choose a source for one station](hvsr_analysis/README.md#wiz-pin)
- [Choose whole-record or station-specific time](hvsr_analysis/README.md#wiz-time)
- [Use different intervals of one continuous recording](hvsr_analysis/README.md#wiz-share)
- [Resolve a blocker and apply the reviewed changes](hvsr_analysis/README.md#wiz-review)
- [Verify the batch assignments after reopening](hvsr_analysis/README.md#wiz-reopen)

**[03 · Conventional H/V processing](hvsr_analysis/README.md#chapter-03)**

- [Read the processing workspace](hvsr_analysis/README.md#proc-map)
- [Assign settings and run Station A](hvsr_analysis/README.md#proc-run)
- [Read the fresh station result](hvsr_analysis/README.md#proc-result)
- [Configure the frequency grid and spectral processing](hvsr_analysis/README.md#proc-spectrum)
- [Review time-domain and spectral rejection settings](hvsr_analysis/README.md#proc-qc)
- [Configure frequency-domain window rejection](hvsr_analysis/README.md#proc-fdwra)
- [Inspect the application’s advanced settings](hvsr_analysis/README.md#proc-advanced)
- [Inspect one curve in both renderers](hvsr_analysis/README.md#proc-views)
- [Change which windows contribute to H/V](hvsr_analysis/README.md#proc-windows)
- [Detect candidate peaks and add a manual pick](hvsr_analysis/README.md#proc-detect)
- [Set peak roles and verify the Hub table](hvsr_analysis/README.md#proc-roles)
- [Read the SESAME assessment and the activity log](hvsr_analysis/README.md#proc-assess)
- [Measure the effect of excluding one window](hvsr_analysis/README.md#window-delta)
- [Compare the edited peak with the Hub record](hvsr_analysis/README.md#hub-readback)
- [Locate processing messages](hvsr_analysis/README.md#process-log)

**[04 · Azimuthal processing](hvsr_analysis/README.md#chapter-04)**

- [Run the directional calculation](hvsr_analysis/README.md#az-run)
- [Read the directional H/V surfaces](hvsr_analysis/README.md#az-summary)
- [Inspect the frequency–azimuth surface](hvsr_analysis/README.md#az-surface)
- [Compare peak amplitudes and directional curves](hvsr_analysis/README.md#az-polar)
- [Export the directional grid and figures](hvsr_analysis/README.md#az-export)

**[05 · Station and combined results](hvsr_analysis/README.md#chapter-05)**

- [Choose a station figure](hvsr_analysis/README.md#res-individual)
- [Select the figure that answers the question](hvsr_analysis/README.md#res-gallery)
- [Export an individual figure or station package](hvsr_analysis/README.md#res-export)
- [Build a combined station curve](hvsr_analysis/README.md#res-combined)
- [Read combined peaks and their distribution](hvsr_analysis/README.md#res-peaks)
- [Save a combined result and export its table](hvsr_analysis/README.md#res-combined-export)

**[06 · Diagnostics and figure composition](hvsr_analysis/README.md#chapter-06)**

- [Configure station diagnostics](hvsr_analysis/README.md#diag-run)
- [Inspect the spectral evidence at a target peak](hvsr_analysis/README.md#diag-evidence)
- [Audit window acceptance and rejection](hvsr_analysis/README.md#diag-window)
- [Open a diagnostic report and verify delivery](hvsr_analysis/README.md#diag-report)
- [Compose a figure in HV Studio](hvsr_analysis/README.md#studio-figure)
- [Export a composed figure](hvsr_analysis/README.md#studio-export)

**[07 · Control and storage reference](hvsr_analysis/README.md#chapter-07)**

- [Project, recording and station controls](hvsr_analysis/README.md#ref-setup)
- [Station Wizard controls by page](hvsr_analysis/README.md#ref-wizard)
- [Processing settings and their scope](hvsr_analysis/README.md#ref-process)
- [Results figure catalogue](hvsr_analysis/README.md#ref-gallery)
- [What each operation saves](hvsr_analysis/README.md#ref-storage)

</details>

## [Bedrock Mapping](bedrock_mapping/README.md)

Combine station peaks and shear-wave velocities with borehole contacts and ground observations. Build point collections, interpolate surfaces and check their elevations along a section.

<a href="images/surfaces.png"><img src="images/surfaces.png" width="900" alt="Bedrock Mapping Results and layer controls next to the 3D Map with separate ground and bedrock surfaces and colour scales"></a>

*Select a surface in Results to adjust its appearance on the map. The 3D view shows the transparent ground surface above bedrock with 10× vertical exaggeration.*

**[Open the complete Bedrock Mapping tutorial](bedrock_mapping/README.md)** · [Download PDF (51 pages)](bedrock_mapping/pdf/HV-Bedrock-Mapping-Operator-Guide.pdf?raw=true)

<details>
<summary><strong>Bedrock Mapping contents · 5 chapters · 43 topics</strong></summary>

**[01 · Project and observations](bedrock_mapping/README.md#chapter-01)**

- [Open the mapping workspace](bedrock_mapping/README.md#bm-open)
- [Locate the controls, results and log](bedrock_mapping/README.md#bm-shell)
- [Save edits and identify derived results](bedrock_mapping/README.md#bm-save)
- [Establish the coordinate and unit references](bedrock_mapping/README.md#bm-site)
- [Set up an interpreted horizon](bedrock_mapping/README.md#bm-horizon)
- [Inspect stations, peaks and assigned velocity](bedrock_mapping/README.md#bm-stations)
- [Import boreholes and read their contacts](bedrock_mapping/README.md#bm-holes)
- [Work with a station or borehole’s nested table](bedrock_mapping/README.md#bm-nested)
- [Calculate a velocity from layered records](bedrock_mapping/README.md#bm-workbook)
- [Review a tabular import before accepting it](bedrock_mapping/README.md#bm-known)
- [Add ground observations and inspect coverage](bedrock_mapping/README.md#bm-ground)

**[02 · Boundaries, depths and point collections](bedrock_mapping/README.md#chapter-02)**

- [Define the footprint and select a clipping boundary](bedrock_mapping/README.md#bm-boundary)
- [Calculate peak-based depth and check the arithmetic](bedrock_mapping/README.md#bm-depth)
- [Compare depth methods and calibrate with boreholes](bedrock_mapping/README.md#bm-calibrate)
- [Choose a preset or define a quantity](bedrock_mapping/README.md#bm-points)
- [Review, save and verify a collection](bedrock_mapping/README.md#bm-review)
- [Collect and transfer a scalar such as Vs](bedrock_mapping/README.md#bm-scalar)

**[03 · Interpolation, extraction and quality control](bedrock_mapping/README.md#chapter-03)**

- [Configure an interpolation and inspect preflight](bedrock_mapping/README.md#bm-interp)
- [Inspect dependencies before updating or deleting](bedrock_mapping/README.md#bm-update)
- [Compare a saved model with a new build](bedrock_mapping/README.md#bm-method)
- [Read the grid limit and the valid footprint](bedrock_mapping/README.md#bm-mask)
- [Sample a surface at pasted locations](bedrock_mapping/README.md#bm-extract)
- [Derive a second physical quantity](bedrock_mapping/README.md#bm-difference)
- [Evaluate held-out predictions](bedrock_mapping/README.md#bm-qc)
- [Distinguish point checks from drilled lower bounds](bedrock_mapping/README.md#bm-checks)

**[04 · Maps, logs and cross-sections](bedrock_mapping/README.md#chapter-04)**

- [Control a layer without changing its data](bedrock_mapping/README.md#bm-layers)
- [Configure shared labels and per-point display](bedrock_mapping/README.md#bm-labels)
- [Inspect contours on a plan map](bedrock_mapping/README.md#bm-map)
- [Separate relief, colour and exaggeration](bedrock_mapping/README.md#bm-3d)
- [Inspect the native 3D scene and its scale](bedrock_mapping/README.md#bm-camera)
- [Define a section and choose its source surfaces](bedrock_mapping/README.md#bm-sections)
- [Bind a section to a specific model](bedrock_mapping/README.md#bm-pin)
- [Read an observation’s chainage and offset](bedrock_mapping/README.md#bm-projection)
- [Compare the profile with and without observations](bedrock_mapping/README.md#bm-plain)
- [Compare a modeled section with a logged contact](bedrock_mapping/README.md#bm-log)
- [Inspect a log and compose a section sheet](bedrock_mapping/README.md#bm-sheet)

**[05 · Delivery and independent verification](bedrock_mapping/README.md#chapter-05)**

- [Choose the contents of a delivery](bedrock_mapping/README.md#bm-export)
- [Choose labels and opening visibility in Google Earth](bedrock_mapping/README.md#bm-earth)
- [Produce publication figures and section sheets](bedrock_mapping/README.md#bm-figures)
- [Deliver tabular and CAD coordinates](bedrock_mapping/README.md#bm-cad)
- [Preview an output and verify its recipient file](bedrock_mapping/README.md#bm-preview)
- [Verify a delivery using its numbers](bedrock_mapping/README.md#bm-readback)
- [Read the finished depth map and trace discrepancies](bedrock_mapping/README.md#bm-trouble)

</details>

## [HV Invert](hv_invert/README.md)

Select the fitting band and model bounds, run a search and compare the H/V curves and shear-wave velocity profiles of the ranked models.

<a href="images/inversion.png"><img src="images/inversion.png" width="900" alt="HV Invert Results workspace with ranked models, the observed and modeled H/V curves, velocity profiles and Layers controls"></a>

*The best-ranked model reproduces the peak frequency, but only 31 of 148 normalized samples lie within ±σ. Check the fit across the full band before transferring the profile.*

**[Open the complete HV Invert tutorial](hv_invert/README.md)** · [Download PDF (43 pages)](hv_invert/pdf/HV-Invert-Operator-Guide.pdf?raw=true)

<details>
<summary><strong>HV Invert contents · 5 chapters · 40 topics</strong></summary>

**[01 · Project and observations](hv_invert/README.md#chapter-01)**

- [Launch for an HV Pro project](hv_invert/README.md#entry-hv-hub)
- [Identify the workbench regions](hv_invert/README.md#entry-workbench)
- [Open the standalone workbench](hv_invert/README.md#entry-standalone)
- [Open a saved inversion folder](hv_invert/README.md#entry-saved-folder)
- [Load an observed H/V curve](hv_invert/README.md#data-observed-file)
- [Select the inversion frequency band](hv_invert/README.md#data-fit-band)
- [Select observed-scale or uniform uncertainty](hv_invert/README.md#data-uncertainty)
- [Review imported, detected and manually picked peaks](hv_invert/README.md#data-peak-evidence)

**[02 · Bounds and model assumptions](hv_invert/README.md#chapter-02)**

- [Review the four starting depth scenarios](hv_invert/README.md#bounds-four-scenarios)
- [Build or revise a layered setup](hv_invert/README.md#bounds-custom-layered)
- [Add different structural assumptions](hv_invert/README.md#bounds-structural-alternatives)
- [Load or enter known shallow Vs layers](hv_invert/README.md#bounds-known-vs-profile)
- [Constrain parameterization and inspect effective limits](hv_invert/README.md#bounds-search-constraints)
- [Use a supplied Param Studio document](hv_invert/README.md#bounds-import-parameterization)
- [Create, review and apply a Param Studio setup](hv_invert/README.md#bounds-author-parameterization)
- [Use supplied bounds JSON](hv_invert/README.md#bounds-import-json)
- [Set inversion acceptance and scoring rules](hv_invert/README.md#bounds-scored-constraints)
- [Prepare checked setups and sample their feasible starting models](hv_invert/README.md#bounds-prepare-preview)

**[03 · Inversion and monitoring](hv_invert/README.md#chapter-03)**

- [Configure the primary and secondary peak terms](hv_invert/README.md#run-peak-objective)
- [Choose the curve objective and roughness terms](hv_invert/README.md#run-curve-objective)
- [Choose normalized or absolute fit before running](hv_invert/README.md#run-normalization)
- [Set the HVf solver and frequency grid](hv_invert/README.md#run-forward-preferences)
- [Set Phase 1 particle-swarm search](hv_invert/README.md#run-phase-one)
- [Choose Phase 2 refinement and optional polish](hv_invert/README.md#run-refinement)
- [Review checked cases, seeds and worker budget](hv_invert/README.md#run-review-jobs)
- [Start the checked jobs](hv_invert/README.md#run-start-sequential)
- [Use live fit, Vs and convergence together](hv_invert/README.md#run-watch-live)
- [Cancel a run or diagnose an unsuccessful case](hv_invert/README.md#run-recover)

**[04 · Results and profile transfer](hv_invert/README.md#chapter-04)**

- [Inspect rankings and choose a comparison group](hv_invert/README.md#results-rank-group)
- [Inspect individual curves and the Vs ensemble](hv_invert/README.md#results-show-models)
- [Verify what ±σ means](hv_invert/README.md#results-sigma-readback)
- [Recompute site parameters for the best-ranked profile](hv_invert/README.md#results-site-parameters)
- [Export a calculation bundle with Save config](hv_invert/README.md#run-save-config)
- [Restore input project/bundle settings and any packaged results](hv_invert/README.md#results-reopen-project)
- [Reopen completed or partial results from disk](hv_invert/README.md#results-reopen-folder)
- [Return to the Hub and refresh project evidence](hv_invert/README.md#hub-invert-refresh)
- [Transfer one retained profile into HV Strip](hv_invert/README.md#results-strip-handoff)

**[05 · Fit comparison, transfer recipe and glossary](hv_invert/README.md#chapter-05)**

- [Fit comparison](hv_invert/README.md#fit-comparison)
- [Profile transfer recipe](hv_invert/README.md#transfer-recipe)
- [Glossary](hv_invert/README.md#glossary)

</details>

## [HV Strip](hv_strip/README.md)

Load a velocity profile, compute its forward response and remove one interface at a time. Use the Step Wizard to compare the H/V peak and the velocity profile at successive steps.

<a href="images/strip.png"><img src="images/strip.png" width="900" alt="HV Strip Step Wizard with the original model selected, two stripping steps, the peak and layer profile, and interface controls"></a>

*The original model has a peak at 16.50 Hz. Select the second step to see how removing the deeper interface shifts it to 18.57 Hz.*

**[Open the complete HV Strip tutorial](hv_strip/README.md)** · [Download PDF (28 pages)](hv_strip/pdf/HV-Strip-Operator-Guide.pdf?raw=true)

<details>
<summary><strong>HV Strip contents · 5 chapters · 40 topics</strong></summary>

**[01 · Projects and velocity profiles](hv_strip/README.md#chapter-01)**

- [Open from HV Hub](hv_strip/README.md#hub-launch)
- [Open a standalone session](hv_strip/README.md#standalone-start)
- [Switch tools and recover a hidden panel](hv_strip/README.md#workspace-tools)
- [Set the output folder](hv_strip/README.md#project-create)
- [Restore the project](hv_strip/README.md#project-reopen)
- [Open only an existing Strip result](hv_strip/README.md#run-folder-open)
- [Map the four supplied columns](hv_strip/README.md#profile-receive)
- [Resolve an invalid mapping](hv_strip/README.md#profile-mapping)
- [Queue files and choose a worksheet](hv_strip/README.md#profile-file-queue)
- [Choose the intended Geopsy model](hv_strip/README.md#profile-multiple-models)
- [Assemble separate Vs, Vp and density profiles](hv_strip/README.md#profile-property-set)
- [Select eligible sources from a directory](hv_strip/README.md#profile-folder)
- [Create a model from layers or a pasted table](hv_strip/README.md#profile-manual-paste)
- [Distinguish focus from checked profiles](hv_strip/README.md#profile-scope)
- [Assign a configuration to specific profiles](hv_strip/README.md#profile-assign-settings)
- [Apply or revert a layer edit](hv_strip/README.md#profile-edit)
- [Export a model or remove a duplicate](hv_strip/README.md#profile-export-remove)
- [Inspect external engine paths](hv_strip/README.md#app-preferences)
- [Locate an error or a completed operation](hv_strip/README.md#jobs-console)

**[02 · Forward response](hv_strip/README.md#chapter-02)**

- [Select an engine in Setup](hv_strip/README.md#forward-engine)
- [Specify the requested band](hv_strip/README.md#forward-band)
- [Run the focused model](hv_strip/README.md#forward-run)
- [Read a guided or manual pick](hv_strip/README.md#forward-wizard)
- [Write the curve and shown picks](hv_strip/README.md#forward-save)
- [Inspect All Profiles and its spread](hv_strip/README.md#forward-ensemble)

**[03 · Progressive stripping](hv_strip/README.md#chapter-03)**

- [Choose workflow or engine only](hv_strip/README.md#strip-setup)
- [Read the new model after one peel](hv_strip/README.md#strip-peel)
- [Navigate the modeled steps](hv_strip/README.md#strip-wizard)
- [Identify the interfaces contributing to a peak](hv_strip/README.md#strip-ledger)
- [Check a detection rule](hv_strip/README.md#strip-method)
- [Compare an identified peak across steps](hv_strip/README.md#strip-tracks)
- [Edit and finish on a separate copy](hv_strip/README.md#strip-manual)
- [Read the overlay, summary and figures](hv_strip/README.md#strip-outputs)
- [Check a reopened folder](hv_strip/README.md#strip-recover)

**[04 · Engine comparison and field evidence](hv_strip/README.md#chapter-04)**

- [Set the study population and engines](hv_strip/README.md#research-inputs)
- [Read each phase outcome](hv_strip/README.md#research-phases)
- [Compare corresponding detected peaks](hv_strip/README.md#research-metrics)
- [Check field-validation availability](hv_strip/README.md#research-field)

**[05 · Saved files and interpretation](hv_strip/README.md#chapter-05)**

- [Locate the numerical source](hv_strip/README.md#output-files)
- [Use the label and evidence together](hv_strip/README.md#interpretation-key)

</details>

[↑ Back to HV_Pro](#hv_pro--illustrated-tutorials) · [All software](../README.md)
