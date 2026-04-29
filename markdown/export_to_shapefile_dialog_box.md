## Export to Shapefile Dialog Box {#t131508 .heading2}

Select **Manage Data \> Outputs and Exports \> Export to \> Shapefile**
to open the **Export to Shapefile** dialog box. This dialog box lets you
select the sets of features to export and the shapefile location into
which the data will be exported.

### Dialog Box Options {#dialog-box-options .heading3}

**Features to export**

In the **Features to export** treeview containing point, line, area, and
compound geometry types, check the boxes beside the items to specify
those sets of features to be exported to the specified export folder.

**Output shapefile name**

Displays, by default, the output shapefile name for the highlighted
features entry in the treeview.  Override the default name by typing a
new name in the text box.  This text box is enabled only when a feature
entry in the treeview is highlighted and checked.

**Output geometry type for the highlighted features**

Displays the output geometry type for the highlighted entry in the
treeview.  An entry in the treeview must be highlighted and checked for
any of these options to be enabled.  Otherwise, these will be disabled
and no option button will be selected. For a compound feature class, all
the options are enabled, while for other feature classes, only the
corresponding geometry type (**point,** **line**, and **area**) is
enabled.

**Export Options**

**Export 3-D coordinates**

Check to export 3-D coordinate information.  2-D coordinate information
is exported by default.

**Append to existing shapefiles**

Check to append output shapefile data if it already exists in the output
folder.  By default, output data is appended to the existing
shapefile(s).

**Export picklist values as descriptions**

Check to specify that coded PickList values will be exported as
descriptions if PickList fields are present in the selected features.
 This option is not checked by default.

**Export point geometry type as multipoint shape**

Check to have point features exported as MultiPoint/MultiPointZ shape
type. Otherwise, point features are exported as Point/PointZ shape type.
 This option is checked by default.

**Text encoding**

This drop-down list allows you to specify the text encoding format to be
used to encode the destination text field values. ANSI is the default
selection. The options are:

1.  ANSI
2.  Unicode (UTF-8) - (UTF-8, use variable number of 8-bit sequences)
3.  Unicode (UTF-16) - (UTF-16 Little Endian, windows default)
4.  Unicode (UTF-16BE) - (UTF-16 Big Endian)

**Location of export files:**  **Export folder**

Specify the name of the folder to which the data will be exported. Type
the folder name or select one using the **Browse** button.  The default
location is the *\\Warehouses* folder specified on the [File
locations](file_locations_tab.htm "File Locations Tab"){#h130916
.jumptemplate target="_self"} tab (**Tools \> Options**).

**Apply**

Click to begin the export and for the software to check for existing
shapefiles corresponding to the selected feature classes in the export
folder.  If a shapefile for at least one feature class already exists,
you will be asked to confirm whether to overwrite or append to it, based
on your selection in **Export options**.  If you confirm the append or
overwrite or if no confirmation was necessary, you will be notified with
a message box that the export is complete after a successful completion
of the export operation.  During export, if any error is encountered,
you will be notified with a message box that the export is complete with
warnings/errors. A log file will be created in the export folder that
contains the details of the completed export operation.
