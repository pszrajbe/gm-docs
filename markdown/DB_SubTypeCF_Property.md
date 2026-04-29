# SubType Property

### Description

The **SubType** property returns the GDO data subtype of the result
value evaluated by the custom function.

### Syntax

object.**SubType**

### Elements

**object**

Required. The **IGMCustomFunctionPackage** interface.

### DataType

Read-Only Long

### Remarks

This property is available only when the **Type** property is
*gdbGraphic* or *gdbSpatial*. It returns an error when **Type** has any
other value.
