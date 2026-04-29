# EventKeyFieldNames Property

### Description

The **EventKeyFieldNames** property gets or sets an array of field names
that define the route that the events are referenced to.

### Syntax

object.**EventKeyFieldNames**

### Elements

**object**

Required. The **LRSEventOccurrencePipe** object.

### DataType

Read-Write Variant

### Remarks

This property may be a string that represents a single field name, or it
may be a safe array of variants or strings that contain multiple field
names.

The **EventKeyFieldNames** property is required before the
**OutputRecordset** can be referenced.

Only fields of type *gdbText*, *gdbInteger*, *gdbLong*, and *gdbBoolean*
are supported.
