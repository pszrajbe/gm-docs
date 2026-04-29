# Execute Method

### Description

The **Execute** method executes the SQL statement associated with the
**ExecuteSQL** object in the underlying database.

### Syntax

object.**Execute( )**

### Elements

**object**

Required. The **ExecuteSQL** interface.

### Remarks

The **SQL** property must be set before calling this method. If the
statement includes any parameters, an SQL parameter must be created and
appended to the SQL parameters collection for each SQL parameter in the
statement before calling this method. Any SQL parameters associated with
this statement will have their output values updated when this method
returns.
