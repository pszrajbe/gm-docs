# InputRecordset Property

### Description

The **InputRecordset** property sets and gets the recordset that
contains the data to be displayed.

### Syntax

object.**InputRecordset**

### Elements

**object**

Required. The **LegendEntry** object.

### DataType

Read-Write **GRecordset**

### Remarks

If the recordset supports the **FilterIterator** extension, no data is
cached. Otherwise, an **IndexCachePipe** is put on the recordset to
cache data.
