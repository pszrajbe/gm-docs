# CachedRecordset Property

### Description

The **CachedRecordset** property gets the cached recordset that contains
the data to be displayed. If the input recordset of the legend entry
supports the **FilterIterator** extension, the input recordset is
returned from this property. If the input recordset to the legend entry
does not support the **FilterIterator** extension, an **IndexCachePipe**
is added on to the end of the input recordset and is returned by this
property.

### Syntax

object.**CachedRecordset**

### Elements

**object**

Required. The **LegendEntry** object.

### DataType

Read-Only **GRecordset**

### Remarks

This property cannot be pulled until the status of the legend entry is
*gmlEntryDataLoaded*.
