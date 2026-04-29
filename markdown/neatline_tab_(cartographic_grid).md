## Neatline Tab (Cartographic Grid) {#t132319 .heading2}

The neatline is the set of lines drawn that typically correspond with
the extent of the map graphics.  The **Neatline** tab of the
**[Cartographic
Grid](cartographic_grid_dialog_box.htm "Cartographic Grid Dialog box"){#h132316
.jumptemplate target="_self"}** dialog box allows you to set the
parameters, placement, and corner labels for a neatline on your map in
the layout window.

### Dialog Box Options {#dialog-box-options .heading3}

**Neatline Coordinate System**

Select to open the **[Neatline Coordinate
System](geoworkspace_coordinate_system_d.htm "GeoWorkspace Coordinate System Dialog Box"){#h130808
.jumptemplate target="_self"}** dialog box and to define the neatline
extent in a coordinate space other than the current GeoWorkspace
coordinate system setting (without modifying the GeoWorkspace coordinate
space).

**Neatline type**

The default neatline type matches the current GeoWorkspace coordinate
system base storage type.  (If the current GeoWorkspace coordinate
system is Projection - Rectangular Grid, the **Geographic** option will
be disabled, and the **Neatline Coordinate System** button will be
disabled.)

**Geographic**

Select to define the neatline type as Geographic.

**Projection**

Select to define the neatline type as Projection.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} You can save the cartographic grid
definition to an *.xml* file.  By design, the saved information in the
*.xml* does not include the projected versus geographic setting of the
neat line.

**Upper left corner**

Enter the upper-left-corner values for the cartographic grid.  Set the
upper-left-corner values according to the selected coordinate space.
 For Geographic, these are Longitude and Latitude; for Projection, these
are X (Easting/Westing) and Y (Northing/Southing).  The coordinate
format settings and the unit and precision settings are based on the
settings defined on the **Units and Formats ([Units and Formats Tab in
GeoMedia Professional and GeoMedia
Advantage](units_and_formats_tab_gmp.htm "Units and Formats Tab in GeoMedia Professional and GeoMedia Advantage"){#h130833
.jumptemplate target="_self"}, [Units and Formats Tab in GeoMedia
Essentials and GeoMedia
Viewer](units_and_formats_tab_gmv.htm "Units and Formats Tab in GeoMedia Essentials and GeoMedia Viewer"){#h130833
.jumptemplate target="_self"})** tab on the **Neatline Coordinate
System** dialog box.

**Lower right corner**

Enter the lower-right-corner values for the cartographic grid.  Set the
lower-right-corner values according to the selected coordinate space.
 For Geographic, these are Longitude and Latitude; for Projection, these
are X (Easting/Westing) and Y (Northing/Southing).  The coordinate
format settings and the unit and precision settings are based on the
settings defined on the **Units and Formats ([Units and Formats Tab in
GeoMedia Professional and GeoMedia
Advantage](units_and_formats_tab_gmp.htm "Units and Formats Tab in GeoMedia Professional and GeoMedia Advantage"){#h130833_2
.jumptemplate target="_self"}, [Units and Formats Tab in GeoMedia
Essentials and GeoMedia
Viewer](units_and_formats_tab_gmv.htm "Units and Formats Tab in GeoMedia Essentials and GeoMedia Viewer"){#h130833_2
.jumptemplate target="_self"})** tab on the **Neatline Coordinate
System** dialog box.

**Define Extent**

Select to enter two layout window data points to define the neatline
extent.  When selected, you are prompted to place the points.  A dynamic
rectangle shape appears on the layout sheet to show the extent of the
neatline.  Once the two points are entered, the **Insert Cartographic
Grid** dialog box reappears with the new default upper-left and
lower-right neatline extent.

**Place neatline**

Select to place a neatline.  (The default setting of this option is to
place a neatline.)

**Style**

Define the neatline style (color, weight, and type).  The default style
settings match the active settings for these items in the layout window.

**Place corner labels**

Select to place corner labels for the neatline.  (The default setting of
this option is to place corner labels.)

**Type**

Select the label type, either Geographic or Projection.  The default
corner label type will match the current GeoWorkspace coordinate system
base storage type.

**Orientation**

Select the corner label orientation:

**Parallel/Perpendicular** (the default) places the corner label
parallel to the neatline on the top and bottom edges and perpendicular
to the neatline on the left and right edges.  All labels read
horizontally.

**Parallel** places the corner labels parallel to the neatline on all
edges.  Labels on the left read bottom to top, labels on the right read
top to bottom, and labels on the top and bottom read left to right.

**Perpendicular** places the corner labels perpendicular to the neatline
on all edges.  Labels on the left and right read left to right, and
labels on the top and bottom read from bottom to top.

**Font**

Define the font for corner labels.  The default font is Arial 10-point
regular, and the default font color is equal to the color of the
neatline.

**Advanced**

Select to define advanced label formatting options through the
**[Advanced Neatline Label
Options](advanced_label_options_dialog_box.htm "Advanced Label Options Dialog Box"){#h132320
.jumptemplate target="_self"}** dialog box.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} When placing neatlines on rotated
map graphics, the neatline will only be rotated on maps placed with the
**Geographic Frame** or **Projected Frame** methods.  For all other
placement methods (**Map Window**, **Polygon**, **Existing Shape**, and
so forth), the neatline will match the minimum bounding rectangle of the
selected map graphics, which is parallel to the sheet edges.
