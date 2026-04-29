## Grid Tab (Cartographic Grid) {#t132323 .heading2}

The grid is a set of horizontal and vertical lines that are placed over
the map within the neatline extents and which never extend past the
neatline.  Grid lines will be rotated appropriately on rotated map
graphics. They are typically used for locating specific points or
quadrants on a map.  The **Grid** tab of the **[Cartographic
Grid](cartographic_grid_dialog_box.htm "Cartographic Grid Dialog box"){#h132316
.jumptemplate target="_self"}** dialog box allows you to set the
parameters for the type and the intervals and for the options for the
grid placement and edge label placement in the layout window.

### Dialog Box Options {#dialog-box-options .heading3}

**Grid Coordinate System**

Select to open the **[Grid Coordinate
System](geoworkspace_coordinate_system_d.htm "GeoWorkspace Coordinate System Dialog Box"){#h130808
.jumptemplate target="_self"}** dialog box and to define the grid in a
coordinate space other than the current GeoWorkspace coordinate system
setting (without modifying the GeoWorkspace coordinate space).

**Grid type**

The default grid type matches the current GeoWorkspace coordinate system
base storage type.  (If the current GeoWorkspace coordinate system is
Projection - Rectangular Grid, the **Geographic** option will be
disabled, and the **Grid Coordinate System** button will be disabled.)

**Geographic (graticule)**

Select to define the grid type as Geographic.

**Projection (grid)**

Select to define the grid type as Projection.

**Grid intervals**

Define the interval at which grid lines are placed.  The intervals
always begin at 0,0.  For Projection settings, this is the origin of the
projected coordinate system.  For Geographic settings, this is the
Greenwich Meridian and the Equator.  The intervals correspond to
Longitude and Latitude for Geographic; for Projection these are X
(Easting/Westing) and Y (Northing/Southing).  The coordinate format
settings and the unit and precision settings are based on the settings
defined on the **Units and Formats ([Units and Formats Tab in GeoMedia
Professional and GeoMedia
Advantage](units_and_formats_tab_gmp.htm "Units and Formats Tab in GeoMedia Professional and GeoMedia Advantage"){#h130833
.jumptemplate target="_self"}, [Units and Formats Tab in GeoMedia
Essentials and GeoMedia
Viewer](units_and_formats_tab_gmv.htm "Units and Formats Tab in GeoMedia Essentials and GeoMedia Viewer"){#h130833
.jumptemplate target="_self"})** tab on the **Grid Coordinate System**
dialog box.

**Skip intervals**

Define the interval at which grid lines will **not** be placed.  The
intervals always begin at 0,0.  For Projection settings, this is the
origin of the projected coordinate system.  For Geographic settings,
this is the Greenwich Meridian and the Equator.  The default value for
Projection is 0, and the default value for Geographic is 00:00:00 d:m:s.
 When 0 is defined for the skip interval, no grid line skipping occurs.

**Define intervals in paper units**

For the Projection grid type, select to define intervals in paper units.
 When this option is chosen, the grid and skip interval units and
precision settings used on the dialog box are obtained from the current
unit and precision settings defined for the **Distance** unit on the
**Layout** tab of the **Options** dialog box.  During placement, the
paper interval will be converted automatically to the appropriate ground
interval based on the current map scale.

**Place grid**

Select to place a grid.  (The default setting of this option depends on
the active setting for the neatline type defined on the **Neatline**
tab.  When the neatline type is Projection, the default is to place a
grid.  When the neatline type is Geographic, the default is to **not**
place a grid.)

**Style**

Define the grid style (color, weight, and type).  The default style
settings match the active settings for these items in the layout window.

**Place edge labels**

Select to place edge labels for the grid.  (The default setting of this
option is dependent upon the active setting for the neatline type
defined on the **Neatline** tab.  When the neatline type is Projection ,
the default is to place edge labels.  When the neatline type is set to
Geographic, the default is to **not** place edge labels.)

**Orientation**

Select the edge label orientation:

**Parallel/Perpendicular** (the default) places the edge label parallel
to the neatline on the top and bottom edges and perpendicular to the
neatline on the left and right edges.  All labels read horizontally.

**Parallel** places the edge labels parallel to the neatline on all
edges.  Labels on the left read bottom to top, labels on the right read
top to bottom, and labels on the top and bottom read left to right.

**Perpendicular** places the edge labels perpendicular to the neatline
on all edges.  Labels on the left and right read left to right, and
labels on the top and bottom read from bottom to top.

**Rotated with grid lines** places the edge labels rotated relative to
the grid lines on all edges. Label orientation will change based on the
map rotation. This option is only available when the coordinate systems
and coordinate types for the mapview, neatline, and grid match.

**Font**

Define the font for edge labels.  The default font is Arial 10-point
regular, and the default font color is equal to the color of the grid.

**Advanced**

Select to define advanced label formatting options through the
**[Advanced Grid Label
Options](advanced_label_options_dialog_box.htm "Advanced Label Options Dialog Box"){#h132320
.jumptemplate target="_self"}** dialog box.
