## Geometry and Content Tab (Layout Map Properties) {#t132193 .heading2}

**(Layout Window Only)**

The **Geometry and Content** tab of the **[Map
Properties](map_properties_dialog_box.htm "Map Properties Dialog Box"){#h132187
.jumptemplate target="_self"}** dialog box lets you view map information
and modify its position, size, and scale in the layout window.

### Tab Options {#tab-options .heading3}

**Frame**

**Map type**

This is a read-only field that displays the type of frame used to
encapsulate the map placed using the **Insert Graphics into Layout
Frames** or **Insert Map** commands.  The field displays **Rectangular**
if the method of placement was **Map Window**, **Paper Size**, or
**Rectangle**. **Boundary** is displayed if the method of selection was
**Existing Shape**, **Polygon**, **Spatial Filter**, **Geographic
frame**, or **Projected frame**.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} The **Existing Shape**,
**Polygon**, **Spatial Filter**, **Geographic frame**, and **Projected
frame** methods have distinct boundaries, so a relationship exists
between the height, width, and map scale.  The ratio of height to width
always remains the same, so that a change to one automatically changes
the other.  The relationship between size (height and width) and map
scale is inverse (increasing the width decreases the scale).  Changing
the height or width automatically changes the scale, and changing the
scale changes the height and width.

The **Map Window**, **Paper Size**, and **Rectangle** methods can be
sized and scaled like the others (default behavior) or, because the
boundary is not fixed, the height, width, and scale can operate
independently of each other.  For these cases, you use the **Modify
width, height, and map scale independently** check box.

**Lower left X**

Type an X coordinate value for the position of the lower- left corner of
the map frame.  The lower-left X and Y values are the anchor point for
the frame on the sheet and are not affected by changes to the height,
width, or scale.  The coordinate is in paper units.

**Lower left Y**

Type a Y coordinate value for the position of the lower- left corner of
the map frame.  The lower-left X and Y values are the anchor point for
the frame on the sheet and are not affected by changes to the height,
width, or scale.  The coordinate is in paper units.

**Height**

Type the height of the map frame on the sheet in paper units.  When the
**Modify width, height, and map scale independently** check box is
unchecked, changing the height value will automatically update the width
and scale values; whereas when the box is checked, changes do not affect
the width or scale.

**Width**

Type the width of the map frame on the sheet in paper units. When the
**Modify width, height, and map scale independently** check box is
unchecked, changing the width value will automatically update the height
and scale values; whereas when the box is checked, changes do not affect
the height or scale.

**Modify width, height, and map scale independently**

This check box is enabled when the method of placement for the map was
**Map Window**, **Paper Size**, or **Rectangle** using the **Insert
Graphics into Layout Frames** or **Insert Map** commands.  The default
for this option is that it is not checked, meaning the width, height,
and scale are dependent, and changing one updates the other two.  When
this option is checked, you can change the scale without changing the
size, change the size without changing the scale, or change the ratio of
width to height.  If the **Static** mode is selected, this option is
unchecked and disabled.

**Map**

**Window**

This is a read-only field that displays the name of the originating map
window from which the map came from.

**Method**

This is a read-only field that displays the method by which this map was
placed from the map window.  Values are **Map Window**, **Existing
Shape**, **Paper Size**, **Rectangle**, **Polygon**, **Spatial Filter**,
**Geographic Frame**, and **Projected Frame**.

**Upper left**

Displays the coordinates of the upper-left corner of the geographic
extent of the map.  This field only displays when the map placement
method was **Map Window**, **Geographic Frame**, or **Projected Frame**,
and it is read- only.

**Lower right**

Displays the coordinates of the lower-right corner of the geographic
extent of the map.  This field only displays when the map placement
method was **Map Window**, **Geographic Frame**, or **Projected Frame**,
and it is read- only.

**Spatial filter**

Displays the name of the spatial filer used during the map placement.
 This read-only field only displays when the map placement method was
**Spatial Filter**.

**Height**

Displays the height of the map in paper units.  This read-only field
only displays when the map placement method was **Paper Size**.

**Width**

Displays the width of the map in paper units.  This read- only field
only displays when the map placement method was **Paper Size**.

**Scale**

Type the map scale.  When the **Modify width, height, and map scale
independently** check box is unchecked, changing the scale value
automatically updates the height and width values; whereas when it is
unchecked, changes do not affect the height or width.

**Mode**

Lets you change the status of the map to **Static** or **Dynamic**.

**Static**

Select to disable map updates so that the map no longer responds to
automatic changes in the originating map window.  

![exclamation_point_icon](769380.png){#f769380 .embeddedgiffiletemplate
height="32" width="32" vspace="0" hspace="0" align="bottom" border="0"}
Once a map is converted to **Static**, it cannot be changed back to
**Dynamic**, and the **Mode** options are disabled.  Changing the mode
to **Static** also disables the ability to have the height, width, and
scale operate independently.

**Dynamic**

Select to automatically enable map updates.  This is the default mode.
