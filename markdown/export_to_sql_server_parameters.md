###### Export To SQL Server Parameters {#t342924 .heading6}

This dialog box lets you select the output filename of the SQL Server
data to be exported.

### Dialog Box Options {#dialog-box-options .heading3}

**Output filename**

The name of the file that contains the exported data. You can change the
filename and the folder in which it is located by using the **Browse**
button.

**Geometry export format**

Displays the available SQL Server export formats supported by the SQL
Server and SQL Server Spatial data servers. This option offers the
following modes:

- *SQL Server Spatial* -- SQL Server 2012 Spatial format. Geometry
  storage uses native spatial GEOMETRY/GEOGRAPHY combined with
  varbinary(max) for geometry types that are not fully supported.
- *GeoMedia* -- Legacy format, SQL Server non-spatial. Geometry storage
  uses varbinary(max).

Choose one of the available export formats from the **Geometry export
format** drop-down list:

Export to SQL Server creates the following files based on the coordinate
system of the GeoWorkspace

Metadata.sql---Creates GeoMedia\'s required metadata objects.

FeatureClassName_pre.sql (one for each feature class or query
exported)---Creates the table using defaults. You can also create the
table or edit the delivered script file for more control.

FeatureClassName.bcp (one for each feature class or query
exported)---Data file for loading data.

FeatureClassName_post.sql (one for each feature class or query
exported)---Populates the SQL Server metadata table and all GeoMedia
metadata tables.

FeatureClassName.dat---contains the attribute and geometry data for use
with the bulk-load processor.

Import.bat---Script file with all of the above files; it uses common
defaults and can be edited for handling specific options.

export.log---Log file that contains either the cause of failure if error
conditions arise or the number of features successfully exported per
selected feature class during the export process.

**Spatial reference system identifier**

Select the appropriate spatial reference system. This field is populated
with all the supported spatial reference systems and is only enabled
when the GeoWorkspace coordinate system defined is a non-projected
coordinate system.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} This option is disabled when the
export format selected is GeoMedia, or when either of the spatial export
formats is selected and the active GeoWorkspace coordinate system is
projected. When the active GeoWorkspace coordinate system is projected,
the Spatial reference system identifier is defined as Projected (SRI).

**OK**

Set the export parameters and dismiss the dialog box.

**Cancel**

Do not set the export parameters, but dismiss the dialog box.
