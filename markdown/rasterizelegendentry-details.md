#### Rasterize Legend Entries {#t367184 .heading4}

On the **Grid** tab, in the **Layer** panel, click **Rasterize Legend
Entries.**

The **Rasterize Legend Entries** command creates a new grid layer from
either vector feature class or query data. The grid layer will have the
same coordinate system, cell resolution, and extents as the current
[Study Area](glossary.htm#o369008 "Study Area"){#h370776 .jumptemplate
target="_self"}.  

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} This command, like **[Rasterize
Features](rasterizefeatures-details.htm "Rasterize Features"){#h367600
.jumptemplate target="_self"}**, can convert point, line, area, and
compound feature classes to raster layers.  See [Conversion
Process](conversionprocess.htm "Conversion Process"){#h367692
.jumptemplate target="_self"} for details.

To rasterize a feature class, select it in the GeoMedia map window
legend, and then select the **Rasterize Legend Entries** command. A new
grid layer, with the same name as the feature class, will be created and
will be included in the active Study Area. The grid layer data values
will be equal to the primary key values of the feature class. All
numeric attributes of the feature class will be linked through the grid
data values, and will be available for use in grid analysis functions.

To rasterize a query, select it in the GeoMedia map window legend and
select the **Rasterize Legend Entries** command. The Available
Attributes dialog box will open, displaying all the numeric attributes
of the query. Select the desired attribute and click OK.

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
