# LinkageOccurrences Property

### Description

This property, an array of longs or strings, provides one or more
linkages to a graphic element. This property specifies the mslink values
for graphic elements when linkages are added. This property can specify
numeric values that represent the mslink values or numeric field names
in the input feature record set, which will be used as the linkage
source.

### Syntax

object.**LinkageOccurrences**

### Elements

**object**

Required. The **ExportToDesignFileService** object.

### DataType

Read-Write Variant (VT_ARRAY \| VT_I4) or (VT_ARRAY \| VT_BSTR)

### Remarks

The default value is NULL.

Valid Variant type is an array of Longs or an array of BSTR.

If -1 value is specified as the **LinkageOccurrences** Value, the
linkages are not exported.
