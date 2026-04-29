# InputRecordsets Property

### Description

The **InputRecordsets** property inputs data to be exported.

### Syntax

Set **object.InputRecordsets** = objRS (type **GRecordset**)

or

Set **object.InputRecordsets** = objGMRS (type **GMRecordsets**)

### Elements

**object**

Required. The **ExportToGeoRSSService** object.

### DataType

Read-Write Variant

### Remarks

Required. This variant can be populated with either a **GRecordset**
object or a **GMRecordsets** collection. If **GMRecordsets** collection
is input, all **GRecordsets** present in the **GMRecordsets** collection
should be in the same coordinate system. All geometries are output by
the service in the coordinate system in which they are found in the
input recordset (no coordinate system transformation is performed).
