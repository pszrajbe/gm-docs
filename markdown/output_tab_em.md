#### Output Tab (Edge Match Dialog Box) {#t341855 .heading4}

This tab displays when you select **Toolbox \> Edge Match \> Automated**
and click the **Output** tab.  Use it to select the warehouse where the
output static queue is stored and to name the queue.

### Dialog Box Options {#dialog-box-options .heading3}

**Connection**

Select a connection from the list of read-write connections in the
GeoWorkspace.  This value is saved as a user preference.

**Queue name**

Enter a unique name for the queue.

**Add unmatched results to queue**

Check to include both matching and not matching records in the output
queue. This check box is always enabled and is not checked by default.

Features with xy-separation within the snap tolerance of GeoMedia are
considered to be coincident. This means that they are in alignment.
Since **Edge Match** identifies features that are candidates to be
edited (referred to as "matches"), features that are already in
alignment are not candidates to be edited and are, therefore, considered
to be unmatched. This causes an unwanted side effect that selecting to
add unmatched results to the queue will also add features that are in
alignment (that is, coincident).

**Exclude coincident features**

Check the **Exclude coincident features** box to exclude records that
contain the coincident (that is, aligned) features from the queue. The
result will be that unmatched non-coincident features will be included
in the output queue.

The **Exclude coincident features** check box is enabled only when the
**Add unmatched results to queue** check box is checked.

If this box is not checked, the coincident (that is, aligned) features
are added to the output queue along with the other unmatched features.
When this occurs, the description field value for the coincident records
has the value of No Match and Coincident.

**View statistics**

Check if you want the **[Edge Match
Statistics](edge_match_statistics_dialog_box.htm "Edge Match Statistics Dialog Box"){#h342546
.jumptemplate target="_self"}** [dialog
box](edge_match_statistics_dialog_box.htm "Edge Match Statistics Dialog Box"){#h342546_2
.jumptemplate target="_self"} to display after processing.
