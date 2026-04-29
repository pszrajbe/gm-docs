#### Conversion Process {#t367396 .heading4}

## Point Feature Class {#point-feature-class .heading2}

#### Feature Class Description {#feature-class-description .heading4}

A point feature is represented by one or more points on a map that
represent the location of a feature. A point can also represent features
that cannot be mapped at the defined map scale. Points can have an
orientation; that is, they can be rotated. Elevation control points, oil
wells, and manholes are all examples of point features

#### Conversion Process {#conversion-process .heading4}

When a point feature is converted to a raster layer, each point is
converted using the identifier. In the example outlined below, the point
feature class in question has 12 points, each with its own unique
identifier (i.e. 12 -- 23).

![](o368269.png){#f368269 .hgdalloutputslinkedgeomediatemplate
height="365" width="594" vspace="0" hspace="0" align="bottom"
border="0"}

When this type of feature class is converted, one Grid Analysis layer is
created and placed into the active Study Area. In this case, twelve
cells are populated with an identifier value that corresponds to each
unique point.

![](o368270.png){#f368270 .hgdalloutputslinkedgeomediatemplate
height="367" width="595" vspace="0" hspace="0" align="bottom"
border="0"}

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} If multiple points were identified
with the same value, these points would still be converted, but the
points that shared the same value would be placed into a single Grid
Analysis legend zone. In the example below, points with a value of 12,
17, and 20 illustrate this concept (i.e. the input record set contained:
three points with an identifier of 12; two points with an identifier of
17, and two points with an identifier of 20).

![](o367947.png){#f367947 .hgdalloutputslinkedgeomediatemplate
height="151" width="512" vspace="0" hspace="0" align="bottom"
border="0"}

![](17665.gif){#f17665 .alialloutputsgraphic height="14" width="35"
vspace="0" hspace="0" align="bottom" border="0"} If multiple points fall
within a single cell, one or more points may be lost. The data lost is
based upon record ordering (i.e. if record 12 falls spatially within the
same cell as record 7, record 12 is persisted).

## Linear Feature Class {#linear-feature-class .heading2}

#### Feature Class Description {#feature-class-description-1 .heading4}

A linear feature is represented by one or more lines and/or arcs. What
appears on the map to be a single line may actually be line segments
strung together to form a single feature. Rivers, railroad tracks,
utility lines, and roads are examples of linear features.

#### Conversion Process {#conversion-process-1 .heading4}

When a linear feature is converted to a raster layer, each line is
converted using the identifier. In the example outlined below, the
linear feature class in question has three set of vertices making up
three lines, each with its own unique identifier value.

![](o368271.png){#f368271 .hgdalloutputslinkedgeomediatemplate
height="365" width="594" vspace="0" hspace="0" align="bottom"
border="0"}

When this type of feature class is converted, one Grid Analysis layer is
created and placed into the active Study Area. In this case, three
raster lines are created and encoded with the corresponding identifier
values.

![](o368272.png){#f368272 .hgdalloutputslinkedgeomediatemplate
height="367" width="595" vspace="0" hspace="0" align="bottom"
border="0"}

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Just as is the case noted above
for point feature classes, if multiple lines were identified with the
same value, these lines would still be converted, but the lines that
shared the same value would be placed into a single Grid Analysis legend
zone.

![light_bulb_icon](light_bulb_icon.png){#f769381_2
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Just as is the case note above for
point feature classes, if multiple lines fall within a single cell, one
or more line segments may be lost. The data lost is based upon record
ordering (i.e. if record 12 falls spatially within the same cell as
record 7, record 12 is persisted).

## Area Feature Class {#area-feature-class .heading2}

#### Feature Class Description {#feature-class-description-2 .heading4}

An area feature is represented by closed boundaries. Each boundary may
or may not contain one or more holes, and the boundaries and holes
themselves may be composed of one or more lines and/or arcs. Counties
and land parcels are examples of area features.

#### Conversion Process {#conversion-process-2 .heading4}

When an area feature is converted to a raster layer, each area is
converted using the identifier. In the example outlined below, the area
feature class in question has four polygons, each with its own unique
identifier value.

![](o368273.png){#f368273 .hgdalloutputslinkedgeomediatemplate
height="366" width="595" vspace="0" hspace="0" align="bottom"
border="0"}

When this type of feature class is converted, one Grid Analysis layer is
created and placed into the active Study Area. In this case, four raster
polygons are created and encoded with the corresponding identifier
values.

![](o368274.png){#f368274 .hgdalloutputslinkedgeomediatemplate
height="366" width="593" vspace="0" hspace="0" align="bottom"
border="0"}

![](17665.gif){#f17665_1 .alialloutputsgraphic height="14" width="35"
vspace="0" hspace="0" align="bottom" border="0"} Just as is the case
noted above for points, if multiple areas were identified with the same
value, these areas would still be converted, but the areas that shared
the same value would be placed into a single Grid Analysis legend zone.

![](17665.gif){#f17665_2 .alialloutputsgraphic height="14" width="35"
vspace="0" hspace="0" align="bottom" border="0"} Just as is the case
note above for point feature classes, if multiple areas fall within a
single cell, some areas may be lost. The data lost is based upon record
ordering (i.e. if record 12 falls spatially within the same cell as
record 7, record 12 will be persisted).

## Compound Feature Class {#compound-feature-class .heading2}

#### Feature Class Description {#feature-class-description-3 .heading4}

A compound feature may have point, linear, and/or area geometry within
the feature class or even within a single feature.

#### Conversion Process {#conversion-process-3 .heading4}

When a compound feature is converted to a raster layer, each area is
converted using the identifier. In the example outlined below, the
compound feature class in question has seven uniquely identified points,
three uniquely identified lines, and three uniquely identified areas.

![](o368275.png){#f368275 .hgdalloutputslinkedgeomediatemplate
height="392" width="593" vspace="0" hspace="0" align="bottom"
border="0"}

When this type of feature class is converted, one Grid Analysis layer is
created and placed into the active Study Area. In this case, seven
raster points, three raster lines, and three raster areas are created
(all encoded with the corresponding identifier values).

![](o368276.png){#f368276 .hgdalloutputslinkedgeomediatemplate
height="392" width="593" vspace="0" hspace="0" align="bottom"
border="0"}

![](17665.gif){#f17665_3 .alialloutputsgraphic height="14" width="35"
vspace="0" hspace="0" align="bottom" border="0"} Just as is the case
noted above for points, if multiple elements were identified with the
same value, these elements would still be converted, but the elements
that shared the same value would be placed into a single Grid Analysis
legend zone.

![](17665.gif){#f17665_4 .alialloutputsgraphic height="14" width="35"
vspace="0" hspace="0" align="bottom" border="0"} Just as is the case
note above for point feature classes, if multiple elements fall within a
single cell, some elements may be lost. The data lost is based upon
record ordering (i.e. if record 12 falls spatially within the same cell
as record 7, record 12 will be persisted).
