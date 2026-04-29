# GeometryCount Property

### Description

The **GeometryCount** property returns the number of records in the
input recordset that match the attribute filter and which have valid
geometries for the specified geometry field. The count is the same as
that in the **RecordCount** property, minus records containing null
geometries or geometries which could not be retrieved from the
recordset.

### Syntax

object.**GeometryCount**

### Elements

**object**

Required. The **LegendEntry** object.

### DataType

Read-Only Long

### Remarks

The **GeometryCount** property returns 0 until the status of the legend
entry is *gmlEntryDataLoaded*.
