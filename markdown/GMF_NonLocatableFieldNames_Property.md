# NonLocatableFieldNames Property

### Description

This property specifies a list of geometry field names in the
**GRecordset** (as defined in the **InputRecordset** property) to be set
to non-locatable in the queue. Using a variant array of strings,
multiple field names can be specified.

### Syntax

Object.NonLocatableFieldNames

### Elements

**object**

Required. The **GMQueueOutput** object.

### Data Type

Read-Write variant

### Remarks

Optional. If not specified, all of the fields in the **GRecordset**
reflect the default settings when the **GRecordset** is created through
the originating pipe.
