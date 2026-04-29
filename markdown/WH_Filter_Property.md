# Filter Property

### Description

The **Filter** property limits the output recordset by appending an
SQL-equivalent WHERE clause to the query criteria. For example, setting
the **Table** property to \"Cities\" and the **Filter** property to
\"Population \> 100000\" results in a recordset that contains all cities
with more than 100,000 people.

------------------------------------------------------------------------

**Note**: Do not use the "WHERE" keyword in setting the **Filter**
property.

------------------------------------------------------------------------

### Syntax

object.**Filter**

### Elements

**object**

Required. The **OriginatingPipe** object.

### DataType

Read-write String

### Remarks
