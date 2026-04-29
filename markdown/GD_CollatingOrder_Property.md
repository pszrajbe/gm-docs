# CollatingOrder Property

### Description

The **CollatingOrder** property returns the sequence of the sort order
in text for string comparison or sorting. The collating order is
specified with the ***locale*** argument of the
**GDatabase.[CreateDatabase](GD_CreateDatabase_Method.htm)** method.

Select the **Constant** button for a list of possible constant values.

### Syntax

object.**CollatingOrder**

### Elements

**object**

Required. The **GDatabase** or **GField** object.

### DataType

Read-only Long

### Remarks

Referencing the **CollatingOrder** property for a **GField** object
owned by **GIndex** object results in an error.
