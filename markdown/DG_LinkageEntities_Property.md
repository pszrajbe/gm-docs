# LinkageEntities Property

### Description

This property, an array of longs, provides one or more linkages to a
graphic element. This property specifies the value(s) of the entity
number(s) for providing linkages.

Any numeric value in the range of 1-65535 is valid.

### Syntax

object.**LinkageEntities**

### Elements

**object**

Required. The **ExportToDesignFileService** object.

### DataType

Read-Write Variant (VT_ARRAY \| VT_I4)

### Remarks

The default value is 0.

Valid Variant type is an array of Longs.

If -1 value is specified as LinkageEntities Value, linkages are not
exported.
