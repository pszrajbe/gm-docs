# GetPicklist Method

### Description

Returns a recordset containing value-description pairs for the picklist,
as filtered by the given filter(if a filter is not provided, then it
returns all records). The returned records contain all possible values
that can be assigned to the current field.

### Syntax

object.**GetPicklist()**

### Elements

**object**

Required. The **Picklist** extension.

### Return Value

***DataType:*** GRecordset \*\
***Description:*** A snapshot recordset representing the list of values
and descriptions from the picklist table.
