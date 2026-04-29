# LRSKeyFieldNames Property

### Description

The **LRSKeyFieldNames** property gets or sets an array of field names
that will provide the key fields of LRS features. The first item in the
array represents the primary key field; subsequent items provide
additional key fields.

### Syntax

object.**LRSKeyFieldNames**

### Elements

**object**

Required. The **LRSPrecisionLocationService** object.

### DataType

Read/Write Variant String \[VC++\], String \[VB\], Variant \[ASP\], when
there is only one key field.

Read/Write Safe array of Variants or Strings \[VC++\], Array of Strings
\[VB\], Array of Variants \[ASP\], when there are multiple key fields.

### Remarks

The **LRSKeyFieldNames** property may be a string representing a single
field name, or it may be a safe array of variants or strings containing
multiple field names. The **LRSKeyFieldNames** property is required
before the **LocationByPoint/LocationByMeasure/LocationByMarkerOffset**
methods can be called. Only fields of type *gdbText*, *gdbInteger*,
*gdbLong*, and *gdbBoolean* are supported. The fields\' types must match
up correspondingly between the LRS, Marker (if present), and Event
recordsets.
