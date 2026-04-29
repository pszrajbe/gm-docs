#### Storage Space Tab {#t285390 .heading4}

Allows you to define the storage units and storage center for the
coordinate system. For a coordinate system that describes a physical
storage (such as a warehouse feature class or the model space of
imagery), these properties define the data storage.

Tab Options (Geographic Storage Space)

**Horizontal storage unit**

This combination of a text box and unit-of-measure drop- down list
allows you to specify the horizontal storage unit for a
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
hspace="0" align="bottom" border="0"} When the dialog box is reached
from the **Define Coordinate System File** executable, the horizontal
storage unit you choose will be stored in the resulting *.csf* file and
will be used for subsequent editing of the *.csf* file.

**Vertical storage unit**

This combination of a text box and unit-of-measure drop- down list
allows you to specify the vertical storage unit for the geographic
storage space.  The vertical storage unit defines what the distance
between sequential Z coordinate values is.  This option is only
available when the base storage type is geographic or projection.  The
number used must be greater than zero, and the default value is 1 meter
(m).

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} When the dialog box is reached
from the **Define Coordinate System File** executable, the vertical
storage unit you choose will be stored in the resulting *.csf* file and
will be used for subsequent editing of the *.csf* file.  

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

Tab Options (Projection Storage Space)

**Horizontal storage unit**

This combination of a text box and unit-of-measure drop- down list
allows you to specify the horizontal storage unit for the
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

This combination of a text box and unit-of-measure drop- down list
allows you to specify the vertical storage unit for the geographic
storage space.  The vertical storage unit defines what the distance
between sequential Z coordinate values is.  This option is only
available when the base storage type is geographic or projection.  The
number used must be greater than zero, and the default value is 1 meter
(m).

![light_bulb_icon](light_bulb_icon.png){#f769381_2
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} When the dialog box is reached
from the **Define Coordinate System File** executable, the horizontal
and vertical storage units you choose will be stored in the resulting
*.csf* file and will be used for subsequent editing of the *.csf* file.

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

Allows you to specify the height value for the center of the projection
storage space.

Tab Options (Geocentric Storage Space)

**Geocentric storage unit**

This combination of a text box and unit-of-measure drop- down list
allows you to specify the geocentric storage unit for the geocentric
storage space.  For the coordinate system of a data source, the
geocentric storage unit defines what the distance between the sequential
X, Y, or Z coordinate values is, when the base storage type is
geocentric.  The number used must be greater than zero, and the default
value is 1 meter (m).

![light_bulb_icon](light_bulb_icon.png){#f769381_3
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} When the dialog box is reached
from the **Define Coordinate System File** executable, the geocentric
storage unit you choose will be stored in the resulting *.csf* file and
will be used for subsequent editing of the *.csf* file.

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

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Coordinate System Definition Dialog Box](285427.htm){target="_self"} |
|                                                                       |
| [General                                                              |
| Tab](general_tab_(define_coordinate_system_file).htm){target="_self"} |
|                                                                       |
| [Projection Space Tab](projection_space_tab.htm){target="_self"}      |
|                                                                       |
| [Projection Parameters Dialog                                         |
| Box](projection_parameters_dialog_box.htm){target="_self"}            |
|                                                                       |
| [Geographic Space Tab](geographic_space_tab.htm){target="_self"}      |
|                                                                       |
| [Reference Ellipsoid Parameters Dialog                                |
| Box](reference_ellipsoid_parameters.htm){target="_self"}              |
|                                                                       |
| [Units and Formats Tab](units_and_formats_tab.htm){target="_self"}    |
+-----------------------------------------------------------------------+
