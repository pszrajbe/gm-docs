# ReadOnlyFieldNames Property

### Description

This property specifies a list of field names in the **GRecordset** (as
defined in the **InputRecordset** property) to be set to read-only in
the **GRecordset**. Using a Variant array of strings, multiple field
names can be specified.

### Syntax

Object.**ReadOnlyFieldNames**

### Elements

**object**

Required. The **GMQueueOutput** object.

### Data Type

Read-Write Variant

### Remarks

This property is optional. If not specified, all of the fields in the
**GRecordset** reflect the default settings when the **GRecordset** is
created through the originating pipe.
