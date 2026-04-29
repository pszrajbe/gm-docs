## Event Properties Dialog Box {#t131783 .heading2}

This dialog box is accessed through the **Dynamic Segmentation**
command.  The options and fields on this dialog box will change
depending upon whether you have selected the **LRM based** or **Datum
based** option on the **[Dynamic
Segmentation](dynamic_segmentation_dialog_box.htm "Dynamic Segmentation Dialog Box"){#h131764
.jumptemplate target="_self"}** dialog box.

### LRM Based Dialog Box Options {#lrm-based-dialog-box-options .heading3}

**Event type**

Select **Point** or **Linear** as the event type.  **Point** is the
default option.

**Event reference type**

Select the event reference type by selecting one of the following
options:  **Measure**, **Marker Offset**, **Coordinate**, or
**Duration**.  Measure is the default option.  The event reference type
that you select determines the **Measure fields** options that are
available on this dialog box.

**Key fields**

**Primary**

Select the primary key of the event feature class from the drop-down
list.

**Secondary**

Select the secondary key of the event feature class from the drop-down
list.  This field is optional.

**Tertiary**

Select the tertiary key of the event feature class from the drop-down
list.  This field is optional.

**Quaternary**

Select the quaternary key of the event feature class from the drop-down
list.  This field is optional.

**Unit**

**Measure**

Select the linear unit of measure from the list of linear units
available in the software.  This option is disabled for the Coordinate
reference type.  The default is the unit set for **Distance** on the
**Units and Formats ([Units and Formats Tab in GeoMedia Professional and
GeoMedia
Advantage](units_and_formats_tab_gmp.htm "Units and Formats Tab in GeoMedia Professional and GeoMedia Advantage"){#h130833
.jumptemplate target="_self"}, [Units and Formats Tab in GeoMedia
Essentials and GeoMedia
Viewer](units_and_formats_tab_gmv.htm "Units and Formats Tab in GeoMedia Essentials and GeoMedia Viewer"){#h130833
.jumptemplate target="_self"})** tab of the **GeoWorkspace Coordinate
System** dialog box.

**Optional**

This field is enabled for the **Duration** reference type.  Select from
the list of linear units available in the software.  The default setting
is the unit set for **Distance** on the **Units and Formats ([Units and
Formats Tab in GeoMedia Professional and GeoMedia
Advantage](units_and_formats_tab_gmp.htm "Units and Formats Tab in GeoMedia Professional and GeoMedia Advantage"){#h130833_2
.jumptemplate target="_self"}, [Units and Formats Tab in GeoMedia
Essentials and GeoMedia
Viewer](units_and_formats_tab_gmv.htm "Units and Formats Tab in GeoMedia Essentials and GeoMedia Viewer"){#h130833_2
.jumptemplate target="_self"})** tab of the **GeoWorkspace Coordinate
System** dialog box.

**Measure fields**

**Event Measure**

If the event type is point and the event reference type is **Measure**,
then you must select the field name of the measure for the event feature
class.  The other **Measure** fields are disabled, and their label is
shown as **Not Used**.

**Start Measure**

If the event type is Linear and the event reference type is **Measure**,
then you must select the field name of the start measure for the event
feature class.  If the event type is Linear and the event reference type
is **Duration**, then select the start measure field name for the event
feature class.

**End Measure**

If the event type is Linear and the event reference type is **Measure**,
then you must select the field name of the end measure for the event
feature class.

**Marker**

If the event type is Point and the event reference type is **Marker
Offset**, then you must select the field name of the marker for the
event feature class.

**Offset**

If the event type is Point and the event reference type is **Marker
Offset**, then you must select the field name of the offset for the
event feature class.

**Begin Marker**

If the event type is Linear and the event reference type is **Marker
Offset**, then you must select the field name of the **Begin marker**
for the event feature class.

**Begin Offset**

If the event type is linear and the event reference type is **Marker
Offset**, then you must select the field name of the **Begin offset**
for the event feature class.

**End Marker**

If the event type is Linear and the event reference type is **Marker
Offset**, then you must select the field name of the **End marker** for
the event feature class.

**End Offset**

If the event type is Linear and the event reference type is **Marker
Offset**, then you must select the field name of the **End offset** for
the event feature class.

**X/ Longitude**

If the event type is point and the event reference type is
**Coordinate**, then you must select the X or Longitude field name for
the event feature class.

**Y/ Latitude**

If the event type is Point and the event reference type is
**Coordinate**, then you must select the Y or Latitude field name for
the event feature class.

**Begin X/ Longitude**

If the event type is linear and the event reference type is
**Coordinate**, then you must select the begin X or Longitude field name
for the event feature class.

**Begin Y/ Latitude**

If the event type is Linear and the event reference type is
**Coordinate**, then you must select the begin Y or Latitude field name
for the event feature class.

**End X/ Longitude**

If the event type is Linear and the event reference type is
**Coordinate**, then you must select the end X or Longitude field name
for the event feature class.

**End Y/ Latitude**

If the event type is Linear and the event reference type is
**Coordinate**, then you must select the end Y or Latitude field name
for the event feature class.

**Duration**

If the event type is linear and the event reference type is
**Duration**, then select the duration field name for the event feature
class.  If the event type is Point, this option is disabled.

**Coordinate tolerance**

Displays the tolerance value of the event coordinate system.  You can
change the value by typing an integer or long value for coordinate
tolerance.  The unit for this value is the unit set for **Distance** on
the **Units and Formats ([Units and Formats Tab in GeoMedia Professional
and GeoMedia
Advantage](units_and_formats_tab_gmp.htm "Units and Formats Tab in GeoMedia Professional and GeoMedia Advantage"){#h130833_3
.jumptemplate target="_self"}, [Units and Formats Tab in GeoMedia
Essentials and GeoMedia
Viewer](units_and_formats_tab_gmv.htm "Units and Formats Tab in GeoMedia Essentials and GeoMedia Viewer"){#h130833_3
.jumptemplate target="_self"})** tab of the **GeoWorkspace Coordinate
System** dialog box.

**Event coordinate system**

**Coordinate system file (.csf)**

Displays the coordinate system file name.  This option is required only
when the event reference type is **Coordinate**.  Click the
corresponding **Browse** button to select a coordinate system file.

**Define/Modify Coordinate System**

Click to open the **[Coordinate System
Properties](geoworkspace_coordinate_system_d.htm "GeoWorkspace Coordinate System Dialog Box"){#h130808
.jumptemplate target="_self"}** dialog box.  By default the *.csf* file
selected in the Coordinate system file (*.csf*) text box is loaded.  Use
this dialog box to alter the coordinate system settings.

### Datum Based Dialog Box Options {#datum-based-dialog-box-options .heading3}

**Event type**

Select the event type, either **Point** or **Linear**.  **Linear** is
the default selection.

**Datum fields**

**Datum ID**

Select the Datum ID field of the event feature class from the drop-down
list.

**Start Measure**

Select the field name of the start measure for the event feature class.

**End Measure**

Select the field name of the end measure for the linear event feature
class.  This name is not required for a Point event feature class
definition.  For a Point event, the label of this field will be **Not
used**.

**Measure unit**

Select the linear unit of measure from the drop-down list, which
displays the list of linear units available in the software.  The
default is the unit set in the LRS Metadata for the datum feature class.
