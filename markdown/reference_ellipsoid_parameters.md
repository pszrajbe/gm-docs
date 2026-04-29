#### Reference Ellipsoid Parameters Dialog Box {#t285389 .heading4}

Specifies the default parameters based on the selected
[![](arrowright.gif){#i286993 .expandicon
border="0"}datum](javascript:toggleBlock('286993') "geodetic datum"){#h286993
.expandingblocktemplate target="_self"} and
[![](arrowright.gif){#i130829 .expandicon
border="0"}ellipsoid](javascript:toggleBlock('130829') "ellipsoid"){#h130829
.expandingblocktemplate target="_self"} . The ellipsoid parameters
cannot be modified unless you choose **user- defined** as the reference
ellipsoid. You can modify user-defined ellipsoid parameters by entering
an equatorial radius value and any other parameter. The software
automatically calculates the remaining values for you.

::: {#d130829 .expandingblock style="display:none"}
The model used to represent the shape of the earth. Because the shape of
the earth\'s surface differs from one geographic area to another,
different ellipsoids describe different areas.
:::

::: {#d286993 .expandingblock style="display:none"}
Precise location of the ellipsoid relative to the earth\'s surface and a
network of control points (geodetic control). This definition usually
includes the origin point of the ellipsoid, its orientation, and the
radius and eccentricity of the ellipsoid.
:::

Dialog Box Options

**Equatorial radius**

The equatorial radius in distance units.

**Polar radius**

The polar radius in distance units.

**Eccentricity**

The eccentricity value, which has no units.

**Flattening**

The flattening value, which has no units.

**Flattening inverse**

The flattening inverse value, which has no units. When the ellipsoid is
defined as a perfect sphere, the flattening inverse is infinite and this
field displays the value "infinite -- sphere". To define such a sphere,
set either Eccentricity or Flattening to zero.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Coordinate System Definition Dialog Box](285427.htm){target="_self"} |
|                                                                       |
| [General                                                              |
| Tab](general_tab_(define_coordinate_system_file).htm){target="_self"} |
|                                                                       |
| [Storage Space Tab](storage_space_tab.htm){target="_self"}            |
|                                                                       |
| [Projection Space Tab](projection_space_tab.htm){target="_self"}      |
|                                                                       |
| [Projection Parameters Dialog                                         |
| Box](projection_parameters_dialog_box.htm){target="_self"}            |
|                                                                       |
| [Geographic Space Tab](geographic_space_tab.htm){target="_self"}      |
|                                                                       |
| [Units and Formats Tab](units_and_formats_tab.htm){target="_self"}    |
+-----------------------------------------------------------------------+
