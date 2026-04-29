# InputGeometryFieldName Property

### Description

The **InputGeometryFieldName** property specifies the name of the
geometry column to be exported.

### Syntax

object.**InputGeometryFieldName**

### Elements

**object**

Required. The **ExportToMapInfoService** object.

### DataType

Read-Write String

### Remarks

This is an optional property. The **ExportToMapInfoService** uses the
primary geometry field or the first encountered geometry in the
**GFields** collection of the input recordset when this property is not
set. (This property is optional.)
