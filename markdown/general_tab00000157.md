## General Tab (Options Dialog Box) {#t130889 .heading2}

Controls general options settings, such as confirming the deletion of
[features](javascript:toggleInline('130859') "feature"){#h130859
.expandinginlinetemplate target="_self"}[ A geographic entity that is
represented on a map by geometry and defined by nongraphic attributes in
the database. A single instance of a feature within a feature
class.]{#d130859 .expandinginline style="display:none"}, displaying
[connection](javascript:toggleInline('130801') "connection"){#h130801
.expandinginlinetemplate target="_self"}[ The link between a
GeoWorkspace and a warehouse.]{#d130801 .expandinginline
style="display:none"} prefixes before feature names, and status bar
operations.

### Tab Options {#tab-options .heading3}

**General Options**

Sets general options for the GeoWorkspace.

**Confirm deletions**

Displays a confirmation dialog box when feature,
[cell](161982.htm#o130891 "cell"){#h130890 .jumptemplate
target="_self"}, or vertex delete operations are performed.

**Show status bar**

Turns the display of the status bar on or off. The status bar shows
details about the commands, [coordinate
readout](javascript:toggleInline('130839') "coordinate readout"){#h130839
.expandinginlinetemplate target="_self"}[ A dynamic readout of the
cursor location in the map window. It includes the geographic coordinate
readout and the projection coordinate readout.]{#d130839
.expandinginline style="display:none"}, and other information. See [The
Status Bar](the_status_bar.htm "The Status Bar"){#h130892 .jumptemplate
target="_self"} for more information.

**Show view extents**

Displays the current view extent in the last panel of the status bar.

**Show display scale**

Displays the current zoom scale in the last panel of the status bar.

**Confirm show value operations**

If turned on, this option shows a message when you click the **Show
Values** button on the **Filter** dialog box.  The message notifies you
that showing all values for the selected attribute might take some time.
 You can continue by selecting **Yes**, or exit by selecting **No**.  By
default, this message appears every time you click the **Show Values**
button.

**Add connection prefix to feature names**

Adds a connection name prefix to feature names displayed on feature
selection controls.

**Do not load data when opening GeoWorkspace**

Specifies that the data will not be displayed when opening an existing
GeoWorkspace. When this option is selected and a GeoWorkspace is opened,
the map and data windows are empty, but the legend entries are created
in the legend in an unloaded state. The data window shows the title of
the feature but no records are displayed. The legend entries and data
windows can then be selectively loaded through the right-click menu
**Load Data** options, or can be loaded all at once through the
**[Update
All](updating_the_map_objects_in_all_.htm "Updating the Map Objects in All Map Windows"){#h130894
.jumptemplate target="_self"}** command.

**Copy data window column headers to clipboard**

Select to copy data window column headers to the clipboard.  This option
is selected by default.  If you are cutting or copying a single cell,
the copy header setting is ignored and the headers are not included.
 Also, if you have copied data to the clipboard with column headers, the
headers are removed before you paste the cell data back in to the data
window.

**Create backup when opening GeoWorkspace**

Select to create a backup whenever you open a GeoWorkspace.

**Match GeoWorkspace and default Warehouse coordinate systems**

Determines whether or not the coordinate system of the warehouse and
GeoWorkspace are matched.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} The default warehouse coordinate
system is assigned by typing **Default** in the **Description** field on
the **[Coordinate
System](general_tab_coordinate_system_properties.htm "General Tab (Coordinate System Properties)"){#h130812
.jumptemplate target="_self"}** dialog box for the specified coordinate
system. This dialog is also displayed when you select the **Assign
Coordinate System** option on the **Database Utilities** dialog and
either the **GeometryProperties** or the **GCoordSystem** table is
empty. In the later case, the **Assign** button is not visible on the
dialaog. If a default coordinate system has not been defined, the first
coordinate system found in the metadata table *GCoordSystem* will be
used.  If more than one default has been assigned to a warehouse, the
first default encountered in the *GcoordSystem* metadata table will be
used.

**When making first connection**

Specifies that the coordinate-system definition of the first warehouse
connection for the GeoWorkspace with the **New Warehouse Connection**
command will be applied to the current GeoWorkspace coordinate system.

**When creating a new warehouse**

Specifies that the coordinate-system definition of the current
GeoWorkspace will be applied when creating a new Access warehouse. (If
this option is not selected, the active template defines the coordinate
system of the new warehouse.)

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- It is highly recommended to use the Database Utilities to set the
  default coordinate system for the warehouse.
- Matching of the GeoWorkspace and the default Warehouse coordinate
  system will fail if the first warehouse connection fails.
- These options will not change between sessions
