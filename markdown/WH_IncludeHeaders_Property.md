# IncludeHeaders Property

### Description

The **IncludeHeaders** property specifies whether or not the DataWindow
column headers should be copied to the clipboard for Dataview cut and
copy operations.

### Syntax

object.**IncludeHeaders**

### Elements

**object**

Required. The **ObjectName** object.

### DataType

Read/Write VARIANT_BOOL

### Remarks

The default value for this property is VARIANT_FALSE---the column
headers are not included.

If a single cell is being cut or copied, this setting is ignored.
Headers are never included for a single cell cut or copy.
