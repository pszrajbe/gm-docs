# Export10gPointFormat Property

### Description

If the **Export10gPointFormat** property value is False, the point
format written by the service for oriented point features and compound
features is the legacy GeoMedia-specific format. If the property value
is True, the point format for these feature types is the Oracle 10g
native oriented point format.

### Syntax

object.**Export10gPointFormat**

### Elements

**object**

Required. The **ExportToOracleObjectService** object.

### DataType

Read-Write Boolean

### Remarks

This property is optional. The default value of this property is False.
