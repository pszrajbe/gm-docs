## Insert Map Dialog Box {#t132179 .heading2}

**(Layout Window Only)**

Select **Layout \> Composition \> Map and Marginalia \> [Insert
Map](inserting_maps_into_layout_sheets.htm "Inserting Maps into Layout Sheets"){#h132180
.jumptemplate target="_self"}** in the layout window to open this dialog
box and to insert maps into layout sheets.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} (Applicable only if GeoMedia 3D is
installed) You will need to toggle your 3D window to 2D in order to plot
the contents.

### Dialog Box Options {#dialog-box-options .heading3}

**Map window**

From the drop-down list, select the map window containing the
appropriate content and symbology of the map. The default map window
displayed will be the last one used in this command (in this session) or
the first map window in the alphabetical drop-down list if it is the
first time this command is used or if the last used map window no longer
exists.

**Geographic extent**

The geographic extent defines the geographic footprint, or coverage, of
the map to be portrayed in the layout window. Select the method for
defining the geographic coverage for the map, and provide any additional
parameters that may be necessary for the method chosen.

**Method**

Select one of several methods available for defining the geographic
extent of the map. The default method displayed in this field is **Map
Window**. Depending on the method chosen, additional fields will be
available for input. The available methods include the following: **Map
Window**, **Existing Shape**, **Rectangle**, **Polygon**, **Paper
Size**, **Spatial Filter**, **Geographic Frame**, and **Projected
Frame**.

**Map Window**

Select to portray the area currently displayed in the selected map
window.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} The map window display area is
defined by the window extent when the map window is in the "Restored"
state. This is due to the fact that only one window can be Maximized at
a time, and when the active window is Maximized, all other non-Minimized
windows revert to their "Restored" state. This behavior may give the
perception that this selection is producing the wrong result. To
illustrate this behavior, open a single map window (with data) and the
layout window. Make the map window active, and Maximize the window. Fit
the map data to the window by selecting **View \> Fit All**. Next,
select **Window \> Tile Horizontally**. The map window and layout window
are now both currently being displayed in their "Restored" states.
However, the displayed data extent in the "Restored" map window is half
the displayed data extent of the Maximized map window. If the windows
are in their Maximized state, and the layout window is active, the map
window will appear "Restored" in the background. If the map window is
active, it will appear Maximized, and the layout window will be
"Restored" in the background. Only one window can be Maximized at a
time, so to get around this behavior, Minimize all windows except the
desired map window, and select **Window \> Tile Horizontally**. The map
window will be made as large as possible within the application,
displaying the "Restored" state.

**Existing Shape**

Select to use an existing, user-defined area geometry type or compound
geometry type (containing an area definition) in the map window to
identify the geographic extent. The area between the outside of the area
feature and the map frame limits is cropped. If no area or compound
features are defined in the legend of the map window selected, this
option is not available.

Selecting this method displays the If selected geometry is a collection
frame with the following options:

**Use largest geometry in collection (the default)**

When this option is selected and a geometry collection is selected that
contains multiple polygons, the largest polygon will be used to define
the geographic extent, the largest of which will be used to define the
geographic center.

**Use all geometries in collection**

When this option is selected and a geometry collection is selected that
contains multiple polygons, all the polygons within the geometry
collection will be considered for generating the geographic extent. A
new layout frame will be created for each polygon in the collection, and
all these layout frames are grouped such that manipulation (Move,
Delete, Scale, and so on) of the geometry collection's layout frames can
be processed as a single entity.

Limitations:

\- Cartographic grids and reference grids will fail as they cannot be
applied on a grouped layout frame.

\- The Insert Graphics into Layout Frames command cannot use these
geometry collections' layout frames to insert new graphics as these
layout frames are grouped.

**Rectangle**

Select to specify a two-point rectangle in the map window to define the
geographic extent.

**Polygon**

Select to digitize a polygon in the map window to define the geographic
extent. The area between the outside of the polygon and the map frame
limits is cropped.

**Paper Size**

Select to define the paper size. The geographic extent varies based on
the plot scale definition. Use the **Height** field to identify the
paper height and the **Width** field to identify the width. The default
height and width values are equal to the paper size settings on the
**Layout Window Page Setup** dialog box.  The unit for the height and
width values are based on the current setting defined for **Distance**
unit on the **Layout** tab of the **Options** dialog box (for example,
mm, cm, in).

**Spatial Filter**

Select to use an existing, user-defined spatial filter to define the
geographic extent. Select a spatial filter from the **Spatial**
**Filter** drop-down list. The area between the outside of the spatial
filter and the map frame limits is cropped. If the spatial filter is
defined by a select set containing a geometry collection, only the
contents included inside the largest of the geometries will be
considered to place the map.

**Geographic Frame**

Select and enter the upper-left and lower-right corners of the
quadrangle using the geographic coordinates (for example, d:m:s) that
will be used to define the extent. This option is valid for projected or
geographic coordinate systems defined in the GeoWorkspace coordinate
system settings. The area between the outside of the quadrangle and the
layout frame limits is cropped.

The **Upper Left** and **Lower Right** key-in fields allow you to
identify the minimum and maximum coordinates of the desired quadrangle.
The coordinates keyed in must be geographic.

**Projected Frame**

Select to enter the upper-left and lower-right corners of the projected
frame or rectangle. This option is valid for projected or geographic
coordinate settings defined in the GeoWorkspace coordinate system
settings. The **Upper Left** and **Lower Right** key-in fields allow you
to identify the minimum and maximum x and y coordinates of the desired
frame or rectangle. The coordinates that you enter must be projected.

**Plot scale**

Defines the relationship between ground units and paper units when
portraying the geographic extent. The default **User- defined** setting
is equal to the **display scale** of the map window selected.

![light_bulb_icon](light_bulb_icon.png){#f769381_2
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} The size of the map produced is
based on the Plot scale and the Geographic extent. If the map size
exceeds the size of the layout sheet, you should reduce the plot scale
and/or geographic extent, or increase the paper size through **Layout
Window Page Setup**.

**Mode**

**Static**

Select to generate a map that represents a "snapshot" in time.
Modifications made in the originating map window will **not**
automatically be reflected in the layout window. Static map graphics may
be temporarily switched to Dynamic for updates using the **Update Map
Graphics** command.

**Dynamic**

Select to generate a map with \"live rendering\" that will automatically
update in the layout window when modifications are made in the
originating map window.  This is the default setting.

![light_bulb_icon](light_bulb_icon.png){#f769381_3
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Plotting performance and quality
may be affected by the **Static** or **Dynamic** mode selection. When
map graphics are placed in the layout window using **Static** mode, they
are rendered at the screen resolution, which is usually less than the
plotting device resolution. In general, **Static** mode graphics plot
faster than **Dynamic** mode graphics, but produce a reduced overall
quality (than **Dynamic** mode graphics). The degree of improved
performance or quality degradation using **Static** over **Dynamic**
mode is based on the density of the data being plotted relative to the
resolution of the plotter device selected. This is especially evident
when plotting high resolution raster images in the layout window.
