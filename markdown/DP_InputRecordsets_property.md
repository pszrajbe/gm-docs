# InputRecordsets Property

### Description

The **InputRecordsets** property specifies the collection of the input
recordsets that are unioned to the one output recordset.

### Syntax

object.**InputRecordsets**

### Elements

**object**

Required. The **UnionPipe** object.

### DataType

Read-Only [GMRecordsets](DP_GMRecordsets_object.htm){<b=""} object

### Remarks

The **InputRecordsets** property is read-only, but the collection is
read-write. The **InputRecordsets** must contain at least one recordset
before the **OutputRecordset** is referenced or reopened.
