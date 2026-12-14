# SW_Pro · Surface-wave dispersion

[All software](../README.md) · Windows `0.1.0`

Follow the survey from the first shot record to averaged dispersion curves. Start with Part I for raw recordings or open Part II if you already have dispersion data.

## Part I · SW_Transform

Set the source and receiver geometry, review shot records and run frequency-domain beamforming (FDBF). Compare processing methods, create sliding sub-arrays and mark the runs you want to open in SW_Trim.

<a href="images/transform.png"><img src="images/transform.png" width="900" alt="SW Transform Process tab showing the project tree, FDBF settings, 24 receivers, a shot gather and eight selected shots"></a>

*The selected hammer shot is 5 m before the first receiver. Check the trace arrivals against the array geometry before running the workflow.*

**[Open the complete SW_Transform tutorial](sw_transform/README.md)** · [Download PDF (24 pages)](sw_transform/pdf/SW_Pro_Part_01.pdf?raw=true)

## Part II · SW_Trim

Open marked runs from SW_Transform or load active files directly. Import passive measurements separately, review points on the frequency canvas and group compatible picks. Save each group average for Dinver.

<a href="images/trim.png"><img src="images/trim.png" width="900" alt="SW Trim Curves workspace showing active and passive Love-wave picks, their two group averages and the corresponding controls in Layers"></a>

*The data tree controls which files contribute. In Layers, switch the L0 and L1 groups and their averages on or off to compare the two branches.*

**[Open the complete SW_Trim tutorial](sw_trim/README.md)** · [Download PDF (10 pages)](sw_trim/pdf/SW_Pro_Part_02.pdf?raw=true)

[↑ Back to SW_Pro](#sw_pro--surface-wave-dispersion) · [All software](../README.md)
