# MaskRecordset Property

### Description

The **MaskRecordset** property specifies the recordset containing the
geometries used in masking the input recordset.

### Syntax

object.**MaskRecordset**

### Elements

**object**

Required. The **SpatialDifferencePipe** object.

### DataType

Read-Write **GRecordset** Object

### Remarks

An **MaskRecordset** is required before referencing the
**OutputRecordset** property. Otherwise, an error results.
