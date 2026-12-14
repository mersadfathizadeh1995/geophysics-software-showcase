<a name="chapter"></a>
# 06 · Diagnostics and figure composition

*HV_Pro › HVSR Analysis · Print pp. 52–57*

[← Station and combined results](05-results.md) · [Contents](../README.md#contents) · [Control and storage reference →](07-reference.md)

Choose a processed station. Follow its spectra and windows into the diagnostic report. The final two procedures use HV Studio to compose a separate figure.

### In this chapter

- [Configure station diagnostics](#diag-run)
- [Inspect the spectral evidence at a target peak](#diag-evidence)
- [Audit window acceptance and rejection](#diag-window)
- [Open a diagnostic report and verify delivery](#diag-report)
- [Compose a figure in HV Studio](#studio-figure)
- [Export a composed figure](#studio-export)

<a name="diag-run"></a>
## Configure station diagnostics

*HV Diag*

Open Results → Diagnostics. Select a station with a conventional result. Choose the module and check its input availability before running.

Spectral Evidence / SESAME uses a target peak for the guided evidence run. Window & Rejection Audit works from the processed windows. Configure the intended module, apply its settings to the selected station or selection, then choose **Run** focused or **Run** selected.

<a href="../images/49-diag-run.png"><img src="../images/49-diag-run.png" width="900" alt="Configure station diagnostics. Stations, diagnostic module settings and the workspace before a diagnostic run."></a>

*Stations, diagnostic module settings and the workspace before a diagnostic run.*

**Check.** The settings and outputs belong to the selected module and station. Read the resulting status and run selection before interpreting an earlier result. A changed setting can make a previous run stale.

[↑ Chapter 6](#chapter) · [All procedures](../README.md#contents)

<a name="diag-evidence"></a>
## Inspect the spectral evidence at a target peak

*HV Diag*

Select a completed Spectral Evidence / SESAME run. Summary identifies the target and reports availability. Switch to Figures and choose a diagnostic in the list.

Inspect the component overlay and panels, absolute log spectra, peak-support zoom, selected-window audit, accepted/rejected comparison, H/V heatmap and mean/median comparison. Compare evidence near the chosen frequency rather than treating a single large amplitude as a unique interface.

<a href="../images/50-diag-evidence.png"><img src="../images/50-diag-evidence.png" width="900" alt="Inspect the spectral evidence at a target peak. Spectral diagnostic figure selection and the component plots."></a>

*Spectral diagnostic figure selection and the component plots.*

**Check.** This run produced eight figures and six tables. In Tables, choose an artifact to inspect the corresponding values or open its CSV. Read unavailable criteria in the context of the acquisition and window data.

[↑ Chapter 6](#chapter) · [All procedures](../README.md#contents)

<a name="diag-window"></a>
## Audit window acceptance and rejection

*HV Diag*

Select Window & Rejection Audit, run it, and open its Summary, Figures and Tables. Use it to account for the retained station windows.

Start with acceptance counts, reason breakdown and the time line. Inspect the accepted/rejected curves, the shadow-median comparison and the window H/V heatmap. A Cox-FDWRA audit requires the associated rejection evidence.

<a href="../images/51-diag-window.png"><img src="../images/51-diag-window.png" width="900" alt="Audit window acceptance and rejection. Window-audit figures and the table of window decisions."></a>

*Window-audit figures and the table of window decisions.*

**Check.** The example package contained seven figures and four tables. Inspect a row’s window index and decision alongside the figure. Changes to scientific membership are made in Process. These diagnostic tables document the run.

[↑ Chapter 6](#chapter) · [All procedures](../README.md#contents)

<a name="diag-report"></a>
## Open a diagnostic report and verify delivery

*HV Diag*

On the Summary page of the intended diagnostic run, select Open HTML report. Open run folder locates its associated files.

Follow a figure or table link inside the local report. Check the station, module, run and target before sending an artifact. If an AI packet was requested, it is a separate local output. The report and the editable project serve different purposes.

<a href="../images/52-diag-report.png"><img src="../images/52-diag-report.png" width="900" alt="Open a diagnostic report and verify delivery. The diagnostic Summary and a local HTML report from the same run."></a>

*The diagnostic Summary and a local HTML report from the same run.*

**Check.** Both report actions returned local HTML files. All 14 relative links in the spectral package and all 11 in the window-audit package resolved. Reopen the project in the Hub and check its station table before beginning another module.

[↑ Chapter 6](#chapter) · [All procedures](../README.md#contents)

<a name="studio-figure"></a>
## Compose a figure in HV Studio

*HV Studio*

From Results → Individual, select Open **HV Studio**. The new workspace starts empty. Open + Figure to select a figure type and a station.

Choose HV curve + windows + peaks and Station A. Adding the figure creates the first sheet. For an aggregate, return to Results → Combined and use Open **HV Studio** there. That route first saves Combined current. Select Combined HV curve and the two-station combined source.

<a href="../images/53-studio-figure.png"><img src="../images/53-studio-figure.png" width="900" alt="Compose a figure in HV Studio. The station figure on its first sheet and the source selector used to create it."></a>

*The station figure on its first sheet and the source selector used to create it.*

**Check.** Use the canvas toolbar button Fit All to see the sheet. Closing Studio returns to the Results tab that launched it.

[↑ Chapter 6](#chapter) · [All procedures](../README.md#contents)

<a name="studio-export"></a>
## Export a composed figure

*HV Studio*

In **HV Studio** select the composed figure, then open **Properties** → Export. Enter the output settings and use Export Figure.

Open the exported image and check its axis labels, legend and page margins. The combined figure in the example produced a 1,390 × 970 PNG. Keep the Results snapshot and any source data needed to rebuild the figure.

<a href="../images/54-studio-export.png"><img src="../images/54-studio-export.png" width="900" alt="Export a composed figure. HV Studio export settings for the two-station combined figure."></a>

*HV Studio export settings for the two-station combined figure.*

**Check.** In the tested build, Save project as… created a .hvstudio directory. **Open project**… entered that directory and did not reopen the sheet. The package reader recovered one subplot. Retain the exported figure for delivery.

[↑ Chapter 6](#chapter) · [All procedures](../README.md#contents)

---

[← Station and combined results](05-results.md) · [Contents](../README.md#contents) · [Control and storage reference →](07-reference.md)

[Read PDF](../pdf/HV-Pro-HVSR-Analysis.pdf) · [Download PDF (62 pages)](../pdf/HV-Pro-HVSR-Analysis.pdf?raw=true)
