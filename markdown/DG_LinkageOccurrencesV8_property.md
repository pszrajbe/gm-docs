# LinkageOccurrences Property

### Description

The **LinkageOccurrences** property, an array of longs or BSTRs, is used
to provide one or more linkages to a graphic element. It specifies the
MSLINK values for graphic elements when linkages are added. This
property can specify numeric values that represent the MSLINK values or
numeric field names in the input feature recordset to be used as the
linkage source.

### Syntax

object.**LinkageOccurrences**

### Elements

**object**

Required. The **ExportToMstnV8Service** object.

### DataType

Read-Write Variant (VT_ARRAY \| VT_I4) or (VT_ARRAY \| VT_BSTR)

### Remarks

The default value is NULL.
