##### Detecting Anomalies {#t341664 .heading5}

### Procedure {#procedure .heading3}

1.  Select **Toolbox \> Geometric Validation \> Validate Geometry**.

2.  On the **Validate Geometry** dialog box
    **[Input](input_tab.htm "Input Tab - Validate Geometry Dialog Box"){#h341961
    .jumptemplate target="_self"}**
    [tab](input_tab.htm "Input Tab - Validate Geometry Dialog Box"){#h341961_2
    .jumptemplate target="_self"}, expand the treeview as needed to
    select the feature classes to be validated.  If you want to select
    all feature classes under a particular node (that is, under the
    connection node, the **Queries node**, or the **Select Set** node,
    select the associated check box.  (However, there can be only one
    select set.)

    ![](o341951.png){#f341951 .hgdalloutputslinkedgeomediatemplate
    height="415" width="455" vspace="0" hspace="0" align="bottom"
    border="0"}

    Optionally, if you have previously used the **Save As** button on
    this tab to save a set of selected feature classes to an XML**?**
    document (as described in the following step), you can click
    **Load** to load the file.  On the **[Load Query Names From
    File](load_query_names_from_file_dialog_box.htm "Load Query Names from File Dialog Box"){#h341962
    .jumptemplate target="_self"}** [dialog
    box](load_query_names_from_file_dialog_box.htm "Load Query Names from File Dialog Box"){#h341962_2
    .jumptemplate target="_self"}, select an XML document, and click
    **Open**.

    ![light_bulb_icon](light_bulb_icon.png){#f769381
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} When the XML file
    loads, all feature classes with names corresponding to names saved
    in the XML will be selected regardless of the connection.

3.  If you want to save the current selections to an XML document, click
    **Save As**.  On the **[Save Query Names File
    As](save_query_names_file_as_dialog_box.htm "Save Query Names File As Dialog Box"){#h341963
    .jumptemplate target="_self"}** [dialog
    box](save_query_names_file_as_dialog_box.htm "Save Query Names File As Dialog Box"){#h341963_2
    .jumptemplate target="_self"}, enter a file name, and click
    **Save**.

4.  Click the
    **[Anomalies](anomalies_tab.htm "Anomalies Tab - Validate Geometry Dialog Box"){#h341964
    .jumptemplate target="_self"}**
    [tab](anomalies_tab.htm "Anomalies Tab - Validate Geometry Dialog Box"){#h341964_2
    .jumptemplate target="_self"}.

5.  In the **Anomalies to detect** box, expand the treeview as needed,
    and select the check boxes of the individual anomalies you want to
    validate.

    ![](o341952.png){#f341952 .hgdalloutputslinkedgeomediatemplate
    height="416" width="466" vspace="0" hspace="0" align="bottom"
    border="0"}

    Optionally, if you have previously used the **Save As** button on
    this tab to save a set of selected anomalies and associated
    parameters to an XML document, you can click **Load** to load the
    file.  On the **[Load Anomaly Definition From
    File](load_anomaly_definition_from_file_dialog_box.htm "Load Anomaly Definition from File Dialog Box - Geometry"){#h341965
    .jumptemplate target="_self"}** [dialog
    box](load_anomaly_definition_from_file_dialog_box.htm "Load Anomaly Definition from File Dialog Box - Geometry"){#h341965_2
    .jumptemplate target="_self"}, select an XML document, and click
    **Open**.

6.  Most of the **Specialized** and **Z (Height)** anomalies have a
    measurement property.  For each checked anomaly, you can change the
    property value by highlighting the anomaly in the treeview and
    typing the value for the property in the **Anomaly properties**
    grid.  Double click the current value to overtype it.

    ![](o341953.png){#f341953 .hgdalloutputslinkedgeomediatemplate
    height="115" width="434" vspace="0" hspace="0" align="bottom"
    border="0"}

7.  If you want the software to attempt to correct anomalies that
    contain an **Auto correct** field in the properties,  select
    **Yes**.

    ![](o341954.png){#f341954 .hgdalloutputslinkedgeomediatemplate
    height="104" width="155" vspace="0" hspace="0" align="bottom"
    border="0"}

8.  In the **Units** area, if you do not want to use the default units
    of measurement for the properties, select the units to be used for
    the **Linear**, **Area**, and **Z (Height)** values.

    ![](o341955.png){#f341955 .hgdalloutputslinkedgeomediatemplate
    height="55" width="434" vspace="0" hspace="0" align="bottom"
    border="0"}

    ![light_bulb_icon](light_bulb_icon.png){#f769381_1
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} The default units
    are the units that are set in GeoMedia Professional on the
    **GeoWorkspace Coordinate System** dialog box **Units and Formats**
    tab.  You can use the **Units** fields on the **Anomalies** tab to
    override the defaults.  If you override the defaults, the new units
    are used in the anomaly detection calculation; however, the
    displayed **Value** does not change.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_2
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} If you change the
    units during this procedure, the new units are saved as a user
    preference.

9.  If you want to save the current selections to an XML document, click
    **Save As** to open the **[Save Anomaly Definition File
    As](save_anomaly_definitions_file_as_dialog_box.htm "Save Anomaly Definition File As Dialog Box"){#h341966
    .jumptemplate target="_self"}** [dialog
    box](save_anomaly_definitions_file_as_dialog_box.htm "Save Anomaly Definition File As Dialog Box"){#h341966_2
    .jumptemplate target="_self"}.  Then enter a file name, and click
    **Save**.

10. Click the
    **[Output](output_tab.htm "Output Tab - Validate Geometry Dialog Box"){#h341967
    .jumptemplate target="_self"}**
    [tab](output_tab.htm "Output Tab - Validate Geometry Dialog Box"){#h341967_2
    .jumptemplate target="_self"}.

11. Select one or both check boxes to output the anomalies to a dynamic
    queue and/or a query.

12. Accept the default names for the queue and query, or type new names.
     If you select the query check box, you can optionally type a
    description.

    ![](o341956.png){#f341956 .hgdalloutputslinkedgeomediatemplate
    height="416" width="466" vspace="0" hspace="0" align="bottom"
    border="0"}

13. Click **OK**.

    *Validation is performed on the selected feature classes.  If
    anomalies are found, and if you selected both the queue and query
    check boxes in the preceding step, the following things occur:*

    - *A queue of the anomalies is created.  You can view the anomalies
      by navigating through the queue using the Queued Edit dockable
      control.*
    - *A* **Queued Edit** *map window opens and displays the first queue
      item.*
    - *A Queued Edit data window opens and displays the queue items (if
      the Queued Edit Data Window option on the Queued Edit control
      Additional Commands menu was checked).*
    - *A query is created.  You can access the query through the
      GeoMedia Professional Analysis \> Queries menu.*
