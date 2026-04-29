# GetRecordset Method

### Description

The **GetRecordset** method returns a pointer to the active
**GRecordset** object. Typically, this method is used to process the
**GRecordset** object (such as to sort the recordset).

### Syntax

object.**GetRecordset(*recordset*)**

### Elements

**object**

Required. The **GMDataview** object.

**recordset**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Object\
***Description:*** The **GRecordset** object assigned to the
**GMDataview** object

### Remarks

The active **GRecordset** object is the record set specified by the
**SetRecordSet** method.
