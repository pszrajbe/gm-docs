#### Rasterize Features {#t367181 .heading4}

On the **Grid** tab, in the **Layer** panel, click **Rasterize
Features.**

The **Rasterize Features** command is similar to the **[Rasterize Legend
Entries](rasterizelegendentry-details.htm "Rasterize Legend Entries"){#h367432
.jumptemplate target="_self"}** command (that is, the **Rasterize
Features** command creates a new Grid Analysis layer for each input
feature class). However, unlike the **Rasterize Legend Entries**
command, the **Rasterize Features** command allows you to convert
feature classes to Grid Analysis layers without having to first load
them into a GeoMedia map window.  The resulting Grid Analysis layers
will have the same coordinate system, cell resolution, and extents as
the current [Study Area](glossary.htm#o369008 "Study Area"){#h370776
.jumptemplate target="_self"}.  

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} This command, like **Rasterize
Legend Entries**, can convert point, line, area, and compound feature
classes to raster layers.  See [Conversion
Process](conversionprocess.htm "Conversion Process"){#h367692
.jumptemplate target="_self"} for details.

To rasterize a feature class, select the **Rasterize Features** command.
 The **Rasterize Features** dialog will open.  Select the feature
classes and click OK.  A new grid layer, with the same name as the
feature class, will be created and will be included in the active Study
Area. The grid layer data values will be equal to the primary key values
of the feature class. All numeric attributes of the feature class will
be linked through the grid data values, and will be available for use in
grid analysis functions.  For additional information regarding these
values, see the *Welcome to Grid Analysis - Study Area* section in the
*Learning Grid Analysis* tutorial. This tutorial is available at [Grid
Analysis
Tutorials](http://community.hexagongeospatial.com/t5/Tutorials/Grid-Analysis/ta-p/604){.jumptemplate
target="_self"}.

To rasterize a query, select the **Rasterize Features** command.  The
**Rasterize Features** dialog will open.  Select the query(s) and click
**OK**.  The Attribute Selection dialog box will open, displaying all
the numeric attributes of the query. Select the desired attribute and
click OK.  If you selected more than one query, an Attribute Selection
dialog will open for each one.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} [Point Collision
options](pointcollisiondetection.htm "Point Collision Detection"){#h367693
.jumptemplate target="_self"} will be presented in the Attribute
Selection dialog when a Point-based query has been selected.

The resulting grid layer will have the name of the query, the cell
resolution and extents of the current Study Area, and the data values of
the selected attribute.

When a GeoMedia feature class or query is rasterized, the [data
units](InformationWindow-Details.htm "Information Window in Edit Window"){#h371355
.jumptemplate target="_self"} setting of the resulting grid layer is
\"None\". This setting may be changed by accessing the
[Information](information-details.htm "Layer Information Window"){#h367436
.jumptemplate target="_self"} window, and using the drop-down **Data
units** list to specify the desired unit of measurement.
