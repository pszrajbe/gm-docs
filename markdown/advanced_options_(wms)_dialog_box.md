## Advanced Options (WMS/WMTS) Dialog Box {#t131341 .heading2}

This dialog box, which is accessed from the **New Warehouse Connection**
dialog box, lets you select the coordinate system options for connecting
to a WMS / WMTS database. It also lets you enter the user name and
password for making a connection to secured WMS / WMTS.

### Dialog Box Options {#dialog-box-options .heading3}

If no matching coordinate system is found for a feature class (layer)

Select one of the following options that give the connect command
instruction for cases where no matching coordinate system is found for a
feature class (layer):

**Skip feature class**

If the software cannot automatically translate the given EPSG code into
a coordinate system definition and if a matching coordinate system file
is not found in the default *\\Program\\EPSG* folder, the feature class
is not shown (that is, no tabledef is created by the data server for
this feature class).

**Abort connection and report error**

If the software cannot automatically translate the given EPSG code into
a coordinate system definition and if a matching coordinate system file
is not found in the default *\\Program\\EPSG* folder, an error is
displayed that indicates the location and name of the missing coordinate
system file.  Also, the connection fails.

The *..\\Program Files (x86)\\Common Files\\Intergraph\\GeoMedia
\<product\>\\Program\\EPSG* folder is designated to be the default
folder for coordinate system files (CSF).

**Authentication**

If you are accessing a secure service, you may need to enter your user
name and password.

**User name**

Type your user name for access to a secure service.

**Password**

Type your password for access to a secure service.

**Image format**

Select the returned file format (**image/png** or **image/jpeg**) from
the drop-down list. The default selection is **image/png**.
