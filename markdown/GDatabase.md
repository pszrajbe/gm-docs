# GDatabase

**GDatabase** is the GDO database object. A valid GDatabase object must
be created and opened before data can be retrieved from the warehouse.
Each GDO data server is assigned a unique ProgID as follows:

**Typelib:** GDO

**ProgID:**

 

Access.GDatabase

Access Read-Write

AccessRO.GDatabase

Access Read-Only

AV.GDatabase

ArcView

GCAD.GDatabase

CAD (MicroStation and AutoCAD)

GeoMediaSmartStore.GDatabase

GeoMedia SmartStore

MI.GDatabase

MapInfo

ODBCRO.GDatabase

ODBC

OracleORO.GDatabase

Oracle (object read-only)

OracleORW.GDatabase

Oracle (object read/write)

SQLServerRO.GDatabase

SQL Server (read-only)

SQLServerRW.GDatabase

SQL Server (read/write)

TextFile.GDatabase

Text File

 

+----------------------------------------+---------------------+---+
| **Properties:**                        |                     |   |
+----------------------------------------+---------------------+---+
| CollatingOrder                         | Long                | r |
+----------------------------------------+---------------------+---+
| Connect                                | String              | r |
+----------------------------------------+---------------------+---+
| GAliasTable                            | String              | r |
+----------------------------------------+---------------------+---+
| GErrors                                | Object              | r |
+----------------------------------------+---------------------+---+
| GRecordsets                            | Object              | r |
+----------------------------------------+---------------------+---+
| GTableDefs                             | Object              | r |
+----------------------------------------+---------------------+---+
| Name                                   | String              | r |
+----------------------------------------+---------------------+---+
| SchemaUpdatable                        | Boolean             | r |
+----------------------------------------+---------------------+---+
| SQLConformance                         | Long                | r |
+----------------------------------------+---------------------+---+
| Transactions                           | Boolean             | r |
+----------------------------------------+---------------------+---+
| Updatable                              | Boolean             | r |
+----------------------------------------+---------------------+---+
| Version                                | String              | r |
+----------------------------------------+---------------------+---+

 

+-----------------------------+--------------+
| **Methods:**                |              |
+-----------------------------+--------------+
| BeginTrans                  |              |
+-----------------------------+--------------+
| ClearModificationLog        | \[in,        |
|                             | optional\]   |
|                             | Variant      |
|                             | Entry        |
+-----------------------------+--------------+
| Close                       |              |
+-----------------------------+--------------+
| CommitTrans                 |              |
+-----------------------------+--------------+
| CreateDatabase              | \[in\]       |
|                             | String       |
|                             | name,\       |
|                             | \[in\]       |
|                             | String       |
|                             | locale       |
+-----------------------------+--------------+
| CreateTableDef              | \[in\]       |
|                             | Variant      |
|                             | name,\       |
|                             | \[out\]      |
|                             | Object       |
|                             | ppGTableDef  |
+-----------------------------+--------------+
| GetExtension                | \[in\]       |
|                             | String       |
|                             | name,\       |
|                             | \[out\]      |
|                             | Object       |
|                             | ppGExtension |
+-----------------------------+--------------+
| OpenDatabase                | \[in\]       |
|                             | String       |
|                             | name,\       |
|                             | \[in,        |
|                             | optional\]   |
|                             | Variant      |
|                             | exclusive,\  |
|                             | \[in,        |
|                             | optional\]   |
|                             | Variant      |
|                             | readonly,\   |
|                             | \[in,        |
|                             | optional\]   |
|                             | Variant      |
|                             | modtrack,\   |
|                             | \[in,        |
|                             | optional\]   |
|                             | Variant      |
|                             | source       |
+-----------------------------+--------------+
| OpenRecordset               | \[in\]       |
|                             | String       |
|                             | name,\       |
|                             | \[in,        |
|                             | optional\]   |
|                             | Variant      |
|                             | type,\       |
|                             | \[in,        |
|                             | optional\]   |
|                             | Variant      |
|                             | options,\    |
|                             | \[in,        |
|                             | optional\]   |
|                             | Variant      |
|                             | spatialop,\  |
|                             | \[in,        |
|                             | optional\]   |
|                             | Variant      |
|                             | geomfilter,\ |
|                             | \[in,        |
|                             | optional\]   |
|                             | Variant      |
|                             | geomfield,\  |
|                             | \[out\]      |
|                             | Object       |
|                             | ppGRecordset |
+-----------------------------+--------------+
| Rollback                    |              |
+-----------------------------+--------------+

[Related Topics:]{style="font-weight: bold;"}

[Connection](Connection.htm)
