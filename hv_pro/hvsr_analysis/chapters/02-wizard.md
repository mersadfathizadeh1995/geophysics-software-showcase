<a name="chapter"></a>
# 02 · Station Wizard

*HV_Pro › HVSR Analysis · Print pp. 17–25*

[← Project and direct station assignment](01-project.md) · [Contents](../README.md#contents) · [Conventional H/V processing →](03-processing.md)

Use a station sheet and a set of recordings for batch assignment. The five pages cover the input table, recorder groups, files, time and review. The examples also show how to repair one assignment and verify it after reopening.

### In this chapter

- [Start a batch of stations](#wiz-open)
- [Map the station sheet](#wiz-input)
- [Group stations by recorder or matching rule](#wiz-sensor)
- [Review and accept proposed recordings](#wiz-files)
- [Choose a source for one station](#wiz-pin)
- [Choose whole-record or station-specific time](#wiz-time)
- [Use different intervals of one continuous recording](#wiz-share)
- [Resolve a blocker and apply the reviewed changes](#wiz-review)
- [Verify the batch assignments after reopening](#wiz-reopen)

<a name="wiz-open"></a>
## Start a batch of stations

*Setup → Station Wizard*

Use the wizard when identities, sensors or recording times are available as a table. Start from a project containing the two recordings and no saved station rows for this alternate route.

In Setup → **Station Assignment**, choose Advanced… → Station wizard…. The five page tabs work on one draft. Use Back and Next to inspect the rules and their consequences.

<a href="../images/14-wiz-open.png"><img src="../images/14-wiz-open.png" width="900" alt="Start a batch of stations. Station Assignment and the open Advanced menu."></a>

*Station Assignment and the open Advanced menu.*

**Check.** Highlighting a row identifies an editing target. The Apply checkbox determines whether that row contributes to the final change list. **Cancel** on an edited draft offers a discard confirmation. The cancelled example left zero stations in the project.

[↑ Chapter 2](#chapter) · [All procedures](../README.md#contents)

<a name="wiz-input"></a>
## Map the station sheet

*Setup → Station Wizard*

Choose Stations → Import table. Map the source columns before importing rows into the draft.

For the teaching sheet, map Station ID, Name and the time columns. Set the input time zone to UTC. Read the sample start and end in the interpretation panel. When elevations are present, specify the unit used in the file.

<a href="../images/15-wiz-input.png"><img src="../images/15-wiz-input.png" width="900" alt="Map the station sheet. Column mapping and the station rows created in the draft."></a>

*Column mapping and the station rows created in the draft.*

**Check.** Inspect the rows on Stations. S001 is Station A, S002 is Station B. The third training row stays outside the commit with Apply cleared. For an existing project, review how duplicate IDs, matched rows, and blanks will be handled before accepting the import.

[↑ Chapter 2](#chapter) · [All procedures](../README.md#contents)

<a name="wiz-sensor"></a>
## Group stations by recorder or matching rule

*Setup → Station Wizard*

On Sensors, groups determine how the wizard searches for recordings. A group can serve several stations.

Add or select a group, highlight the station rows in the lower table, choose the target group, then Assign. In the example, both applied stations belong to Field pair. Open Edit pattern to inspect the matching rule.

<a href="../images/16-wiz-sensor.png"><img src="../images/16-wiz-sensor.png" width="900" alt="Group stations by recorder or matching rule. Assigning group membership and inspecting a sensor rule."></a>

*Assigning group membership and inspecting a sensor rule.*

**Check.** Per-station, Continuous and Pattern cover different recording arrangements. Select the kind that describes the acquisition. Inspect the member count and rule before proposing files. Sensor membership and Z/N/E component orientation are separate inputs.

[↑ Chapter 2](#chapter) · [All procedures](../README.md#contents)

<a name="wiz-files"></a>
## Review and accept proposed recordings

*Setup → Station Wizard*

On Recordings, select the group to compare candidate files with proposed station assignments.

Read the candidate file, target station and proposal status. A match on screen is still a proposal. Use the Assign N stations action for the intended rows. Use Pick files or Choose recording when the match is absent or ambiguous.

<a href="../images/17-wiz-files.png"><img src="../images/17-wiz-files.png" width="900" alt="Review and accept proposed recordings. The recording group, proposed matches and explicit assignment action."></a>

*The recording group, proposed matches and explicit assignment action.*

**Check.** For the per-station example, check Recording A.mseed against S001 and Recording B.mseed against S002. Check each assignment before proceeding to Time.

[↑ Chapter 2](#chapter) · [All procedures](../README.md#contents)

<a name="wiz-pin"></a>
## Choose a source for one station

*Setup → Station Wizard*

Use a manual source when an individual station needs a different file from the group proposal.

On Recordings, select the station, choose Pick files and inspect its pinned source. To return it to automatic matching, choose **Use the proposal**. Review the resulting candidate and accept the intended assignment.

<a href="../images/18-wiz-pin.png"><img src="../images/18-wiz-pin.png" width="900" alt="Choose a source for one station. A The selected station has a pinned source. B After Use the proposal, both station intervals show Covered in the proposal table."></a>

- **A** · The selected station has a pinned source.
- **B** · After Use the proposal, both station intervals show Covered in the proposal table.

**Check.** The preference belongs to the selected station. Compare the other station before and after pinning. A displayed proposal still requires acceptance in the draft and the final Review step.

[↑ Chapter 2](#chapter) · [All procedures](../README.md#contents)

<a name="wiz-time"></a>
## Choose whole-record or station-specific time

*Setup → Station Wizard*

On Time, highlight the station to edit. Apply the station-sheet time or specify start and end in the time editor.

For S001 use **From sheet** or set 09:05–09:25 UTC on 15 January 2020. Leave S002 on **Whole record** for this per-station case. Confirm the UTC interpretation before accepting an edited local time.

<a href="../images/19-wiz-time.png"><img src="../images/19-wiz-time.png" width="900" alt="Choose whole-record or station-specific time. Station time assignments and the date/time editor."></a>

*Station time assignments and the date/time editor.*

**Check.** A station can have the correct filename and the wrong interval. Compare its time range with recording coverage. If a range exceeds that coverage, return to Time, correct the row and inspect Review again.

[↑ Chapter 2](#chapter) · [All procedures](../README.md#contents)

<a name="wiz-share"></a>
## Use different intervals of one continuous recording

*Setup → Station Wizard*

A single recorder can cover several station occupations. Assign its files to the group and keep the station intervals distinct.

In the shared-recorder example, two rows use Recording A.mseed. The first uses 09:03–09:09 UTC and the second uses 09:25–09:35 UTC. On Recordings, inspect the group-wide file proposal and accept it into the draft.

<a href="../images/20-wiz-share.png"><img src="../images/20-wiz-share.png" width="900" alt="Use different intervals of one continuous recording. A continuous recording proposed for two separate station intervals."></a>

*A continuous recording proposed for two separate station intervals.*

**Check.** Use Time to inspect both rows. **Whole record** is unavailable for this shared case. The example draft was discarded after verification so it would not overwrite the per-station project.

[↑ Chapter 2](#chapter) · [All procedures](../README.md#contents)

<a name="wiz-review"></a>
## Resolve a blocker and apply the reviewed changes

*Setup → Station Wizard*

On Review, inspect the issue filter and the affected row before committing the draft.

An interval later than its assigned recording blocked **Finish** for one row. Return to Time, restore the correct range from the sheet and check Review again. Open the change list to inspect the applied IDs and counts.

<a href="../images/21-wiz-review.png"><img src="../images/21-wiz-review.png" width="900" alt="Resolve a blocker and apply the reviewed changes. Review with a blocking time issue and the final confirmation after correction."></a>

*Review with a blocking time issue and the final confirmation after correction.*

**Check.** Choose **Finish**, inspect the confirmation and choose Apply. The saved project contained S001 and S002. S003 stayed excluded. If removal of existing IDs is proposed, review the IDs and the separate confirmation before proceeding.

[↑ Chapter 2](#chapter) · [All procedures](../README.md#contents)

<a name="wiz-reopen"></a>
## Verify the batch assignments after reopening

*Setup → Station Assignment → Preview*

Reopen the same project through the Hub. Select the saved station under Setup → **Preview**.

For Station A, verify its three components and the UTC caption from 09:05 to 09:25. **Fit all** locates the interval from 300 to 1,500 s after recording start. Select Station B and confirm **Whole record**.

<a href="../images/22-wiz-reopen.png"><img src="../images/22-wiz-reopen.png" width="900" alt="Verify the batch assignments after reopening. The reopened wizard project in station-level Preview."></a>

*The reopened wizard project in station-level Preview.*

**Check.** The two routes produced the same file memberships and intervals in separate projects. The wizard also retained the sensor group and last imported station table. Processing can start once an assigned station is available.

[↑ Chapter 2](#chapter) · [All procedures](../README.md#contents)

[Compare the direct assignment](01-project.md#preview-reopen) · [Run a station](03-processing.md#proc-run)

---

[← Project and direct station assignment](01-project.md) · [Contents](../README.md#contents) · [Conventional H/V processing →](03-processing.md)

[Read PDF](../pdf/HV-Pro-HVSR-Analysis.pdf) · [Download PDF (62 pages)](../pdf/HV-Pro-HVSR-Analysis.pdf?raw=true)
