# InputRecordsets Property

### Description

The **InputRecordsets** property inputs the data to be exported, and is
required. This variant can be populated with either a **GRecordset**
object or a **GMRecordsets** collection. If populated with a
**GMRecordsets** collection, all **GRecordsets** present in the
**GMRecordsets** collection should be in the same coordinate system.

### Syntax

object.**InputRecordsets**

### Elements

**object**

Required. The **ExportToGMLService** object.

### DataType

Read-Write Variant

### Remarks

This property must be set before the **Execute** method can be called.
