#### Connectivity Anomaly Definitions File Properties Dialog Box {#t341753 .heading4}

This dialog box displays when you select **Toolbox \> Geometric
Validation \> Automated Validation**, click **New Connectivity**, and
then click **Properties** beside the **Anomaly Definitions file** field.
 Use it to specify the anomaly types to check for during validation and
to set the anomaly properties.  The properties include any parameters
required to define the anomaly, as well as an option to correct each
instance of the anomaly type as it is encountered.

### Dialog Box Options {#dialog-box-options .heading3}

**Anomalies to detect**

A list of all anomaly types that can be detected.  The list is organized
as a treeview, with the **Anomaly types** check box at the top and two
categories of anomalies (Standard and Specialized) at the second level.
 The third level consists of the individual anomalies.  If you check the
second level check box, all anomalies in that category are selected.  If
you check the first-level **Anomaly types** check box, all anomalies of
all types are selected.

**Anomaly properties**

Specify the properties for the anomaly that is checked and selected.

**Name**

Displays the property name.

**Auto Correct**

Some anomalies have an **Auto Correct** property.  If you set the value
for **Auto Correct** to **Yes**, the software will attempt to correct
that anomaly when it is encountered.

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
field on the GeoMedia Professional **GeoWorkspace Coordinate System**
dialog box - **Units and Formats** tab when the **Type** is set to
**Area**.

**Load**

Click **Load** to display the **Load Anomaly Definitions from File**
dialog box where you can select an XML document containing anomaly
definitions.
