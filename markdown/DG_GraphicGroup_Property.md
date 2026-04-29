# GraphicGroup Property

### Description

The **GraphicGroup** property specifies the graphic group number. If
this property is set, the service assigns the specified graphic group
number to all output elements generated from the input recordset. If
this property is not set, graphic group numbers are automatically
generated and assigned to "compound" elements so that the individual
component elements for a given compound element are associated. The
default value is 0.

### Syntax

object.**GraphicGroup**

### Elements

**Object**

Required. The **ExportToDesignFileService** object.

### DataType

Read-Write Variant (VT_I4)

### Remarks

Valid Variant types are Integer and Long.
