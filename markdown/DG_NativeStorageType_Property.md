# NativeStorageType Property

### Description

The **NativeStorageType** property specifies the target SQL Server
spatial data type. The following NativeGeometryStorage constants are
defined for this property: ngsGeometry: 0; ngsGeography: 1. The default
value is ngsGeometry. If 0 is specified, the target SQL Server spatial
data type will be geometry. If 1 is specified, the target SQL Server
spatial data type will be geography.

### Syntax

object.**NativeStorageType**

### Elements

**object**

Required. The **ExportToSQLServerService** object.

### DataType

Read-Write LONG

### Remarks

The default value is 0.
