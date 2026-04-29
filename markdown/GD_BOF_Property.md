# BOF Property

### Description

The **BOF** property indicates whether the current record position is
before the first record in a **GRecordset** object. If this property is
**True**, the current record position is before the first record.

### Syntax

object.**BOF**

### Elements

**object**

Required. The **GRecordset** object.

### DataType

Read-only Boolean.

### Remarks

The **EOF** property along with the **BOF** property used in conjunction
provides a method of testing if a recordset is empty before attempting
an action on the recordset. That is because an attempted action on an
empty recordset results in an error. If both the **BOF** and **EOF**
properties are **True**, the **GRecordset** object is empty.
