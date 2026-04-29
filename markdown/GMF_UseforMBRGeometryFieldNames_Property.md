# UseforMBRGeometryFieldNames Property

### Description

The **UseforMBRGeometryFieldNames** property specifies a list of
geometry field names in the **GRecordset** (as defined in the
**InputRecordset** property) that are used to derive the locator box
presented in the Queued Edit Map Window in the **GMQueuedEdit** control.
The geometries are added to the Queued Edit Map Window legend and are
viewable. Using a variant array of strings, multiple geometry field
names can be specified.

### Syntax

object.**UseforMBRGeometryFieldNames**

### Elements

**object**

Required. The **GMQueueOutput** object.

### DataType

Read-Write Variant

### Remarks

Optional. If not specified, the **GMQueuedEdit** control calculates the
locator box using all of the geometry fields with the type of
*gdbSpatial* or *gdbGraphic* in the **GRecordset**.
