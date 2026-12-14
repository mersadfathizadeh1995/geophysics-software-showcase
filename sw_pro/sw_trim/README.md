# SW_Pro · SW_Trim

**Part II** · Windows `0.1.0` · [Download PDF (10 pages)](pdf/SW_Pro_Part_02.pdf?raw=true) · [Contents](#contents) · [Part I · SW_Transform](../sw_transform/README.md)

Use SW_Trim to combine active and passive dispersion data, edit measured curves and save group averages for inversion in Dinver.

Start with the three marked runs from [Part I · SW_Transform](../sw_transform/README.md) or go directly to [active files](#load-an-active-result-from-its-files) or [passive files](#load-passive-files-with-their-k-limits).

<a href="images/01-trim-contents.png"><img src="images/01-trim-contents.png" width="540" alt="Two measured Love-wave branches with black group averages and vertical scatter bars on the frequency plot."></a>

*Two measured Love-wave branches with their saved group averages on a frequency plot.*

## Contents

| Chapter | Procedures |
| --- | --- |
| **Load dispersion data** | [Import marked runs from SW_Transform](#import-marked-runs-from-sw_transform) · [Load an active result from its files](#load-an-active-result-from-its-files) · [Load passive files with their k-limits](#load-passive-files-with-their-k-limits) |
| **Inspect and edit curves** | [Switch datasets, files and individual curves](#switch-datasets-files-and-individual-curves) · [Read both canvases and set their properties](#read-both-canvases-and-set-their-properties) · [Delete points and check the edit](#delete-points-and-check-the-edit) · [Show a spectrum, a wavelength line or passive k-limits](#show-a-spectrum-a-wavelength-line-or-passive-k-limits) |
| **Average and deliver** | [Create a group and inspect its average](#create-a-group-and-inspect-its-average) · [Save the group averages for Dinver](#save-the-group-averages-for-dinver) |

## Import marked runs from SW_Transform

*SW Pro › SW Trim › Data › + Add › From SW_Transform project…*

Begin in `MASW_Example` with the three marked full-spread runs from Part I. SW Trim reads the linked SW_Transform project and lists each run under its acquisition.

1. **Open SW Trim** from the Hub. On the **Data** sub-tab choose **+ Add** and **From SW_Transform project…**. The sibling transform project opens automatically.
2. Choose **New dataset…** and enter Rayleigh, or select Rayleigh if it exists. Enable **Marked runs only**. Tick the Hammer and Vibroseis runs and leave each selection on **Combined**. Click **Import**.
3. Open the same dialog again. Choose Love as the destination and tick its Hammer run. Check the acquisition and midpoint before importing.

<a href="images/02-trim-project.png"><img src="images/02-trim-project.png" width="900" alt="Project import menu, checked combined hammer and vibroseis runs, and the imported Rayleigh records."></a>

*The star identifies a marked run. Tick the box to import it. Combined includes its source positions and companion spectrum.*

**Check** · Rayleigh contains `8` hammer and `4` vibroseis source curves. Love contains `8` hammer source curves.

[↑ Contents](#contents)

## Load an active result from its files

*Data › + Add › Data files…*

Use this route when you have the output files directly. The example repeats Rayleigh / Hammer in a separate dataset named **Files example** so it can also be used for practice.

1. Select the destination dataset. Choose **+ Add**, **Data files…**, then **+ Add files…**. In `midpoint_23.0m` select `combined_mid23.0m_fdbf.csv`.
2. In that row, click the **Spectrum** cell (…) and select `combined_mid23.0m_fdbf_spectrum.npz` from the same folder. Check the acquisition as well as the filename. The two hammer runs use the same basename.
3. Click **Add & Load**. Check **Curves**, **Array**, **Shots** and **Spectrum** in the **Data** table. The spectrum check here records availability. Its display is controlled on **Curves**.

<a href="images/03-trim-files.png"><img src="images/03-trim-files.png" width="834" alt="Matching spectrum attached to the active CSV, the Add &amp; Load button and eight loaded curves."></a>

*The array is 24 receivers at 2 m. Keeping the run sidecars alongside the files lets this example recover its geometry.*

**Check** · Both import routes give the same `8,977` frequency–velocity pairs across eight sources and the same spectrum file.

[↑ Contents](#contents)

## Load passive files with their k-limits

*Data › + Add › Passive + k-limits…*

Load the passive array results into the corresponding wave dataset. Each file has its own wavenumber limits.

1. Select Rayleigh. Choose **+ Add** → **Passive + k-limits…**. Use **+ Add files…** to stage `MAM_ARTBF.max` and set **Wave** to Rayleigh.
2. Click its **K-limits** cell, choose **Load from file…**, and open the `klimits.csv` from that same processing run. Confirm the two values. Repeat per row and click **Add & Load**.
3. Switch to Love and repeat for `MAM_LDS3.max` with **Wave** set to Love. The remaining files follow the same procedure.

<a href="images/04-trim-passive.png"><img src="images/04-trim-passive.png" width="900" alt="Six Rayleigh and four Love files with individual wavenumber limits and the Load from file dialog."></a>

*Each row retains its own wave and limits. The k-limits dialog in C belongs to one file.*

**Files in this example**

| Rayleigh files (MAM_ prefix) | Love files (MAM_ prefix) |
| --- | --- |
| ARTBF, RTBF, Conventional, ARDS, ConventionalRayleigh, Capon | `LDS3, CaponTransverse, LDS2, ConventionalTransverse` |

**Check** · The example contains six passive Rayleigh files and four passive Love files. The two illustrated runs display `0.0810–0.2114 rad/m`.

[↑ Contents](#contents)

## Switch datasets, files and individual curves

*Curves › Data Tree · Layers › Data*

A dataset is the active workspace. A file can supply several source curves. Open **Curves** directly from **Data**.

<a href="images/05-trim-workspace.png"><img src="images/05-trim-workspace.png" width="900" alt="Data Tree and Layers around the frequency plot, with examples of a disabled file and a hidden source."></a>

*The left tree selects datasets and files. The right tree controls the individual source layers. The central plot uses frequency in hertz.*

- **A** · In **Data Tree**, click the name of the dataset you want to view. Its files expand and the canvas changes to that dataset.
- **B** · Use the check beside a file to include or exclude the entire file from the working view. Restore the check to bring its curves back.
- **C** · To hide just one curve, open **Layers** → **Data**, expand the file and clear that curve’s check. Its siblings stay visible. Select **Files example** for the practice edits.

**Check** · With the file enabled you can switch off a single source curve while the other sources remain on the plot.

[↑ Contents](#contents)

## Read both canvases and set their properties

*Curves › Properties › General › View mode*

The same observation can be plotted against frequency or wavelength. Phase velocity stays on the vertical axis of both plots.

1. In **Properties** → **General**, choose **Both panels**. The frequency plot is on the left and the wavelength plot is on the right. At `15 Hz` the `−5 m` source has $v = 153.56\,\mathrm{m/s}$, giving $\lambda = v/f = 10.24\,\mathrm{m}$.
2. **General** controls the grid, axis scale and ticks. Frequency ticks are in Hz and wavelength ticks are in metres. Open **Legend** to choose which entries appear and which plot carries them.
3. For the colour or symbol of one measured source, right-click its row in **Layers** → **Data** and choose **Layer Settings…**. Return to **Properties** → **General** and choose **Frequency (V–f)** for the remaining procedures.

<a href="images/06-trim-dual.png"><img src="images/06-trim-dual.png" width="900" alt="The same source against frequency and wavelength, with the General view selector and Legend properties."></a>

*A shows one hammer source against frequency (Hz) on the left and wavelength (m) on the right. B and C show the General and Legend tabs.*

**Check** · The next steps use one frequency canvas. A wavelength guide can also be drawn on that canvas.

[↑ Contents](#contents)

## Delete points and check the edit

*Curves › Actions › Box Select Tool*

Practice on **Files example**, with the source curves you want to edit visible. The two clusters below the isolated highest point make a clear test.

1. Click **Box Select Tool**. Drag a tight rectangle around the blue and purple clusters shown in B. Check its edges before deleting.
2. Click **Delete**, or press the **Delete** key with the plot active. Compare the same part of the frequency plot. Points from visible layers inside the selection are removed.
3. Click **Undo**. Check that both clusters return in the same positions. Use **Save Project** to retain an intended edit in your working project.

<a href="images/07-trim-delete.png"><img src="images/07-trim-delete.png" width="863" alt="Box Select Tool and Delete above matching views of the points before deletion, after deletion and after Undo."></a>

*The dashed outline is the actual selection. Each detail shows the same portion of the frequency canvas.*

**Check** · The two clusters disappear after **Delete** and return after **Undo**. The three details use identical axes and bounds.

[↑ Contents](#contents)

## Show a spectrum, a wavelength line or passive k-limits

*Curves › Layers › Overlays*

Keep the frequency plot active. The following overlays answer three different questions and can be switched independently.

1. **Spectrum.** Select **Files example**. On **Spectrum** use **All Off**, then tick the `−5 m` source to see its energy image behind the points. Clear it when you finish the comparison.
2. **Wavelength.** Under **λ Lines** → **Compute**, click **Compute λ Lines**. Under **Lines** keep the desired source checked. The `−5 m` record gives a `28 m` guide in this example. On this plot the guide follows $v = f\lambda$.
3. **Passive array.** Switch to Love and open **K-limits**. Tick the child under `MAM_LDS3` to display its saved guides. Clearing the check hides the guides while preserving the limits attached to the file.

<a href="images/08-trim-overlays.png"><img src="images/08-trim-overlays.png" width="900" alt="Separate frequency plots with a source spectrum, a wavelength guide and passive array wavenumber limits."></a>

*A uses one active source spectrum. B uses a geometry-derived wavelength. C uses the wavenumber pair loaded with the passive file.*

**Check** · Only A shows a spectrum. B and C show the requested guides on plain frequency plots.

[↑ Contents](#contents)

## Create a group and inspect its average

*Curves › Layers › Data › + Group*

A named group gathers points along a branch that you select. For this exercise, return to **Files example**, show the eight source layers and leave their spectra off.

1. Choose **+ Group**, enter `Branch A` and confirm. Click the `Branch A` row under **Groups**. The row identifies the destination for the next selection.
2. Click **Add window**. Drag across the part of the branch you want to include. Repeat to extend the group, then click **Done**. A window can include points from more than one source.
3. Expand `Branch A`. Use its **Average** child to show or hide the group curve. Check the member and offset counts beside the group name before saving.

<a href="images/09-trim-groups.png"><img src="images/09-trim-groups.png" width="900" alt="Branch A group name, Add window control, group membership and the average on the frequency plot."></a>

*Branch A is the practice selection. The finished project in the next section has its own saved groups.*

**Check** · The illustrated window assigned `3,033` points from eight sources. The saved `Branch A` average has `50` populated bins.

[↑ Contents](#contents)

## Save the group averages for Dinver

*Curves › Actions › Save Dispersion TXT*

Open the completed example. Its Rayleigh dataset contains `R0` and `R1`. Its Love dataset contains `L0` and `L1`. The plots below show the measurements and their averages.

1. Select Rayleigh in **Data Tree**. Under **Layers** → **Data** → **Groups**, check `R0` and its **Average** child. Keep the spectrum off so the group is easy to inspect.
2. On the **Curves** toolbar click **Save Dispersion TXT**. Select `Group: R0` and save as `R0.txt`. With only one eligible average the save dialog opens directly.
3. Repeat for `R1`. Switch to Love and save `L0` and `L1` individually. Each TXT row gives frequency (Hz), slowness (s/m), relative velocity scatter ($\sigma_v/v$) and contributing point count.

<a href="images/10-trim-deliver.png"><img src="images/10-trim-deliver.png" width="900" alt="Save Dispersion TXT, the group selector and the measured Rayleigh and Love branches with spectra hidden."></a>

*A opens the save dialog. B selects the group. D and E each show one frequency canvas, first for Rayleigh and then for Love.*

**Readback of one exported bin**

| File | Frequency (Hz) | Slowness (s/m) | Relative scatter | Count |
| --- | --- | --- | --- | --- |
| `R0.txt` | `5.400000` | `0.0028113638` | `0.035582478532` | `10` |

**Check** · `R0.txt` has `52` rows, `R1.txt` `47,` `L0.txt` `29` and `L1.txt` `20`. Each file contains one group average.

[↑ Contents](#contents)

---

[← SW_Transform](../sw_transform/README.md) · [Contents](#contents) · [SW_Pro guides](../README.md)
