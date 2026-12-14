# FWI_Pro · From field recordings to a shear-wave velocity section

[Read PDF](pdf/FWI_Pro-Workspace-Tour.pdf) · [Download PDF (7 pages)](pdf/FWI_Pro-Workspace-Tour.pdf?raw=true) · [Tour contents](#contents) · [All software](../README.md)

Follow one receiver from its field trace to the predicted waveform. Inspect how a fitting window is chosen, where the shear-wave velocity model changed and how the recovered model performs on a shot withheld from fitting.

<a name="section-profile"></a>
<a href="images/02-results.png"><img src="images/02-results.png" width="900" alt="Shear-wave velocity section and the depth profile at the selected line position"></a>

*The vertical cursor in the section locates the profile on the right. Choose a saved model in Results to examine both views together.*

<a name="contents"></a>
## Tour contents

| Page | Procedure |
| --- | --- |
| 01 | [Processing and Results](#workspace) |
| 02 | [Propose a fitting window for each receiver](#window) |
| 03 | [Check what falls outside the window](#late-arrivals) |
| 04 | [Inspect shot geometry and survey coverage](#geometry) |
| 05 | [Set up the inversion](#inversion) |
| 06 | [Explore where the model changed](#model-change) |
| 07 | [Compare recorded and predicted waveforms](#waveform-fit) |

[Start with the field trace](#workspace) · [Inspect the model update](#model-change) · [Go to the independent shot](#waveform-fit)

<a name="workspace"></a>
## Processing and Results

*Data → Processing · Results → Model*

In **Processing**, select shot 2 and receiver `G005`. Compare the recorded trace with the filtered waveform, then read the source spectrum and the effect of amplitude scaling below.

<a href="images/01-processing.png"><img src="images/01-processing.png" width="900" alt="Field recording, filtered working display, recorded power spectrum and peak normalization"></a>

*The working display uses an 8–40 Hz band. The field trace remains available.*

<a href="images/03-shot-receiver.png"><img src="images/03-shot-receiver.png" width="645" alt="Shot and receiver selectors for the working trace"></a>

*The source is at 56 m. Receiver G005 is at 8 m.*

In **Results**, select a saved run, open **Model** and select a position along the line. The [opening section](#section-profile) shows the resulting section and profile.

<a href="images/04-results-tabs.png"><img src="images/04-results-tabs.png" width="900" alt="Results tabs for model, gradient, convergence, waveform fit, receiver misfit and summary"></a>

*Use the tabs to switch views within the selected run.*

<a href="images/05-export-tools.png"><img src="images/05-export-tools.png" width="480" alt="Open run folder, Export results and Export PNG controls"></a>

*Use Export results for the run or Export PNG for the current view.*

[↑ Tour contents](#contents)

---

<a name="window"></a>
## Propose a fitting window for each receiver

*Survey review window → Data → Window review · Processing*

1. Select shot 2. Compare the proposed fitting intervals for all 24 receivers.
2. Read time downwards. Green marks the proposed interval. The dashed line at 1.0 s marks the end of the records used for the saved inversion.
3. Select `G005` and check the interval against the recorded motion.

<a href="images/06-window-review.png"><img src="images/06-window-review.png" width="900" alt="Shot 2 gather with proposed green windows and orange late-motion flag"></a>

*At G005, 48 m from the source, the suggested interval is 0.17–0.45 s. The original trace remains available on both sides.*

### How the proposal is calculated

Each receiver supplies its own pre-trigger background level. The rise in cumulative energy above that level gives an estimated start and end for the main 8–40 Hz packet.

Two straight lines follow those estimates with distance from the source. Each edge has its own slope, so a packet can arrive later and last longer farther down the line.

<a href="images/07-normalization.png"><img src="images/07-normalization.png" width="650" alt="Peak amplitude along the line with shot and receiver scaling"></a>

*One scale for the shot preserves relative amplitudes. Scaling each trace to its own peak makes waveform shapes easier to compare.*

[↑ Tour contents](#contents)

---

<a name="late-arrivals"></a>
## Check what falls outside the window

*Survey review window → Data → Window review · Trace QC*

Inspect the orange flag after the proposed window. Compare the arrival time across the three adjacent receivers before changing either edge.

<a href="images/08-late-arrival.png"><img src="images/08-late-arrival.png" width="570" alt="Three adjacent traces showing coherent motion beyond the proposed window"></a>

*Orange marks a similar arrival at three adjacent receivers. The display enlarges each trace so its shape and timing are visible.*

The check looks beyond both edges for 120 ms of motion shared by three neighbors. In this example, both pairs exceed 0.94 correlation after a timing adjustment, and all three signals exceed 3.9 times their background RMS.

<a href="images/09-trace-qc.png"><img src="images/09-trace-qc.png" width="900" alt="Trace QC with pre-trigger background and the proposed packet at G005"></a>

*Trace QC shows the pre-trigger background in grey and the proposed packet in green. At G005 the packet’s RMS amplitude is about 53 times the background.*

> [!NOTE]
> G005 has a strong main packet, yet a second arrival appears near 0.63 s. Inspect its timing across the three receivers before deciding whether to include it in the fit.

[↑ Tour contents](#contents)

---

<a name="geometry"></a>
## Inspect shot geometry and survey coverage

*Data → Prepare → Evidence · Survey review window → Survey line · Coverage*

1. In **Evidence**, select **Gather** to display all 24 traces. Use per-trace scaling to inspect weak arrivals without modifying the saved samples.
2. On the survey line, select `G005`. Check the receiver–source distance against the ruler.
3. Open **Coverage** and follow the rows for the inversion and independent shots.

<a href="images/10-evidence.png"><img src="images/10-evidence.png" width="900" alt="Evidence menu open over the gather"></a>

*The display scale affects the view only.*

<a href="images/11-survey-line.png"><img src="images/11-survey-line.png" width="900" alt="Survey ruler linking receiver G005 to the selected shot"></a>

*Select G005. The ruler measures 48 m from the receiver at 8 m to the source at 56 m.*

<a href="images/12-coverage.png"><img src="images/12-coverage.png" width="730" alt="Shot-by-receiver coverage for fitted shots and held-out shot 7"></a>

*Each row is a shot. Read across it to see which receivers recorded it. Green marks the 72 source–receiver pairs used in the inversion. Orange marks the independent check, shot 7.*

[↑ Tour contents](#contents)

---

<a name="inversion"></a>
## Set up the inversion

*Inversion → Source & solver settings*

Review the starting model and frequency bands before choosing how Salvus will measure the fit. The settings shown belong to this example.

<a href="images/13-inversion.png"><img src="images/13-inversion.png" width="900" alt="Inversion workspace with initial model and solver controls"></a>

*The frequency schedule and starting model stay visible while you choose how Salvus will measure the fit.*

### A · Frequency schedule

| Minimum (Hz) | Maximum (Hz) | Updates |
| --- | --- | --- |
| 8 | 15 | 2 |
| 8 | 25 | 2 |
| 8 | 40 | 2 |

<a href="images/14-frequency-bands.png"><img src="images/14-frequency-bands.png" width="400" alt="Frequency schedule with three bands and two updates per band"></a>

*Read each row as one band with its own update count.*

### B · Misfit function

<a href="images/15-objective.png"><img src="images/15-objective.png" width="520" alt="Misfit selector showing TF phase and L2"></a>

*Select TF phase or L2 to define what the solver fits.*

### C · Gradient conditioning

<a href="images/16-gradient-settings.png"><img src="images/16-gradient-settings.png" width="520" alt="Horizontal and vertical smoothing and source and receiver cutout controls"></a>

*The example uses 6 m horizontal and 2 m vertical smoothing, with 3 m and 1.5 m cutouts around sources and receivers.*

[↑ Tour contents](#contents)

---

<a name="model-change"></a>
## Explore where the model changed

*Results → Model · Results → Gradient*

1. Select **Change from initial**. Locate `x = 22 m` and inspect the depth profile at that position.
2. Open **Gradient** and choose a frequency band. Inspect the sensitivity of the objective to local changes in shear-wave speed.
3. Hold the line position fixed when comparing saved states.

<a href="images/17-model-change.png"><img src="images/17-model-change.png" width="900" alt="Signed change in shear-wave speed with the selected profile at 22 m"></a>

*Red shows an increase from the initial model. Blue shows a decrease.*

<a href="images/18-gradient.png"><img src="images/18-gradient.png" width="900" alt="Gradient for the selected frequency band"></a>

*Compare the gradient with the model change at the same position. The quantities have different meanings.*

<a href="images/19-snapshots.png"><img src="images/19-snapshots.png" width="285" alt="Model selector including initial, stages, final and iteration snapshots"></a>

*Select the starting model, a completed band, the final model or a snapshot.*

[↑ Tour contents](#contents)

---

<a name="waveform-fit"></a>
## Compare recorded and predicted waveforms

*Results → Waveform fit · Survey review window → Held-out shot*

Select an event and receiver under **Waveform fit**. Read the gather, the recorded and predicted traces and the timing offset along the line.

<a href="images/20-waveform-fit.png"><img src="images/20-waveform-fit.png" width="900" alt="Waveform fit with gather, trace overlays and receiver timing offsets"></a>

*Check timing as well as waveform shape at the selected receiver.*

### Independent shot 7

Shot 7 was reserved before fitting. Select `G005` in **Held-out shot** and compare the observed motion with the starting and recovered predictions over the same interval.

<a href="images/21-held-out-shot.png"><img src="images/21-held-out-shot.png" width="900" alt="Held-out shot comparison along the array and at receiver G005"></a>

*The display reports improvement at 7 of 24 receivers for this shot. Inspect the full line before drawing a survey-wide conclusion.*

<a href="images/22-held-out-trace.png"><img src="images/22-held-out-trace.png" width="900" alt="Held-out G005 trace with observed, starting and recovered waveforms"></a>

*The receiver detail shows how the three traces align through the first packet and later motion.*

---

[↑ Tour contents](#contents) · [Review the model change](#model-change) · [All software](../README.md)
