# Type Property

### Description

The **Type** property sets or gets the type of database used in the
connection.  This is the ProgID of a particular **GDatabase**
implementation (GDO Server).  See the table below for the correct
values.

  ----------------------------------- -----------------------------------
  **Data server**\                    **Value**\

  Access (Read-Write)\                Access.GDatabase\

  Access (Read-Only)\                 AccessRO.GDatabase\

  ArcView\                            AV.GDatabase\

  CAD\                                GCAD.GDatabase\

  Excel\                              Excel.GDatabase\

  File Geodatabase (Read-Only)\       FGDBRO.GDatabase\

  File Geodatabase (Read-Write)\      FGDBRW.GDatabase\

  G/Technology\                       GTechnology.GDatabase\

  GeoMedia SmartStore\                GeoMediaSmartStore.GDatabase\

  GeoPackage (Read-Write)\            GeoPackageRW.GDatabase\

  GML\                                GML2.GDatabase\

  I/CAD MAP\                          ICADMAP.GDatabase\

  KML\                                KML.GDatabase\

  MapInfo\                            MI.GDatabase\

  Object Space\                       ObjectSpace.GDatabase\

  ODBC Tabular (Read-Only)\           ODBCRO.GDatabase\

  Oracle Object LTT (Read-Write)\*\   OracleOLTTRW.GDatabase\

  Oracle Object Model (Read-Only)\    OracleORO.GDatabase\

  Oracle Object Model (Read-Write)\   OracleORW.GDatabase\

  PostGIS (Read-Write)\               PostGISRW.GDatabase\

  SQL Server (Read-Only)\             SQLServerRO.GDatabase\

  SQL Server (Read-Write)\            SQLServerRW.GDatabase\

  SQL Server Spatial (Read-Write)\    SQLServerSpatialRW.GDatabase\

  Text File\                          TextFile.GDatabase\

  VPF\                                VPF.GDatabase\

  WCS\                                WCS.GDatabase\

  WFS (Read-Only)\                    WFS2.GDatabase\

  WFS (Read-Write)\*\                 WFSRW.GDatabase\

  WMS\                                WMS.GDatabase\

  WMTS\                               WMTS.GDatabase\
  ----------------------------------- -----------------------------------

\* Not available in GeoMedia Objects.

### Syntax

object.**Type**

Set the property as, for example, object.**Type = \"Access.GDatabase\"**

### Elements

**object**

Required. The **Connection** object.

### DataType

Read-write String if connection is closed

Read-only String if connection is open

### Remarks

The **Type** property cannot be set if the connection is open. To change
a connection\'s database, close the connection
(**Connection.Disconnect** method), set the **Type** property, and open
the connection (**Connection.Connect** method).

The database specified by the **Connection.Location** and
**Connection.ConnectInfo** properties must be of the same database type
as specified by the **Connection.Type** property; otherwise, an error
results from **Connection.Connect**.
