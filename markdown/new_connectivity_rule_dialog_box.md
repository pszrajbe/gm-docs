#### New Connectivity Rule Dialog Box {#t341757 .heading4}

The **New Connectivity Rule** dialog box displays when you select
**Toolbox \> Geometric Validation \> Automated Validation** and click
**New Connectivity**.  Use it to create/modify an Advanced Connectivity
rule.  (For rules that have already been created, this dialog box has
the caption **Connectivity Rule Properties**.)

### Dialog Box Options {#dialog-box-options .heading3}

**Name**

Type a unique name for the automated validation rule.

**Query Names files**

Displays the path and file name of the Query Name XML file.  The Query
Name XML file contains those features that are to be validated in the
rule.

If you select **Properties** (see below) and then select **Advanced
feature selection** on the **Query Names File Properties** dialog box, a
second **Query Name files** field displays below the first.  It displays
the path and file name of the Query Name XML file from the right-side
group on the **Query Names File Properties** dialog box.

**Properties**

Click to display the [Query Names File Properties dialog
box](query_names_file_properties_dialog_box.htm "Query Names File Properties Dialog Box"){#h342304
.jumptemplate target="_self"}, where you can create, view, and edit the
features to validate.

**Anomaly Definitions file**

Displays the full path and file name of the Anomaly Definition XML file.
 The Anomaly Definition XML file contains the anomalies and parameters
to be checked in the rule.

**Properties**

Displays the [Connectivity Anomaly Definitions File Properties dialog
box](connectivity_anomaly_definitions_file_properties_dialog_box.htm "Connectivity Anomaly Definitions File Properties Dialog Box"){#h342305
.jumptemplate target="_self"}. where you can specify the anomaly types
to check for and the associated anomaly parameters.

**Output anomalies to static queue**

**Connection**

Select a connection where the output anomalies will be stored.

**Queue name**

Enter a unique name for the queue to which the anomalies will be output.
