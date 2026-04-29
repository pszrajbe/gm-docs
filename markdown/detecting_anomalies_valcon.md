###### Detecting Anomalies {#t341668 .heading6}

Use **Validate Connectivity** to detect connectivity
[anomalies](anomaly_definitions_valcon.htm "Anomaly Types Detected (Validate Connectivity)"){#h341992
.jumptemplate target="_self"} for all the features in one or more
feature classes or queries, or for all the features in a select set.
 This command has two modes of operation:  standard mode and advanced
mode.

### Standard mode {#standard-mode .heading3}

In standard mode, you specify only one group of feature classes or
queries or a select set.  Features from the same feature class are
compared, as well as features from different feature classes.

### Advanced mode {#advanced-mode .heading3}

In advanced mode, you specify two groups of feature classes and queries
for comparison:  one group on the left side of the dialog box, and one
group on the right side.  There are three groups of anomalies; each
group is handled differently.

  ----------------------------------------------------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  **This group of anomalies\...**                                                                 **Is handled as follows\...**
  Overshoots, Undershoots, Unbroken Intersecting Geometry, Non-coincident Intersecting Geometry   Every record belonging to the **Validate features in** group (on the left side of the dialog box) is compared against every record in the **With features in** group (on the right side of the dialog box).  Geometric conditions that may exist between two records on the left, two records on the right, or a record on the right compared to a record on the left are not considered anomalies.
  Node Mismatch, Shared Face, Shared Edge                                                         Every record on the left is compared against records on the right, but the left and right recordset collections are interchangeable.  Here geometric conditions that exist between two records on the left or between two records on the right are not considered anomalies.  Only when the condition exists between a record on the left and a record on the right is it an anomaly, and it does not matter which is on the left or right.
  Slivers, Gaps, Dead Ends                                                                        Every record is compared against every other record regardless of whether they are on the left or right side.
  ----------------------------------------------------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

**Examples**

  ------------- ------------------------------ ------------------------------- ---------------------------------------------
  **Anomaly**   **Left side feature class:**   **Right side feature class:**   **Detects:**
  Overshoot     Interstates                    Rivers                          Interstates that overshoot rivers
  Shared Face   Vegetation                     Lakes                           Vegetation that shares a face with lakes
  Sliver        Lakes                          Interstates                     All slivers involving lakes and interstates
  ------------- ------------------------------ ------------------------------- ---------------------------------------------

### Anomaly types {#anomaly-types .heading3}

By default, all the [standard
anomalies](standard_anomalies_valcon.htm "Standard Anomalies (Connectivity Validation)"){#h341993
.jumptemplate target="_self"} are selected for validation, but you can
select any set of individual anomalies.

The [specialized
anomalies](specialized_anomalies_valcon.htm "Specialized Anomalies (Connectivity Validation)"){#h341994
.jumptemplate target="_self"} are characterized by
tolerances/parameters. During this procedure, you can set
tolerances/parameters for those anomalies.  During validation,
measurements are made on the input geometry to determine if the
conditions defined by the tolerances/parameters are met.  When the
conditions are met, an anomaly is found.  For example, for a **Shared
Edge**, if a line or area boundary shares an edge with another line or
area boundary and the length of the shared edge is less than the defined
**Tolerance**, the edge is found to be an anomaly.

For queues created with **Validate Connectivity**, you can set an option
for the current queue item to advance if you change the value in the
**Status Review/Update** field on the Queued Edit control.

### Procedure {#procedure .heading3}

1.  Select **Toolbox \> Geometric Validation \> Validate Connectivity**.

2.  On the **Validate Connectivity** dialog box **Input** tab, expand
    the treeview as needed to select the feature classes to be
    validated.  If you want to select all feature classes under a
    particular node (that is, under the connection node, the **Queries**
    node**,** or the **Select Set** node, select the associated check
    box.  (However, there can be only one select set.)

    ![](o341985.png){#f341985 .hgdalloutputslinkedgeomediatemplate
    height="413" width="461" vspace="0" hspace="0" align="bottom"
    border="0"}

    Optionally, if you have previously used the **Save As** button on
    this tab to save a set of selected feature classes to an XML
    document (as described in the following step), you can click
    **Load** to load the file.  On the **[Load Query Names From
    File](load_query_names_from_file_dialog_box_valcon.htm "Load Query Names from File Dialog Box"){#h341995
    .jumptemplate target="_self"}** [dialog
    box](load_query_names_from_file_dialog_box_valcon.htm "Load Query Names from File Dialog Box"){#h341995_2
    .jumptemplate target="_self"}, select an XML document, and click
    **Open**.

    ![light_bulb_icon](light_bulb_icon.png){#f769381
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"}  When the XML file
    loads, all feature classes with names corresponding to names saved
    in the XML will be selected regardless of the connection.

3.  On the **[Save Query Names File
    As](save_query_names_file_as_dialog_box_valcon.htm "Save Query Names File As Dialog Box"){#h341996
    .jumptemplate target="_self"}** [dialog
    box](save_query_names_file_as_dialog_box_valcon.htm "Save Query Names File As Dialog Box"){#h341996_2
    .jumptemplate target="_self"}, enter a file name, and click
    **Save**.

4.  If you want to select two feature classes to validate, select the
    **Advanced feature selection** check box.  The setting of this check
    box is saved as a session preference.

    *A* **With features in** *list, identical to the* **Validate
    features in** *list, displays*.

    ![](o341986.png){#f341986 .hgdalloutputslinkedgeomediatemplate
    height="332" width="437" vspace="0" hspace="0" align="bottom"
    border="0"}

    Select or load features as described in Step 2.

5.  Click the **Anomalies** tab.

6.  In the **Anomalies to detect** area, expand the treeview as needed,
    and select the check boxes of the individual anomalies you want to
    validate.

    ![](o341987.png){#f341987 .hgdalloutputslinkedgeomediatemplate
    height="396" width="449" vspace="0" hspace="0" align="bottom"
    border="0"}

    Optionally, if you have previously used the **Save As** button on
    this tab to save a set of selected anomalies and associated
    parameters to an XML document, you can click **Load** to load the
    file.  On the **[Load Anomaly Definitions From
    File](load_anomaly_definitions_from_file_dialog_box_valcon.htm "Load Anomaly Definitions from File Dialog Box - Connectivity"){#h341997
    .jumptemplate target="_self"}** [dialog
    box](load_anomaly_definitions_from_file_dialog_box_valcon.htm "Load Anomaly Definitions from File Dialog Box - Connectivity"){#h341997_2
    .jumptemplate target="_self"}, select an XML document, and click
    **Open**.

7.  The **Specialized** anomalies have a measurement property.  For each
    checked anomaly, you can change the property value by highlighting
    the anomaly in the treeview and typing the new value in the
    **Anomaly properties** grid.  Double click the current value to over
    type it.

    ![](o341988.png){#f341988 .hgdalloutputslinkedgeomediatemplate
    height="86" width="411" vspace="0" hspace="0" align="bottom"
    border="0"}

8.  In the **Units** area, if you do not want to use the default units
    of measurement for the anomaly properties, select the units to be
    used for the **Linear** and **Area** values.

    ![](o341989.png){#f341989 .hgdalloutputslinkedgeomediatemplate
    height="48" width="400" vspace="0" hspace="0" align="bottom"
    border="0"}

    ![light_bulb_icon](light_bulb_icon.png){#f769381_1
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"}  The default units
    are the units that are set in GeoMedia Professional on the
    **GeoWorkspace Coordinate System** dialog box **Units and Formats**
    tab.  You can use the **Units** fields on the **Anomalies** tab to
    override the defaults.  If you override the defaults, the new units
    are used in the anomaly detection calculation; however, the
    displayed **Value** does not change.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_2
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"}  If you change the
    units during this procedure, the new units are saved as user
    preferences.

9.  If you want to save the current selections to an XML document, click
    **Save As** to open the **[Save Anomaly Definitions File
    As](save_anomaly_definitions_file_as_dialog_box_valcon.htm "Save Anomaly Definitions File As Dialog Box"){#h341998
    .jumptemplate target="_self"}** [dialog
    box](save_anomaly_definitions_file_as_dialog_box_valcon.htm "Save Anomaly Definitions File As Dialog Box"){#h341998_2
    .jumptemplate target="_self"}.  Then enter a file name, and click
    **Save**.

10. Click the **Output** tab.

11. Select a connection and either accept the default queue name or
    enter a new name.

    ![](o341990.png){#f341990 .hgdalloutputslinkedgeomediatemplate
    height="396" width="449" vspace="0" hspace="0" align="bottom"
    border="0"}

12. Click **OK**.

    *Validation is performed on the selected feature classes.  If
    anomalies are found, the following things occur:*

    - *A queue of the anomalies is created.  You can view the anomalies
      by navigating through the queue using the Queued Edit dockable
      control.*
    - *A* **Queued Edit** *map window opens and displays the first queue
      item.*
    - *If the* **Queued Edit Data Window** *option on the Queued Edit
      control* **Additional Commands** *menu is checked, a* **Queued
      Edit** *data window opens and displays the queue items.*
