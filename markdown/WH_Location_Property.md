# Location Property

### Description

The **Location** property sets or gets the path or filename of a GDO
**GDatabase** object.

  ----------------------- ----------------------- -----------------------
  **Data server**\        **Location property     **Comments**\
                          meaning**\              

  Access (Read-Write)\    Access Data File\       \

  Access (Read-Only)\     Access Data File\       \

  ArcView\                ArcView Shape Files     \
                          Folder\                 

  CAD\                    CAD Server Schema File\ \

  Excel\                  Full path and name of   \
                          Excel file.\            

  File Geodatabase        File Geodatabase        \
  (Read-Only)\            Folder\                 

  File Geodatabase        File Geodatabase        \
  (Read-Write)\           Folder\                 

  G/Technology\           Not used.\              \

  GeoMedia SmartStore\    Not used but must be    \
                          set.\                   

  GeoPackage              Full path and name of   \
  (Read-Write)\           GeoPackage file.\       

  GML\                    Full path and name of   \
                          GML file, or URL of GML 
                          data.\                  

  I/CAD MAP\              Not used but must be    \
                          set.\                   

  KML\                    Not used but must be    \
                          set.\                   

  MapInfo\                MapInfo Tables Folder\  \

  Object Space\           Object Space file\      \

  ODBC Tabular            Not used but must be    Value must be unique
  (Read-Only)\            set.\                   for each connection
                                                  (serves as an
                                                  identifier).\

  Oracle Object LTT       \                       \
  (Read-Write)\*\                                 

  Oracle Object Model     Not used.\              \
  (Read-Only)\                                    

  Oracle Object Model     Not used.\              \
  (Read-Write)\                                   

  PostGIS (Read-Write)\   Not used.\              \

  SQL Server (Read-Only)\ Not used.\              \

  SQL Server              Not used.\              \
  (Read-Write)\                                   

  SQL Server Spatial      Not used.\              \
  (Read-Write)\                                   

  Text File\              Not used but must be    \
                          set.\                   

  VPF\                    VPF Library directory\  \

  WCS\                    Not used but must be    \
                          set.\                   

  WFS\                    Web Feature Service     \
                          (WFS) URL\              

  WFS-T\                  Web Feature Service     \
                          (WFS) URL\              

  WMS\                    Not used but must be    \
                          set.\                   

  WMTS\                   Not used but must be     
                          set.\                   
  ----------------------- ----------------------- -----------------------

\* Not available in GeoMedia Objects.

### Syntax

object.**Location**

### Elements

**object**

Required. The **Connection** object.

### DataType

Read-write String if connection is closed.

Read-only String if connection is open.

### Remarks

The **Location** property cannot be reset if the connection is open. To
change a connection\'s database, close the connection
(**Connection.Disconnect** method), set the **Location** property to the
desired database, and open the connection (**Connection.Connect**
method).

The database specified by the **Connection.Location** and
**Connection.ConnectInfo** properties must be of the same database type
as specified by the **Connection.Type** property; otherwise, an error
results from **Connection.Connect**.

The **Connection**.**Location** property value corresponds to the
**Name** argument to GDatabase.OpenDatabase.
