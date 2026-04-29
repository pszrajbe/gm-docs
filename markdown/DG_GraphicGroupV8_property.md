# GraphicGroup Property

### Description

The **GraphicGroup** property specifies the graphic group number. If
this property is set, the service assigns the specified graphic group
number to all of the output elements that were generated from the input
recordset. The default value is 0.

If this property is not set or is set to 0, graphic group numbers are
automatically generated and assigned to compound elements so that the
individual component elements for a given compound element are
associated.

The valid range is 0-65535.

### Syntax

object.**GraphicGroup**

### Elements

**object**

Required. The **ExportToMstnV8Service** object.

### DataType

Read-Write Variant (VT_I4)

### Remarks
