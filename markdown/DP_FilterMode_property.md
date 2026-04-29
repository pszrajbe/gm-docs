# FilterMode Property

### Description

The **FilterMode** property sets or gets the mechanism by which the rows
of the recordset are filtered.

### Syntax

object.**FilterMode**

### Elements

**object**

Required. The **ValueListFilterPipe** object.

### DataType

Read/Write Long Integer

### Remarks

**FilterMode** should be set to one of the following constants:

- *gmvlfpInclusion*
- *gmvlfpExclusion*

When the **FilterMode** is set to *gmvlfpInclusion*, only those rows in
the input recordset whose values appear in the ValueList array will be
passed to the output recordset; all other rows will be filtered out.

When the **FilterMode** is set to *gmvlfpExclusion*, only those rows in
the input recordset whose values do not appear in the ValueList array
will be passed to the output recordset; all other rows will be filtered
out.

When multiple fields are involved, a logical \"and\" is applied, and a
record must match on the values for all of the fields. Conversely, a
record is rejected if any single field value fails to match.

The default value is *gmvlfpInclusion*.
