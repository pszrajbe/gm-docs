### Publish to GeoMedia SmartStore Warehouse {#t121741 .heading3}

The **GeoMedia SmartStore Warehouse** is a spatially indexed cache of
2-D geometry and significant attributes used to facilitate the quick
generation of maps without querying the original warehouse database. It
supports all of the GeoMedia GDO-based warehouse types. The GeoMedia
SmartStore data server supports read-only access to the SmartStore
Warehouse.

SmartStore allows you to specify the feature classes and database
columns within each feature class that you want to publish. The software
supports all of the GeoMedia geometry types except raster geometry, and
it accommodates various coordinate systems from the input warehouse
connections. You have the option of using the coordinate system of the
input warehouse, or you can specify that SmartStore is to transform the
data to a different coordinate system.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}  If the source warehouse
connection does not have coordinate system information, then no
coordinate system transformation can take place.

A SmartStore Warehouse can only accommodate one geometry field per
feature class. To work around this restriction for feature classes that
have more than one geometry column, you can publish data including one
geometry field to one SmartStore Warehouse, the second geometry field to
a second SmartStore Warehouse, and so forth. The product allows you to
make connections to multiple SmartStore Warehouses in order to view all
geometries. You can choose to publish only a limited number of feature
classes per SmartStore Warehouse (*.ddc* file) or a single feature class
per *.ddc* file. The Warehouse Connection Wizard allows you to specify a
single *.ddc* file or a folder that contains multiple *.ddc* files from
a single source warehouse, and the product will read all the *.ddc*
files from that folder as a single connection.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}  SmartStore will publish DDC files
of version 2.01 or 3.02 to enable reading them in G/Technology version
9.x or 10.02 or 10.1. If the source feature class contains the fields
G3E_ID, G3E_FID, G3E_CID, G3E_FNO, or G3E_CNO, their data type should
match the following mapping:

  --------- ---------------------------------------------------------------------------------------------------------
  Column    Data Type
  G3E_CID   gdbLong  (this is because G/Technology defines this field as Number (10) in Oracle database )
  G3E_CNO   gdbShort/gdbInteger (this is because G/Technology defines this field as Number (5) in Oracle database )
  G3E_FID   gdbLong (this is because G/Technology defines this field as Number (10) in Oracle database )
  G3E_FNO   gdbShort/gdbInteger(this is because G/Technology defines this field as Number (5) in Oracle database )
  G3E_ID    gdbLong (this is because G/Technology defines this field as Number (10) in Oracle database )
  --------- ---------------------------------------------------------------------------------------------------------

![light_bulb_icon](light_bulb_icon.png){#f769381_2
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} If you specify a folder containing
multiple *.ddc* files, all the *.ddc* files must be from a single source
warehouse.  If you specify a folder that contains *.ddc* files from
multiple source warehouses, you will encounter errors.

SmartStore provides you with a graphic user interface to publish your
SmartStore warehouse and to create, edit, or modify SmartStore Profiles.
The publishing process can be done interactively through this user
interface, or you can use a command line interface to publish the data
in a batch operation. The batch operation uses a SmartStore Profile file
as input. The Publish to GeoMedia SmartStore Warehouse utility allows
you to create and edit these Profile files.

![light_bulb_icon](light_bulb_icon.png){#f769381_3
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} GeoMedia SmartStore has the
following limitations:

- Rich Text Format is not supported.

- Z values are stripped from the data if the 3D flag is not set in the
  SmartStore Profile. Arcs are a special case in which not only are the
  Z values stripped (only if the 3D flag is not set), but the arc is
  transformed down to the xy plane and so loses its shape.

- If the **Publish 3D coordinates** option is selected, none of the
  field values of the G/Technology specific key fields (G3E_ID, G3E_FID,
  G3E_CID, G3E_FNO, or G3E_CNO) should be empty. Otherwise, the
  corresponding record with empty field values will not be published in
  the SmartStore warehouse file, and the process will continue to
  publish other valid records.

- Images can not be published to the SmartStore.

- Publish process ignores the composite text flag within the input text
  point geometry blob while publishing. This is because G/Technology\'s
  text blob format does not have provisions for composite text.

- Keys are not maintained in the SmartStore file format.

- SmartStore has a single coordinate system. Feature classes with
  different coordinate systems are not supported.

- Attribute queries against the SmartStore can be slow. SmartStore was
  designed to enhance the display of graphics, not as a store optimized
  for attribute queries.

- Incremental updates are not supported. You must publish all the data
  at one time.

  ![light_bulb_icon](light_bulb_icon.png){#f769381_4
  .sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
  hspace="0" align="bottom" border="0"} You cannot perform incremental
  updates in the sense of appending to an existing *.ddc* file or only
  updating a portion of a *.ddc* file. You must publish all the data for
  a single *.ddc* file at one time. However, this does not mean that you
  must publish your entire source warehouse at one time. You can choose
  to publish only a limited number of feature classes per *.ddc* file,
  or even a single feature class per *.ddc* file. When updates are
  necessary, you can update only the specific *.ddc* file in question.

+---------------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                                  |
|                                                                           |
| [Overview of the Publish to GeoMedia SmartStore Warehouse                 |
| Utility](121739.htm){target="_self"}                                      |
|                                                                           |
| [Publishing the SmartStore                                                |
| Warehouse](smartprofpublishing_the_smartstore_wareho.htm){target="_self"} |
|                                                                           |
| [Publish to GeoMedia SmartStore Warehouse Dialog                          |
| Box](smartprofpublish_to_geomedia_smartstore_w.htm){target="_self"}       |
|                                                                           |
| [SmartStore Profile                                                       |
| Format](smartstore_profile_format.htm){target="_self"}                    |
|                                                                           |
| [Log File Format](log_file_format.htm){target="_self"}                    |
|                                                                           |
| [About Hexagon](573725_12.htm){target="_self"}                            |
|                                                                           |
| [Product Documentation Copyright and Terms of                             |
| Use](759985_11.htm){target="_self"}                                       |
+---------------------------------------------------------------------------+
