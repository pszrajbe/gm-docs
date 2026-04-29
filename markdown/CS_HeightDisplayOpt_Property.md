# HeightDisplayOpt Property

### Description

The setting of the **HeightDisplayOpt** property specifies whether to
include heights when formatting geographic and projection point strings
for output.

Select the Constant button above for a list of constant values and
names.

### Syntax

object.**HeightDisplayOpt**

### Elements

**object**

Required. The **UnitAndFormatSpec** object.

### DataType

Read-write Constant

### Remarks

This **HeightDisplayOpt** property is ignored by the
**ParseValueString** and **ParsePointString** methods, which always
parse a height value if it is present in a geographic or projection
point string.
