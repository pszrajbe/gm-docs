#### Validate Connectivity Dialog Box - Anomalies Tab {#t341768 .heading4}

Use this tab to specify the anomaly types to check for during validation
and to set the anomaly properties.  The properties include any
parameters required to detect the anomaly as well as an option to
correct each instance of the anomaly as it is encountered (not available
for all anomaly types).

### Tab Options {#tab-options .heading3}

**Anomalies to detect**

A list of all anomaly types that can be detected.  The list is organized
as a treeview, with the **Anomaly types** check box at the top and two
categories of anomalies (**Standard** and **Specialized**) at the second
level.  The third level consists of the individual anomalies.  If you
check the second level check box, all anomalies in that category are
selected.  If you check the first-level **Anomaly types** check box, all
anomalies of all types are selected.

**Anomaly properties**

Specify the properties for the anomaly that is checked and selected.

**Name**

Displays the property name.

**Value**

Enter the value for the property.

**Units**

**Linear**

Type or select a linear unit to be used for linear anomaly calculations.
 The default value comes from the value that is set in the **Unit**
field on the GeoMedia Professional **GeoWorkspace Coordinate System**
dialog box - **Units and Formats** tab when the **Type** is set to
**Distance**.

**Area**

Type or select an area unit to be used for area anomaly calculations.
 The default value comes from the value that is set in the **Unit**
field on the **GeoMedia Professional GeoWorkspace Coordinate System**
dialog box - **Units and Formats** tab when the **Type** is set to
**Area**.

**Load**

Click **Load** to display the [Load Anomaly Definitions from File dialog
box](load_anomaly_definitions_from_file_dialog_box_valcon.htm "Load Anomaly Definitions from File Dialog Box - Connectivity"){#h341997
.jumptemplate target="_self"} where you can select an XML document
containing the anomaly types to detect and associated parameters.

**Save As**

Click **Save As** to save the selected anomalies and associated
parameters to an XML document.
