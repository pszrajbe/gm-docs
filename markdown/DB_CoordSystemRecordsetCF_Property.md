# CoordSystemRecordset Property

### Description

The **CoordSystemRecordset** property returns a **GRecordset** object
that represents the coordinate system of the custom function.

### Syntax

object.**CoordSystemRecordset**

### Elements

**object**

Required. The **IGMCustomFunctionPackage** interface.

### DataType

Read-Only **GRecordset**

### Remarks

This property is available only when the **Type** property is
*gdbGraphic* or *gdbSpatial*. It returns an error when **Type** has any
other value, or if the source data does not support the *CoordSystem*
extension.
