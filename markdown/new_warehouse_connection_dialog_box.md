## New Warehouse Connection Dialog {#t131335 .heading2}

Use the **New Warehouse Connection** dialog to specify the connection
type appropriate for your data and any required information for the type
of connection you choose. You can select any connection type with any of
the three GeoMedia Desktop tiers. This dialog opens when you select
**Manage Data \> Warehouses \> [New Warehouse
Connection](new_warehouse_connection_dialog_box.htm "New Warehouse Connection Dialog"){#h131332
.jumptemplate target="_self"}**.

### Dialog Options {#dialog-options .heading3}

**Connection type**

Select a connection type from this list of all the data servers that are
available to the product.

**Connection name**

When the dialog opens, a default name of the new connection shows. Keep
the default name, or enter a new name.

**Connection description**

(Optional) Enter a description for the new connection.

**Enable feature caching**

Turns feature caching on or off. When checked, feature caching is
activated for the connection being created. Default is unchecked. Its
associated value is stored with the connection in the GeoWorkspace. When
checked, **Location** is enabled.

**Location -** Specify the path to a folder in which feature cache files
for this connection are to be accessed and created. Enabled only when
feature caching has been enabled for the connection. Default value is
determined by the **Feature Cache Files** preference as set from **File
Locations** tab of the **Options** dialog.

**Enable advanced feature model**

Turns advanced feature model on or off.  When checked, advanced feature
model is activated for the connection being created, through use of the
AFM proxy data server. Default is unchecked. Its associated value is
stored with the connection in the GeoWorkspace. When checked, the
**Advanced** tab on the ribbon is activated.

**\<Database Location\>**

The name of this text box varies depending on the connection type. Enter
a database location, or select the location using the **Browse** button.

**\<Connection Information\>**

The names of the connection information text boxes vary depending on the
connection type. Enter or browse for the information as appropriate for
your connection type. Specific information for the various connections
available follows, as designated for each type. Connection types that
are not specified by product are available to all three.

Making Connections to your Data

- [Connecting to Access
  Databases](824643.htm "Connecting to Access Databases"){#h833397
  .jumptemplate target="_self"}
- [Connecting to ArcView
  Datasets](824644.htm "Connecting to ArcView Datasets"){#h833398
  .jumptemplate target="_self"}
- [Connecting to CAD
  Databases](824645.htm "Connecting to CAD Databases"){#h833399
  .jumptemplate target="_self"}
- [Connecting to Data Server .INI
  Files](825792.htm "Connecting to Data Server .INI Files"){#h825837
  .jumptemplate target="_self"}
- [Connecting to Excel
  Files](996888.htm "Connecting to Excel Files"){#h996889 .jumptemplate
  target="_self"}
- [Connecting to File Geodatabase
  Workspaces](824646.htm "Connecting to File Geodatabase Workspaces"){#h833400
  .jumptemplate target="_self"}
- [Connecting to G/Technology
  Warehouse](914147.htm "Connecting to G/Technology Warehouse"){#h914152
  target="_self"}
- [Connecting to GeoMedia
  SmartStore](824674.htm "Connecting to GeoMedia SmartStore"){#h833401
  .jumptemplate target="_self"}
- [Connecting to GeoPackage
  Databases](892867.htm "Connecting to GeoPackage Databases"){#h892868
  .jumptemplate target="_self"}
- [Connecting to Geospatial PDF
  Files](1284775.htm "Connecting to Geospatial PDF Files"){#h1284786
  .jumptemplate target="_self"}
- [Connecting to GML
  Servers](824680.htm "Connecting to GML Warehouses"){#h833402
  .jumptemplate target="_self"}
- [Connecting to I/CAD MAP
  Servers](825794.htm "Connecting to I/CAD MAP Server"){#h825838
  .jumptemplate target="_self"}
- [Connecting to KML (Keyhole Markup Language) Data
  Servers](825795.htm "Connecting to KML (Keyhole Markup Language) Data Servers"){#h825839
  .jumptemplate target="_self"}
- [Connecting to MapInfo](825796.htm "Connecting to MapInfo"){#h825840
  .jumptemplate target="_self"}
- [Connecting to ODBC Tabular Read-Only Data
  Sources](825797.htm "Connecting to ODBC Tabular Read-Only Data Sources"){#h825841
  .jumptemplate target="_self"}
- [Connecting to Oracle Object Model
  Databases](825826.htm "Connecting to Oracle Object Model Databases"){#h825842
  .jumptemplate target="_self"}
- [Connecting to PostGIS
  Databases](826604.htm "Connecting to PostGIS Databases"){#h826605
  .jumptemplate target="_self"}
- [Connecting to SQL Server
  Databases](826000.htm "Connecting to SQL Server Databases"){#h826010
  .jumptemplate target="_self"}
- [Connecting to SQL Server Spatial Read-Write
  Databases](825828.htm "Connecting to SQL Server Spatial Read-Write Databases"){#h825844
  .jumptemplate target="_self"}
- [Connecting to Text
  Files](825827.htm "Connecting to Text Files"){#h825843 .jumptemplate
  target="_self"}
- [Connecting to Vector Product Format (VPF)
  Data](825829.htm "Connecting to Vector Product Format (VPF) Data"){#h825845
  .jumptemplate target="_self"}
- [Connecting to Web Coverage Services
  (WCS)](825833.htm "Connecting to Web Coverage Services (WCS)"){#h825846
  .jumptemplate target="_self"}
- [Connecting to Web Feature Services (WFS or
  WFS-T)](888107.htm "Connecting to Web Feature Services (WFS or WSF-T)"){#h825847
  .jumptemplate target="_self"}
- [Connecting to Web Map Services
  (WMS)](825835.htm "Connecting to Web Map Services (WMS)"){#h825848
  .jumptemplate target="_self"}
- [Connecting to Web Map Tile Services
  (WMTS)](825836.htm "Connecting to Web Map Tile Services (WMTS"){#h825849
  .jumptemplate target="_self"}

![exclamation_point_icon](769380.png){#f769380 .embeddedgiffiletemplate
height="32" width="32" vspace="0" hspace="0" align="bottom" border="0"}
Once a dataset is converted to AFM, creating feature classes in non-AFM
mode is not supported for connections to databases that do not support
triggers (like Access) or for database instances that do not have
triggers enabled.

If connected in non-AFM mode to a database instance that has AFM
metadata but no AFM database triggers installed, then the AFM portion of
the metadata is not created for feature classes when using Feature Class
Definition command, etc. This can be rectified by running the Feature
Model command and adding feature classes (and attribute classes).
