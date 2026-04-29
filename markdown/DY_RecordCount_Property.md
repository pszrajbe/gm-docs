# RecordCount Property

### Description

The **RecordCount** property returns the number of records in the input
recordset that match the attribute filter. If no attribute filter is
given, the count is the same as that of the recordset.

### Syntax

object.**RecordCount**

### Elements

**object**

Required. The **LegendEntry** object.

### DataType

Read-Only Long

### Remarks

The **RecordCount** property returns 0 until the status of the legend
entry is *gmlEntryDataLoaded*.
