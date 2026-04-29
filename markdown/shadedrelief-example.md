##### Shaded Relief Example {#t367370 .heading5}

The results of a **Shaded Relief** command are very useful for
visualizing terrain. **Shaded Relief** can be used on any type of
surface layer or on a processed contour layer.

Digital Elevation Models (DEMs) are numerical representations of the
Earth\'s surface. Each Grid cell contains a value that represents the
average elevation for the area represented by the cell. When taken
together, it is possible to simulate the effects of lighting a surface
by analyzing the relationship of each Grid cell to its neighbors and
comparing the apparent orientation of the Grid cell to that of a vector
representing a presumed angle of illumination and assigning a value and
tone that models the effect of the angle of incidence made by the
illumination vector to the surface.

The **Shaded Relief** command takes three different approaches to
lighting a surface, **Illumination**, **Date & Time**, and **Smoothed**.

### Creating a Shaded Relief Layer: Illuminating the surface {#creating-a-shaded-relief-layer-illuminating-the-surface .heading3}

The **Illumination** tab of the **Shaded Relief** command can be used to
illuminate a surface, such as this DEM of Mt. St. Helens, from any
position above the horizon. This means that the surface can be
illuminated from artifical angles, that is, angles that are not possible
in nature due to the relative positions of the Sun and Earth.

![](o368205.png){#f368205 .hgdalloutputslinkedgeomediatemplate
height="538" width="407" vspace="0" hspace="0" align="bottom"
border="0"}

The default illumination angle is an **Azimuth** of 315 degrees by an
**Elevation** of 45 degrees. This angle produces a traditional shaded
relief layer, illuminated from the North West. In the Northern
Hemisphere, this illumination angle is rarely possible in nature and
generally impossible for most locations. However, it produces an effect
that makes a surface look \"correct\".

In the example below, the **Azimuth** and **Elevation** are adjusted
slightly to increase the apparent contrast of the image.

![](17665.gif){#f17665 .alialloutputsgraphic height="14" width="35"
vspace="0" hspace="0" align="bottom" border="0"} The preview window
allows the user to view the results before executing the command. The
preview reveals details in the surface not visible in the original DEM.

![](o368206.png){#f368206 .hgdalloutputslinkedgeomediatemplate
height="641" width="499" vspace="0" hspace="0" align="bottom"
border="0"}

The result layer is a sharp, high contrast shaded relief model of Mt.
St. Helens.

![](o368207.png){#f368207 .hgdalloutputslinkedgeomediatemplate
height="538" width="407" vspace="0" hspace="0" align="bottom"
border="0"}

### Creating a Shaded Relief Layer: Insolating the surface {#creating-a-shaded-relief-layer-insolating-the-surface .heading3}

The **Date & Time** tab of the **Shaded Relief** command can be used to
illuminate a surface, such as this DEM of Mt. St. Helens, to simulate
the solar illumination for any date and time supported by the Windows
operating system. The is useful for reconstructing the lighting
conditions on a given day at a given time. Higher solar angles result in
whiter Grid cells while lower solar angles result in blacker Grid cells.
An absolute color seequence is applied to each **Date & Time** **Shaded
Relief** result so that they are visually comparable.

![](o368205.png){#f368205_1 .hgdalloutputslinkedgeomediatemplate
height="538" width="407" vspace="0" hspace="0" align="bottom"
border="0"}

In this example, the lighting conditions for the Mt. St. Helens DEM is
being modelled for July 28, 2004 at 3:37:24 PDT (Pacific Daylight
Savings Time). The preview allows you to view the results prior to
running the command. For reference, the dialog box displays UTC time.

![](o368208.png){#f368208 .hgdalloutputslinkedgeomediatemplate
height="643" width="499" vspace="0" hspace="0" align="bottom"
border="0"}

The result layer shows what the lighting conditions for Mt. St. Helens
were like on the specified date at the specified time (assuming no cloud
cover).

![](o368209.png){#f368209 .hgdalloutputslinkedgeomediatemplate
height="538" width="407" vspace="0" hspace="0" align="bottom"
border="0"}

### Creating a Shaded Relief Layer: Cleaning up anomalies {#creating-a-shaded-relief-layer-cleaning-up-anomalies .heading3}

The **Smoothed** tab of the **Shaded Relief** command can be used to
illuminate a surface, such as this DEM of Mt. St. Helens, from one of
the eight cardinal directions. This means that the surface can be
illuminated from artifical angles, that is, angles that are not possible
in nature due to the relative positions of the Sun and Earth. The
command applies a smoothing filter to the DEM that can be used to remove
any anomalies. This is useful to improve the appearance when the source
data is of poor quality.

![](o368205.png){#f368205_2 .hgdalloutputslinkedgeomediatemplate
height="538" width="407" vspace="0" hspace="0" align="bottom"
border="0"}

This example shows the highest degree of smoothing being applied to the
Mt. St. Helens DEM with an illumination source in the South West. The
default azimuth is NW, which produces a \"traditional\" shaded relief
model. By tradition, the illumination elevation is always 45 degrees.
The preview can be used to view the results of the level of smoothing
and the illumination azimuth.

![](o368210.png){#f368210 .hgdalloutputslinkedgeomediatemplate
height="642" width="497" vspace="0" hspace="0" align="bottom"
border="0"}

The result layer is a smooth looking shaded relief model. Adjust the
color sequence to increase contrast by changing the distribution from
**Sequential** to **Change in Area**.

![](o368211.png){#f368211 .hgdalloutputslinkedgeomediatemplate
height="538" width="407" vspace="0" hspace="0" align="bottom"
border="0"}

### Creating a Shaded Relief Layer Using an SDTS DEM {#creating-a-shaded-relief-layer-using-an-sdts-dem .heading3}

Each cell in a Spatial Data Transfer Standard (SDTS) DEM reflects the
average elevation of the real-world parcel represented by that cell. A
DEM with a cell resolution of 10 meters on the ground provides a more
detailed picture than a DEM with a cell resolution of 200 meters on the
ground. The final appearance of the shaded relief model will vary
depending on the cell resolution of the base DEM. Most United States
Geological Survey (USGS) DEMs have a 30-meter cell resolution.

Use the options in the **Shaded Relief** command dialog box to generate
a preview that works best for the **Source layer**.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} A copy of the **Source layer** is
placed into the **Source map window**. The contents of this window can
be panned by placing the mouse pointer over the window, and clicking and
dragging the mouse.

![](o368212.png){#f368212 .hgdalloutputslinkedgeomediatemplate
height="303" width="548" vspace="0" hspace="0" align="bottom"
border="0"}

### Creating a Shaded Relief Model from a Source Layer Containing Contours {#creating-a-shaded-relief-model-from-a-source-layer-containing-contours .heading3}

Contours are commonly used to store elevation information. To create a
shaded relief model for this type of source, the data must first be
converted to a continuous surface using one of the
[interpolation](glossary.htm#o368996 "Interpolation"){#h370360
.jumptemplate target="_self"} commands. Grid Analysis has four
interpolation commands: **[Inverse Distance
Weighted](idw-details.htm "IDW"){#h367452 .jumptemplate
target="_self"}** [(IDW)](idw-details.htm "IDW"){#h367452_2
.jumptemplate target="_self"}, **[Ordinary
Kriging](ordinarykriging-details.htm "Ordinary Kriging"){#h367453
.jumptemplate target="_self"}**,
**[Spline](spline-details.htm "Spline"){#h367454 .jumptemplate
target="_self"}** and
[O](ordinarykrigingsuite-details.htm "Ordinary Kriging Suite"){#h367573
.jumptemplate target="_self"}**[rdinary Kriging
Suite](ordinarykrigingsuite-details.htm "Ordinary Kriging Suite"){#h367573_2
.jumptemplate target="_self"}**. Use one of these commands to produce
the continuous surface layer, then use **Shaded Relief** to produce the
shaded relief model.

![](o368213.png){#f368213 .hgdalloutputslinkedgeomediatemplate
height="185" width="567" vspace="0" hspace="0" align="bottom"
border="0"}

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} If the contours are stored in a
GeoMedia [warehouse](glossary.htm#o369013 "Warehouse"){#h370775
.jumptemplate target="_self"} in
[vector](glossary.htm#o369012 "Vector"){#h371005 .jumptemplate
target="_self"} format, use the **[Define Study
Area](definenew-details.htm "Define a New Study Area"){#h367429
.jumptemplate target="_self"}** command in conjunction with the
**[Rasterize Legend
Entry](rasterizelegendentry-details.htm "Rasterize Legend Entries"){#h367432
.jumptemplate target="_self"}** command to convert the vector data into
a grid layer.

[Shaded Relief](shadedrelief-details.htm "Shaded Relief"){#h367547
.jumptemplate target="_self"}
