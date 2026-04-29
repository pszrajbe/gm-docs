#### Define a New Study Area {#t367230 .heading4}

On the **Grid** tab, in the **Study Area** panel, click **Define New.**

The **Define New** command is used to create a new [Study
Area](glossary.htm#o369008 "Study Area"){#h370776 .jumptemplate
target="_self"}. The extents of the new Study Area can be set by either
clicking and dragging to define a rectangular area, or (with GeoMedia
Desktop) by using the Precision Coordinate entry function.

Before defining a Study Area, make sure that the GeoWorkspace is
referenced to the coordinate system that will be used with the Study
Area. Use the **GeoWorkspace Coordinate System** command in GeoMedia
Desktop to set the GeoWorkspace coordinate system to the coordinate
system of the Study Area.

### Details {#details .heading3}

To define a new Study Area, select the **Define New** command. The
cursor will appear as a cross hair ![](o367803.png){#f367803
.hgdalloutputslinkedgeomediatemplate height="29" width="29" vspace="0"
hspace="0" align="bottom" border="0"}.

Next, define the boundaries of the new Study Area. To do so:

- click and drag the cursor in the map window to define a rectangular
  area.

GeoMedia Advantage and GeoMedia Professional users also have the option
of using the Precision Coordinates feature. Either

- enter the coordinates of one corner of the rectangular Study Area in
  the Precision Coordinate field, press the keyboard Enter key, and then
  enter the coordinates of the diagonally opposite corner; or
- combine the two methods, positioning the cursor and clicking to set
  one of the corners, and entering a coordinate pair to position the
  diagonally opposite corner. (The position of the first corner can be
  set using the cursor, and the second using the Precision Coordinates
  entry, or, the first can be entered using Precision Coordinates, and
  the second by positioning the cursor and clicking.)

GeoMedia Advantage and GeoMedia Professional users also have the option
of using the SmartSnap services. Toggle on the type(s) of Snap you wish
to use and define a new Study Area either with the drag method or the
precision coordinates method and the Study Area bounds will snap to the
nearest vector that meets the snap criteria you have specified. Raster
snapping is not supported.

To cancel the process before the Study Area boundary has been defined,
press the keyboard ESC key.

Once both corners have been positioned, the outline of the new Study
Area will appear as a dashed outline in the map window, and the **Set up
raster Study Area** dialog box will open. In the dialog box, specify the
connection, a unique name for the new Study Area, and the cell
resolution that will apply to all grid layers in the Study Area, then
click **OK**. The new Study Area will become the active Study Area.

The **Define New** command works best when the azimuth of the map window
is North, or close to North.
