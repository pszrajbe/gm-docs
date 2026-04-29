## Storage Space Tab {#t130821 .heading2}

Allows you to define the storage units and storage type for the
coordinate system in the active
[GeoWorkspace](javascript:toggleInline('130795') "GeoWorkspace"){#h130795
.expandinginlinetemplate target="_self"}[   A file through which you
view geographic data. If you are connected to a read-write warehouse,
you can also place and manipulate data from the GeoWorkspace.]{#d130795
.expandinginline style="display:none"} or feature class.

### Dialog Box Options (Geographic Storage Space) {#dialog-box-options-geographic-storage-space .heading3}

**Horizontal storage unit**

This combination of a text box and unit-of-measure drop-down list allows
you to specify the horizontal storage unit for the
[![](arrowright.gif){#i130822 .expandicon
border="0"}geographic](javascript:toggleBlock('130822') "geographic data"){#h130822
.expandingblocktemplate target="_self"} storage space. The horizontal
storage unit defines the distance between sequential integer coordinate
values. (For example, if the storage unit is 0.0001 sec., and the x
coordinate of a point changes from 1 to 2, the distance in the x
direction of the change is 0.0001 sec.) The number used must be greater
than zero, and the default value is 1 degree.

::: {#d130822 .expandingblock style="display:none"}
A *geographic* coordinate system references a spheroid, expressing
coordinates as *longitude*, *latitude*, *height*, where *longitude* is
the angular distance from a prime meridian, *latitude* is the angular
distance from the equator, and *height* is measured above a known
reference surface.
:::

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} The geographic horizontal storage
unit on the **Storage Space** tab is always expressed in terms of
degrees when the dialog is reached from the **Feature Class Definition**
command. If you use a unit other than degrees when defining the
horizontal storage unit, it is translated to the equivalent horizontal
storage unit in terms of degrees, and will be displayed as degrees on
the dialog box. When the dialog box is reached from the **Define
Coordinate System File** executable, the horizontal storage unit you
choose will be stored in the resulting *.csf* file and will be used for
subsequent editing of the *.csf* file. When the dialog box is reached
from the **[GeoWorkspace Coordinate
System](defining_a_coordinate_sy00000042.htm "Defining a Coordinate System for a GeoWorkspace"){#h130824
.jumptemplate target="_self"}** command, the horizontal storage unit you
choose will be stored in the GeoWorkspace and will be used for
subsequent editing of the GeoWorkspace coordinate system.

**Vertical storage unit**

This combination of a text box and unit-of-measure drop-down list allows
you to specify the vertical storage unit for the geographic storage
space.  The vertical storage unit defines what the distance between
sequential Z coordinate values is.  This option is only available when
the base storage type is geographic or projection.  The number used must
be greater than zero, and the default value is 1 meter (m).

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} The geographic vertical storage
unit on the **Storage Space** tab is always expressed in terms of meters
when the dialog is reached from the **Feature Class Definition**
command.  If you use a unit other than meters when defining the vertical
storage unit, it is translated to the equivalent vertical storage unit
in terms of meters, and will be displayed as meters on the dialog box.
 When the dialog box is reached from the **Define Coordinate System
File** executable, the vertical storage unit you choose will be stored
in the resulting *.csf* file and will be used for subsequent editing of
the *.csf* file.  When the dialog box is reached from the **GeoWorkspace
Coordinate System** command, the vertical storage unit you choose will
be stored in the GeoWorkspace and will be used for subsequent editing of
the GeoWorkspace coordinate system.

**Storage center**

Allows you to offset the range of storage coordinates that is used. For
example, you may want all coordinates to be positive. A normal data set
has a center of (0,0), which means no shifting is defined.

**Longitude**

Allows you to specify the [![](arrowright.gif){#i130814 .expandicon
border="0"}longitude](javascript:toggleBlock('130814') "longitude"){#h130814
.expandingblocktemplate target="_self"} value for the center of the
geographic storage space.

::: {#d130814 .expandingblock style="display:none"}
The X coordinate (meridian) in a geographic coordinate system. Longitude
is typically measured in degrees, minutes, and seconds from the central
or zero meridian.
:::

**Latitude**

Allows you to specify the [![](arrowright.gif){#i130816 .expandicon
border="0"}latitude](javascript:toggleBlock('130816') "latitude"){#h130816
.expandingblocktemplate target="_self"} value for the center of the
geographic storage space.

::: {#d130816 .expandingblock style="display:none"}
The Y coordinate (parallel) in a geographic coordinate system. Latitude
is typically measured in degrees, minutes, and seconds from the equator.
:::

**Height**

Allows you to specify the height value for the center of the geographic
storage space.

### Dialog Box Options (Projection Storage Space) {#dialog-box-options-projection-storage-space .heading3}

**Horizontal storage unit**

This combination of a text box and unit-of-measure drop-down list allows
you to specify the horizontal storage unit for the
[![](arrowright.gif){#i130825 .expandicon
border="0"}projection](javascript:toggleBlock('130825') "projection"){#h130825
.expandingblocktemplate target="_self"} storage space. The horizontal
storage unit defines the distance between sequential integer coordinate
values. (For example, if the storage unit is 0.0001 ft., and the x
coordinate of a point changes from 1 to 2, the distance in the x
direction of the change is 0.0001 ft.) The number used must be greater
than zero, and the default value is 1 meter (m).

::: {#d130825 .expandingblock style="display:none"}
A representation of the 3-D curved surface of the earth on a flat (2-D)
surface.
:::

**Vertical storage unit**

This combination of a text box and unit-of-measure drop-down list allows
you to specify the vertical storage unit for the geographic storage
space.  The vertical storage unit defines what the distance between
sequential Z coordinate values is.  This option is only available when
the base storage type is geographic or projection.  The number used must
be greater than zero, and the default value is 1 meter (m).

![light_bulb_icon](light_bulb_icon.png){#f769381_2
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} The projection horizontal and
vertical storage units on the **Storage Space** tab are always expressed
in terms of meters when the dialog is reached from the **Feature Class
Definition** command.  If you use a unit other than meters when defining
the horizontal or vertical storage unit, it is translated to the
equivalent storage unit in terms of meters, and will be displayed as
meters on the dialog box.  When the dialog box is reached from the
**Define Coordinate System File** executable, the horizontal and
vertical storage units you choose will be stored in the resulting *.csf*
file and will be used for subsequent editing of the *.csf* file.  When
the dialog box is reached from the **GeoWorkspace Coordinate System**
command, the horizontal and vertical storage units you choose will be
stored in the GeoWorkspace and will be used for subsequent editing of
the GeoWorkspace coordinate system.

**Storage center**

Allows you to offset the range of storage coordinates that is used. For
example, you may want all coordinates to be positive. A normal data set
has a center of (0,0), which means no shifting is defined.

**X**

Allows you to specify the X value for the center of the projection
storage space.

**Y**

Allows you to specify the Y value for the center of the projection
storage space.

**Height**

Allows you to specify the height value for the center of the geographic
storage space.

### Dialog Box Options (Geocentric Storage Space) {#dialog-box-options-geocentric-storage-space .heading3}

**Geocentric storage unit**

This combination of a text box and unit-of-measure drop-down list allows
you to specify the geocentric storage unit for the geocentric storage
space.  For the coordinate system of a data source, the geocentric
storage unit defines what the distance between the sequential X, Y, or Z
coordinate values is, when the base storage type is geocentric.  The
number used must be greater than zero, and the default value is 1 meter
(m).

![light_bulb_icon](light_bulb_icon.png){#f769381_3
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} The geocentric storage unit on the
**Storage Space** tab is always expressed in terms of meters when the
dialog is reached from the **Feature Class Definition** command.  If you
use a unit other than meters when defining the geocentric storage unit,
it is translated to the equivalent geocentric storage unit in terms of
meters, and will be displayed as meters on the dialog box.  When the
dialog box is reached from the **Define Coordinate System File**
executable, the geocentric storage unit you choose will be stored in the
resulting *.csf* file and will be used for subsequent editing of the
*.csf* file.  When the dialog box is reached from the **GeoWorkspace
Coordinate System** command, the geocentric storage unit you choose will
be stored in the GeoWorkspace and will be used for subsequent editing of
the GeoWorkspace coordinate system.

**Storage center**

Allows you to offset the range of storage coordinates that is used.  For
example, you may want all coordinates to be positive.  A normal data set
has a center of (0,0), which means no shifting is defined.

**X**

Allows you to specify the X value for the center of the geocentric
storage space.

**Y**

Allows you to specify the Y value for the center of the geocentric
storage space.

**Z**

Allows you to specify the Z value for the center of the geocentric
storage space.
