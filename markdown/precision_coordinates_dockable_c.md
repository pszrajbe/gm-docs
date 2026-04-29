## Precision Coordinates Dockable Control {#t130842 .heading2}

Select **Home \> Properties and Information \> Precision**
**Coordinates** to open this dockable control. The control displays the
precision coordinates for the current cursor position in a [map
window](javascript:toggleInline('130837') "map window"){#h130837
.expandinginlinetemplate target="_self"}[ The window in which you view
feature geometries, images and labels, as well as the North arrow, scale
bar, and legend.]{#d130837 .expandinginline style="display:none"}, and
allows you to enter precise geographic or projected absolute coordinates
and azimuth-distance or bearing-distance relative coordinates.

### Dockable Control Options {#dockable-control-options .heading3}

### **Coordinate Type** {#coordinate-type .heading3}

Displays the current coordinate type for the display and key-in of
precision coordinates. The following four types are available: absolute
geographic coordinates, absolute projected coordinates, coordinates
which are relative to the previous point by a given azimuth and
distance, and coordinates which are relative to the previous point by a
given bearing and distance. The **Coordinate Type** field indicates the
currently selected formatting options for each type of coordinate. For
example, the absolute geographic coordinate selection would be indicated
by **Lon,Lat(d:m:s)** if the formatting options on the **Units and
Formats ([Units and Formats Tab in GeoMedia Professional and GeoMedia
Advantage](units_and_formats_tab_gmp.htm "Units and Formats Tab in GeoMedia Professional and GeoMedia Advantage"){#h130833
.jumptemplate target="_self"}, [Units and Formats Tab in GeoMedia
Essentials and GeoMedia
Viewer](units_and_formats_tab_gmv.htm "Units and Formats Tab in GeoMedia Essentials and GeoMedia Viewer"){#h130833
.jumptemplate target="_self"})** tab of the **GeoWorkspace**
**Coordinate System** dialog box are set for **Longitude/Latitude**
geographic ordering and **d:m:s** as the geographic unit.

**Coordinate readout and entry**

Displays the [coordinate
readout](javascript:toggleInline('130839') "coordinate readout"){#h130839
.expandinginlinetemplate target="_self"}[ A dynamic readout of the
cursor location in the map window. It includes the geographic coordinate
readout and the projection coordinate readout.]{#d130839
.expandinginline style="display:none"} for the current cursor position
and lets you type precise coordinates within the map window. When
entering absolute coordinates, the first two coordinates are interpreted
as a longitude/latitude or east/north pair, according to the
**Coordinate Type** selection and the **Precision Coordinates**
formatting options. If a third coordinate is specified, it is used as an
elevation. The absolute coordinates are converted to world coordinates.
The first two coordinates are used as the X and Y world coordinates
(formatting options determine which is which), and the third coordinate
is used as the Z world coordinate. When entering relative coordinates, a
distance value and an angular value are entered. The angular value is
either an azimuth or a bearing, depending upon the **Coordinate Type**
selection. These two values and the previous point location are used to
calculate a new point, which is converted to world coordinates. The
previous point location may be established by either cursor click or
precision coordinate entry.

**Coordinate options**

Displays the update options for coordinate display.

**Update coordinates on mouse move**

Specifies that the coordinates update as you move the cursor over a map
window.

**Update coordinates on click**

Specifies that the coordinates update when you click in a map window.

**Clear coordinates after enter**

Specifies that the **Coordinate readout and entry** field will be
cleared after you enter coordinate values.

**Use alternate coordinate system**

Specifies that the MapView world coordinates are transformed into the
appropriate type coordinate (geographic or projected) on the Alternate
Coordinate System.  For azimuth-distance and bearing-distance relative
coordinates this also specifies that the Alternate Coordinate System is
used for distance and azimuth or bearing calculations.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} You can set preferences for the
coordinate formats and readouts using the **Units and Formats** tab of
the **GeoWorkspace** **Coordinate System** dialog box. For
azimuth-distance and bearing-distance relative types, the preferences
for distance measurement are set on the **Units and Formats** tab.
