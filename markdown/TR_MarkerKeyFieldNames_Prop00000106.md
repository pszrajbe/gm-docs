# MarkerKeyFieldNames Property

### Description

The **MarkerKeyFieldNames** property gets or sets an array of field
names that provide the common key to join the Event features to the LRS
and Marker features.

### Syntax

object.**MarkerKeyFieldNames**

### Elements

**object**

Required. The **LRSEventConversionPipe** object.

### DataType

Read-Write Variant String \[VC++\], String \[VB\], Variant \[ASP\], when
there is only one key field.

Read-Write Safe array of Variants or Strings \[VC++\], Array of Strings
\[VB\], Array of Variants \[ASP\], when there are multiple key fields.

### Remarks

The **MarkerKeyFieldNames** property may be null, it may be a string
representing a single field name, or it may be a safe array of variants
or strings containing multiple field names. If the
**EventReferenceType** is *gmnMarkerOffsetEvents* and the **MarkerType**
is *gmnExternalMeasureMarkers*, the **MarkerKeyFieldNames** property is
required before the **OutputRecordset** can be referenced. Only fields
of type *gdbText*, *gdbInteger*, *gdbLong*, and *gdbBoolean* are
supported. The fields\' types must match up correspondingly between the
LRS, Marker, and Event recordsets.
