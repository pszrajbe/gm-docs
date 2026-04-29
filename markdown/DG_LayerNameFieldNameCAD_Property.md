# LayerNameFieldName Property

### Description

The **LayerNameFieldName** property specifies a field from the input
recordset. While exporting the features, the corresponding field value
of the record being exported is used as the layer name.

### Syntax

object.**LayerNameFieldName**

### Elements

**object**

Required. The **ExportToAutoCADService** object.

### DataType

BSTR

### Remarks

If the corresponding field value contains more than 26 characters, the
field value is truncated to 26 characters to make a layer name.

If the value of the specified field refers to an existing layer name,
the properties **LayerIsOn**, **LayerIsFrozen**, and **LayerIsLocked**
are ignored and are read accordingly from the existing layer name.
