# AdditionalGeometryFieldNames Property

### Description

The **AdditionalGeometryFieldNames** property specifies a list of
geometry field names in the **GRecordset** (as defined in the
**InputRecordset** property) to be presented along with the geometries
defined in the **UseforMBRGeometryFieldNames** property. These
geometries are then used by the **GMQueuedEdit** control to display in
the Queued Edit Map Window. These geometries are not included in the
calculation of the locator box. Using a variant array of strings,
multiple geometry field names can be specified.

### Syntax

object.**AdditionalGeometryFieldNames**

### Elements

**object**

Required. The **GMQueueOutput** object.

### DataType

Read-Write Variant

### Remarks

Optional. If not specified, the **GMQueuedEdit** control displays the
geometry in all defined geometry fields with the type of *gdbSpatial* or
*gdbGraphic* in the **GRecordset**.
