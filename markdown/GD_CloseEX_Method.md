# Close Method

### Description

The **Close** method explicitly closes the **ExecuteSQL** object and any
**SQLParameter** objects associated with it. Oracle resources are freed.

### Syntax

object.**Close( )**

### Elements

**object**

Required. The **ExecuteSQL** interface.

### Remarks

After the **Close** method is called, the **ExecuteSQL** object, its
**SQLParameters** collection, and any **SQLParameter** objects
associated with this statement are set to an invalid state.
