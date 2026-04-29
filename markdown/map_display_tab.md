## Map Display Tab {#t130899 .heading2}

Controls display settings for [map
windows](javascript:toggleInline('220283') "map window"){#h220283
.expandinginlinetemplate target="_self"}[ The window in which you view
feature geometries, images and labels, as well as the North arrow, scale
bar, and legend.]{#d220283 .expandinginline style="display:none"}, such
as the appearance of objects in resized windows and feature colors.

### Tab Options {#tab-options .heading3}

**When resizing map windows**

Specifies how map windows behave when resized.

**Fit map to window**

Fits the map to the size of windows so the area displayed remains
constant, but the map scale varies.

**Preserve map scale**

Preserves the map scale so the scale of the area displayed remains
constant, but the area displayed varies.

**When panning map windows use**

Specifies how panning will work in the map windows.

**Dynamic pan**

All the graphics in the map window move continuously in unison with the
mouse cursor when panning is performed as you press and hold the left
mouse button.  Dynamic pan is the default.

**Fast pan**

The graphics in the map window remain fixed while panning is performed.
 This mode is useful if the map window contains a large number of
graphic objects, images in particular, which results in dynamic panning
not being smooth and efficient.

**When adding legend entries use**

Select the scaling option: **View scaling** (the default option) or
**Paper scaling**.

**Advanced image processing**

When set, images that are displayed will be rigorously re-project into
the coordinate system of the GeoWorkspace. For details about the process
of transforming images into the GeoWorkspace\'s coordinate system,
please refer to the [Advanced Image
Processing](663589.htm "Advanced Image Processing"){#h663590
.jumptemplate target="_self"} topic.

**Enable base surface in 3D map window**

When set, 3D map windows will utilize a base surface file in the
display. See the [Toggle 3D](1283269.htm "Toggle 3D"){#h1395432
.jumptemplate target="_self"} and [Merging Base Surface
Files](1301045.htm "Merging Base Surface Files"){#h1352267 .jumptemplate
target="_self"} commands for more information.

**Colors**

Sets the colors of map objects in map windows.

**Select**

Accesses the **[Color](color_dialog_box.htm "Color Dialog Box"){#h130902
.jumptemplate target="_self"}** dialog box to set the color of selected
map objects when locating with SmartLocate .

**Handles**

Accesses the **Color** dialog box to set the color of map object handles
.

**Highlight**

Accesses the **Color** dialog box to set the highlight color of map
objects when they are highlighted as the cursor passes over them.

**Background**

Accesses the **Color** dialog box to set the background color of map
windows.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} These options will not change
between sessions. Colors are stored in the GeoWorkspace.

**Monitor size definition**

Specifies the calculation method for determining the viewable size of
the monitor. This size (or width) is used to calculate the display scale
for map window display operations. The monitor size setting are saved as
user preferences and set on a per user/machine basis.

**Fixed**

Uses the GetDeviceCaps(hDC, LOGPIXELSX) function for a value in
dots-per-inch (dpi) and is the same as the pre-GeoMedia 6.1
functionality. It is also equivalent to setting the available
\"UseMonitorResolution\" registry key to 1 (true).

**Actual** (default)

Uses the GetDeviceCaps(hDC, HORZSIZE) function for a value in
millimeters (mm) and is the same as the GeoMedia 6.1 functionality and
the GeoMedia 2015 default settings.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} This value contains the reported
value from the hardware monitor device (that is, HORZSIZE) that may or
may not be correct for all manufacturers.

**Define viewable size**

Enables the manual **Width** field.

**Width**

User-defined value in millimeters (mm) is determined by either
physically measuring the width of the displayable area of the monitor or
by consulting the associated manufacturer's device specification.
