# GeometryExportFormat Property

### Description

The **GeometryExportFormat** property specifies the geometry export
format. The following GeometryExportFormatType constants are defined for
this property: gefGeoMedia: 0; gefSQLSpatial: 2. The default value is
gefSQLSpatial. If 0 is specified, only GeoMedia GDO blob column will be
created and populated; no SQL Server native spatial column will be
created/populated. If 2 is specified, the SQL Server native spatial
column will be created/populated; For geometry types that are not fully
supported, varbinary(max) column will be also created/populated.

### Syntax

object.**GeometryExportFormat**

### Elements

**object**

Required. The **ExportToSQLServerService** object.

### DataType

Read-Write LONG

### Remarks

The default value is 2.
