### Creating a Warehouse {#t131439 .heading3}

The **Manage Data \> Warehouses \> Warehouse \> New Warehouse** command
allows you to create a new
[read-write](javascript:toggleInline('130932') "read-write"){#h130932
.expandinginlinetemplate target="_self"}[ A warehouse connection that
allows you to view, analyze, and change the data.]{#d130932
.expandinginline style="display:none"} warehouse based on either Access
or GeoPackage. A warehouse is a database that contains
[features](javascript:toggleInline('130859') "feature"){#h130859
.expandinginlinetemplate target="_self"}[ A geographic entity that is
represented on a map by geometry and defined by nongraphic attributes in
the database. A single instance of a feature within a feature
class.]{#d130859 .expandinginline style="display:none"} and their
[geometry](javascript:toggleInline('130938') "geometry"){#h130938
.expandinginlinetemplate target="_self"}[ The graphic representation of
a feature in the map window. Features are represented by five geometry
types: area, linear, point, compound, and graphics (labels).]{#d130938
.expandinginline style="display:none"} that you can view in a
[GeoWorkspace](javascript:toggleInline('130795') "GeoWorkspace"){#h130795
.expandinginlinetemplate target="_self"}[   A file through which you
view geographic data. If you are connected to a read-write warehouse,
you can also place and manipulate data from the GeoWorkspace.]{#d130795
.expandinginline style="display:none"} or
[import](javascript:toggleInline('131440') "import"){#h131440
.expandinginlinetemplate target="_self"}[ To copy data from a source
warehouse and to store it in a target warehouse. You can import data
from any supported warehouse to either an Access warehouse or to an
Oracle warehouse.]{#d131440 .expandinginline style="display:none"} into
a read-write warehouse.

Warehouse files and their corresponding template files contain
feature-related objects. The objects include:

- Feature class definitions
- Feature instances
- Coordinate system
- Raster images

Access warehouses have a *.mdb* extension, and GeoPackage warehouses
have a *.gpkg* extension. and are stored in the \<drive\>:*\\Warehouses*
folder. You can change the location where warehouses are stored by using
![Application button](o441016.png){#f441016
.hgdalloutputslinkedgeomediatemplate height="24" width="45" vspace="0"
hspace="0" align="bottom" border="0"} **\> Options \> File Locations**.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Access-based warehouses, catalogs,
and libraries all use *\*.mdb* files.  You should maintain these in
separate directories in order to make the individual database type more
easily found.  In addition, the software has separate folder locations
for the Access versions of these files, and you should add the word
catalog, library, or warehouse to filenames in order to distinguish them
from each other.  Oracle and SQL Server can also contain libraries and
catalogs, and the associated schemas should be named to distinguish them
from standard spatial schemas.

To Create an Access Warehouse

1.  Select **Manage Data \> Warehouses \> Warehouse \> New Warehouse**.
2.  On the **Warehouse Template** dialog box, select the Access template
    you want to use to create the warehouse.
3.  Click **Document**.
4.  Click **New**.
5.  On the **New Warehouse** dialog box, specify where you want to save
    the warehouse.
6.  Type a file name for the warehouse in the **File name** field.
7.  Select **Access Databases (\*.mdb)** from the **Save as type**
    drop-down list.
8.  Click **Save**.

###  {#section .heading3}

To Create an Access Warehouse Template

1.  Select **Manage Data \> Warehouses \> Warehouse \> New Warehouse**.
2.  On the **Warehouse Template** dialog box, select the Access template
    you want to use to create the warehouse template.
3.  Click **Template**.
4.  Click **New**.
5.  On the **New Warehouse** dialog box, specify where you want to save
    the warehouse template.
6.  Type a file name for the warehouse template in the **File name**
    field.
7.  Select **Access Templates (\*.mdt)** from the **Save as type**
    drop-down list.
8.  Click **Save**.

To Create a GeoPackage Warehouse

1.  Select **Manage Data \> Warehouses \> Warehouse \> New Warehouse.**
2.  On the **Warehouse Template** dialog box, select the GeoPackage
    template you want to use to create the warehouse.
3.  Click **Document**.
4.  Click **New**.
5.  On the **New Warehouse** dialog box, specify where you want to save
    the warehouse.
6.  Type a file name for the warehouse in the **File name** field.
7.  Select **GeoPackage Databases (\*.gpkg)** from the **Save as type**
    drop-down list.
8.  Click **Save**.

To Create a GeoPackage Warehouse Template

1.  Select **Manage Data \> Warehouses \> Warehouse \> New Warehouse**.
2.  On the **Warehouse Template** dialog box, select the GeoPackage
    template you want to use to create the warehouse template.
3.  Click **Template**.
4.  Click **New**.
5.  On the **New Warehouse** dialog box, specify where you want to save
    the warehouse template.
6.  Type a file name for the warehouse template in the **File name**
    field.
7.  Select **GeoPackage Databases (\*.gpkg)** from the **Save as type**
    drop-down list.
8.  Click **Save.**

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} For GeoPackage, the same *.gpkg*
extension is used for both warehouses and warehouse templates. The only
distinction drawn is the default folder into which the file is saved.

+------------------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                                     |
|                                                                              |
| [Warehouses](131438.htm){target="_self"}                                     |
|                                                                              |
| [Connecting to a Warehouse](connecting_to_a_warehouse.htm){target="_self"}   |
|                                                                              |
| [Editing a Warehouse                                                         |
| Connection](editing_a_warehouse_connection.htm){target="_self"}              |
|                                                                              |
| [Defining and Managing Spatial                                               |
| Filters](defining_and_managing_spatial_filters.htm){target="_self"}          |
|                                                                              |
| [Designating Spatial Filter Reference                                        |
| Features](designating_spatial_filter_reference_features.htm){target="_self"} |
|                                                                              |
| [Managing Warehouse Images](managing_warehouse_images.htm){target="_self"}   |
|                                                                              |
| [Exporting Data to AutoCAD](exporting_data_to_autocad.htm){target="_self"}   |
|                                                                              |
| [Exporting Data to Design                                                    |
| Files](exporting_data_to_design_files.htm){target="_self"}                   |
|                                                                              |
| [Exporting Data to File Geodatabase](658838.htm){target="_self"}             |
|                                                                              |
| [Exporting to GML](exporting_to_gml.htm){target="_self"}                     |
|                                                                              |
| [Exporting Data to MapInfo Interchange                                       |
| Format](exporting_data_to_mapinfo_interc.htm){target="_self"}                |
|                                                                              |
| [Exporting to an Oracle Object Model Database in GeoMedia Professional and   |
| GeoMedia Advantage](exporting_to_an_oracle_object_mo.htm){target="_self"}    |
|                                                                              |
| [Exporting Data to                                                           |
| Shapefiles](exporting_data_to_shapefiles.htm){target="_self"}                |
|                                                                              |
| [Exporting to an SQL Server Database in GeoMedia Professional and GeoMedia   |
| Advantage](exporting_to_an_ms_sql_server_da.htm){target="_self"}             |
|                                                                              |
| [Feature Caching - Explained](460217.htm){target="_self"}                    |
|                                                                              |
| [Feature Caching - Process](660834.htm){target="_self"}                      |
|                                                                              |
| [Feature Caching - Batch Publishing](661261.htm){target="_self"}             |
|                                                                              |
| [Outputting to GeoTIFF in GeoMedia                                           |
| Professional](outputting_to_geotiff.htm){target="_self"}                     |
|                                                                              |
| [Outputting Feature Data to                                                  |
| Warehouses](outputting_feature_data_to_warehouses.htm){target="_self"}       |
+------------------------------------------------------------------------------+
