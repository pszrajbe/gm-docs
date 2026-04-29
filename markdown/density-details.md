#### Density {#t367094 .heading4}

On the **Grid** tab, in the **Analysis** panel, click **Interpolation \>
Density.**

The **Density** command is an
[interpolation](glossary.htm#o368996 "Interpolation"){#h370360
.jumptemplate target="_self"} function that uses kernel density
estimation to generate density maps. Kernel density estimation is a way
of estimating probability density functions of a random variable.
 Specifically, it can extract areas where the concentration of incidents
is high, and it can identify clusters in geographic space, thereby
distilling complex information into a simple picture. The output can be
further synthesized (i.e. used as input into the **Isoline** command to
produce Isoline maps, and/or used as input into the **Group** command to
produce Thematic Hotspot maps).

Continuous surface maps such as those created by the **Density** command
use a variety of kernel shapes to aggregate points within a specified
search radius (or bandwidth) to create a statistical surface that
represents the density of events across an area. Kernel density
estimation is particularly useful for identifying the locations, spatial
extents, and the intensity of hotspots (that is, areas of high density)
within a sparse matrix of incident locations. Input into this command
could include, for example, Epidemiological events (pandemic locations),
Law Enforcement events (crime locations), Utility events (outage
locations), or Transportation events (accident locations).  

The output of the **Density** command is a visually attractive surface
and helps to invoke further investigation and exploration of the
reasoning behind why incidents are concentrated in some areas.  The
resulting values of the density map are expressed as units of density.

A \"density\" unit is an amount of something per unit area.  Population,
for example, is defined only at the sampling unit level\--household,
block, census tract, county, state, or other region\--but is frequently
reported as a density: people per square mile, per square kilometer.

The density is well-defined at all points, provided one specifies what
region around a point is used to summarize the data.  The population per
square mile at any point could be computed by summing all discrete
population values within a circle of radius Sqrt(1/Pi) miles centered at
the point.  It could also be computed by summing all discrete population
values within a circle of radius 100 miles and dividing by the circle\'s
area (10,000 \* Pi square miles).

### Inputs {#inputs .heading3}

The **Density** command uses a point feature class as input. The
optional Mask feature uses an area- feature class or query as input. The
optional Mask feature directs where data interpolation will occur. Use a
mask layer to exclude certain areas from having interpolated values.

### Results {#results .heading3}

The **Density** command generates a result layer of continuous data
values where the results represent a density value.  Density is an
amount of something per unit area.  Population, for example, is defined
only at the sampling unit level\--household, block, census tract,
county, state, or other region\--but is frequently reported as a
density: people per square mile, per square kilometer.  The goal of
density interpolation is to estimate how the densities of events vary
within a geographic area.

### Details {#details .heading3}

**Point feature**

The Point feature drop-down list allows the user to select a point
feature class as input for the command.

**Intensity attribute**

The Intensity attribute drop-down list populates when the user selects a
feature class for Point feature (the default value in this drop-down
list is \<None\>). This drop-down list only contains attributes names
that have a data type of numeric. This drop-down list allows the user to
select an Intensity value for the Point feature. For example, if the
Point feature drop-down list contains earthquake locations, then the
Intensity attribute drop-down list could be used to set a magnitude
value to each location.  Or if the Point feature drop-down list contains
bore hole samples, then the Intensity attribute drop-down list could be
used to set a Magnesium level to each location.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Negative values are excluded from
the calculation (i.e. given a weight of 0) as these values can
de-normalize the resulting surface making a probability surface
impossible.

**Weight attribute**

The Weight attribute drop-down list populates when the user selects a
Point feature (the default setting for this option is \<None\>). This
drop-down list only contains attributes names that have a data type of
numeric. This drop-down list allows the user to select an attribute
contains the Weight value for the Point feature. This value works in
unison with the Intensity attribute value. For example, if the Point
feature drop-down list contains crime locations and the Intensity
attribute drop-down list contains the number of crimes at a location, a
Weight attribute could be used to assign a higher weight to the crimes
that take place in a specific part of town (i.e. downtown incidents
could be assigned a weight of two thereby doubling its intensity at
these locations).

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Negative values are excluded from
the calculation (i.e. given a weight of 0) as these values can
de-normalize the resulting surface making a probability surface
impossible.

**Weight type**

The **Weight type** buttons enable only when a Weight attribute is
selected. There are two radio buttons:  "Absolute" and "Relative".
 Absolute weight takes each weight value as-is in the density
interpolation algorithm while Relative scales each original weight by
1.0/sum of all weights.

The following example demonstrates how weight values are applied to the
input **Point** feature when the **Relative weight** option is selected.

**Relative weighting**

![](o367517.png){#f367517 .hgdalloutputslinkedgeomediatemplate
height="52" width="117" vspace="0" hspace="0" align="bottom" border="0"}

**Verification**

![](o367518.png){#f367518 .hgdalloutputslinkedgeomediatemplate
height="42" width="91" vspace="0" hspace="0" align="bottom" border="0"}

**Where:**

![](o367519.png){#f367519 .hgdalloutputslinkedgeomediatemplate
height="69" width="325" vspace="0" hspace="0" align="bottom" border="0"}

**Example**

![](o367520.png){#f367520 .hgdalloutputslinkedgeomediatemplate
height="369" width="386" vspace="0" hspace="0" align="bottom"
border="0"}

**Verification**

![](o367521.png){#f367521 .hgdalloutputslinkedgeomediatemplate
height="24" width="295" vspace="0" hspace="0" align="bottom" border="0"}

**Use mask feature**

The Use mask feature checkbox allows the user to specify an area of
interest feature class. This optional feature targets where data
interpolation will occur (i.e. the interpolation will take place only
within instances in the mask feature class specified in the Mask feature
drop-down list).  By default, this checkbox is not checked.

**Mask feature**

The Mask feature class drop-down list contains only area- feature
classes as only area features can be used to delineate a mask area. This
drop-down list enables if the Use mask map checkbox is checked.  This
box will be empty the first time the Use mask feature checkbox is
checked.  Once enabled, this drop-down list allows the user to select a
mask area feature.

**Kernel drop-off shape**

The Kernel drop-off shape drop-down list allows the user to specify the
preferred drop-off shape. This drop-down list contains four options
Quartic (this shape approximates Normal -- also called Gaussian-
distribution), Uniform (flat, also called equal-probability or
rectangular distribution), Triangular (conic), and Exponential
(sometimes called peaked distribution). The default is Quartic..

**Adaptive bandwidth (tab)**

The Adaptive bandwidth tab allows the user to modify the input parameter
of **Approximate number of K-nearest neighbors** that influences the
size, and therefore the shape of the kernel.

![](o367522.png){#f367522 .hgdalloutputslinkedgeomediatemplate
height="206" width="386" vspace="0" hspace="0" align="bottom"
border="0"}

[Map of incident points]{.small}

The sequence of pictures below illustrate how the system calculates an
adaptive bandwidth, using two points as an example (although the system
actually calculates the bandwidth for every point in the map), and using
a nearest-neighbors value of k=5.

![](o367523.png){#f367523 .hgdalloutputslinkedgeomediatemplate
height="206" width="388" vspace="0" hspace="0" align="bottom"
border="0"}

[Find Nearest Neighbors (K=5)]{.small}

In this example, Point B has neighbors closer to it than Point A, so the
adaptive bandwidth for Point A is larger than that for Point B, since
the adaptive bandwidth takes the average distance of the (in this case,
5) nearest neighbors of each point, as shown below.

![](o367524.png){#f367524 .hgdalloutputslinkedgeomediatemplate
height="208" width="386" vspace="0" hspace="0" align="bottom"
border="0"}

[Calculate Bandwidth]{.small}

The volume of the kernel shapes needs to be equal.  The picture below
illustrates that because the volume of each shape must be equal, and the
footprint of each shape (meaning, the bandwidth size) is already
determined, the shapes themselves need to change.  Note that this forces
the shape around Point A to be flatter than the shape around Point B.

![](o367525.png){#f367525 .hgdalloutputslinkedgeomediatemplate
height="103" width="631" vspace="0" hspace="0" align="bottom"
border="0"}

[Compute Kernel Drop-off Shape]{.small}

To further describe the kernel estimation results, it is helpful to draw
a profile to include the shapes of the points in this example.  This
profile is shown below as the distance from a point, shown as M to
another point, shown as N.

![](o367526.png){#f367526 .hgdalloutputslinkedgeomediatemplate
height="111" width="626" vspace="0" hspace="0" align="bottom"
border="0"}

[Draw a profile that includes the shapes of these points (shown as a
distance from point M to point N]{.small}**)**

If you were to place this profile on a graph of distance vs. density,
you see that the density of Point B is greater than that of Point A.
 Suppose the threshold (Multiple of mean) that you selected was
indicated by a horizontal line that went halfway up the Y axis.  This
would indicate that Point B would register as a hotspot, whereas Point A
would not.

![](o367527.png){#f367527 .hgdalloutputslinkedgeomediatemplate
height="136" width="430" vspace="0" hspace="0" align="bottom"
border="0"}

[Draw the profile on a graph of distance vs. density]{.small}

This adaptive approach to kernel density estimation results in a surface
that better reflects local density conditions within the data, as shown
in the respective fixed and adaptive bandwidth results below.

+--------------------------------------+--------------------------------------+
| ![](o367528.png){#f367528            | ![](o367529.png){#f367529            |
| .hgdalloutputslinkedgeomediatemplate | .hgdalloutputslinkedgeomediatemplate |
| height="181" width="264" vspace="0"  | height="180" width="260" vspace="0"  |
| hspace="0" align="bottom"            | hspace="0" align="bottom"            |
| border="0"}                          | border="0"}                          |
|                                      |                                      |
| [Result of fixed band width k =      | [Result of adaptive bandwidth k =    |
| 5]{.small}                           | 5]{.small}                           |
+--------------------------------------+--------------------------------------+

The **Approximate number of k-nearest neighbors** analysis text box
allows the user to specify the number of nearest neighbors or k. The
default value for this option is 10.   This value must be an integer
greater than zero.

![light_bulb_icon](light_bulb_icon.png){#f769381_2
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Bandwidth selection is a critical
variable in the interpolation process. Many kernel density interpolation
approaches described in the literature calculate bandwidth using only
the geographic extent of the points and thereby do not reflect the
geographic distribution of the points within the area of interest. This
approach to kernel density estimation can result in misleading density
values and maps that are either too smooth or too spiky. Grid Analysis
can employ an Adaptive bandwidth approach to overcome these limitations.
The Adaptive bandwidth approach analyzes each point within the input
layer to determine an appropriate bandwidth value for each point in the
map layer (that is, the bandwidth adapts to match the local conditions).

For example: if k = 10, the algorithm analyzes each point to determine
its bandwidth based upon its ten nearest neighbors (i.e. for every point
location in the layer the algorithm searches for the ten closest points,
then determines the local bandwidth to be the average distance to these
ten closest points, then applies a kernel estimation using the
calculated bandwidth value).  With this approach, the "local" spatial
relationships within the points are taken into account, thereby
effectively reflecting the degree of local clustering within the data.

**Fixed bandwidth tab**

The Fixed bandwidth tab allows the user to change the number of nearest
neighbors and the value of the bandwidth.  The user has the option to
specify a "K-nearest neighbors" value and have the bandwidth size
automatically calculated based on that value or the user may specify his
own bandwidth size

**K-nearest neighbors**

This control allows the user to specify the number of nearest neighbors
or k. The number of nearest neighbors affects the size of the bandwidth
of the kernel which influences the values within the kernel and,
therefore, the characteristics of the curve.  When this value is
modified, the Size value will be updated with a recommended bandwidth
that reflects the overall degree of clustering present in the map layer
selected by the user.  The default value for this option is 10.   Valid
values are integers greater than zero.

![light_bulb_icon](light_bulb_icon.png){#f769381_3
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} As noted earlier, bandwidth
selection is a critical variable in the interpolation process. Guessing
a bandwidth can result in misleading density values and maps that are
either too smooth or too spiky. The Calculated bandwidth option reduces
the potential for this, as it uses all of the points in the input layer
to determine the overall degree of clustering for the input map layer.
For example: if K-nearest neighbors = 10, each point in the input layer
will be analyzed to determine the average distance to each of its ten
nearest neighbors, then once an average has been calculated for each
point in the input layer, an overall average is calculated for the
entire layer and this values is then used to populate the Size text box.
With this approach, the user does not have to guess at a bandwidth
value.

**Size**

This is a text box that allows any floating point input greater than 0.
 This control is disabled if the "Calculated bandwidth" option is
selected and displays a calculated value based on the value specified in
the "K-nearest neighbors" control.  If the "User defined bandwidth"
option is selected, then this control is enabled and the user may change
its value.  If the user changes the value of "Size", then the "K-nearest
neighbors" value will be blanked out.

The **Unit** drop down allows the user to select the unit for the
bandwidth size.

**Calculated bandwidth**

If this option is selected, then Size will be disabled and the Size
value will be based on the specified "K-nearestd neighbors".

**User defined bandwidth**

If this option is selected, then Size will become enabled, allowing the
user to key in his own value.

**Place results in map window**

The **Place results in map window** checkbox allows the user to either
place the results in the map window or not.

**Normalization**

The Normalization drop-down list allows the user to specify the
preferred normalization. This drop-down list contains two options:
Probability and Density. The default is Density. When Normalization is
set to Probability, the density surface is scaled to reflect the
probability, in %, of an incident occurring within the cell area.

![light_bulb_icon](light_bulb_icon.png){#f769381_4
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Normalization is not applied
during the kernel density estimation process; it is applied to the
resultant density surface. The Normalization scheme defines the overall,
uniform scaling of the density surface, such that the sum of all
non-VOID grid cells within the input layer (volume under the surface)
equals N/A, where N is the number of incidents within the Study Area and
A is the area of a grid cell. However, if normalization is Probability,
then the volume under the surface equals 100%. If intensity and/or
weight attributes are used, they are factored in before normalization
operation takes place. Density surfaces obtained with different
normalization schemes, all other parameters being equal, are perfect
replicas of each other, but enclosing different volumes under the
surface.  Hotspot analysis conducted on any of the normalization schemes
yields identical results.

The Normalization option affects the available values in the Area unit
drop-down list.  If the Normalization option is Density, then the Area
unit drop-down list contains a list of area units.  If the Normalization
option is Probability, then the Area unit value contains "cells" and is
disabled.

When the Normalization option is changed, the value in the Area unit
drop-down list is appended to the Density layer name text box value.

**Area unit**

The Area unit drop-down list allows the user to select area units when
Density is selected as normalization type. The default setting is km\^2.
.  This drop down list contains: cell, hectare, cm\^2, m\^2, km\^2,
in\^2, ft\^2, mi\^2, acres. This list is in alphabetical order. Any unit
smaller then Acres or Hectares is not recommended for typical GIS
applications.  Only for those applications that apply to very small
areas, such as the surface area of a leaf, smaller units may apply.

[Density Example](density_example.htm "Density Example"){#h367530
.jumptemplate target="_self"}
