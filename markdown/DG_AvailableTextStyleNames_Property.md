# AvailableTextStyleNames Property

### Description

The **AvailableTextStyleNames** is a read-only property. It returns the
available text style names in the output file only if an existing output
file is specified. Otherwise, this property returns STANDARD as the
default text style name.

### Syntax

object.**AvailableTextStyleNames**

### Elements

**object**

Required. The **ExportToAutoCADService** object.

### DataType

Read-only Variant

### Remarks

The default value is STANDARD.

The **Append** property of this service must be set to True to extract
the available text styles from the output file. Otherwise, the default
value of False is assumed, and no text styles are returned.
